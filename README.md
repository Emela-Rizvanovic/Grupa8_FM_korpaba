## Opis projekta
Ovaj projekat predstavlja testiranje kontakt forme na web aplikaciji **korpa.ba**, na stranici za pomoć korisnicima (`/pomoc`).

Projekat je rađen u okviru predmeta **Formalne metode**.

Testovi obuhvataju različite scenarije unosa podataka, uključujući pozitivne i negativne testne slučajeve, kao i provjeru validacije korisničkog unosa.

---

## Tehnike testiranja korištene u projektu

U okviru ovog projekta korištene su sljedeće tehnike testiranja:

- **Ekvivalentnost particioniranja (Equivalence Partitioning)**
- **Analiza granične vrijednosti (Boundary Value Analysis)**
- **Testiranje tabele odluka (Decision Table Testing)**
- **Testiranje tranzicije stanja (State Transition Testing)**
- **Testiranje izjava i pokrivenost (Statement Coverage)**
- **Testiranje odluka i pokrivenost (Decision Coverage)**
- **Pogađanje pogreške (Error Guessing)**
- **Istraživačko testiranje (Exploratory Testing)**

---

## Kako pokrenuti automatizirane testove

### Preduvjeti
Prije pokretanja testova potrebno je instalirati:

- **Node.js** (verzija 16 ili novija)
- **Microsoft Edge** browser (najnovija verzija)
- Aktivnu internet konekciju

---

### Korak 1: Ekstraktovanje ZIP fajla
Ako je projekat dostavljen kao ZIP fajl:

**Windows:**
- Pronaći ZIP fajl projekta
- Desni klik na fajl
- Odabrati opciju **Extract All… / Ekstraktuj sve…**
- Odabrati lokaciju i potvrditi ekstrakciju

---

### Korak 2: Instalacija dependencies
Otvoriti Command Prompt ili PowerShell i pozicionirati se u root folder projekta:

```bash
cd naziv-projekta
```


Zatim instalirati sve potrebne pakete:
```bash
npm install
```

Ova komanda će instalirati sljedeće biblioteke:
- selenium-webdriver (^4.x)
- mocha (^11.x)
- chai (^6.x)

Napomena: Selenium WebDriver automatski upravlja browser driverom za Microsoft Edge.

### Korak 3: Pokretanje testova
Za pokretanje svih automatizovanih testova koristiti:
```bash
npm test
```

Tokom izvršavanja testova automatski se otvara Microsoft Edge browser i vrši se testiranje kontakt forme.

### Korak 4: Pregled rezultata
Nakon izvršenja testova, u terminalu će se prikazati:

✅ Uspješno izvršeni testovi (passing)
❌ Neuspješni testovi (failing)
⏱️ Ukupno vrijeme izvršenja testova


⚙️ Tehničke napomene
- Svaki test sadrži setup i teardown logiku (before, beforeEach, after)
- Svaki test sadrži assert validacije pomoću Chai biblioteke
- Validacija forme se provjerava putem HTML5 browser poruka (validationMessage)
- Testovi se izvršavaju na realnoj web aplikaciji: https://www.korpa.ba/pomoc
- Stabilnost testova zavisi od dostupnosti web aplikacije i internet konekcije
- Microsoft Edge browser mora biti instaliran i ažuriran

🎓 Fakultet: FIT Mostar
📘 Predmet: Formalne metode
👩‍💻 Studenti: Lejla Gurić, Hana Hadžihusejnović, Emela Rizvanović - Grupa 8