# P0.1 – Desplegament de l'aplicació Extagram

Projecte intermodular ASIXc2 · Institut Tecnològic de Barcelona · **Grup G03**

Aquest repositori conté la documentació, la configuració i el codi del desplegament d'**Extagram**, una aplicació PHP per publicar textos i imatges, sobre la infraestructura de xarxa del grup a IsardVDI. L'aplicació es desplega primer en una sola màquina i després es reparteix en contenidors Docker, amb un proxy invers, balanceig de càrrega i servidors separats per a la part dinàmica, les imatges, els fitxers estàtics i la base de dades.

---

## Objectiu

Desplegar Extagram amb alta disponibilitat i escalabilitat, segons l'arquitectura de l'enunciat:

| Servidor | Imatge | Funció |
|---|---|---|
| S1 | `nginx:alpine` | Proxy invers: rep totes les peticions i reparteix `extagram.php` entre S2 i S3 |
| S2, S3 | `php:fpm` | Executen `extagram.php` (part dinàmica) |
| S4 | `php:fpm` | Executa `upload.php` i desa les imatges a `/uploads` |
| S5 | `nginx:alpine` | Serveix les imatges pujades (part estàtica) |
| S6 | `nginx:alpine` | Serveix `style.css` i `preview.svg` (part estàtica) |
| S7 | `mysql` | Base de dades, que també guarda les imatges com a BLOB per si falla la carpeta |

## Equip

| Membre | Rol | Responsabilitats |
|---|---|---|
| Victor Barreda | Xarxa | R-N01, D-N01 (DNS i DHCP), clients, xarxes Docker i esquema de xarxa |
| Adam Ben Mansor | Dades | B-N01 (MySQL a l'Sprint 1), contenidor S7, esquema d'`extagram_db` i emmagatzematge de les imatges |
| Marc Balastegui | Web i Git | Repositori, W-N01, Nginx i PHP-FPM, contenidors S1–S6 |

La planificació dels sprints és a [01 – Equip i planificació](docs/01-equip-i-sprints.md), i les actes de les reunions, a [docs/actes](docs/actes/).

---

## Índex de documentació

### Projecte

| Document | Contingut | Sprint |
|---|---|---|
| [00 – Anàlisi](docs/00-analisi.md) | Anàlisi del projecte, necessitats i tecnologies escollides | 1 |
| [01 – Equip i planificació](docs/01-equip-i-sprints.md) | Rols, sprints, hores, recursos, riscos i prevenció de riscos laborals | 1–3 |
| [02 – Arquitectura](docs/02-arquitectura.md) | Xarxa, pla d'adreçament, esquema de xarxa i arquitectura S1–S7 | 1–2 |
| [Actes](docs/actes/) | Actes dels sprint planning i sprint review | 1–3 |

### Màquines

| Document | Màquina | Responsable | Sprint |
|---|---|---|---|
| [03 – R-N01](docs/03-r-n01.md) | Router: NAT i tallafocs | Victor | 1 |
| [04 – D-N01](docs/04-d-n01.md) | DNS (amb la zona `extagram.itb`) i DHCP | Victor | 1 |
| [05 – B-N01](docs/05-b-n01.md) | Base de dades MySQL de l'MVP | Adam | 1 |
| [06 – W-N01](docs/06-w-n01.md) | Servidor web i MVP de l'Extagram | Marc | 1 |
| [07 – Clients](docs/07-clients.md) | PC-Windows i PC-Linux | Victor | 1 |

### Aplicació i tancament

| Document | Contingut | Sprint |
|---|---|---|
| [08 – Docker](docs/08-docker.md) | Contenidors S1–S7, proxy invers, balanceig i volums | 2–3 |
| [09 – Proves](docs/09-proves.md) | Funcionament de la web i caiguda de nodes redundants | 2–3 |
| [10 – Flux Git](docs/10-git.md) | Control de versions i pujada a producció | 1–3 |

Els documents s'afegeixen a mesura que avança el projecte.

---

## Estructura del repositori

```
P0.1-ASIXc2CgC-G03/
├── README.md            Aquesta pàgina
├── .gitignore
├── app/                 Codi de l'Extagram (extagram.php, upload.php, style.css, preview.svg)
├── docker/              docker-compose.yml i configuració dels contenidors (Sprints 2 i 3)
├── config/              Fitxers de configuració reals, una carpeta per màquina
│   ├── README.md        Què és cada fitxer i on va
│   ├── R-N01/
│   ├── D-N01/
│   ├── B-N01/
│   └── W-N01/
├── sql/                 Script de creació d'extagram_db
├── docs/
│   ├── 00-analisi.md … 10-git.md
│   ├── actes/           Una acta per reunió: sprint1-planning.md, sprint1-review.md…
│   └── img/             Una carpeta per document: r-n01/, d-n01/, b-n01/, w-n01/…
└── manuals/             Manual d'usuari i manual d'administració (Sprint 3)
```

## Accés

Tots els equips tenen l'usuari `bchecker`, amb permisos d'administrador i accés per SSH als servidors. La contrasenya es comunica al professor per separat.
