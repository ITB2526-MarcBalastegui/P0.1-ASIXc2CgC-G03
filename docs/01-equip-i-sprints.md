# Acta: Sprint 1 – Sprint planning

[⬅ Tornar a l'índex](../../README.md)

| | |
|---|---|
| **Data** | 14/12/2026 |
| **Assistents** | Victor Barreda, Adam Ben Mansor, Marc Balastegui |
| **Sprint** | 1, del 15/12/2026 al 19/01/2027 |
| **Objectiu de l'sprint** | Analitzar el projecte, tornar a muntar la infraestructura i tenir Extagram funcionant en una sola màquina (MVP) |

---

## 1. Ordre del dia

1. Lectura de l'enunciat del P0.1 i repartiment de rols.
2. Decisions sobre la infraestructura.
3. Backlog del projecte i tasques de l'Sprint 1.
4. Organització del repositori.

## 2. Rols

Es mantenen els rols del P0.0:

| Membre | Rol | Responsabilitats al P0.1 |
|---|---|---|
| Victor | Xarxa | R-N01, D-N01 (amb la zona `extagram.itb`), clients, xarxes Docker i esquema de xarxa |
| Adam | Dades | B-N01 / S7 (MySQL), esquema d'`extagram_db` i emmagatzematge de les imatges |
| Marc | Web i Git | Repositori, W-N01, MVP de l'Sprint 1, Nginx/PHP-FPM i contenidors S1–S6 |

Tot i el repartiment, cada membre ha de conèixer i poder defensar tot el projecte, tal com indica l'enunciat.

## 3. Decisions

| # | Decisió | Motiu |
|---|---|---|
| 1 | S'esborren les màquines del P0.0 i es tornen a crear les mateixes (R-N01, D-N01, B-N01, W-N01 i clients), amb els mateixos noms, IPs i xarxes | Indicació del professor: partir de zero perquè la base de dades del P0.0 no interfereixi amb la de l'Extagram |
| 2 | Es fa servir Ubuntu Server 24.04 LTS | Permet reaprofitar la configuració provada al P0.0 (carpeta `config/` del seu repositori). Té suport fins al 2029. A partir de l'Sprint 2, els serveis van en contenidors amb les seves pròpies versions |
| 3 | Es reaprofita la configuració del P0.0 per tornar a muntar les màquines, i cada màquina es documenta de nou amb captures noves | Estalvia temps i redueix errors, i el repositori del P0.1 s'entén per si sol |
| 4 | Es crea un repositori nou, `P0.1-ASIXc2gC-G03`, amb la mateixa estructura de documentació que el P0.0 | Projecte nou amb historial propi. S'hi afegeixen `docker/` i `docs/actes/` |
| 5 | Al DNS s'afegeix la zona `extagram.itb` amb els noms `db`, `static` i `storage` | El codi de l'Extagram fa servir aquests noms |
| 6 | Les dates dels sprints són provisionals | Les del PDF són del curs passat. Es confirmaran amb el professor |

## 4. Tasques de l'Sprint 1

| Persona | Tasca | Hores |
|---|---|---|
| **Victor** | Sprint planning, ProofHub i acta | 1 h 30 min |
| | Anàlisi de la xarxa, el DNS i el proxy invers | 1 h |
| | Muntar i documentar R-N01 | 1 h 30 min |
| | Muntar D-N01 amb la zona `extagram.itb` | 2 h 30 min |
| | Configurar els clients (PC-Windows i PC-Linux) | 1 h |
| | Documentació de la infraestructura | 2 h |
| | Sprint review i acta | 30 min |
| **Adam** | Anàlisi de MySQL i de l'emmagatzematge d'imatges en BLOB | 1 h 30 min |
| | Muntar i documentar B-N01 | 1 h 30 min |
| | Crear `extagram_db` i l'usuari `extagram_admin` (només des de la DMZ) | 1 h 30 min |
| | Disseny de l'ampliació de la taula `posts` (BLOB, nom i tipus MIME) | 2 h |
| | Proves de connexió a la BBDD des de W-N01 | 1 h |
| | Documentació de la base de dades | 2 h 30 min |
| **Marc** | Crear el repositori, l'estructura i la deploy key | 1 h 30 min |
| | Anàlisi de Nginx, PHP-FPM i Docker | 1 h |
| | Muntar i documentar W-N01 | 1 h |
| | MVP de l'Extagram amb Nginx i PHP-FPM | 3 h |
| | Desplegar l'Extagram amb la carpeta `uploads` | 2 h |
| | Documentació de l'MVP i del flux Git | 1 h 30 min |
| | **Total** | **30 h (10 h per persona)** |

## 5. Estat del ProofHub

![Backlog de l'Sprint 1 a ProofHub](/docs/img/actes/sprint1-planning-proofhub.png)

*Projecte `P0.1-ASIXc2C-G03` a ProofHub en el moment de la reunió: les 19 tasques de l'Sprint 1 a To Do, amb responsable i dates.*

## 6. Propers passos

- Marc crea el repositori i hi afegeix la resta de l'equip.
- Victor acaba R-N01 (començat el mateix 14/12) i munta D-N01, que les altres màquines necessiten per tenir xarxa i noms.
- Es confirmen les dates dels sprints amb el professor.
- Pròxima reunió: sprint review de l'Sprint 1, el 19/01/2027.
