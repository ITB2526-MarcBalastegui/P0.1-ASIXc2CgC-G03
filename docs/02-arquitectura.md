# Arquitectura

[⬅ Tornar a l'índex](../README.md)

Aquest document explica com està muntat l'Extagram: les xarxes i les adreces de cada màquina, els noms DNS que fa servir l'aplicació, com funciona en una sola màquina a l'Sprint 1 i com es reparteix en els contenidors S1–S7 a l'Sprint 2. També explica quin camí fa cada petició i com es protegeix la xarxa.

---

## 1. Visió general

```mermaid
flowchart LR
    Internet((Internet))
    subgraph Isard["IsardVDI"]
        R["R-N01<br/>Router, NAT i tallafocs"]
        subgraph DMZ["DMZ · ITB13 · 10.3.1.0/24"]
            W["W-N01 · 10.3.1.20<br/>Extagram"]
        end
        subgraph Intranet["Intranet · ITB14 · 10.3.2.0/24"]
            D["D-N01 · 10.3.2.20<br/>DNS i DHCP"]
            B["B-N01 · 10.3.2.10<br/>MySQL (Sprint 1)"]
            C["Clients<br/>10.3.2.100–200"]
        end
    end
    Internet --- R
    R --- DMZ
    R --- Intranet
    C -- "http://extagram.itb" --> W
    W -- "MySQL 3306 (Sprint 1)" --> B
    W -- "DNS 53" --> D
```

La infraestructura té dues xarxes internes separades per R-N01:

- **DMZ:** hi ha el servidor que dona servei a l'exterior, W-N01. Si algú l'ataqués, no podria arribar a la resta de la Intranet.
- **Intranet:** hi ha els serveis interns (DNS, DHCP i la base de dades de l'Sprint 1) i els clients.

L'aplicació va a la DMZ perquè és la part exposada. A l'Sprint 1 corre directament a W-N01, i a l'Sprint 2 es reparteix en contenidors dins de la mateixa W-N01.

## 2. Xarxes i adreces

| Xarxa | Xarxa d'Isard | Rang | Porta d'enllaç | Ús |
|---|---|---|---|---|
| DMZ | ASIXC2-ITB13 | 10.3.1.0/24 | 10.3.1.1 (R-N01) | Servidor web |
| Intranet | ASIXC2-ITB14 | 10.3.2.0/24 | 10.3.2.1 (R-N01) | DNS, DHCP, base de dades i clients |
| Default | Default | DHCP d'Isard | — | Sortida a Internet de R-N01 |
| VPN | Wireguard VPN | DHCP d'Isard | — | Accés des de casa a R-N01 i W-N01 |

| Màquina | Xarxes | Adreça | Funció |
|---|---|---|---|
| R-N01 | Default, ITB13, ITB14, VPN | 10.3.1.1 i 10.3.2.1 | Router, NAT i tallafocs |
| D-N01 | ITB14 | 10.3.2.20 | DNS (zones `g03.intra` i `extagram.itb`) i DHCP |
| B-N01 | ITB14 | 10.3.2.10 | MySQL per a l'MVP de l'Sprint 1 |
| W-N01 | ITB13, VPN | 10.3.1.20 | Extagram: Nginx i PHP-FPM a l'Sprint 1, contenidors S1–S7 a l'Sprint 2 |
| PC-Windows, PC-Linux | ITB14 | DHCP, de 10.3.2.100 a 10.3.2.200 | Clients per provar la web |

## 3. Noms DNS

El codi de l'Extagram fa servir aquests noms, i per això D-N01 té la zona `extagram.itb`:

| Nom | On apareix al codi | Sprint 1 | Sprint 2 |
|---|---|---|---|
| `extagram.itb` i `www.extagram.itb` | Adreça de la web que obre el navegador | 10.3.1.20 (W-N01) | 10.3.1.20 (S1) |
| `static.extagram.itb` | `style.css` i `preview.svg` a `extagram.php` | 10.3.1.20 (W-N01) | 10.3.1.20 (S1, que ho envia a S6) |
| `storage.extagram.itb` | Les imatges pujades, a `extagram.php` | 10.3.1.20 (W-N01) | 10.3.1.20 (S1, que ho envia a S5) |
| `db.extagram.itb` | Connexió a MySQL a `extagram.php` i `upload.php` | 10.3.2.10 (B-N01) | Àlies del contenidor S7 dins de la xarxa Docker |

Tots els noms web apunten a la mateixa IP. És Nginx qui decideix què fa amb cada petició segons el nom (`server_name`) i la ruta (`location`).

A l'Sprint 2, la connexió a la base de dades queda dins de W-N01: el contenidor S7 té l'àlies `db.extagram.itb` a la xarxa Docker, i els contenidors el resolen amb el DNS intern de Docker sense passar per D-N01.

**HTTP fins al P0.2.** El codi carrega `style.css`, `preview.svg` i les imatges amb `https://`. Com que al P0.1 no hi ha certificats (la seguretat s'afegeix al P0.2), aquestes adreces es canvien a `http://` al codi desplegat.

## 4. Sprint 1: l'MVP en una sola màquina

```mermaid
flowchart LR
    C["Client"] -- "HTTP 80" --> N
    subgraph W["W-N01 · 10.3.1.20"]
        N["Nginx"] -- "*.php" --> P["PHP-FPM"]
        N -- "/uploads/" --> U[("Carpeta uploads")]
        P -- "desa la imatge" --> U
    end
    P -- "MySQL 3306" --> B[("B-N01<br/>extagram_db")]
```

L'enunciat demana un primer disseny mínimament viable amb tot el servidor web en una sola màquina:

- **Nginx** serveix els fitxers estàtics (`style.css`, `preview.svg` i les imatges de `uploads/`) i passa els fitxers `.php` a PHP-FPM.
- **PHP-FPM** executa `extagram.php`, que mostra els posts, i `upload.php`, que desa la imatge a la carpeta `uploads/` i el post a la base de dades.
- **MySQL a B-N01** guarda els posts a la taula `posts` d'`extagram_db`. L'usuari `extagram_admin` només pot connectar-se des de la DMZ.

Les imatges es desen a la carpeta `uploads`, un dels dos mètodes que accepta l'enunciat. La còpia de les imatges a la base de dades (BLOB) es dissenya a l'Sprint 1 i es fa a l'Sprint 2.

## 5. Sprint 2: contenidors S1–S7

```mermaid
flowchart LR
    C["Client"] -- "HTTP 80" --> S1
    subgraph W["W-N01 · 10.3.1.20 · xarxa Docker bridge"]
        S1["S1 · nginx:alpine<br/>Proxy invers"]
        S2["S2 · php:fpm<br/>extagram.php"]
        S3["S3 · php:fpm<br/>extagram.php"]
        S4["S4 · php:fpm<br/>upload.php"]
        S5["S5 · nginx:alpine<br/>Imatges"]
        S6["S6 · nginx:alpine<br/>style.css, preview.svg"]
        S7[("S7 · mysql<br/>extagram_db")]
        V[("Volum uploads")]
        DB[("Volum dbdata")]
        S1 -- "balanceig" --> S2
        S1 -- "balanceig" --> S3
        S1 -- "upload.php" --> S4
        S1 -- "storage" --> S5
        S1 -- "static" --> S6
        S2 --> S7
        S3 --> S7
        S4 --> S7
        S4 -- "escriu" --> V
        S5 -- "llegeix" --> V
        S7 --- DB
    end
```

L'aplicació es reparteix en set contenidors a W-N01, tots connectats a la mateixa xarxa Docker de tipus bridge, tal com demana l'enunciat. Només S1 publica un port a la màquina (el 80); la resta només són accessibles des de dins de la xarxa Docker.

| Contenidor | Imatge | Funció | Fitxers o dades |
|---|---|---|---|
| **S1** | `nginx:alpine` | Proxy invers: rep totes les peticions i les reparteix | `nginx.conf` amb un `upstream` per a S2 i S3 |
| **S2, S3** | `php:fpm` | Executen `extagram.php`: la part dinàmica que mostra els posts | `extagram.php` |
| **S4** | `php:fpm` | Executa `upload.php`: desa la imatge i el post | `upload.php` i el volum `uploads` |
| **S5** | `nginx:alpine` | Serveix les imatges pujades: part estàtica | El volum `uploads`, compartit amb S4 |
| **S6** | `nginx:alpine` | Serveix `style.css` i `preview.svg`: part estàtica | Els dos fitxers |
| **S7** | `mysql` | Base de dades. També guarda una còpia de cada imatge (BLOB) per si la carpeta no està disponible | El volum `dbdata` i l'script d'inici `sql/` |

**Com reparteix S1 les peticions:**

| Petició | Va a | Com |
|---|---|---|
| `/` i `extagram.php` | S2 o S3 | Balanceig de càrrega (`upstream`, per torns). Si un dels dos cau, S1 envia les peticions a l'altre |
| `upload.php` | S4 | Ruta pròpia |
| `storage.extagram.itb` | S5 | Per nom (`server_name`) |
| `static.extagram.itb` | S6 | Per nom (`server_name`) |

**Volums.** Les imatges es guarden al volum `uploads`, que S4 escriu i S5 llegeix, i les dades de MySQL al volum `dbdata`. Així no es perden si es torna a crear un contenidor.

**Què passa amb B-N01.** A l'Sprint 2, la base de dades passa al contenidor S7 de W-N01, i B-N01 deixa de fer servir per a l'aplicació. Es manté la configuració de l'Sprint 1 com a referència.

## 6. Camí de cada petició

**Veure els posts** (`http://extagram.itb/`):

1. El client pregunta a D-N01 per `extagram.itb` i rep 10.3.1.20.
2. La petició arriba a S1, que l'envia a S2 o a S3.
3. PHP-FPM executa `extagram.php`, que llegeix els posts de S7.
4. El navegador rep l'HTML i demana `style.css` i `preview.svg` a `static.extagram.itb` (S6) i les imatges a `storage.extagram.itb` (S5).

**Publicar un post amb imatge:**

1. El formulari envia el text i la imatge a `upload.php`.
2. S1 envia la petició a S4.
3. S4 desa la imatge al volum `uploads` amb un nom únic i guarda el text i el nom de la imatge a S7.
4. S4 redirigeix el navegador a `/`, i la nova imatge ja la pot servir S5 perquè comparteixen el volum.

## 7. Seguretat de la xarxa

R-N01 controla el trànsit entre la DMZ i la Intranet amb aquestes regles (detall a [03 – R-N01](03-r-n01.md)):

| Trànsit | Permès? | Per què |
|---|---|---|
| Intranet → DMZ | Sí | Els clients han de poder obrir la web |
| W-N01 → B-N01, port 3306 | Sí | L'MVP de l'Sprint 1 es connecta a MySQL |
| DMZ → D-N01, port 53 | Sí | Els servidors de la DMZ han de resoldre noms |
| Qualsevol altre trànsit DMZ → Intranet | No | Si W-N01 queda compromès, no pot arribar a la resta de la Intranet |
| DMZ i Intranet → Internet | Sí, amb NAT | Per instal·lar paquets i descarregar imatges de Docker |

A l'Sprint 2, Docker obre el port 80 de S1 directament amb les seves pròpies regles d'iptables, i se salta el tallafocs local de W-N01. Per això el control d'accés es fa a R-N01.

L'enunciat indica que al P0.1 no cal tenir en compte la seguretat ni la caiguda de la base de dades o del servidor d'imatges. Aquests aspectes, i el pas a HTTPS, es treballen al P0.2.

## 8. Decisions d'arquitectura

| Decisió | Motiu |
|---|---|
| Es manté la infraestructura del P0.0 (mateixes màquines, xarxes i adreces), muntada de zero | Indicació del professor. Evita conflictes amb la base de dades del projecte anterior |
| No es fa servir F-N01 | L'Extagram no necessita FTP: les imatges es pugen per la web |
| S1–S7 a W-N01, en una sola xarxa bridge | L'enunciat demana segregar l'aplicació en contenidors en local, connectats per una xarxa pont |
| HTTP fins al P0.2 | No hi ha certificats al P0.1; el codi es canvia de `https://` a `http://` |
| Un sol punt d'entrada (S1) per a tots els noms web | Simplifica el DNS i el tallafocs: tot el trànsit web va a 10.3.1.20, port 80 |

## 9. Fonts

- Enunciat del projecte P0.1, *Desplegament d'aplicació Extagram* (mòdul 0379).
- Nginx. [Using nginx as HTTP load balancer](https://nginx.org/en/docs/http/load_balancing.html).
- Nginx. [Module ngx_http_upstream_module](https://nginx.org/en/docs/http/ngx_http_upstream_module.html).
- Docker. [Bridge network driver](https://docs.docker.com/engine/network/drivers/bridge/).
- Docker. [Volumes](https://docs.docker.com/engine/storage/volumes/).
- Docker Hub. Imatges oficials [nginx](https://hub.docker.com/_/nginx), [php](https://hub.docker.com/_/php) i [mysql](https://hub.docker.com/_/mysql).
