# Izvještaji i e-KIF

Kartica **Izvještaji**.

## Period

Brzi izbor: **Ovaj mjesec**, **Prošli mjesec**, **Ova godina**, **Prošla godina**, ili upišite datume **Od** i **Do**.

U izvještaje ulaze fakture, avansne i storno fakture. Predračuni i ponude se ne računaju.

## Na ekranu

| Dio | Sadržaj |
|---|---|
| Ukupno | Fakturisano (sa PDV-om), osnovica, izlazni PDV, naplaćeno, otvoreno, odbitni ulazni PDV i **PDV za uplatu** (izlazni minus odbitni ulazni) |
| Promet po mjesecima | Broj faktura, iznos, naplaćeno i otvoreno po mjesecu |
| PDV po stopama | Osnovica i PDV za svaku stopu |
| Najbolji kupci | Kupci po iznosu u periodu |
| Dugovanja kupaca | Na današnji dan: nije dospjelo, 1–30, 31–60, 61–90 i preko 90 dana kašnjenja |

## Excel (.xlsx)

**Preuzmi Excel** daje fajl `Kvit-izvjestaj-OD_DO.xlsx` s listovima:

- **KIF:** knjiga izlaznih faktura,
- **KUF:** knjiga ulaznih faktura (vidi [Ulazne fakture](Ulazne-fakture)),
- **Promet po mjesecima,**
- **PDV po stopama** (samo za obveznike PDV-a),
- **Kupci,**
- **Dugovanja.**

Datumi i iznosi su pravi Excel datumi i brojevi, pa ih računovođa može sortirati i sabirati.

## e-KIF za UIO (.csv)

**Preuzmi e-KIF** pravi datoteku *e-Isporuke* za jedan kalendarski mjesec, po tehničkom uputstvu UIO za dostavljanje podataka iz knjigovodstvenih evidencija. Naziv fajla je u obliku `PDVBROJ_GGMM_2_01.csv`, npr. `200000000000_2610_2_01.csv`.

Uslovi:

- firma je u sistemu PDV-a,
- u kartici **Moja firma** upisan je PDV broj firme (12 cifara) i sjedište (entitet),
- odabran je tačno jedan mjesec (**Ovaj mjesec** ili **Prošli mjesec**).

Kako Kvit popunjava datoteku:

- Kupci s PDV brojem (12 cifara) idu u kolone za obveznike PDV-a; ostali u kolone za lica koja nisu obveznici. PDV broj kupca upisujete kod klijenta.
- PDV na isporuke licima koja nisu obveznici ide i u polje 32, 33 ili 34 PDV prijave, prema entitetu sjedišta vaše firme.
- Iznos fakture je **sa PDV-om**.
- Storno se iskazuje **negativnim iznosima**.
- Konačna faktura se iskazuje iznosom **umanjenim za avans**.
- Tip dokumenta: 01 za fakturu, 03 za avansnu fakturu.

> **Prije prve predaje neka datoteku provjeri vaš računovođa.** Tehničko uputstvo UIO ne određuje izričito neke od gornjih slučajeva (iznos sa ili bez PDV-a, negativni iznosi, avansi), pa su korištena uobičajena rješenja.

Datoteku **e-KUF** (e-Nabavke) pravi dugme pored, za ulazne fakture. Vidi [Ulazne fakture](Ulazne-fakture).

Izvor: [UIO – Podnošenje knjigovodstvenih evidencija elektronskim putem, tehničko uputstvo](https://www.uino.gov.ba/portal/wp-content/uploads/8-E-PROPISI/1-ePDV/3-Tehnicko-uputstvo-Dostavljanje-podataka-iz-knjigovodstvenih-evidencija.pdf)
