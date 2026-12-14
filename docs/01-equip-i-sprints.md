# Equip i planificació dels sprints

[⬅ Tornar a l'índex](../README.md)

Aquest document explica com està organitzat el treball del grup: qui fa cada part, les tasques de cadascú amb les seves hores, el calendari, els recursos i els riscos, i què s'ha fet a cada sprint. L'estat de cada sprint es mostra amb captures del tauler de ProofHub, i les decisions de cada reunió són a les [actes](actes/).

---

## 1. Equip i rols

| Membre | Rol | Màquines i serveis | Responsabilitat |
|---|---|---|---|
| Victor Barreda | Xarxa | R-N01, D-N01, PC-Windows, PC-Linux. Contenidors S5 i S6 | Router, tallafocs, DNS (zona `extagram.itb`), DHCP, clients, xarxa Docker i esquema de xarxa |
| Adam Ben Mansor | Dades | B-N01. Contenidors S7 i S4 | MySQL, base de dades `extagram_db`, emmagatzematge de les imatges i pujada de fitxers |
| Marc Balastegui | Web i Git | W-N01. Contenidors S1, S2 i S3 | Repositori, servidor web, MVP, proxy invers i balanceig |

**Criteri del repartiment.** Es mantenen els rols del P0.0. Cada persona és responsable de la seva part de principi a fi: munta les màquines, les configura, les prova i en fa la documentació. Tot i així, tots els membres han de conèixer i poder defensar el projecte sencer, tal com indica l'enunciat.

**Regles comunes a tot l'equip:**

- **Configuració base igual a totes les màquines:** hostname, IP fixa (excepte els clients), usuari `bchecker` amb sudo i cloud-init desactivat.
- **Un document per màquina amb els mateixos apartats:** funció, màquina a IsardVDI, configuració base, xarxa, serveis, comprovacions i fitxers de configuració. Les captures van a `docs/img/<màquina>/` i els fitxers de configuració a `config/<MÀQUINA>/`.
- **Tasques a ProofHub:** cada tasca té responsable, dates i hores. Passa de *To Do* a *Done* quan està feta, comprovada i documentada al repositori.

---

## 2. Planificació general

El projecte es divideix en tres sprints, segons l'enunciat:

| Sprint | Objectiu | Resultat esperat al final |
|---|---|---|
| **1. Anàlisi i MVP** | Analitzar el projecte, tornar a muntar la infraestructura i tenir l'Extagram funcionant en una sola màquina | R-N01, D-N01, B-N01 i W-N01 funcionant; Extagram a W-N01 amb Nginx i PHP-FPM, guardant les imatges a la carpeta `uploads` |
| **2. Docker i balanceig** | Passar l'aplicació a contenidors S1–S7 en una xarxa bridge | Proxy invers (S1), balanceig entre S2 i S3, pujada (S4), imatges (S5), estàtics (S6) i MySQL (S7). Esquema de xarxa a Packet Tracer |
| **3. Proves i tancament** | Comprovar que tot funciona i que l'aplicació aguanta la caiguda de nodes | Proves de funcionament i de caiguda de S2 o S3, manuals, documentació revisada i sprint review final |

### Dependències entre tasques

- **El router bloqueja gairebé tot.** Les altres màquines no tenen sortida a Internet fins que R-N01 funciona. Per això és la primera tasca de l'Sprint 1.
- **El DNS va abans que l'aplicació.** El codi de l'Extagram es connecta a `db.extagram.itb` i carrega fitxers de `static.extagram.itb` i `storage.extagram.itb`. Sense la zona `extagram.itb` a D-N01, la web no funciona.
- **La base de dades va abans de l'MVP.** `extagram.php` llegeix els posts de MySQL. Les proves de connexió des de W-N01 es fan quan B-N01 i W-N01 ja estan muntades.
- **L'MVP va abans de Docker.** Primer es comprova que l'aplicació funciona en una sola màquina, i després es reparteix en contenidors. Si falla a Docker, se sap que el problema és dels contenidors i no del codi.

### Cronograma

| Sprint | Inici | Final | Fita al final de l'sprint |
|---|---|---|---|
| 1. Anàlisi i MVP | 15/12/2026 | 19/01/2027 | Infraestructura muntada i Extagram funcionant a W-N01 |
| 2. Docker i balanceig | 19/01/2027 | 27/01/2027 | S1–S7 funcionant amb `docker compose`, i esquema de xarxa a Packet Tracer |
| 3. Proves i tancament | 02/02/2027 | 10/02/2027 | Proves fetes, manuals i documentació final |

Les dates són provisionals: les de l'enunciat són del curs passat, i s'han de confirmar amb el professor.

### Hores

Cada persona hi dedica 10 hores per sprint, és a dir, 30 hores per sprint i 90 hores en total. Les hores de cada tasca són a les taules de cada sprint i al full de backlog.

| Persona | Sprint 1 | Sprint 2 | Sprint 3 | Total |
|---|---|---|---|---|
| Victor | 10 h | 10 h | 10 h | 30 h |
| Adam | 10 h | 10 h | 10 h | 30 h |
| Marc | 10 h | 10 h | 10 h | 30 h |
| **Total** | **30 h** | **30 h** | **30 h** | **90 h** |

### Recursos

**Màquines** (IsardVDI, plantilla Ubuntu Server 24.04):

| Màquina | vCPU | RAM | Xarxes | Funció |
|---|---|---|---|---|
| R-N01 | 2 | 2 GB | Default, ITB13, ITB14, VPN | Router, NAT i tallafocs |
| D-N01 | 2 | 2 GB | ITB14 | DNS i DHCP |
| B-N01 | 4 | 8 GB | ITB14 | MySQL per a l'MVP de l'Sprint 1 |
| W-N01 | 2 | 4 GB | ITB13, VPN | Servidor web: MVP a l'Sprint 1 i contenidors S1–S7 a l'Sprint 2 |

Els clients Windows i Linux es creen a partir de les plantilles d'escriptori d'Isard, només amb ITB14.

**Programari i serveis:**

| Eina | Per a què |
|---|---|
| Nginx i PHP-FPM | Servidor web i execució de l'Extagram |
| MySQL | Base de dades `extagram_db` |
| Docker i Docker Compose | Contenidors S1–S7 (Sprint 2) |
| bind9 i isc-dhcp-server | DNS i DHCP a D-N01 |
| iptables | NAT i tallafocs a R-N01 |
| GitHub | Repositori, documentació i desplegament |
| ProofHub | Planificació i seguiment de les tasques |
| Cisco Packet Tracer | Esquema de xarxa (Sprint 2) |

### Riscos

| Risc | Probabilitat | Impacte | Mesura |
|---|---|---|---|
| R-N01 cau o es configura malament: cap màquina interna té Internet | Mitjana | Alt | És la primera tasca de l'Sprint 1. La configuració és a `config/R-N01/` per refer-la ràpidament |
| Els noms d'`extagram.itb` no resolen i la web no carrega la base de dades ni les imatges | Mitjana | Alt | La zona es crea a l'Sprint 1, abans de l'MVP, i es comprova amb `dig` des de W-N01 |
| El tallafocs talla la connexió de W-N01 a MySQL | Baixa | Alt | La regla del port 3306 de W-N01 a B-N01 ja hi és des del principi, i es comprova amb els comptadors de la regla |
| Conflicte de ports entre els serveis de l'Sprint 1 i els contenidors de l'Sprint 2 (Nginx al port 80, MySQL al 3306) | Alta | Mitjà | Abans d'aixecar els contenidors, s'aturen i es desactiven els serveis instal·lats a la màquina |
| Els ports publicats per Docker se salten el tallafocs de la màquina (UFW) | Mitjana | Mitjà | El control d'accés es fa a R-N01, que separa la DMZ de la Intranet |
| El codi de l'enunciat té errors i problemes de seguretat (cometes tipogràfiques, XSS, cap validació dels fitxers pujats) | Alta | Mitjà | Es revisa el codi a l'Sprint 1 i es documenten les correccions |
| Les imatges dels contenidors ocupen massa disc a W-N01 | Mitjana | Mitjà | Es comprova l'espai lliure abans de l'Sprint 2 i s'utilitzen imatges `alpine` quan és possible |
| Endarreriment per les vacances de Nadal, enmig de l'Sprint 1 | Alta | Mitjà | Les tasques que bloquegen la resta (router, DNS, base de dades) es fan abans de les vacances |
| Pèrdua de la configuració d'una màquina | Baixa | Alt | Fitxers de configuració al repositori (`config/`) i codi a `app/` |

### Prevenció de riscos laborals

La feina del projecte és treball amb ordinador: a l'aula i des de casa, amb sessions llargues davant de la pantalla configurant màquines, escrivint documentació i fent proves. Segons la Llei 31/1995 de Prevenció de Riscos Laborals i el Reial Decret 488/1997, sobre el treball amb equips amb pantalla, els riscos principals són ergonòmics, visuals i psicosocials.

| Risc | On apareix al projecte | Mesura preventiva | Responsable |
|---|---|---|---|
| Trastorns musculoesquelètics (esquena, coll, canells) | Sessions llargues configurant servidors i documentant | Cadira regulada a l'alçada de la taula, pantalla a l'altura dels ulls i a uns 50–70 cm, canells recolzats i peus a terra | Cada membre, al seu lloc de treball |
| Fatiga visual | Lectura contínua de terminals, logs i captures | Regla 20-20-20: cada 20 minuts, mirar 20 segons a uns 6 metres. Pantalla sense reflexos i brillantor adaptada a la sala | Cada membre |
| Sedentarisme i fatiga física | Blocs de feina de diverses hores seguides | Pausa de 5–10 minuts cada hora. Cap sessió de més de 2 hores sense un descans llarg | Cada membre |
| Estrès per les dates d'entrega | Sprints 2 i 3 curts (una setmana cadascun) | Sprints de 10 h per persona i seguiment a ProofHub. Si algú no arriba, es redistribueix la feina en lloc d'allargar les sessions | Victor (coordinació de la planificació) |
| Fatiga mental i errors per cansament | Configuració de xarxa, tallafocs i contenidors, on un error pot deixar un servei sense accés | Les tasques delicades no es fan al final d'una sessió llarga. Es guarda una còpia dels fitxers abans de cada canvi | Responsable de cada màquina |
| Risc elèctric i caigudes | Cables de carregadors i equips a l'aula i a casa | Cables recollits i fora de les zones de pas. No es connecten massa equips a la mateixa regleta | Cada membre |

**Seguiment.** Al començament de cada sprint, l'equip revisa si algú ha tingut molèsties o sobrecàrrega de feina i, si cal, ajusta el repartiment de tasques a ProofHub.

**Fonts:**

- [Llei 31/1995, de 8 de novembre, de Prevenció de Riscos Laborals](https://www.boe.es/buscar/act.php?id=BOE-A-1995-24292) (BOE).
- [Reial Decret 488/1997, sobre equips que inclouen pantalles de visualització](https://www.boe.es/buscar/act.php?id=BOE-A-1997-8671) (BOE).
- INSST. [Guía técnica para la evaluación y prevención de los riesgos relativos a la utilización de equipos con pantallas de visualización](https://www.insst.es/documentacion/catalogo-de-publicaciones/guia-tecnica-para-la-evaluacion-y-prevencion-de-los-riesgos-relativos-a-la-utilizacion-de-equipos-con-pantallas-de-visualizacion).

---

## 3. Sprint 1 – Anàlisi i MVP

Dates: del 15/12/2026 al 19/01/2027. Planificació a l'[acta de l'sprint planning](actes/sprint1-planning.md).

### Tasques

| Persona | Tasca | Inici | Fi | Hores |
|---|---|---|---|---|
| **Victor** | Sprint planning, ProofHub i acta | 14/12/2026 | 14/12/2026 | 1 h 30 min |
| | Anàlisi de la xarxa, el DNS i el proxy invers | 15/12/2026 | 17/12/2026 | 1 h |
| | Muntar i documentar R-N01 | 14/12/2026 | 17/12/2026 | 1 h 30 min |
| | Muntar D-N01 amb la zona `extagram.itb` | 17/12/2026 | 08/01/2027 | 2 h 30 min |
| | Configurar els clients (PC-Windows i PC-Linux) | 08/01/2027 | 12/01/2027 | 1 h |
| | Documentació de la infraestructura | 12/01/2027 | 16/01/2027 | 2 h |
| | Sprint review i acta | 19/01/2027 | 19/01/2027 | 30 min |
| **Adam** | Anàlisi de MySQL i de l'emmagatzematge d'imatges en BLOB | 15/12/2026 | 17/12/2026 | 1 h 30 min |
| | Muntar i documentar B-N01 | 17/12/2026 | 19/12/2026 | 1 h 30 min |
| | Crear `extagram_db` i l'usuari `extagram_admin` (només des de la DMZ) | 19/12/2026 | 08/01/2027 | 1 h 30 min |
| | Disseny de l'ampliació de la taula `posts` | 08/01/2027 | 12/01/2027 | 2 h |
| | Proves de connexió a la BBDD des de W-N01 | 12/01/2027 | 14/01/2027 | 1 h |
| | Documentació de la base de dades | 14/01/2027 | 18/01/2027 | 2 h 30 min |
| **Marc** | Crear el repositori, l'estructura i la deploy key | 15/12/2026 | 15/12/2026 | 1 h 30 min |
| | Anàlisi de Nginx, PHP-FPM i Docker | 15/12/2026 | 17/12/2026 | 1 h |
| | Muntar i documentar W-N01 | 17/12/2026 | 19/12/2026 | 1 h |
| | MVP de l'Extagram amb Nginx i PHP-FPM | 19/12/2026 | 09/01/2027 | 3 h |
| | Desplegar l'Extagram amb la carpeta `uploads` | 09/01/2027 | 14/01/2027 | 2 h |
| | Documentació de l'MVP i del flux Git | 14/01/2027 | 18/01/2027 | 1 h 30 min |
| | **Total de l'sprint** | | | **30 h** |

### Inici de l'sprint

L'sprint comença amb les 19 tasques a *To Do*, totes al 0%.

![Inici de l'Sprint 1 a ProofHub](img/actes/sprint1-planning-proofhub.png)

*Tauler de ProofHub a l'inici de l'Sprint 1: 19 tasques pendents, amb responsable i dates.*

### Què hem fet

_S'omple durant l'sprint._

### Final de l'sprint

_Captura del tauler i resum de l'sprint review._

---

## 4. Sprint 2 – Docker i balanceig

_Pendent de l'sprint planning de l'Sprint 2._

## 5. Sprint 3 – Proves i tancament

_Pendent de l'sprint planning de l'Sprint 3._
