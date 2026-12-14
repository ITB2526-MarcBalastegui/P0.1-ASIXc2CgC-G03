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
| Adam Ben Mansor | Dades | B-N01 / S7 (MySQL), esquema d'`extagram_db` i emmagatzematge de les imatges |
| Marc Balastegui | Web i Git | Repositori, W-N01, Nginx i PHP-FPM, contenidors S1–S6 |

La planificació dels sprints és a [01 – Equip i planificació](docs/01-equip-i-sprints.md), i les actes de les reunions, a [docs/actes](docs/actes/).

---

## Índex de documentació

| Document | Contingut | Sprint |
|---|---|---|
| [00 – Anàlisi](docs/00-analisi.md) | Anàlisi del projecte, necessitats i tecnologies escollides | 1 |
| [01 – Equip i planificació](docs/01-equip-i-sprints.md) | Rols, sprints, hores, recursos, riscos i prevenció de riscos laborals | 1–3 |
| [02 – Arquitectura](docs/02-arquitectura.md) | Xarxa, pla d'adreçament, esquema de xarxa i arquitectura S1–S7 | 1–2 |
| [03 – Infraestructura](docs/03-infraestructura.md) | Router R-N01, DNS i DHCP a D-N01, i clients | 1 |
| [04 – Base de dades](docs/04-bbdd.md) | MySQL i `extagram_db` | 1–2 |
| [05 – MVP](docs/05-mvp.md) | Extagram en una sola màquina | 1 |
| [06 – Docker](docs/06-docker.md) | Contenidors, proxy invers i balanceig | 2–3 |
| [07 – Proves](docs/07-proves.md) | Funcionament de la web i caiguda de nodes redundants | 2–3 |
| [08 – Flux Git](docs/08-git.md) | Control de versions i pujada a producció | 1–3 |
| [Actes](docs/actes/) | Actes dels sprint planning i sprint review | 1–3 |

Els documents s'afegeixen a mesura que avança el projecte.

---

## Estructura del repositori

```
P0.1-ASIXc2gC-G03/
├── README.md        Aquesta pàgina
├── app/             Codi de l'Extagram
├── docker/          docker-compose.yml i configuració dels contenidors
├── config/          Fitxers de configuració reals de cada màquina
├── sql/             Script de creació de la base de dades
├── docs/            Documentació, un fitxer per apartat
│   ├── actes/       Actes de les reunions d'sprint
│   └── img/         Captures i diagrames, una carpeta per document
└── manuals/         Manual d'usuari i manual d'administració
```

## Accés

Tots els equips tenen l'usuari `bchecker`, amb permisos d'administrador i accés per SSH als servidors. La contrasenya es comunica al professor per separat.
