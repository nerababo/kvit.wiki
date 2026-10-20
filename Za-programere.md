# Za programere

## Kako je Kvit napravljen

- **Jedan fajl:** cijela aplikacija je `index.html` (HTML, CSS i JavaScript), bez build koraka i bez frameworka.
- **Bez servera:** podaci se čuvaju u `localStorage` preglednika pod ključem `kvit-v1` kao jedan JSON objekt (firma, izgled, klijenti, proizvodi, dokumenti, ponavljajuće fakture, nacrt).
- **Bez biblioteka:** Excel fajlovi (.xlsx) se pišu i čitaju vlastitim kodom (SpreadsheetML + zip; čitanje koristi `DecompressionStream` preglednika). PDF se pravi preko dijaloga za štampu i CSS-a za A4.
- **Vanjski resursi:** samo fontovi s Google Fonts.

## Vlastita kopija

Kvit je statična stranica:

- **GitHub Pages:** forkujte repozitorij, pa Settings → Pages → Deploy from branch → `main` / root.
- **Cloudflare Pages ili Netlify:** povežite repozitorij, bez build komande, izlazni folder `/`.
- **Lokalno:** otvorite `index.html` u pregledniku.

## Struktura repozitorija

| Fajl | Sadržaj |
|---|---|
| `index.html` | Cijela aplikacija |
| `assets/` | Logo (SVG) i ikona za mobitel |
| `primjer-stavke.csv` | Primjer za uvoz stavki |
| `README.md` | Opis i plan razvoja |
| `LICENSE` | MIT licenca |

## Doprinos

1. Otvorite [Issue](https://github.com/nerababo/kvit/issues) s opisom greške ili prijedloga.
2. Za veće izmjene prvo se dogovorimo u Issueu.
3. Pull request neka bude mali i ima jedan cilj. Provjerite ekran, PDF (štampu) i mobitel.

Plan razvoja je u [README-u](https://github.com/nerababo/kvit#plan-razvoja).

## Licenca

[MIT](https://github.com/nerababo/kvit/blob/main/LICENSE)
