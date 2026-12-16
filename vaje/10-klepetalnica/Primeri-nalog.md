# Primeri programerskih nalog (sistemi s porazdeljenim pomnilnikom)

## Naloga 1

Strežnik TCP od odjemalca prejme niz in mu ga vrne zapisanega z velikimi črkami. Ko strežnik preizkusimo z več odjemalci hkrati, odgovor dobi samo prvi. Pojasnite, zakaj se to zgodi, in strežnik popravite tako, da bo sočasno stregel poljubnemu številu odjemalcev.

```go
package main

import (
	"net"
	"strings"
	"time"
)

func handle(conn net.Conn) {
	defer conn.Close()
	buf := make([]byte, 1024)
	n, err := conn.Read(buf)
	if err != nil {
		return
	}
	conn.Write([]byte(strings.ToUpper(string(buf[:n]))))
}

func main() {
	listener, err := net.Listen("tcp", ":9876")
	if err != nil {
		panic(err)
	}
	conn, err := listener.Accept()
	if err != nil {
		panic(err)
	}
	handle(conn)
}
```

## Naloga 2

Odjemalec na strežniku desetkrat zapored izvede polog v višini 10 enot. Strežnik in odjemalec komunicirata s pomočjo paketa `net/rpc`. Vsaka zahteva ima enolično oznako `id`. Odgovor se na poti do odjemalca lahko izgubi, kar simuliramo tako, da strežnik včasih odgovori z zamudo, daljšo od časovne omejitve odjemalca. Odjemalec za vsak poskus nastavi časovno omejitev 100 ms in zahtevo ponavlja, dokler ne dobi odgovora.

- Dopolnite funkcijo `Deposit` na odjemalcu tako, da vrne napako klica `call.Error`, če odgovor strežnika prispe pravočasno, sicer pa napako konteksta `ctx.Err()`.
- Končno stanje je pogosto večje od 100. Pojasnite, zakaj in popravite metodo `Deposit` na strežniku tako, da bo končno stanje pravilno. Simulacije zakasnitve odgovora pri tem ne smete odstraniti. Namig: dodati bo potrebno tudi novo podatkovno strukturo v strukturo `Bank`. 

```go
package main

import (
	"context"
	"fmt"
	"math/rand"
	"net"
	"net/rpc"
	"sync"
	"time"
)

type Bank struct {
	mu      sync.Mutex
	balance int // stanje na strežniku
}

// Deposit na strežniku izvede polog
func (b *Bank) Deposit(id int, reply *bool) error {
	b.mu.Lock()
	b.balance += 10
	b.mu.Unlock()
	if rand.Intn(2) == 0 { // odgovor zamudi in se za odjemalca izgubi
		time.Sleep(200 * time.Millisecond)
	}
	return nil
}

// Deposit na odjemalcu pokliče oddaljeno metodo in čaka na odgovor
func Deposit(client *rpc.Client, id int) error {
	ctx, cancel := context.WithTimeout(context.Background(), 100*time.Millisecond)
	defer cancel()
	// client.Go pošlje zahtevo in takoj vrne, ne da bi čakal na odgovor;
	// ko odgovor prispe, se klic (call) pojavi na kanalu call.Done
	call := client.Go("Bank.Deposit", id, new(bool), nil)
	// manjkajoča koda
}

func main() {
	bank := &Bank{}
	rpc.Register(bank)
	listener, _ := net.Listen("tcp", ":9876")
	go rpc.Accept(listener)
	client, _ := rpc.Dial("tcp", "localhost:9876")
	for id := range 10 {
		for Deposit(client, id) != nil { // zahtevo ponavljamo, dokler ne uspe
		}
	}
	fmt.Println("končno stanje:", bank.balance)
}
```

## Naloga 3

Shrambo ključev in vrednosti smo organizirali v modul z naslednjo strukturo:

```
kvstore/
├── go.mod
├── cmd/
│   └── server/
│       └── main.go
└── store/
    └── store.go
```

- S katerim ukazom v mapi `kvstore` zgradimo izvršljivo datoteko strežnika in kako se ta datoteka imenuje?
- Koda se trenutno ne prevede. Poiščite napake, pojasnite, zakaj do njih pride, in jih odpravite. Pri popravljanju ne spreminjajte strukture map in imen datotek.
- Modul smo objavili v javnem repozitoriju `github.com/vpsa/kvstore`. Kolega želi v svojem modulu uporabiti paket `store`. Kaj mora narediti?

