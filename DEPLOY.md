# VisionCraft AI — instrukcja wdrożenia (darmowy hosting)

Strona jest w pełni statyczna: `index.html` + folder `assets/`. Nie wymaga backendu ani builda.

```
visioncraft-site/
├── index.html      ← cała strona (HTML + CSS + JS + 4 języki)
├── DEPLOY.md       ← ta instrukcja
└── assets/         ← logo, favicony (+ tu wrzucaj przyszłe zdjęcia/wideo-plakaty)
```

---

## Opcja A (zalecana): Cloudflare Pages — drag & drop, 2 minuty

Masz już konto Cloudflare (strona travelandshield na Workers), więc:

1. Wejdź na **https://dash.cloudflare.com** i zaloguj się.
2. W menu bocznym: **Workers & Pages → Create → Pages → Upload assets** (metoda "Direct Upload").
3. Nazwij projekt np. `visioncraftai` → **Create project**.
4. Przeciągnij **cały folder `visioncraft-site`** (albo kliknij "select from computer" i wskaż folder).
5. Kliknij **Deploy site**. Po ~30 sekundach strona żyje pod adresem:
   `https://visioncraftai.pages.dev`
6. Aktualizacja strony w przyszłości: **Workers & Pages → visioncraftai → Create new deployment** → przeciągasz folder ponownie.

**Własna domena (opcjonalnie, później):** w projekcie Pages → zakładka **Custom domains** → dodaj np. `visioncraftai.com` (domenę trzeba kupić, ale sam hosting pozostaje darmowy).

## Opcja B: GitHub Pages (masz konto travelandshield-create)

1. Na github.com: **New repository** → nazwa `visioncraftai` → Public → Create.
2. **Add file → Upload files** → przeciągnij zawartość folderu `visioncraft-site` (index.html musi być w katalogu głównym repo, a obok niego folder `assets`).
3. **Commit changes**.
4. **Settings → Pages → Branch: main / (root) → Save**.
5. Po 1–2 min strona działa pod `https://travelandshield-create.github.io/visioncraftai/`.

---

## Po wdrożeniu — 3 rzeczy do podpięcia

### 1. Formularz kontaktowy (żeby wiadomości przychodziły na maila)
Teraz formularz działa w trybie awaryjnym: otwiera program pocztowy z gotową wiadomością na visioncraftaiworks@gmail.com. Żeby wiadomości przychodziły bezpośrednio:
1. Załóż darmowe konto na **https://formspree.io** (na visioncraftaiworks@gmail.com).
2. **New form** → skopiuj ID formularza (wygląda jak `xdorwqbz`).
3. W `index.html` znajdź `YOUR_FORM_ID` i podmień na swoje ID.
4. Wgraj stronę ponownie (Opcja A pkt 6).
Darmowy plan Formspree = 50 wiadomości/mies. — dla portfolio aż nadto.

### 2. Filmy (kafelki "The Work" i "Featured")
W `index.html` szukaj komentarzy **`INSERT VIDEO`** — przy każdym jest gotowy szablon iframe. Najlepiej Vimeo (czysty player, bez reklam):
```html
<div style="position:relative;aspect-ratio:16/9;border-radius:14px;overflow:hidden;border:1px solid #222a4b">
  <iframe src="https://player.vimeo.com/video/TWOJE_ID?title=0&byline=0&portrait=0&color=e3b04a"
          style="position:absolute;inset:0;width:100%;height:100%;border:0"
          allow="autoplay; fullscreen; picture-in-picture" allowfullscreen></iframe>
</div>
```
Podmieniasz cały `<div class="video-ph">…</div>` na powyższe. YouTube analogicznie: `https://www.youtube.com/embed/VIDEO_ID?rel=0`.

### 3. Zdjęcia
Szukaj komentarzy **`REPLACE IMAGE`**:
- **Suwak Przed/Po**: wrzuć `assets/before.jpg` i `assets/after.jpg` (ten sam kadr, wersja log i po gradingu), wstaw `<img>` do warstw `.ba-before` / `.ba-after` — wzór w komentarzu.
- **Panel "The Studio"**: podmień emblemat na zdjęcie studia/portret (`assets/studio.jpg`).
- **Opinie klientów**: podmień `[ Client Name ]` na prawdziwe nazwiska, gdy zbierzesz opinie.
- **Statystyki** w sekcji Studio: podmień liczby na własne (`data-to="..."`).

## Zmiana treści / języków
Wszystkie teksty w 4 językach są w jednym miejscu: obiekt `I18N` na dole `index.html` (sekcje `en:`, `fr:`, `de:`, `pl:`). Edytujesz tekst przy kluczu i wgrywasz stronę ponownie.
