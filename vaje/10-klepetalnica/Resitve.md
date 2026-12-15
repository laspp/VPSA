# Rešitve primerov programerskih nalog (sistemi s porazdeljenim pomnilnikom)

## Naloga 1

Strežnik metodo `Accept` pokliče samo enkrat, zato sprejme le prvo povezavo. Ko jo obdela, se funkcija `main` konča in strežnik preneha delovati. Ostali odjemalci odgovora ne dobijo.

Popravek: povezave sprejemamo v neskončni zanki in vsako povezavo obdelamo v svoji gorutini, da lahko strežemo več odjemalcem hkrati.

```go
package main

import (
	"fmt"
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
	for {
		conn, err := listener.Accept()
		if err != nil {
			fmt.Println(err)
			continue
		}
		go handle(conn)
	}
}
```

## Naloga 2

Klic `client.Go` zahtevo pošlje asinhrono, zato lahko s stavkom `select` čakamo na odgovor ali na iztek konteksta:

```go
// Deposit na odjemalcu pokliče oddaljeno metodo in čaka na odgovor
func Deposit(client *rpc.Client, id int) error {
	ctx, cancel := context.WithTimeout(context.Background(), 100*time.Millisecond)
	defer cancel()
	// client.Go pošlje zahtevo in takoj vrne, ne da bi čakal na odgovor;
	// ko odgovor prispe, se klic (call) pojavi na kanalu call.Done
	call := client.Go("Bank.Deposit", id, new(bool), nil)
	select {
	case <-call.Done:
		return call.Error
	case <-ctx.Done():
		return ctx.Err()
	}
}
```

Blokirajočega klica `client.Call` ne moremo uporabiti neposredno, saj ne sprejme konteksta. Odjemalec bi na zamujen odgovor preprosto počakal in zahteve ne bi nikoli ponovil.

Končno stanje je večje od 100, ker polog ni idempotenten. Če odgovor zamudi, je strežnik polog že izvedel. Odjemalec po izteku časovne omejitve zahtevo ponovi in strežnik isti polog izvede še enkrat.

Popravek: strežnik si zapomni oznake že obdelanih zahtev. Ponovljene zahteve ne izvede še enkrat, odgovor pa vseeno pošlje, saj se je prejšnji morda izgubil. Brez odgovora bi odjemalec zahtevo ponavljal v nedogled. V strukturo `Bank` dodamo slovar `processed`, ki ga v `main` ustvarimo z `bank := &Bank{processed: map[int]bool{}}`:

```go
type Bank struct {
	mu        sync.Mutex
	balance   int          // stanje na strežniku
	processed map[int]bool // oznake že obdelanih zahtev
}

// Deposit na strežniku izvede polog
func (b *Bank) Deposit(id int, reply *bool) error {
	b.mu.Lock()
	if !b.processed[id] {
		b.processed[id] = true
		b.balance += 10
	}
	b.mu.Unlock()
	if rand.Intn(2) == 0 { // odgovor zamudi in se za odjemalca izgubi
		time.Sleep(200 * time.Millisecond)
	}
	return nil
}
```

Ključavnica je potrebna. Paket `net/rpc` vsako zahtevo obdela v svoji gorutini, zato lahko ponovljena zahteva teče hkrati s prvotno, ki še čaka na pošiljanje odgovora.

## Naloga 3

Izvršljivo datoteko zgradimo z ukazom `go build ./cmd/server`. Dobi ime po mapi, v kateri je paket `main`, torej `server` (v sistemu Windows `server.exe`).

Koda se ne prevede zaradi naslednjih napak:

- Paket `store` uvozimo s potjo `"store"`. Pot uvoza paketa iz našega modula je sestavljena iz imena modula in poti do mape paketa, zato mora biti `"github.com/vpsa/kvstore/store"`. Go sicer paket `store` išče med standardnimi paketi in ga ne najde.
- Datoteka `store/store.go` je v mapi `store`, vendar določa paket `storage`. V kodi paket uporabljamo pod imenom iz stavka `package`, zato `store.New` ni definiran. Paket preimenujemo v `store`, saj imajo paketi po dogovoru isto ime kot mapa. Druga možnost je, da v `main.go` pišemo `storage.New`, vendar je to zavajajoče.
- Metoda `get` ni izvožena, zato je iz paketa `main` ne moremo poklicati. Preimenujemo jo v `Get`.
- Modul `github.com/google/uuid` ni naveden v `go.mod`, zato se prevajanje ustavi z napako `no required module provides package github.com/google/uuid`. Odvisnost dodamo z ukazom `go get github.com/google/uuid` ali `go mod tidy`.

