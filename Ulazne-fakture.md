# Ulazne fakture (KUF)

Kartica **Ulazne fakture** služi za fakture koje dobijete od dobavljača: knjiga ulaznih faktura (KUF), ulazni PDV i datoteka e-KUF za UIO.

## Unos fakture

Popunite obrazac i kliknite **Dodaj u KUF**.

| Polje | Napomena |
|---|---|
| Dobavljač * | Kad dobavljača unesete drugi put, Kvit sam popuni sjedište, PDV broj, JIB i vrstu dokumenta. |
| Sjedište dobavljača | Kako piše na fakturi. |
| PDV broj / JIB | PDV broj ima 12 cifara, JIB 13. Za dobavljača u sistemu PDV-a upišite PDV broj. |
| Vrsta dokumenta | 01 roba i usluge iz zemlje, 02 vlastita potrošnja, 03 dati avans, 04 JCI (uvoz), 05 ostalo (npr. usluge iz inostranstva). |
| Broj fakture * | Broj s fakture dobavljača. Ista faktura istog dobavljača ne može se unijeti dva puta. |
| Datum fakture * | Datum izdavanja s fakture. |
| Datum prijema * | Kad ste fakturu primili. **Po ovom datumu faktura ulazi u mjesec (poreski period).** |
| Iznos bez PDV-a * | Osnovica. |
| PDV | Računa se sam (17%) dok ga ne promijenite. Za JCI upišite PDV s carinske deklaracije. |
| PDV koji se može odbiti | Jednak PDV-u, osim ako nemate pravo na odbitak (npr. reprezentacija): tada upišite 0 ili umanjen iznos. |
| Napomena | Za vas; ne ide u e-KUF. |

Ako firma nije u sistemu PDV-a, PDV koji se može odbiti je 0.

## Lista

Ispod obrasca su fakture za **Ovaj mjesec**, **Prošli mjesec** ili **Sve**, s ukupnim iznosima. **Uredi** učitava fakturu u obrazac (**Sačuvaj izmjene**), **Obriši** traži potvrdu.

## PDV za uplatu

U kartici **Izvještaji**, za odabrani period:

- **Odbitni ulazni PDV:** zbir PDV-a koji se može odbiti iz ulaznih faktura (po datumu prijema),
- **PDV za uplatu:** izlazni PDV iz izdanih faktura minus odbitni ulazni PDV. Ako je ulazni veći, piše **PDV preplata**.

## Excel i e-KUF

- **Preuzmi Excel** sadrži i list **KUF**.
- **Preuzmi e-KUF za UIO** pravi datoteku *e-Nabavke* za jedan mjesec (naziv npr. `200000000000_2610_1_01.csv`), po tehničkom uputstvu UIO: zaglavlje, jedan red po fakturi i zbirni red.

Kako Kvit popunjava e-KUF:

- iznos bez PDV-a, sa PDV-om, ulazni PDV, odbitni i neodbitni PDV prema unesenim podacima,
- neodbitni PDV ide i u polje 32, 33 ili 34 PDV prijave prema entitetu sjedišta vaše firme,
- za JCI (uvoz) PDV broj i JIB dobavljača su nule, kako traži uputstvo,
- paušalna naknada je 0.

> **Prije prve predaje neka datoteku provjeri vaš računovođa**, posebno raspodjelu neodbitnog PDV-a po poljima 32–34.

Uslovi su isti kao za e-KIF: firma u sistemu PDV-a, PDV broj firme (12 cifara) i odabran tačno jedan mjesec. Vidi [Izvještaji i e-KIF](Izvjestaji-i-e-KIF).
