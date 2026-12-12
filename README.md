# Wojciech Ciebiera – portfolio

Strona portfolio: informatyk helpdesk (PC Help, Cieszyn) i twórca stron internetowych.
Realizacje: sklep **Retro Arena** (Next.js, AI, Stripe, Cloudflare) i katalog **Evol Miniatures** (PHP, MySQL).

Strona jest statyczna: jeden plik `index.html` (HTML, CSS i JavaScript) oraz folder `img`. Nie wymaga budowania ani serwera.

## Publikacja na GitHub Pages (za darmo)

1. Załóż konto na [github.com](https://github.com) i nowe repozytorium o nazwie `TWOJ-LOGIN.github.io`
   (zamiast `TWOJ-LOGIN` wpisz swoją nazwę użytkownika). Repozytorium ustaw jako **Public**.
2. W repozytorium kliknij **Add file → Upload files** i przeciągnij **całą zawartość** tego folderu
   (`index.html`, `404.html`, `robots.txt`, `sitemap.xml`, `.nojekyll`, `README.md` i folder `img`).
   Plik `.nojekyll` jest ukryty – w Windows włącz w Eksploratorze *Widok → Pokaż → Ukryte elementy*.
3. Kliknij **Commit changes**.
4. Wejdź w **Settings → Pages**. W sekcji *Build and deployment* wybierz
   *Source: Deploy from a branch*, gałąź `main` i folder `/ (root)`, potem **Save**.
5. Po 1–2 minutach strona będzie pod adresem `https://TWOJ-LOGIN.github.io/`.

### Po publikacji

- Adres strony (`https://ciebiera.github.io/`) jest już wpisany w `robots.txt`, `sitemap.xml` i w znacznikach podglądu linku w `index.html`.
- Dodaj stronę w [Google Search Console](https://search.google.com/search-console) i zgłoś mapę strony `sitemap.xml`.
- Własna domena (opcjonalnie): **Settings → Pages → Custom domain**, potem rekordy DNS u rejestratora
  według [instrukcji GitHub](https://docs.github.com/pages/configuring-a-custom-domain-for-your-github-pages-site),
  na końcu zaznacz **Enforce HTTPS**. Po zmianie domeny popraw adres w trzech plikach wymienionych wyżej.

## Struktura

| Plik / folder | Zawartość |
|---|---|
| `index.html` | cała strona |
| `404.html` | strona dla nieistniejących adresów |
| `img/retro-arena/`, `img/ofertator-allegro/`, `img/analizator-allegro/`, `img/evol-miniatures/` | zrzuty ekranu projektów (WebP 2400 px), `mini/` – miniatury, `pelne/` – całe strony |
| `img/og.png` | obrazek podglądu linku (1200 × 630) |
| `robots.txt`, `sitemap.xml` | informacje dla wyszukiwarek |
| `.nojekyll` | wyłącza przetwarzanie Jekyll na GitHub Pages |

## Edycja treści

- Stanowiska i umiejętności: tablice `JOBS`, `EDU` i `SK` w sekcji `<script>` pliku `index.html`.
- Zrzuty ekranu i podpisy w galeriach: obiekt `PROJ` w sekcji `<script>`
  (`[plik, adres widoczny na pasku, nazwa miniatury, podpis]`). Nowy zrzut dodaj w trzech rozmiarach:
  `img/<projekt>/nazwa.webp` (2400 × 1500), `mini/nazwa.webp` (480 × 300) i `pelne/nazwa.webp`.
- Opisy projektów i bloki „Wyzwanie / Moja rola / Rozwiązanie / Efekt”: elementy `<article class="proj">` w sekcji `id="realizacje"`.

## Kontakt

wojciech@ciebiera.int.pl
