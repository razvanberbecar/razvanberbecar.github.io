# razvanberbecar.github.io

Site de prezentare în română. HTML și CSS, fără pași de construire. Singurul JavaScript
este cel scurt din `index.html`, pentru butonul de temă albă sau neagră.

- `index.html`: textele și secțiunile
- `style.css`: aspectul (culorile, inclusiv ale temei negre, și distanțele sunt la început)
- `img/`: capturile
- `fonts/`: fonturile Big Shoulders (titluri) și Instrument Sans (text). Ambele au
  licență liberă, SIL Open Font License 1.1. Păstrează fișierele `...-OFL.txt` lângă ele.

Ca să vezi site-ul pe calculator, deschide `index.html` cu dublu clic.

## Cum adaugi sau schimbi o captură

1. Pune imaginea în `img/`, de exemplu `img/exemplu.webp`.
2. În `index.html`, în placa proiectului, copiază rândurile de mai jos imediat înainte
   de `</article>` și schimbă numele fișierului, lățimea, înălțimea și descrierea:

```html
<a class="poza" href="img/exemplu.webp">
  <img src="img/exemplu.webp" width="1440" height="900" loading="lazy" alt="Ce se vede în imagine">
</a>
```

Pentru o captură de telefon folosește `class="poza poza-telefon"`. Mai multe capturi
de telefon se pun împreună într-un `<div class="ecrane">`, ca la Freshly și Edge.

## Dacă schimbi un titlu mare

Titlul paginii, numele proiectelor și numărul de telefon umplu exact lățimea plăcii.
Dacă textul devine mai lung sau mai scurt, schimbă mărimea lui din `style.css`:

- titlul paginii: `.t1` ... `.t4`, de două ori (o dată pentru telefon, o dată pentru calculator)
- numele proiectelor: `--marime` din `.frontrow`, `.orar`, `.freight`, `.freshly`, `.edge`
- numărul de telefon: `.telefon-mare`

## Publicare

Publicarea se face din ramura `main` (GitHub Pages).

După ce modifici `style.css`, mărește numărul din `style.css?v=2` în `index.html`
(`?v=3`, `?v=4` ...), ca vizitatorii să primească varianta nouă.