Popravljena `store/store.go`:

```go
// Package store implements a simple in-memory key-value store that is safe for concurrent use.
package store

import "sync"

// Store holds key-value pairs.
type Store struct {
	lock sync.RWMutex
	data map[string]string
}

// New creates an empty store.
func New() *Store {
	return &Store{data: make(map[string]string)}
}

// Put stores value under key.
func (s *Store) Put(key, value string) {
	s.lock.Lock()
	defer s.lock.Unlock()
	s.data[key] = value
}

// Get returns the value stored under key and reports whether the key exists.
func (s *Store) Get(key string) (string, bool) {
	s.lock.RLock()
	defer s.lock.RUnlock()
	v, ok := s.data[key]
	return v, ok
}
```

Popravljena `cmd/server/main.go`:

```go
package main

import (
	"fmt"

	"github.com/google/uuid" // paket za ustvarjanje naključnih enoličnih identifikatorjev (UUID)
	"github.com/vpsa/kvstore/store"
)

func main() {
	s := store.New()
	for i := range 3 {
		key := uuid.NewString()            // enoličen ključ vnosa
		s.Put(key, fmt.Sprint("vnos ", i)) // vrednost z zaporedno številko
		v, ok := s.Get(key)
		fmt.Println(key, v, ok)
	}
}
```

Po popravku ukaz `go mod tidy` v `go.mod` doda odvisnost od modula `github.com/google/uuid` in ustvari datoteko `go.sum`.

Kolega modul doda v svoj `go.mod` z ukazom `go get github.com/vpsa/kvstore` in paket uvozi s potjo `github.com/vpsa/kvstore/store`.

## Naloga 4

Napaki:

- Polji `name` in `location` v sporočilu `Station` imata isto številko. Številke polj morajo biti znotraj sporočila različne, zato polju `location` dodelimo številko 3.
- Metoda `ListStations` nima argumenta. gRPC zahteva natanko en argument, ki mora biti sporočilo, zato uporabimo vgrajeni tip `google.protobuf.Empty`.

Iz istega razloga metoda `GetLast` ne more prejeti kar niza z oznako postaje. Oznako zavijemo v sporočilo `StationID`.

```protobuf
syntax = "proto3";

package weather;
option go_package = "weather/proto/weatherpb";

import "google/protobuf/empty.proto";

message Station {
    string id = 1;
    string name = 2;
    string location = 3;
}

message StationID {
    string id = 1;
}

message Measurement {
    string station_id = 1;
    double temperature = 2;
    double humidity = 3;
}

message UploadSummary {
    int32  count = 1;
    double avg_temperature = 2;
}

service WeatherService {
    rpc AddStation(Station) returns (google.protobuf.Empty);
    rpc ListStations(google.protobuf.Empty) returns (stream Station);
    rpc GetLast(StationID) returns (Measurement);
    rpc Upload(stream Measurement) returns (UploadSummary);
    rpc Watch(StationID) returns (stream Measurement);
}
```

## Naloga 5

Dopolnjena metoda `run`:

```go
func (n *Node) run() {
	for w := range n.in {
		time.Sleep(50 * time.Millisecond) // zakasnitev omrežja
		n.lock.Lock()
		n.store[w.Key] = w.Value
		n.lock.Unlock()
		if n.next != nil {
			n.next.in <- w // posredujemo nasledniku
		} else {
			close(w.Ack) // rep potrdi vpis
		}
	}
}
```

Program izpiše `vpis potrjen, x = 1`.

Ključavnico potrebujemo, ker metodo `Read` kliče druga gorutina (odjemalec) hkrati z gorutino `run`, ki v slovar piše. Brez ključavnice bi prišlo do tveganega stanja.

Pred potrditvijo lahko `head.Read("x")` že vrne `1`, `tail.Read("x")` pa še prazen niz. Če bi odjemalci brali iz različnih procesov, bi lahko en odjemalec videl novo vrednost, drugi pa za njim še staro, kar krši strogo skladnost. Rep ima samo potrjene zapise, zato branje iz repa vedno vrne zadnje potrjeno stanje.
