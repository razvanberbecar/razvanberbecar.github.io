# razvanberbecar.github.io

Site de prezentare în română. Doar HTML și CSS, fără JavaScript, fără pași de construire.

- `index.html`: textele și secțiunile
- `style.css`: aspectul (culorile și distanțele sunt la început)
- `img/`: capturile
- `fonts/`: fonturile Big Shoulders (titluri) și Instrument Sans (text). Ambele au
  licență liberă, SIL Open Font License 1.1. Păstrează fișierele `...-OFL.txt` lângă ele.

Ca să vezi site-ul pe calculator, deschide `index.html` cu dublu clic.

## Cum adaugi o captură la un proiect

1. Pune imaginea în `img/`, de exemplu `img/frontrow.webp`.
2. În `index.html`, caută „CUM ADAUGI O CAPTURĂ”: acolo sunt rândurile de copiat.
   Pentru o captură de telefon folosește `class="poza poza-telefon"`.

Placa proiectului se rearanjează singură.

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
