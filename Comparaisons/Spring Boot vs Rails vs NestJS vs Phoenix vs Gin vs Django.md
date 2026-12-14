# Synthèse — Infrastructures et Frameworks : Comparaison de six frameworks web sur l'ensemble du cycle de vie logiciel

Auteur : Antonin DELOISON  
M2 MIAGE Groupe 2  

> **Résumé exécutif :**  
> Le choix d'une pile technique en entreprise ne se résume pas à sa vitesse de prototypage initiale : il engage l'organisation sur l'intégralité du cycle de vie logiciel (conception, persistance des données, sécurité, déploiement Cloud, exploitation SRE, maintien en condition opérationnelle, assistance par IA générative et décommissionnement). Aucun framework ne dominant sur tous ces axes, l'architecture résulte d'un arbitrage stratégique entre vélocité de livraison, sobriété FinOps, exigence temps réel et capacité d'intégration au Système d'Information. Réalisée dans le cadre du module Infrastructures et Frameworks (IF), cette étude confronte les cinq technologies des ateliers de la promotion (Ruby on Rails, Django, Phoenix, Gin et NestJS) à Java / Spring Boot, pris comme socle de référence industriel.

> **Précision méthodologique (Niveaux d'abstraction)** :  
> Pour éviter de comparer des outils qui n'ont pas le même périmètre, il faut distinguer trois catégories :
> * **Frameworks complets (« batteries incluses »)** : Ruby on Rails (Ruby), Django (Python), Phoenix (Elixir) et Spring Boot (Java) intègrent nativement ORM/requêtage, migrations, sécurité, sessions et architecture applicative.
> * **Framework modulaire Back-end** : NestJS (TypeScript) fournit une architecture structurée (modules, DI, validation), mais laisse le choix de l'ORM et de la sécurité à assembler.
> * **Micro-framework / Routeur HTTP** : Gin (Go) n'est qu'un routeur HTTP avec middlewares. Constater qu'il ne fournit ni ORM ni protection CSRF par défaut n'est pas un défaut caché, mais la conséquence logique de son périmètre minimaliste (on compare ici un moteur nu à des véhicules complets).

---

## Sommaire

1. [Matrice comparative transversale](#1-matrice-comparative-transversale)
   * [1.1. Grille de notation pondérée](#11-grille-de-notation-pondérée)
2. [Concurrence et passage à l'échelle](#2-concurrence-et-passage-à-léchelle)
   * [2.1. Stabilité de la latence (P95 / P99)](#21-stabilité-de-la-latence-p95--p99)
3. [Conteneurisation et temps réel](#3-conteneurisation-et-temps-réel)
   * [3.1. Déploiement Cloud-native](#31-déploiement-cloud-native)
   * [3.2. Distribution WebSockets et PubSub](#32-distribution-websockets-et-pubsub)
   * [3.3. Stratégie Front-end : Rendu serveur vs API-first (SPA)](#33-stratégie-front-end--rendu-serveur-vs-api-first-spa)
4. [Persistance et intégrité des données](#4-persistance-et-intégrité-des-données)
5. [Sécurité native et surface d'attaque](#5-sécurité-native-et-surface-dattaque)
6. [Architecture et productivité développeur](#6-architecture-et-productivité-développeur)
   * [6.1. Injection de dépendances](#61-injection-de-dépendances)
   * [6.2. Outillage d'exploitation](#62-outillage-dexploitation)
7. [Observabilité et exploitation SRE](#7-observabilité-et-exploitation-sre)
   * [7.1. Matrice de maturité OpenTelemetry](#71-matrice-de-maturité-opentelemetry)
   * [7.2. Compromis d'exploitation](#72-compromis-dexploitation)
8. [Apports et limites de l'IA générative](#8-apports-et-limites-de-lia-générative)
   * [8.1. Bilan sur « Les Bons Comptes »](#81-bilan-sur--les-bons-comptes-)
9. [Écosystème et bassin d'emploi](#9-écosystème-et-bassin-demploi)
10. [Retours d'expérience par technologie](#10-retours-dexpérience-par-technologie)
11. [Gouvernance et architecture d'entreprise](#11-gouvernance-et-architecture-dentreprise)
    * [11.1. Grille de gouvernance SI](#111-grille-de-gouvernance-si)
    * [11.2. Urbanisation du SI](#112-urbanisation-du-si)
    * [11.3. Stratégie de « Reboot Legacy »](#113-stratégie-de--reboot-legacy-)
    * [11.4. Risque éditeur (Vendor Lock-in)](#114-risque-éditeur-vendor-lock-in)
    * [11.5. Maintien en Condition Opérationnelle (MCO) et obsolescence](#115-maintien-en-condition-opérationnelle-mco-et-obsolescence)
    * [11.6. Décommissionnement et fin de vie applicative](#116-décommissionnement-et-fin-de-vie-applicative)
12. [Conclusion : Matrice d'arbitrage DSI](#12-conclusion--matrice-darbitrage-dsi)

---

## 1. Matrice comparative transversale

| Critère | Ruby on Rails (Ruby) | Django (Python) | NestJS (TypeScript) | Phoenix (Elixir) | Gin (Go) | Spring Boot (Java) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Niveau et Périmètre** | Fullstack complet (SSR + Hotwire) | Fullstack complet MVT (+ Admin natif et DRF) | Back-end modulaire (API pur) | Fullstack temps réel (LiveView + API) | Micro-framework HTTP (à assembler) | Back-end complet (écosystème tout-en-un) |
| **Langage et Typage** | Ruby (dynamique fort, métaprogrammation) | Python (dynamique fort, lisible, *type hints* optionnels) | TypeScript (typage statique structurel sur JS) | Elixir (fonctionnel pur, dynamique fort, immuable) | Go (compilé, impératif minimaliste, 25 mots-clés) | Java (typage statique nominal strict, JVM) |
| **Concurrence et Exécution** | Multi-processus Puma (contourne le GVL par forking) + threads | Multi-processus Gunicorn/Uvicorn (contourne le GIL) ; ASGI async | Mono-thread asynchrone (Event Loop non bloquante) | Acteurs BEAM (~2 Ko/processus, 1 scheduler/cœur) | Goroutines légères ordonnancées sur les cœurs | Multi-thread OS + Virtual Threads (Java 21+ / Loom) |
| **Accès aux données et Transactions** | ActiveRecord (intégré, couplage fort BDD) | Django ORM (`makemigrations`, `@transaction.atomic`, `select_for_update`) | Libre (Prisma, TypeORM) | Ecto (explicite, *Changesets*, `Ecto.Multi`) | Libre (`sqlc`/`pgx` en prod ; GORM pour prototyper) | Hibernate / JPA (`@Transactional`, Data Mapper) |
| **Sécurité par défaut** | Élevée (CSRF, XSS, Strong Params natifs) | Élevée (CSRF, XSS, SQLi, PBKDF2 natifs) | À configurer (oubli de `helmet`/CORS = faille) | Élevée (CSRF, XSS `HEEx`, `live_session` natifs) | Minimale (Échappement XSS via `html/template`, zéro CSRF natif) | Élevée (Spring Security complet, mais verbeux) |
| **Conteneurs et Démarrage** | Images moyennes, Kamal simplifie le déploiement | Images moyennes (`python-slim` + `requirements.txt`) | Natif Cloud, démarrage rapide (~1-2s) | `mix release` simple ; clustering K8s via `libcluster` | Imbattable (binaire statique, image 13 Mo, ms) | Lourd en JVM classique ; < 1s avec GraalVM / CRaC |
| **Scaling Temps Réel (PubSub)** | Redis obligatoire (ActionCable multi-nœuds) | Channels + Redis obligatoire en multi-nœuds | Redis Pub/Sub (ou Kafka) obligatoire | Cluster BEAM natif (`Phoenix.PubSub` sans Redis) | Broker externe obligatoire (Redis, NATS) | Broker externe obligatoire (Redis, RabbitMQ, Kafka) |
| **FinOps et Résilience** | ~250-400 Mo RAM ; workers isolés par process | ~200-350 Mo RAM ; workers isolés par process | ~150-200 Mo RAM ; filtré par *Exception Filters* | ~50-150 Mo RAM ; supervision *Let it crash* | ~15-50 Mo RAM ; `Recovery` contre les *panics* | JVM classique (~512 Mo+) ; ~50-120 Mo sous GraalVM |
| **Écosystème et Emploi** | Mature, fort sur les scale-ups tech FR | Colossal (porté par la Data Science et l'IA) | Énorme (npm), forte demande Fullstack TS | De niche (Hex qualitatif, recrutement difficile) | Très fort côté Cloud/Infra (standard DevOps) | Standard mondial n°1 (banques, SI, ESN) |

### 1.1. Grille de notation pondérée

Pour objectiver l'arbitrage architectural, chaque technologie est évaluée de 1 (faible / fort effort requis) à 5 (référence / natif) sur huit axes représentatifs d'un cycle de vie logiciel, incluant la capacité à se débloquer en cas d'incident (communauté) et l'assistance par IA générative. Deux pondérations types sont appliquées pour refléter des contextes d'entreprise opposés :
* **Profil A — Produit / MVP rapide** : priorité à la vélocité de livraison (`×3`), à la sécurité native (`×2`) et à la productivité via l'IAg (`×2`).
* **Profil B — SI critique / Forte charge (« Think HUGE »)** : priorité à la performance/scalabilité (`×3`), à la pérennité/recrutement (`×2`), à l'observabilité SRE (`×2`) et au support communautaire (`×2`).

| Critère d'évaluation (note / 5) | Ruby on Rails | Django | NestJS | Phoenix | Gin | Spring Boot |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Vélocité initiale (Time-to-Market)** | 5 | 5 | 4 | 3 | 3 | 3 |
| **Performance, Concurrence et FinOps** | 3 | 3 | 4 | 5 | 5 | 4 |
| **Sécurité par défaut** | 5 | 5 | 3 | 5 | 2 | 5 |
| **Intégrité des données et Transactions** | 4 | 4 | 4 | 5 | 3 | 5 |
| **Observabilité et Exploitation SRE** | 3 | 3 | 3 | 5 | 4 | 5 |
| **Pérennité SI et Bassin de recrutement** | 3 | 5 | 5 | 2 | 4 | 5 |
| **Support communautaire (Docs, Fixes, StackOverflow)** | 4 | 5 | 4 | 2 | 4 | 5 |
| **Compatibilité IAg et Vérification à la compilation** | 3 | 4 | 5 | 2 | 4 | 5 |
| **Score brut (/ 40)** | **30** | **34** | **32** | **29** | **29** | **37** |
| **Score pondéré — Profil A (MVP rapide) (/ 60)** | **48** | **53** | **48** | **42** | **41** | **53** |
| **Score pondéré — Profil B (SI critique) (/ 65)** | **46** | **53** | **52** | **48** | **51** | **60** |

*Lecture des résultats :* En intégrant le support communautaire et l'assistance par l'IAg, l'écart se creuse entre les écosystèmes grand public et les niches. Spring Boot et Django dominent globalement grâce à leur documentation immense et à la facilité de résolution de problèmes. Sur un MVP rapide (Profil A), Django, Spring Boot (porté par l'IAg et le typage strict), Rails et NestJS mènent la danse, tandis que Phoenix et Gin reculent sur ce profil. Sur un SI critique (Profil B), Spring Boot reste intouchable, suivi de Django, NestJS et Gin ; Phoenix paye ici son isolement communautaire et la faiblesse de son outillage IA en cas de blocage technique.

---

## 2. Concurrence et passage à l'échelle

La façon dont chaque moteur gère la montée en charge (« Think HUGE ») dépend de son modèle d'exécution, mais les clichés historiques ne tiennent plus face aux évolutions récentes :

* **Java / Spring Boot (L'effet Project Loom et GraalVM)** :
  * L'image d'un Spring Boot « dinosaure » limité à *1 thread OS par requête, 1 Go de RAM et 30 secondes de démarrage* est aujourd'hui datée.
  * Avec Java 21+ et les Virtual Threads (Project Loom), Spring gère des centaines de milliers de connexions concurrentes avec une empreinte mémoire minime, sans bloquer les threads du système d'exploitation.
  * Avec GraalVM Native Image ou Project CRaC, le démarrage à froid passe sous la seconde sur Kubernetes et la consommation de RAM chute drastiquement. La JVM reste par ailleurs intouchable sur les calculs CPU intensifs en parallèle.
* **Ruby on Rails (Puma et le mythe du GVL)** :
  * Le serveur Puma combine deux niveaux : du multi-processus (forking) et du multi-threading.
  * Contrairement à une idée reçue, le multi-processus de Puma existe justement pour contourner le verrou GVL de Ruby : chaque worker est un processus OS indépendant avec son propre GVL. Seuls les threads à l'intérieur d'un même worker sont soumis au GVL (et uniquement sur du calcul pur CPU, jamais pendant l'attente d'une requête SQL ou réseau).
* **Django (Python — GIL, WSGI et ASGI)** :
  * Python possède un verrou similaire (GIL). En production, on déploie Django derrière Gunicorn avec plusieurs workers multi-processus (chacun ayant son propre interpréteur Python) pour exploiter tous les cœurs CPU.
  * Depuis les versions modernes (Django 4/5), le support ASGI (via Uvicorn) permet de gérer des vues et appels I/O asynchrones, même si le calcul pur en Python reste nettement plus lent qu'en Java ou Go.
* **NestJS (Event Loop et Exception Filters)** :
  * Le modèle mono-thread asynchrone est redoutablement efficace pour les entrées/sorties (I/O) légères, mais reste sensible aux calculs CPU bloquants qui gèlent la boucle d'événements.
  * En revanche, NestJS n'est pas fragile au premier bug HTTP : ses *Exception Filters* globaux interceptent la quasi-totalité des erreurs synchrones et promesses rejetées dans le cycle requête/réponse sans faire tomber le processus Node.
* **Phoenix / Elixir (BEAM)** :
  * Des millions de micro-processus isolés (~2 Ko) avec un *Garbage Collector* indépendant par processus (zéro gel global).
  * Limite réelle observée en production : si la BEAM excelle sur la concurrence réseau et la disponibilité, le GC par processus et le passage par messages deviennent un frein sur des structures de données massives en mémoire (c'est la raison pour laquelle Discord a migré certains services ultra-critiques comme *Read States* d'Elixir vers Rust, tout en gardant Elixir pour son routage temps réel).
* **Gin / Go (Goroutines et Binaire natif)** :
  * Les goroutines s'ordonnancent nativement sur tous les cœurs CPU avec une empreinte minimale (image Docker Alpine de 13 Mo grâce à `CGO_ENABLED=0` et `go:embed`).

### 2.1. Stabilité de la latence (P95 / P99)
En production sous forte charge, la moyenne ne suffit pas : l'expérience utilisateur dépend des 1 % de requêtes les plus lentes (P99) :
* **Phoenix (BEAM) et Go (Gin)** : offrent les P99 les plus prévisibles grâce au *Garbage Collector* isolé par micro-processus sur la BEAM et au GC concurrent à pauses sub-millisecondes en Go.
* **NestJS (Event Loop)** : peut subir des pics de latence P99 brutaux dès qu'un traitement synchrone un peu long bloque le fil unique pour toutes les requêtes en file d'attente.
* **Django (Python) et Rails (Ruby)** : voient leur P99 directement impacté dès qu'une requête déclenche un piège N+1 non optimisé ou un calcul CPU bloquant un worker synchrone.
* **Spring Boot (JVM)** : nécessite de régler correctement son GC (G1GC / ZGC) sur les gros tas mémoire pour éviter les micro-pauses, même si Java 21+ améliore nettement ce comportement.

---

## 3. Conteneurisation et temps réel

### 3.1. Déploiement Cloud-native
* **Go / Gin et NestJS** : Go (langage même de Docker et Kubernetes) et NestJS sont taillés pour les conteneurs éphémères sans état (*stateless*).
* **Django (Python) et Ruby on Rails** : s'empaquètent facilement dans Docker (`python-slim` + `venv`/pip ou images Ruby + Kamal), mais restent légèrement plus lourds en taille d'image et en RAM que Go/Node.
* **Phoenix (Elixir)** : repose sur la BEAM (1986), pensée à l'origine pour des serveurs fixes et du *hot code reloading*. Empaqueter un conteneur avec `mix release` est simple, mais sur Kubernetes (où les IPs des pods changent sans arrêt), le clustering automatique exige d'ajouter et configurer une librairie comme `libcluster`. Le *hot code reloading* est quant à lui abandonné au profit du remplacement complet de conteneurs.

### 3.2. Distribution WebSockets et PubSub
Lorsqu'une application temps réel tourne sur plusieurs instances derrière un *Load Balancer* (Alice est connectée en WebSocket sur le Serveur 1, Bob sur le Serveur 2), un événement déclenché par Alice doit être relayé au Serveur 2 :

```text
[ NestJS / Spring Boot / Rails / Gin / Django ]
Alice ──(WS)──► [Serveur 1] ──► [ Redis Pub/Sub ou Kafka ] ──► [Serveur 2] ──(WS)──► Bob

[ Phoenix (Elixir) ]
Alice ──(WS)──► [Serveur 1 (BEAM)] ◄══(Cluster natif)══► [Serveur 2 (BEAM)] ──(WS)──► Bob
```

* **NestJS, Spring Boot, Rails, Gin et Django** : ont besoin d'une brique d'infrastructure externe (Redis Pub/Sub, RabbitMQ ou Kafka) pour synchroniser les nœuds (avec Django Channels + Redis pour Django).
* **Phoenix (Elixir)** : embarque `Phoenix.PubSub` nativement au-dessus du réseau distribué de la BEAM (via `libcluster`), évitant ainsi de déployer Redis — tout en gardant un adaptateur Redis activable si l'hébergeur bloque le trafic inter-conteneurs.

### 3.3. Stratégie Front-end : Rendu serveur vs API-first (SPA)

Le choix d'un framework back-end conditionne directement l'architecture de l'interface utilisateur et l'organisation des équipes :

* **L'approche Fullstack intégrée (« HTML over the wire »)** :
  * Ruby on Rails (Hotwire / Turbo), Phoenix (LiveView) et Django / Gin couplés à HTMX permettent de produire des interfaces dynamiques et réactives sans écrire de JavaScript complexe ni maintenir de dépôt front-end séparé.
  * *Avantage DSI :* Une seule équipe maîtrise l'ensemble de la chaîne, la validation des règles métier n'est pas dupliquée entre le client et le serveur, et le coût de maintenance diminue fortement.
* **L'approche découplée API-first (SPA / Mobile)** :
  * NestJS et Spring Boot (ainsi que Django via *Django REST Framework*) exposent des contrats JSON/OpenAPI consommés par un front-end autonome (React, Angular, Vue) ou des applications mobiles natives (iOS/Android).
  * *Arbitrage :* Cette séparation double l'effort d'ingénierie (deux pipelines CI/CD, gestion du CORS, synchronisation des types OpenAPI), mais devient indispensable dès que le produit exige une exposition multi-canal (Web + Mobile) ou des interactions riches en mode déconnecté.

---

## 4. Persistance et intégrité des données

1. **ActiveRecord (Rails)** : Productivité maximale sur les CRUD, migrations intégrées, mais couplage fort entre la logique métier et la table SQL.
2. **Django ORM (Django)** : Très proche d'ActiveRecord en productivité, mais avec une déduction automatique des migrations depuis les classes Python (`makemigrations` / `migrate`). La prévention des requêtes N+1 passe explicitement par `select_related()` (jointure) et `prefetch_related()`, et les transactions par `@transaction.atomic` couplé à `select_for_update()` (verrou exclusif PostgreSQL, ignoré par SQLite).
3. **Prisma (NestJS)** : Contrat déclaratif (`schema.prisma`) générant un client 100 % typé, idéal pour détecter les régressions à la compilation TypeScript.
4. **Ecto (Phoenix)** : Requêtage explicite sans chargement caché (évite les requêtes N+1 silencieuses), validation via *Changesets*, et gestion transactionnelle via `Ecto.Multi` (pipelines d'opérations atomiques avec rollbacks métier explicites).
5. **Go / Gin — Nuance importante sur GORM vs `sqlc`** :
   * Dans le cadre du TP *Les Bons Comptes*, GORM a été choisi pour aller vite sur les opérations CRUD.
   * Cependant, GORM est l'antithèse de la philosophie Go : il repose massivement sur la réflexion (`reflect`), cache le SQL généré et introduit la même « magie » que Hibernate ou ActiveRecord. En production, les équipes Go privilégient `sqlc` (qui génère du code Go strictement typé directement depuis de vraies requêtes SQL) ou `pgx`, avec un passage explicite du contexte transactionnel `*sql.Tx`.
6. **Hibernate / JPA (Spring Boot)** : Le plus complet pour les optimisations de cache en entreprise, avec gestion déclarative des transactions via `@Transactional`, mais exige une vraie maîtrise (sessions, *lazy loading* et pièges des proxys AOP lors des appels internes).

---

## 5. Sécurité native et surface d'attaque

C'est une différence critique entre frameworks complets et micro-frameworks :
* **Batteries incluses (Spring Security, Rails, Django, Phoenix)** : La protection CSRF (`{% csrf_token %}` en Django) pour les sessions basées sur des cookies *(les APIs stateless par jeton JWT en en-tête `Authorization` n'étant pas exposées au CSRF)*, l'échappement XSS dans les gabarits, les requêtes SQL paramétrées, la gestion sécurisée des sessions/cookies et le hachage fort (PBKDF2/bcrypt) sont actifs par défaut. En Rails, les *Strong Parameters* empêchent en plus le *Mass Assignment* dès la création du contrôleur.
* **Approches à assembler (Gin, NestJS)** : La surface d'attaque repose entièrement sur la vigilance du développeur.
  * Sur Gin, `html/template` protège du XSS, mais il n'y a aucune protection CSRF par défaut ni gestion de session intégrée : si l'équipe oublie de configurer `SameSite=Lax`, les en-têtes de sécurité ou les *Trusted Proxies*, l'application est vulnérable dès le premier déploiement.
  * Même constat sur NestJS où il faut penser à activer explicitement `helmet`, la politique CORS et les DTOs avec `ValidationPipe` (`whitelist: true`).

---

## 6. Architecture et productivité développeur

### 6.1. Injection de dépendances
* **Java (Spring)** : Vitale pour découpler un langage statique rigide et permettre les tests par mocks.
* **TypeScript (NestJS)** : Centrale (`@Injectable`) pour structurer l'écosystème Node/JS et imposer une architecture modulaire (DDD / Hexagonale).
* **Go (Gin)** : Câblage manuel explicite des dépendances dans `main.go` (`NewExpenseService(repo)`).
* **Ruby (Rails) et Python (Django)** : Absente. Les deux langages s'appuient sur le *duck typing* et le mocking dynamique à la volée (`unittest.mock.patch` en Python) sans avoir besoin d'un conteneur IoC lourd.
* **Elixir (Phoenix)** : Absente (par conception fonctionnelle). Comme il n'y a ni classes ni objets, on passe explicitement les données ou modules aux fonctions pures.

### 6.2. Outillage d'exploitation
* **Productivité Back-office** : Django se démarque de tous les autres grâce à son interface `/admin/` générée automatiquement en quelques lignes pour consulter et corriger les données en support interne.
* **Tests** : `ExUnit` + SQL Sandbox de Phoenix permet d'exécuter les tests BDD en parallèle en 1-2s ; `go test -race` détecte les data races nativement ; Django (`TestCase`) et Rails (`Minitest`) offrent des rollbacks SQL rapides, tandis que `@SpringBootTest` reste plus lent au chargement complet du contexte.
* **Tâches de fond** : Spring Batch domine les traitements industriels ; Oban (Phoenix) tourne sur PostgreSQL sans Redis, contrairement à Celery (Django), BullMQ (NestJS) ou Sidekiq (Rails).
* **Contrats OpenAPI** : Générés automatiquement par SpringDoc en Spring ; possibles sur NestJS (`@nestjs/swagger`) et Django REST Framework (`drf-spectacular`) ; plus manuels sur Rails, Phoenix et Gin.

---

## 7. Observabilité et exploitation SRE

En production sous forte charge (« Think HUGE »), une application doit être pilotable en continu. Selon le référentiel d'ingénierie SRE et le standard OpenTelemetry (CNCF), la maturité opérationnelle d'un framework s'évalue sur sa capacité à exposer nativement les trois piliers de l'observabilité (Logs structurés, Métriques, Traces distribuées) ainsi que ses sondes d'orchestration (Kubernetes) et ses outils de profilage à chaud.

### 7.1. Matrice de maturité OpenTelemetry

| Pilier / Standard SRE | Ruby on Rails (Ruby) | Django (Python) | NestJS (TypeScript) | Phoenix (Elixir) | Gin (Go) | Spring Boot (Java) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Logs structurés (JSON)** | À configurer (`lograge` ou `Semantic Logger`) | À configurer (`structlog` ou `python-json-logger`) | À configurer (intercepteurs `Pino` / `Winston`) | Natif (`Logger` Elixir + formatteurs JSON) | Minimaliste (`log/slog` standard Go 1.21+ à brancher) | Natif (Logback / Log4j2 structuré dès Spring Boot 3.4+) |
| **Métriques (Prometheus / RED)** | Externe (`prometheus_exporter` + sidecar) | Externe (`django-prometheus`) | Externe (`@willsoto/nestjs-prometheus`) | Natif (`:telemetry` BEAM + `Telemetry.Metrics`) | À câbler (`promhttp` + middlewares latence/statut) | Natif (Micrometer + `/actuator/prometheus`) |
| **Traces distribuées (OpenTelemetry)** | Instrumentation manuelle ou auto-agent Ruby | Auto-instrumentation (`opentelemetry-distro`) | SDK Node OTel (sensible au contexte async) | Support natif via pont `:telemetry` → OTel | Instrumentation manuelle (passage explicite de `context.Context`) | Référence (Agent Java zéro-code ou Micrometer Tracing) |
| **Sondes K8s (Health / Readiness)** | Route `/up` native (Rails 7.1+) | Externe (`django-health-check`) | Module dédié (`@nestjs/terminus`) | À exposer via un `Plug` dédié | À coder à la main (`/healthz`, `/readyz` SQL) | Natif (`/actuator/health/liveness` et `readiness`) |
| **Profilage à chaud (Production)** | Coûteux (`rack-mini-profiler`, `stackprof` ou APM) | Externe (`py-spy` ou APM type Sentry/Datadog) | Difficile (heap snapshots V8 lourds sur l'Event Loop) | Excellent (Phoenix LiveDashboard intégré) | Excellent (`net/http/pprof` natif à coût quasi nul) | Référence (Java Flight Recorder (JFR) + Actuator) |

### 7.2. Compromis d'exploitation

* **Le modèle « Out-of-the-box » (Spring Boot et Phoenix)** : Spring Boot (via *Actuator* et *Micrometer*) et Phoenix (via *:telemetry* et *LiveDashboard*) exposent dès le démarrage l'état des pools de connexions, la mémoire du runtime et les latences HTTP sans polluer le code métier. L'agent Java OpenTelemetry permet même d'injecter le traçage distribué sans modifier une seule ligne de code.
* **Le modèle « Explicit-by-design » (Go / Gin)** : En Go, rien n'est magique : le développeur doit propager explicitement `ctx context.Context` de la requête HTTP jusqu'à la requête SQL pour corréler les traces OpenTelemetry, et coder ses propres sondes `/readyz`. En contrepartie, l'outil de profilage `pprof` est intégré à la bibliothèque standard et permet d'analyser CPU et goroutines en production avec un surcoût négligeable.
* **Le modèle « Écosystème à assembler » (NestJS, Django, Rails)** : L'observabilité repose sur des briques tierces à standardiser dans les *blueprints* d'équipe (`Terminus` + `Pino` sur NestJS, `django-prometheus` + `Sentry` sur Django, `Lograge` sur Rails). Une attention particulière est requise sur NestJS, où le profilage mémoire en production peut bloquer brièvement la boucle d'événements.

---

## 8. Apports et limites de l'IA générative

L'intérêt d'un langage face aux assistants IA ne se mesure pas à des anecdotes de versions de prompts, mais à la capacité du système de types à bloquer les hallucinations avant la production, ainsi qu'aux gains et pièges concrets observés en développement :

* **Contrôle strict à la compilation (Spring Boot / Java, NestJS / TypeScript, Gin / Go)** : Le typage statique et le compilateur interceptent immédiatement les méthodes inventées, les imports morts ou les incohérences de contrat dès l'écriture ou le build. *(Attention sur Go : le compilateur n'empêche pas un pointeur `nil` ou une mauvaise logique HTTP silencieuse).*
* **Contrôle partiel ou absent à la compilation (Django / Python, Rails / Ruby, Phoenix / Elixir)** : En l'absence de typage statique vérifié à la compilation, une hallucination de l'IA sur un nom de champ, un droit d'accès manquant ou un oubli de `select_related()` / `select_for_update()` passe le démarrage et explose au *runtime* ou dégrade la charge. Une couverture stricte par tests automatisés (`pytest`/`TestCase`, `Minitest` ou `ExUnit`) est donc non négociable.

### 8.1. Bilan sur « Les Bons Comptes »

| Axe d'impact | Ce que l'IAg a apporté (Gains) | Là où l'IAg nous a piégés (Limites) |
| :--- | :--- | :--- |
| **Productivité et Boilerplate** | Génération quasi instantanée des migrations Django/Rails, des DTOs NestJS, des contrôleurs REST et des gabarits `html/template` + `htmx` en Go. | Tend à produire du code inutilement verbeux ou des architectures sur-découpées sur des micro-frameworks comme Gin. |
| **Courbe d'apprentissage** | Aide précieuse pour découvrir rapidement des syntaxes idiomatiques (ex. *Changesets* et *Pattern Matching* en Elixir, compréhensions en Python). | Difficulté à déboguer quand l'équipe ne maîtrise pas les concepts sous-jacents générés (ex. goroutines/pointeurs `nil` en Go, pipeline Ecto ou requêtes N+1 cachées en Django). |
| **Versions et APIs récentes** | Très fiable sur les standards historiques stables (Java Streams, ActiveRecord de base, SQL). | Hallucinations fréquentes sur des APIs récentes : anciennes syntaxes *Spring Security 5* au lieu de 6, vieux helpers *Phoenix LiveView* dépréciés ou gems Rails obsolètes. |
| **Sécurité et Concurrence** | Génère proprement les validations de format de base (`@IsPositive`, `validates`, `ModelForm`). | Failles silencieuses critiques : oubli régulier du contrôle d'autorisation métier (`403` sur suppression d'une dépense par un autre membre) ou absence spontanée de verrou transactionnel (`select_for_update` / `$transaction`) sur la clôture simultanée. |

---

## 9. Écosystème et bassin d'emploi

* **Java / Spring Boot** : Communauté mondiale massive, standard n°1 des grandes entreprises, banques et ESN. Aucun problème de recrutement ni de connecteurs métiers.
* **Python / Django** : Communauté gigantesque portée par la domination de Python en Data Science, IA et enseignement. Propulse Instagram, Mozilla, Disqus ; recrutement très fluide en France.
* **TypeScript / NestJS** : Écosystème npm gigantesque et recrutement très fluide grâce à la popularité de React/Node, au prix d'un fort renouvellement des dépendances (*churn*).
* **Ruby on Rails (Ruby)** : Écosystème mature et solide. Loin d'être mort en France, il propulse des scale-ups majeures (Doctolib, Pennylane, PayFit, Alan) ainsi que Shopify ou GitHub, même si les profils seniors restent plus rares et chers que des développeurs Java, Python ou JS.
* **Go / Gin** : Communauté très active sur le Cloud, les APIs et les outils d'infrastructure (Docker, Kubernetes, Terraform, Uber, Cloudflare).
* **Elixir / Phoenix** : Technologie de niche (communauté petite mais très experte sur Hex). Utilisée avec succès par Discord (routage temps réel), Remote.com ou Duffel *(à ne pas confondre avec WhatsApp, bâti en Erlang pur avant Elixir)*. Le recrutement en France demande de former les équipes en interne et les SDKs métiers rares doivent parfois être écrits à la main.

---

## 10. Retours d'expérience par technologie

La mise en œuvre du même sujet métier (gestion de dépenses partagées) à travers les six ateliers du module a permis de confronter concrètement chaque pile :

### Ruby on Rails (Ruby)
* **Forces clés** : Vélocité inégalée pour sortir un CRUD complet (TP *Splitly*), *Convention over Configuration*, sécurité native par *Strong Parameters* (`Current.user` imposé côté serveur) et approche Fullstack sans SPA grâce à Hotwire/Turbo.
* **Points de vigilance** : Piège du calcul en mémoire (`@expenses.sum(&:amount)` au lieu de `@wallet.expenses.sum(:amount)` en SQL), couplage fort du modèle ActiveRecord à la base de données et absence de vérification des types à la compilation.
* **Verdict** : Le meilleur accélérateur pour valider un produit web complet rapidement avec une petite équipe.

### Django (Python)
* **Forces clés** : Socle « batteries incluses » très lisible, architecture MVT claire (*View* = contrôleur, *Template* = vue), migrations auto-déduites (`makemigrations`), et back-office `/admin/` prêt en 5 lignes. Gestion rigoureuse de la précision financière (`DecimalField`) et des accès concurrents (`@transaction.atomic` + `select_for_update()` sur PostgreSQL).
* **Points de vigilance** : Piège classique des requêtes N+1 en boucle (à corriger explicitement avec `select_related`/`prefetch_related`), verrouillage `select_for_update()` ignoré par SQLite en local, et nécessité d'ajouter *Channels + Redis* pour du temps réel.
* **Verdict** : Choix pragmatique idéal pour les applications de gestion sûres et les projets connectés à l'écosystème Data/IA.

### NestJS (TypeScript)
* **Forces clés** : Architecture modulaire structurée (`@Module`, `@Injectable`), unification Front/Back en TypeScript, contrat typé de bout en bout avec Prisma, et pipeline HTTP très propre (`JwtAuthGuard` `401` → `ValidationPipe + DTO` `400` → `Service` `409 Conflict`). Bonne gestion financière en centimes entiers et *Refresh token* en cookie `HttpOnly`.
* **Points de vigilance** : Nécessite de maintenir un projet Front séparé, configuration manuelle de la sécurité (`helmet`, CORS) et attention à ne jamais bloquer l'Event Loop avec des calculs CPU lourds.
* **Verdict** : Le standard moderne le plus naturel pour une équipe Fullstack TypeScript orientée APIs et microservices modulaires.

### Phoenix (Elixir)
* **Forces clés** : Modèle d'acteurs sur la BEAM (~2 Ko par processus), isolation stricte entre `Contexts` métier et couche Web (`Plug` / `LiveView`), validation explicite sans magie par *Changesets* Ecto (`Ecto.Multi`), et synchronisation WebSocket en direct par différentiel binaire (< 10 ms) avec `Phoenix.PubSub` natif.
* **Points de vigilance** : Courbe d'apprentissage fonctionnelle raide (immuabilité, *Pattern Matching*), clustering Kubernetes à câbler (`libcluster`) et bassin de recrutement de niche.
* **Verdict** : Technologie redoutable dès que le temps réel massif, la tolérance aux pannes et la faible latence sont au cœur du produit.

### Gin (Go)
* **Forces clés** : Sobriété et performance exceptionnelles (image Docker Alpine de 13 Mo avec `go:embed`), goroutines natives, tests rapides avec détection de data races (`go test -race`), et observabilité Cloud-native (`/healthz`, `/readyz`, `/metrics` Prometheus).
* **Points de vigilance** : Micro-framework nu qui oblige à tout assembler (`http` → `service` → `repository` → `domain`), zéro protection CSRF par défaut (`SameSite=Lax` à coder à la main), pièges silencieux (pointeurs `nil`, redirections `303` vides) et GORM à éviter en prod au profit de `sqlc`/`pgx`.
* **Verdict** : L'outil parfait pour les passerelles API, microservices haute performance et briques d'infrastructure Cloud.

### Spring Boot (Java — Référentiel socle de comparaison)
* **Forces clés** : Socle d'entreprise complet et éprouvé, typage statique strict, gestion transactionnelle déclarative (`@Transactional`), sécurité industrielle (Spring Security), observabilité *Actuator* native, et modernité Cloud grâce aux Virtual Threads (Java 21+) et GraalVM.
* **Points de vigilance** : Verbosité du boilerplate (entités, DTOs, mappers, repositories), courbe de configuration de Hibernate/JPA (*lazy loading*, proxys AOP sur `@Transactional`) et empreinte mémoire lourde sans GraalVM.
* **Verdict** : Le choix de référence incontournable pour les cœurs de métier critiques, bancaires et les grands SI à fort enjeu de pérennité.

---

## 11. Gouvernance et architecture d'entreprise

Dans une grande organisation (DSI), le choix d'un framework ne dépend pas uniquement de ses performances locales, mais de son positionnement dans le référentiel d'architecture d'entreprise (cadre TOGAF, Tech Radar interne et cartographie applicative ArchiMate).

### 11.1. Grille de gouvernance SI

| Critère SI | Ruby on Rails (Ruby) | Django (Python) | NestJS (TypeScript) | Phoenix (Elixir) | Gin (Go) | Spring Boot (Java) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Positionnement Tech Radar** | Hold / Niche (entités autonomes) | Adopt (portails métier, Data et IA) | Adopt (standard BFF et API Web/Mobile) | Trial / Assess (temps réel critique) | Adopt (standard Cloud, Edge et Microservices) | Adopt (Socle Core principal du SI) |
| **Interopérabilité SI (Bus, Legacy)** | REST/AMQP standards ; peu de SOAP/ESB | Excellente sur REST, Python ML/Data et Celery | Bonne via REST, GraphQL, Kafka et gRPC | Excellente sur HTTP/WebSocket ; limitée sur legacy | Excellente sur gRPC, Kafka et REST haute perf | Maximale (Kafka, MQ, SOAP, mainframe) |
| **Standardisation et Blueprints** | *Convention over Configuration* | Structure `apps/` + DRF/Celery standardisés | `@Module()` imposé + Template Repo EA (Prisma, Pino, OTel) | Contexts Phoenix + règles d'équipe strictes | Template Repo EA strict (tout est à assembler) | Custom Spring Starters internes |
| **Observabilité et Run (SRE)** | Effort moyen OTel (voir Section 7) | Effort faible OTel (voir Section 7) | Effort moyen OTel (voir Section 7) | Natif via `:telemetry` (voir Section 7) | Effort manuel explicite OTel (voir Section 7) | Natif / Zéro-code OTel (voir Section 7) |
| **Risque RH (Bus Factor à 10 ans)** | Modéré à élevé (bassin senior restreint) | Très faible (vivier Python/Data massif) | Faible (très large vivier Fullstack JS/TS) | Élevé (niche nécessitant formation interne) | Modéré (vivier fort en Ops/Cloud) | Très faible (bassin mondial illimité) |

### 11.2. Urbanisation du SI

L'urbanisation du SI consiste à affecter chaque technologie à la zone où son rapport valeur/risque est optimal :
* **Cœur de métier / Back-office critique → Spring Boot (Java)** : Gestion des transactions financières, référentiels centraux et traitements batch nécessitant traçabilité, stabilité à 15 ans et intégration legacy.
* **Portails de gestion, Back-offices rapides et Briques Data / IA → Django (Python)** : Applications internes riches avec administration immédiate (`/admin/`) et intégration directe de modèles de Data Science / Machine Learning.
* **Couche d'exposition / BFF (*Backend for Frontend*) → NestJS (TypeScript)** : Agrégation d'APIs pour les applications web et mobiles, capitalisant sur le partage des contrats TypeScript avec le front-end.
* **Passerelles API, Edge et Outillage Cloud → Gin (Go)** : Services légers à fort trafic, proxys, connecteurs Cloud-native et composants d'infrastructure où la sobriété FinOps (13 Mo) et la latence priment.
* **Applications métiers autonomes / Spin-offs → Ruby on Rails (Ruby)** : Outils internes ou nouveaux produits lancés en mode commando pour valider un marché rapidement sans alourdir l'équipe front/back.
* **Briques Temps Réel critiques → Phoenix (Elixir)** : Fonctionnalités collaboratives en direct, chats, notifications massives et tableaux de bord live nécessitant des dizaines de milliers de WebSockets persistants.

### 11.3. Stratégie de « Reboot Legacy »
Lorsqu'une entreprise modernise un vieux système monolithique (*Strangler Fig Pattern* : extraction progressive de fonctionnalités derrière une API Gateway sans tout réécrire d'un bloc) :
* **Faciliter l'extraction progressive** : Gin (Go) et NestJS (TypeScript) sont idéaux pour remplacer morceau par morceau un vieux backend Java EE ou PHP grâce à leurs conteneurs légers et rapides à déployer.
* **Coût de sortie (Réversibilité)** : Sortir d'un monolithe Rails ou Django fortement couplé à l'ORM (ActiveRecord / Django ORM) demande du refactoring. À l'inverse, les Contexts de Phoenix, les Modules (Architecture Hexagonale) de NestJS et les interfaces de Spring Boot isolent suffisamment le métier pour permettre une migration future sans casser tout le SI.

### 11.4. Risque éditeur (Vendor Lock-in)
* **Java / Spring Boot** : Vigilance juridique et budgétaire requise sur les licences Oracle JDK (souvent contournée en standardisant sur OpenJDK / Eclipse Temurin) et sur l'évolution de la gouvernance de VMware/Spring sous Broadcom.
* **Go / Gin** : Piloté par Google, sous licence BSD permissive et garanti par une promesse stricte de rétrocompatibilité depuis Go 1.0 (2012).
* **Ruby on Rails, Django, NestJS et Phoenix** : Écosystèmes 100 % communautaires sous licences permissives (BSD / MIT / Apache 2.0), encadrés par des fondations indépendantes (ex. *Django Software Foundation*) sans dépendance commerciale à un éditeur unique.

### 11.5. Maintien en Condition Opérationnelle (MCO) et obsolescence

En phase de RUN, le coût de possession (TCO) dépend directement de la capacité des équipes d'exploitation à appliquer les correctifs de sécurité (CVE) et à absorber les montées de version majeures sans interrompre le service :

* **MCO prévisible et faible dette de mise à jour (Go / Gin, Django)** :
  * Go bénéficie d'une promesse de rétrocompatibilité stricte depuis Go 1.0 : la recompilation d'un service ancien avec un compilateur récent pour corriger une faille de sécurité se fait généralement sans casser le code métier.
  * Django publie une version LTS (Long Term Support) tous les 2 ans (supportée 3 ans) avec un calendrier de dépréciation progressif, permettant aux équipes de RUN de planifier sereinement les fenêtres de migration.
* **MCO encadré par l'outillage de migration (Ruby on Rails, Phoenix, Spring Boot)** :
  * Rails et Phoenix fournissent des guides et tâches automatisées (`rails app:update`), mais exigent de suivre régulièrement les versions mineures pour éviter un effet falaise.
  * Spring Boot assure une grande stabilité sur ses branches mineures, tandis que les sauts majeurs (ex. passage à Spring Boot 3 et migration `javax` → `jakarta`) constituent de vrais chantiers de remédiation facilités par des outils de refactoring automatisé (type *OpenRewrite*).
* **Vigilance continue sur la chaîne de dépendances (NestJS / écosystème npm)** :
  * La richesse de npm entraîne un renouvellement rapide des paquets (*churn*) et un arbre de dépendances profond. En production, le MCO impose d'automatiser l'audit des vulnérabilités (Dependabot / Renovate) et de verrouiller strictement les arbres de dépendances (`package-lock.json`) pour éviter les régressions lors des redéploiements.

### 11.6. Décommissionnement et fin de vie applicative

Dernière étape du cycle de vie logiciel en DSI, le décommissionnement (extinction d'un service obsolète, archivage légal des données et bascule des flux) varie sensiblement selon le couplage architectural du framework :

* **Passage en lecture seule et extinction progressive (API-first vs Monolithe)** :
  * Sur les architectures orientées API et *stateless* (Gin, NestJS, Spring Boot) ou isolées par domaines (Contexts Phoenix), le passage en mode *Read-Only* avant extinction se pilote facilement au niveau de l'API Gateway ou d'un middleware global (`410 Gone` sur les routes d'écriture), tout en réduisant l'empreinte serveur au strict minimum (un seul conteneur de ~20 Mo en Go).
  * Sur les monolithes fortement couplés aux vues serveur (Rails, Django MVT), la mise en lecture seule impose généralement d'intervenir sur les gabarits et formulaires pour neutraliser les actions métier.
* **Extraction et pérennité des archives de données** :
  * Lorsque la logique de validation ou les états sont fortement portés par le code applicatif (callbacks *ActiveRecord*, *Changesets* Ecto ou colonnes JSON non typées), l'archivage brut de la base SQL ne suffit pas : il faut exporter les données dans un format pivot auto-documenté (Parquet, JSON/OpenAPI) avant de couper l'application.
* **Démantèlement de l'infrastructure périphérique** :
  * Une application Go/Gin ou Phoenix (sans Redis, portée par PostgreSQL et *Oban*) se décommissionne avec un minimum de dépendances externes. À l'inverse, l'extinction d'une stack Rails, Django ou NestJS nécessite de purger et démanteler conjointement les briques périphériques associées (instances Redis, files de tâches *Sidekiq*, *Celery* ou *BullMQ*).

---

## 12. Conclusion : Matrice d'arbitrage DSI

L'étude comparative de ces six piles techniques montre que le choix d'un framework ne consiste jamais à élire le « meilleur » outil dans l'absolu, mais à sélectionner le compromis le plus acceptable face à la contrainte critique du projet :

| Si la contrainte n°1 du projet est... | Le choix recommandé est... | Le compromis que la DSI accepte consciemment |
| :--- | :--- | :--- |
| **La pérennité et l'intégration SI** (cœur bancaire, conformité, maintien sur 10-15 ans) | **Spring Boot (Java)** | Une verbosité initiale plus élevée et un ticket d'entrée architectural exigeant. |
| **Le Time-to-Market complet** (lancer un produit web de bout en bout avec une petite équipe) | **Ruby on Rails (Ruby)** | Un bassin de recrutement senior plus restreint et un couplage fort à l'ORM. |
| **La productivité métier + Data/IA** (back-office de gestion rapide ou exposition de modèles ML) | **Django (Python)** | Des performances CPU brutes limitées en dehors des bibliothèques natives C/Python. |
| **L'unification Fullstack et APIs** (mutualiser les compétences Front/Back en TypeScript) | **NestJS (TypeScript)** | Une vigilance constante sur les dépendances npm, la sécurité manuelle et l'Event Loop. |
| **La sobriété FinOps et Cloud-native** (passerelles à fort trafic, edge, microservices légers) | **Gin (Go)** | L'absence de cadre « batteries incluses » imposant une discipline stricte sur l'architecture. |
| **Le temps réel massif et la résilience** (WebSockets persistants, haute disponibilité sans Redis) | **Phoenix (Elixir)** | Un changement de paradigme fonctionnel et un effort de formation interne des équipes. |

**Enseignement transversal du module :**  
La confrontation pratique sur *Les Bons Comptes* confirme que les frameworks modernes convergent progressivement sur leurs capacités fondamentales (Java 21 rattrape Go/Node sur la légèreté des threads, Django et Rails intègrent l'asynchrone et le rendu réactif sans SPA). Dès lors, le facteur différenciant en entreprise n'est plus uniquement la performance brute du moteur, mais l'adéquation entre le niveau d'abstraction de l'outil, la maturité de l'équipe et le coût de gouvernance sur le long terme.
