# Masovno izdavanje

Više dokumenata odjednom. Nalazi se na dnu kartice **Arhiva**, u odjeljku **Masovno izdavanje**.

## A) Iz Excel ili CSV fajla

### 1. Preuzmite predložak

Kliknite **Preuzmi predložak (.xlsx)**. Fajl `Kvit-predlozak-masovno-izdavanje.xlsx` ima četiri lista:

| List | Sadržaj |
|---|---|
| **Fakture** | Ovdje upisujete podatke. Ima primjer redove i padajuće liste za vrstu i PDV. |
| **Uputstvo** | Kratko uputstvo. |
| **Klijenti** | Vaši postojeći klijenti, da nazive prepišete tačno. |
| **Proizvodi** | Vaši proizvodi i cijene. |

### 2. Popunite list „Fakture“

**Jedan red je jedna stavka.** Redovi s istim brojem u prvoj koloni čine jedan dokument.

| Kolona | Obavezno | Prazno znači |
|---|---|---|
| Faktura br. u fajlu | da | – |
| Vrsta | ne | Faktura (može i Predračun ili Ponuda) |
| Datum | ne | dan učitavanja |
| Rok plaćanja (dana) | ne | 15 |
| Kupac | da, u prvom redu dokumenta | – |
| Adresa kupca, JIB kupca, PDV broj kupca | ne | – |
| Stavka | da | – |
| Jed. mjere | ne | kom |
| Količina | ne | 1 |
| Cijena bez PDV-a | da | – |
| Rabat % | ne | 0 |
| PDV % | ne | 17 |
| Napomena | ne | – |

Primjer: dokument 1 ima jednu stavku, dokument 2 ima tri.

| Faktura br. u fajlu | Kupac | Stavka | Količina | Cijena bez PDV-a |
|---|---|---|---|---|
| 1 | Tehno servis d.o.o. | Izrada web stranice | 1 | 1200 |
| 2 | Kafe bar Most | Održavanje za {mjesec} | 1 | 150 |
| 2 | | Hosting i domena | 1 | 96 |
| 2 | | Konsultacije | 3 | 60 |

Pravila:

- Podatke o kupcu, vrstu, datum, rok i napomenu dovoljno je upisati **u prvi red** dokumenta.
- Brojevi: `1200`, `1.200,50` ili `1200.50`. Datumi: `20.10.2026.` ili kao datum u Excelu.
- `{mjesec}` i `{godina}` u nazivu stavke zamjenjuju se mjesecom i godinom datuma dokumenta.
- **Obrišite primjer redove** (kupac počinje sa „PRIMJER“). Kvit ih neće izdati.

### 3. Učitajte fajl

Kliknite **Učitaj popunjen fajl** ili prevucite fajl na označeno polje. Podržani su `.xlsx` i `.csv`. Stari format `.xls` nije podržan; u Excelu odaberite *Sačuvaj kao* → `.xlsx`.

### 4. Provjerite pregled

Kvit **još ništa ne izdaje**. Prvo prikaže:

- koliko je dokumenata i stavki pronađeno,
- tabelu s kupcem, datumom, brojem stavki, iznosom i statusom (**Spremno** ili **Greška**),
- poruke po redovima, npr. „Red 9: datum „32.13.2026“ nije ispravan“.

Crvene poruke su **greške**: taj dokument se ne izdaje dok ne ispravite fajl. Žute poruke su **upozorenja** (npr. JIB nema 13 cifara): dokument se izdaje, ali provjerite podatak.

Kupac se prepoznaje po JIB-u ili tačnom nazivu. Novi kupci imaju oznaku **novi**; označite kvačicu da ih Kvit doda u listu klijenata.

### 5. Izdajte

Kliknite **Izdaj N dokumenata**. Ispravni dokumenti dobiju brojeve redom, onako kako su poredani u fajlu. Dokumente s greškom ispravite u fajlu i učitajte samo njih ponovo.

### CSV

Iste kolone, istim redom, s redom zaglavlja na vrhu. Odvajanje tačka-zarezom (preporučeno), zarezom ili tabulatorom. Tekst s tačka-zarezom stavite u navodnike. Kodiranje UTF-8.

## B) Isti dokument za više kupaca

Za članarine, isto održavanje za više firmi i slično.

1. U kartici **Nova faktura** napravite dokument sa stavkama (kupca ne morate birati).
2. U **Arhivi**, u odjeljku **Isti dokument za više kupaca**, označite kupce (ili **Označi sve**).
3. Kliknite **Izdaj N dokumenata**.

Svaki kupac dobija svoj dokument sa sljedećim brojem, današnjim datumom i istim rokom plaćanja kao dokument u editoru.
