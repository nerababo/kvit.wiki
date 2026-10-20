# Izrada fakture

Faktura se pravi u kartici **Nova faktura**. Lijevo su vaši proizvodi i klijenti, desno je faktura onako kako će izgledati u PDF-u.

## Stavke

| Šta želite | Kako |
|---|---|
| Dodati stavku | Prevucite proizvod na fakturu, na mjesto gdje ga želite. Plava linija pokazuje gdje će se pojaviti. Na mobitelu dugme **+** iznad fakture otvara listu; kliknite **+** pored proizvoda. |
| Povećati količinu | Prevucite isti proizvod ponovo; količina se poveća za 1. Ili upišite količinu direktno. |
| Promijeniti redoslijed | Uhvatite stavku za ručku **⋮⋮** lijevo od broja i prevucite je gore ili dolje. |
| Ukloniti stavku | Kliknite **×** na kraju reda ili prevucite stavku nazad u lijevi panel. |
| Promijeniti naziv, cijenu, rabat | Kliknite u polje na fakturi i upišite. |

Brojeve možete pisati kako ste navikli: `1200`, `1.200,50`, `1200.50` ili `2.222.222`.

### Uvoz stavki iz Excela

Ako imate listu stavki u Excelu, sačuvajte je kao CSV s kolonama `naziv;količina;cijena;PDV` i prevucite fajl na fakturu. Sve stavke se dodaju odjednom. Primjer: [primjer-stavke.csv](https://github.com/nerababo/kvit/blob/main/primjer-stavke.csv)

```
naziv;količina;cijena;PDV
Izrada logotipa;1;350;17
Sat konsultacija;4;60;17
```

Kolona PDV nije obavezna (zadano 17%).

## Kupac

Prevucite klijenta iz lijeve liste u polje **Kupac** ili kliknite **Odaberi** pored klijenta. Na fakturi se prikažu naziv, adresa, JIB i PDV broj kupca.

## Kolone na fakturi

Dugme **Kolone** iznad fakture sakriva kolone koje vam ne trebaju: redni broj, jedinica mjere, količina, cijena, rabat i PDV %. Naziv i iznos se uvijek prikazuju. Izbor važi za sve dokumente i za PDF.

Kad je kolona **Cijena** skrivena, iznos stavke upisujete direktno u kolonu **Iznos**. Tako pravite jednostavnu fakturu tipa „Održavanje stranice, 500 KM“.

## Datumi i broj

- **Datum izdavanja** i **Rok plaćanja** mijenjate klikom na datum. Za ponudu piše „Ponuda važi do“.
- **Broj** se dodjeljuje sam, redom (1/2026, 2/2026…). Svi dokumenti dijele isti niz brojeva.

## Ukupno i iznos slovima

Kvit računa osnovicu, PDV po stopama i iznos za uplatu, te ispisuje iznos slovima, npr. „hiljadu devetsto trideset KM i 50/100“.

## Podnožje: plaćanje i napomena

Na dnu fakture, sitnim slovima:

- **plaćanje:** žiro račun i poziv na broj (iz kartice Moja firma),
- **napomena:** kliknite na tekst i upišite, npr. uslove isporuke ili zahvalu. Prazna napomena se ne štampa.

## Dugmad iznad fakture

| Dugme | Šta radi |
|---|---|
| Izbornik vrste | Bira vrstu: faktura, predračun, ponuda ili avansna faktura. Vidi [Vrste dokumenata](Vrste-dokumenata). |
| **+ Stavke i kupci** | Samo na mobitelu: otvara listu proizvoda i klijenata. |
| **Uredi izgled** | Logo, boja, slova i raspored. Vidi [Izgled dokumenata](Izgled-dokumenata). |
| **Kolone** | Prikaz i sakrivanje kolona. |
| **Nova** | Prazna faktura. |
| **PDF / Štampa** | PDF ili štampa (A4). |
| **Sačuvaj u arhivu** | Sprema dokument i priprema sljedeći broj. |

## Izmjena sačuvanog dokumenta

U **Arhivi** kliknite **Otvori** pored dokumenta. Dokument se otvori u kartici Nova faktura; nakon izmjene kliknite **Sačuvaj u arhivu**. Za pogrešnu fakturu koja je već poslana kupcu koristite **storno**, ne brisanje.
