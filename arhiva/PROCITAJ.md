# Arhiva slika

Ovde stoji izlaz koji vise ne odgovara ni jednoj aktuelnoj objavi.

| Fajl | Zasto |
|---|---|
| `2026-W45-dva-datuma-*` | slug objave poravnat sa imenom fajla, novi izlaz je `2026-W45-rok-2027-*` |
| `2026-W47-backup*` | isto, novi izlaz je `2026-W47-backup-koji-niste-probali*` |

## W49 se NE arhivira

Slike `2026-W49-besplatna-aplikacija-*` su 2.12.2026. bile premestene ovde jer
je objava vec izasla na LinkedIn 1.12. **Vracene su istog dana.**

Razlog: u Buffer redu je stajala ista objava za **Instagram, 3.12. u 19:00**, i
ona pokazuje na adresu `raw.githubusercontent.com/.../2026-W49-besplatna-aplikacija-01.jpg`.
Premestanje je tu adresu pretvorilo u 404 i objava bi izasla bez slika.

**Pravilo:** pre nego sto se bilo koja slika premesti ili obrise, proveri
Buffer red. Objava moze biti objavljena na jednom kanalu a jos cekati na drugom.
`sadrzaj.py` vodi jedan status po objavi i taj slucaj ne vidi.