Datoteka `go.mod`:

```
module github.com/vpsa/kvstore

go 1.25
```

Datoteka `store/store.go`:

```go
package storage

import "sync"

type Store struct {
	lock sync.RWMutex
	data map[string]string
}

func New() *Store {
	return &Store{data: make(map[string]string)}
}

func (s *Store) Put(key, value string) {
	s.lock.Lock()
	defer s.lock.Unlock()
	s.data[key] = value
}

func (s *Store) get(key string) (string, bool) {
	s.lock.RLock()
	defer s.lock.RUnlock()
	v, ok := s.data[key]
	return v, ok
}
```

Datoteka `cmd/server/main.go`:

```go
package main

import (
	"fmt"
	"store"

	"github.com/google/uuid" // paket za ustvarjanje naključnih enoličnih identifikatorjev (UUID)
)

func main() {
	s := store.New()
	for i := range 3 {
		key := uuid.NewString()            // enoličen ključ vnosa
		s.Put(key, fmt.Sprint("vnos ", i)) // vrednost z zaporedno številko
		v, ok := s.get(key)
		fmt.Println(key, v, ok)
	}
}
```

## Naloga 4

Za vremenske postaje želimo pripraviti storitev gRPC. Začeli smo pisati opisno datoteko `weather.proto`, ki vsebuje dve napaki. Napaki odpravite in specifikacijo dopolnite z manjkajočimi sporočili in metodami:

- `GetLast`: odjemalec pošlje oznako postaje, strežnik vrne zadnjo meritev te postaje;
- `Upload`: postaja strežniku pošlje poljubno število meritev; ko strežnik prejme vse, vrne število sprejetih meritev in povprečno temperaturo;
- `Watch`: odjemalec pošlje oznako postaje, strežnik pa mu pošilja vsako novo meritev te postaje, dokler odjemalec klica ne prekliče.

Meritev vsebuje oznako postaje, temperaturo in vlažnost.

```protobuf
syntax = "proto3";

package weather;
option go_package = "weather/proto/weatherpb";

import "google/protobuf/empty.proto";

message Station {
    string id = 1;
    string name = 2;
    string location = 2;
}

// manjkajoča sporočila

service WeatherService {
    rpc AddStation(Station) returns (google.protobuf.Empty);
    rpc ListStations() returns (stream Station);
    // manjkajoče metode
}
```

## Naloga 5

Verižno replikacijo smo simulirali z gorutinami. Vsak proces v verigi je predstavljen s strukturo `Node`, zahteve za vpis prejema po kanalu `in`. Zaradi enostavnosti rep potrditev pošlje neposredno odjemalcu, tako da zapre kanal `Ack`.

- Dopolnite metodo `run` tako, da proces posodobi svojo shrambo in zahtevo posreduje nasledniku. Če je proces rep, naj potrdi vpis.
- Zakaj potrebujemo ključavnico `lock`, čeprav shrambo spreminja samo gorutina `run`?
- Kaj lahko vrne `head.Read("x")` in kaj `tail.Read("x")`, če ju odjemalec pokliče, preden prejme potrditev? Pojasnite, zakaj v osnovni različici verižne replikacije bralne zahteve obdeluje samo rep.

```go
package main

import (
	"fmt"
	"sync"
	"time"
)

type Write struct {
	Key, Value string
	Ack        chan struct{} // potrditev za odjemalca
}

type Node struct {
	lock  sync.RWMutex
	store map[string]string
	in    chan Write
	next  *Node // nil pri repu
}

func NewNode(next *Node) *Node {
	n := &Node{store: make(map[string]string), in: make(chan Write, 10), next: next}
	go n.run()
	return n
}

func (n *Node) run() {
	for w := range n.in {
		time.Sleep(50 * time.Millisecond) // zakasnitev omrežja
		// manjkajoča koda
	}
}

func (n *Node) Read(key string) string {
	n.lock.RLock()
	defer n.lock.RUnlock()
	return n.store[key]
}

func main() {
	tail := NewNode(nil)
	middle := NewNode(tail)
	head := NewNode(middle)

	w := Write{Key: "x", Value: "1", Ack: make(chan struct{})}
	head.in <- w
	<-w.Ack
	fmt.Println("vpis potrjen, x =", tail.Read("x"))
}
```
