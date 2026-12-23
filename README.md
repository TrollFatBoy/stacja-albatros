# Stacja Albatros · strona

Pocztówki z miejsc, których nie ma / Postcards from places that don't exist.
Instagram: [@stacja.albatros](https://www.instagram.com/stacja.albatros/)

Adres strony po włączeniu GitHub Pages: **https://trollfatboy.github.io/stacja-albatros/**

---

## Wrzucenie na GitHub Pages, klik po kliku

1. Wejdź na **github.com** i zaloguj się (konto `trollfatboy`).
2. Kliknij **+** w prawym górnym rogu, potem **New repository**.
3. W polu **Repository name** wpisz `stacja-albatros`. Zaznacz **Public**. Nic więcej nie zaznaczaj. Kliknij **Create repository**.
4. Na pustej stronie repozytorium kliknij link **uploading an existing file**.
5. Otwórz rozpakowany folder `stacja-albatros` i przeciągnij do okna przeglądarki **całą jego zawartość**: `index.html`, `pocztowki.js`, `README.md`, `robots.txt`, `sitemap.xml` i folder `img`.
6. Poczekaj, aż wszystkie pliki się wczytają (około 40 plików). Na dole kliknij **Commit changes**.
7. Wejdź w **Settings** (zakładka u góry repozytorium), potem w menu po lewej **Pages**.
8. W sekcji **Build and deployment**: **Source** ustaw na **Deploy from a branch**, **Branch** na **main**, folder na **/ (root)**. Kliknij **Save**.
9. Po 1–2 minutach na górze tej samej strony pojawi się adres strony. Otwórz go i sprawdź.
10. Wklej adres do bio na Instagramie.

Plik `.nojekyll` jest w paczce na wszelki wypadek. Na Macu jest ukryty (pokażesz go skrótem Cmd + Shift + kropka), ale bez niego strona też działa.

## Dodanie nowej pocztówki

1. W repozytorium wejdź do folderu `img`, kliknij **Add file → Upload files** i wrzuć obraz `pNN.jpg` (960×1200 px, np. `p25.jpg`). **Commit changes**.
2. Wróć do głównego folderu, kliknij plik `pocztowki.js`, potem ikonę ołówka (Edit).
3. Skopiuj ostatni wpis `{n:24, ...}`, wklej go przed końcowym `];`, dodaj przecinek po poprzednim wpisie i zmień numer, nazwy, datę, opisy oraz pozycję pinezki `x`, `y` (procenty mapy).
4. **Commit changes**. Strona odświeży się sama po około minucie.

**Premiera o godzinie:** wpis z polem `od:"2026-12-31T18:00:00+01:00"` można wrzucić wcześniej. Strona pokaże go dopiero o tej godzinie. Podgląd z przyszłości: dopisz do adresu `?dzien=2026-12-31T18:00`.

## Gdyby repozytorium miało inną nazwę

Zamień adres `https://trollfatboy.github.io/stacja-albatros/` na nowy w trzech plikach: `index.html` (znaczniki podglądu linku na górze), `robots.txt` i `sitemap.xml`.

## Pliki

- `index.html` – cała strona (HTML, CSS, JS)
- `pocztowki.js` – dane pocztówek (PL/EN, historia, ciekawostka, pinezka na mapie)
- `img/` – pocztówki `p01–p34`, tapety `t01–t04`, mapa, logo, favicony, obraz podglądu linku `og.jpg`
