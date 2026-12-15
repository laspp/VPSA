# Klepetalnica

Tokrat bomo postavili preprosto klepetalnico, ki bo uporabnikom omogočala pogovor z velikim jezikovnim modelom, podobno kot storitve ChatGPT, Claude ali Gemini, le v precej manjšem obsegu. Strežnik bo jezikovni model izvajal lokalno s knjižnico [llama-go](https://github.com/liminalpurple/llama-go), z odjemalci pa se bo pogovarjal prek ogrodja gRPC, ki smo ga spoznali v [prejšnjih vajah](../08-grpc/Grpc.md).

## Jezikovni model in knjižnica llama-go

Knjižnica llama-go omogoča, da jezikovni model poganjamo neposredno v programu Go, brez zunanjih storitev ali programskih vmesnikov v oblaku. Llama-go prek vmesnika CGO kliče funkcije knjižnice [llama.cpp](https://github.com/ggml-org/llama.cpp), ki modele v formatu GGUF izvaja lokalno na procesorju ali grafičnem pospeševalniku. Pri delu z njo ločimo dva pojma:
- model (`llama.Model`) hrani uteži modela; naložimo ga samo enkrat,
- kontekst (`llama.Context`) je delovno stanje, v katerem model obdeluje poziv in generira odgovor nanj. Iz enega modela lahko ustvarimo več kontekstov.

Primer minimalnega klepeta z llama-go najdete v datoteki [chat.go](./koda/chat.go). Program naloži model, ustvari en kontekst in v zanki bere vprašanja s standardnega vhoda. Pri tem si velja zapomniti:

- Model si prejšnjih sporočil ne zapomni. Pri vsakem klicu `ctx.Chat` mu zato podamo celotno zgodovino pogovora (sistemski poziv, dosedanja vprašanja in odgovore ter novo vprašanje), sicer se pogovor ne nadaljuje smiselno.
- Kontekst ni varen za sočasno uporabo: v vsakem trenutku ga lahko uporablja le ena gorutina.
- Kontekst ima omejeno velikost (v primeru 4096 žetonov). Če zgodovina pogovora preraste velikost konteksta, klic `ctx.Chat` vrne napako.

### Priprava okolja

- Uporabite manjši model v formatu GGUF, ki teče na procesorju, na primer Qwen3-0.6B ali Qwen3-1.7B. Modele najdete na spletni strani [Hugging Face](https://huggingface.co/). Model Qwen3-1.7B je na voljo na [tej povezavi](https://huggingface.co/Qwen/Qwen3-1.7B-GGUF/tree/main).
- Knjižnica llama-go uporablja CGO in jo je treba pred uporabo prevesti. Sledite navodilom v [repozitoriju](https://github.com/liminalpurple/llama-go). Če pri prevajanju dobite napake zaradi manjkajoče knjižnice OpenSSL, knjižnico prevedite z ukazom `CMAKE_ARGS="-DLLAMA_OPENSSL=OFF" make libbinding.a`.
- Prevajalniku povejte, kje je prevedena knjižnica, nato pa primer poženite na gruči Arnes:
```bash
$ module load Go
$ export LIBRARY_PATH=../llama-go C_INCLUDE_PATH=../llama-go
$ srun --pty --constraint=turin go run . Qwen3-1.7B-Q8_0.gguf
```

## Domača naloga 8

Vaša naloga je, da primer [chat.go](./koda/chat.go) predelate v storitev gRPC, ki jo lahko hkrati uporablja več odjemalcev. Rešitev (modul) v obliki datoteke zip oddajte preko [spletne učilnice](https://ucilnica.fri.uni-lj.si/mod/assign/view.php?id=61268).

Storitev sestavljata:
- **strežnik**, ki ob zagonu enkrat naloži model in nato streže odjemalcem,
- **odjemalec**, ki od uporabnika bere sporočila s standardnega vhoda, jih pošilja strežniku in izpisuje odgovore modela.

Specifikacijo storitve v jeziku Protocol Buffers napišite sami (sporočila in storitev v datoteki `.proto`) in iz nje ustvarite kodo za strežnik in odjemalca. Kot izhodišče za strukturo modula lahko uporabite [predlogo](../08-grpc/koda/predloga/) iz prejšnjih vaj. Storitev naj nudi vsaj naslednje oddaljene metode ter ustrezna sporočila:

| Metoda | Opis |
|---|---|
| `Connect` | Odjemalec jo pokliče ob zagonu. Strežnik ustvari nov kontekst in prazen pogovor (s sistemskim pozivom) ter odjemalcu vrne identifikator seje. |
| `SendMessage` | Odjemalec pošlje identifikator seje in sporočilo uporabnika. Strežnik sporočilo skupaj z zgodovino pogovora preda modelu v kontekstu te seje, vprašanje in odgovor doda v zgodovino ter odjemalcu vrne odgovor. |
| `Disconnect` | Odjemalec jo pokliče, ko uporabnik konča pogovor (npr. ob Ctrl+D). Strežnik zapre kontekst seje (`ctx.Close()`) in pozabi njeno zgodovino. |

Pri tem upoštevajte še naslednje zahteve:
- Model naložite le enkrat (`llama.LoadModel`), za vsakega novega odjemalca pa ustvarite svoj kontekst (`model.NewContext`). Seje (kontekste in zgodovine pogovorov) hranite v delovnem pomnilniku, npr. v slovarju.
- Strežnik mora hkrati streči več odjemalcem. Ker kontekst ni varen za sočasno uporabo, poskrbite, da posamezen kontekst v vsakem trenutku uporablja le ena zahteva.
- Če odjemalec pošlje neznan identifikator seje, strežnik vrne napako s kodo `codes.NotFound`. Če klic `ctx.Chat` vrne napako, jo strežnik odjemalcu vrne s kodo `codes.Internal`. Odjemalec napako izpiše in nadaljuje.

Delovanje preverite tako, da poženete strežnik in vsaj dva odjemalca, ki se s strežnikom pogovarjata hkrati.

**Namig:** generiranje odgovora na procesorju lahko traja tudi več sekund. Za klic `SendMessage` zato v odjemalcu uporabite kontekst z dovolj dolgo časovno omejitvijo (npr. `context.WithTimeout` z eno minuto) ali pa kontekst brez časovne omejitve. Strežnik ob zagonu naj izpiše ime vozlišča, na katerem teče, da ga lahko podate odjemalcu, tako kot v [prejšnjih vajah](../08-grpc/Grpc.md).

**Rok za oddajo 5. 1. 2027.**
