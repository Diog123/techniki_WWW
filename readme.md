# Na czas? – opóźnienia tramwajów w Krakowie

Projekt indywidualny na zajęcia Techniki WWW.

Statyczna strona pokazująca przykładowe opóźnienia krakowskich tramwajów. Działa bez JavaScriptu i bez backendu: wszystko jest zrobione w HTML, CSS i Bootstrapie.

## Podstrony

| Plik | Zawartość |
|---|---|
| `index.html` | Odjazdy: tabele z trzech przystanków, rozwijane kolejne odjazdy, wyszukiwarka, komunikat o utrudnieniach, sekcja „Wkrótce” |
| `linie.html` | Kafelki z liniami tramwajowymi i ich średnim opóźnieniem |
| `kontakt.html` | Anonimowy formularz zgłoszenia problemu i rozwijane pytania |
| `help.html` | Wsparcie projektu z wyborem kwoty (wersja demonstracyjna) |

## Technologie

- HTML5 (znaczniki semantyczne)
- CSS3 (Flexbox, Grid, media queries, animacje)
- Bootstrap 5.3 

## Struktura plików

```
index.html
linie.html
kontakt.html
help.html
css/style.css
img/
mockupy/
```

## Wymagania

| Wymaganie | Gdzie |
|---|---|
| Mockupy | folder `mockupy/` |
| Min. 2 podstrony | 4 podstrony z tym samym nagłówkiem, menu i stopką |
| Responsywność | media queries w `style.css`, siatka Bootstrapa w `kontakt.html` |
| Flexbox / Grid | Flexbox: nagłówek, menu, przystanki; Grid: kafelki linii |
| Dostępność | `alt`, etykiety formularzy, `caption` i `scope` w tabelach, link „Przejdź do treści”, widoczny fokus, `prefers-reduced-motion` |
| Nagłówki i semantyczny HTML | h1 → h2 → h3; `header`, `nav`, `main`, `section`, `article`, `aside`, `footer` |
| Dziedziczenie i selektory | `body`, `color: inherit`; grupowanie, potomek, dziecko `>`, sąsiad `+`, rodzeństwo `~`, atrybut, `:has()` |
| Zdjęcia z `alt` | zdjęcie tramwaju (`index.html`), grafika z kawą (`help.html`) |
| Spójna paleta | zmienne CSS w `:root` |
| Pseudoklasy i przejścia | `:hover`, `:focus-visible`, `:active`, `:checked`, `:nth-child` + `transition` |
| Stylizacja tekstu | Georgia i Verdana, pogrubienie, kursywa, różne rozmiary |
| Bootstrap | formularze, przyciski, alert, tabele, karty |
| Pseudoelementy | `::before`, `::after`, `::marker` |

## Dodatkowo (poza wymaganiami)

- Animowany tramwaj w nagłówku (CSS `@keyframes`), zatrzymuje się po najechaniu myszką
- Tło w tory narysowane samym CSS (gradienty)
- Migający wykrzyknik przy dużych opóźnieniach
- Sekcja „Wkrótce”: autobusy w Krakowie i tramwaje w Warszawie

## Autor

Diogenis Chatzinikolaou