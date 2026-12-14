# Synthèse — Infrastructures et Frameworks : Comparaison de six frameworks web sur l'ensemble du cycle de vie logiciel

Auteur : Antonin DELOISON  
M2 MIAGE Groupe 2  

> **Résumé exécutif :**  
> Le choix d'une pile technique engage une organisation sur l'ensemble du cycle de vie logiciel : conception, persistance des données, sécurité, déploiement Cloud, exploitation SRE, maintien en condition opérationnelle, assistance par IA générative et décommissionnement. Aucun framework ne s'impose sur tous ces axes à la fois ; l'architecture résulte donc d'un arbitrage entre vélocité de livraison, sobriété FinOps, exigence temps réel et capacité d'intégration dans le Système d'Information. Dans le cadre du module Infrastructures et Frameworks (IF), cette synthèse confronte les cinq technologies abordées lors des ateliers de la promotion (Ruby on Rails, Django, Phoenix, Gin et NestJS) à Java / Spring Boot, utilisé ici comme socle industriel de référence.

> **Précision méthodologique (Niveaux d'abstraction) :**  
> Tous les outils étudiés ne se situent pas au même niveau d'abstraction. Ruby on Rails (Ruby), Django (Python), Phoenix (Elixir) et Spring Boot (Java) sont des frameworks complets dits « batteries incluses », qui intègrent ORM, migrations, sécurité et gestion des sessions. NestJS (TypeScript) propose une architecture back-end modulaire (modules, injection de dépendances, validation) mais laisse le choix de l'ORM et des briques de sécurité au développeur. Enfin, Gin (Go) est un micro-framework centré sur le routage HTTP et les middlewares : l'absence d'ORM ou de protection CSRF native découle simplement de ce périmètre minimaliste, et non d'un oubli.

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

Pour objectiver la comparaison, j'ai évalué chaque technologie de 1 (effort important requis) à 5 (référence native) sur huit axes couvrant l'ensemble du cycle de vie logiciel. Deux pondérations ont ensuite été appliquées pour simuler deux contextes opposés : un **Profil A (Produit / MVP rapide)** qui privilégie la vélocité (`×3`), la sécurité native (`×2`) et l'assistance par IAg (`×2`), et un **Profil B (SI critique « Think HUGE »)** qui met l'accent sur la performance (`×3`), la pérennité SI (`×2`), l'observabilité SRE (`×2`) et le support communautaire (`×2`).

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

À la lecture des scores, Spring Boot et Django se détachent nettement grâce à la maturité de leurs écosystèmes et à la qualité de leur documentation. Sur un lancement de produit rapide (Profil A), Django, Spring Boot (bien épaulé par les assistants IA et le typage strict), Rails et NestJS arrivent en tête. À l'inverse, sur un SI critique (Profil B), Spring Boot conserve une nette avance devant Django, NestJS et Gin ; Phoenix est pénalisé ici par sa communauté plus restreinte et par un outillage IA moins fiable en cas de blocage.

---

## 2. Concurrence et passage à l'échelle

Le comportement sous forte charge dépend directement du modèle d'exécution de chaque langage, mais les évolutions récentes ont rebattu plusieurs idées reçues.

L'image d'un **Spring Boot** lourd limité à un thread système par requête et à de longs temps de démarrage est aujourd'hui dépassée. Depuis Java 21+, les **Virtual Threads (Project Loom)** permettent de gérer des centaines de milliers de connexions concurrentes sans bloquer de threads OS, tandis que **GraalVM Native Image** et Project CRaC réduisent la consommation mémoire et ramènent le démarrage sous la seconde. Du côté des langages dynamiques, **Ruby on Rails** contourne le verrou GVL grâce au forking multi-processus de Puma, où chaque worker dispose de son propre processus et de son propre GVL ; seuls les threads intra-worker restent soumis au GVL sur le calcul pur, jamais lors des attentes SQL ou réseau. **Django** suit une logique similaire avec Gunicorn en multi-processus pour contourner le GIL de Python, tout en intégrant le support ASGI (Uvicorn) depuis ses versions 4 et 5 pour gérer les entrées/sorties asynchrones.

Sur le terrain du non-bloquant natif, **NestJS** s'appuie sur la boucle d'événements mono-thread de Node.js, très efficace sur les échanges réseau légers mais vulnérable aux calculs CPU synchrones qui gèlent tout le serveur. Contrairement à un script Node basique, ses *Exception Filters* globaux interceptent proprement les erreurs HTTP et les promesses rejetées sans faire chuter le processus. **Phoenix** va encore plus loin avec le modèle d'acteurs de la machine virtuelle BEAM, qui isole des millions de micro-processus d'environ 2 Ko chacun. Toutefois, la gestion de structures massives en mémoire y reste coûteuse, ce qui explique pourquoi Discord a fini par migrer certains services critiques comme *Read States* vers Rust tout en conservant Elixir pour son routage temps réel. Enfin, **Gin** tire parti des goroutines de Go, ordonnancées nativement sur l'ensemble des cœurs CPU et compilées dans un binaire statique (`CGO_ENABLED=0`, `go:embed`) tenant dans une image Docker Alpine de 13 Mo.

### 2.1. Stabilité de la latence (P95 / P99)
En production, la moyenne masque les ralentissements subis par les 1 % de requêtes les plus lentes (P99). Sur ce critère, Phoenix et Go offrent les latences les plus prévisibles grâce au ramasse-miettes isolé par processus sur la BEAM et au GC concurrent sub-milliseconde en Go. À l'inverse, NestJS s'expose à des pics brutaux de P99 si un calcul synchrone bloque l'Event Loop, tandis que Django et Rails voient leur P99 se dégrader rapidement en cas de requêtes N+1 non maîtrisées. Spring Boot nécessite quant à lui un réglage adapté du GC (G1GC ou ZGC) sur les gros tas mémoire, un point nettement amélioré depuis Java 21+.

---

## 3. Conteneurisation et temps réel

### 3.1. Déploiement Cloud-native
Les époques de conception se reflètent dans l'intégration avec Docker et Kubernetes. Go (qui a servi à écrire Docker et Kubernetes) et NestJS s'adaptent naturellement aux conteneurs éphémères sans état. Django et Rails s'empaquètent sans difficulté via des images `python-slim` ou l'outil Kamal intégré à Rails 8, mais gardent une empreinte mémoire plus élevée. Phoenix présente un cas particulier : bien que `mix release` produise un conteneur propre, la BEAM de 1986 a été pensée pour des nœuds fixes et des mises à jour à chaud. Sous Kubernetes, où les adresses IP changent en permanence, le clustering exige d'ajouter `libcluster`, et le *hot code reloading* est généralement abandonné au profit du remplacement complet de conteneurs.

### 3.2. Distribution WebSockets et PubSub
Lorsqu'une application temps réel tourne sur plusieurs serveurs derrière un répartiteur de charge, une action déclenchée par Alice sur le Serveur 1 doit être transmise à Bob connecté sur le Serveur 2 :

```text
[ NestJS / Spring Boot / Rails / Gin / Django ]
Alice ──(WS)──► [Serveur 1] ──► [ Redis Pub/Sub ou Kafka ] ──► [Serveur 2] ──(WS)──► Bob

[ Phoenix (Elixir) ]
Alice ──(WS)──► [Serveur 1 (BEAM)] ◄══(Cluster natif)══► [Serveur 2 (BEAM)] ──(WS)──► Bob
```

Dans les architectures classiques (NestJS, Spring Boot, Rails, Gin et Django), les instances restent isolées les unes des autres : il faut obligatoirement déployer un broker externe comme Redis Pub/Sub (ou Django Channels couplé à Redis), RabbitMQ ou Kafka. Phoenix se distingue en intégrant `Phoenix.PubSub` directement sur le réseau distribué de la BEAM via `libcluster`, ce qui évite d'ajouter Redis tout en gardant un adaptateur Redis de secours si l'hébergeur bloque le trafic inter-conteneurs.

### 3.3. Stratégie Front-end : Rendu serveur vs API-first (SPA)
Le choix du framework back-end oriente directement l'architecture front-end. L'approche Fullstack intégrée (« HTML over the wire »), portée par Rails (Hotwire/Turbo), Phoenix (LiveView) ou Django et Gin associés à HTMX, permet d'obtenir des interfaces réactives sans écrire de JavaScript lourd ni maintenir un second dépôt. Pour une DSI, une seule équipe gère toute la chaîne et la logique métier reste centralisée. À l'opposé, l'approche découplée API-first (NestJS, Spring Boot ou Django REST Framework) s'appuie sur des contrats JSON/OpenAPI consommés par une application React/Vue ou mobile. Si cette séparation double les pipelines CI/CD et impose de gérer le CORS et la synchronisation des types, elle devient indispensable pour une exposition multi-canal (Web et mobile) ou un fonctionnement hors-ligne.

---

## 4. Persistance et intégrité des données

Chaque pile adopte une philosophie différente pour dialoguer avec la base de données et sécuriser les transactions :

1. **ActiveRecord (Rails)** privilégie la productivité CRUD avec des migrations intégrées, au prix d'un couplage fort entre les objets métier et les tables SQL.
2. **Django ORM** offre une ergonomie voisine mais déduit automatiquement les migrations depuis les modèles Python (`makemigrations`). La prévention des requêtes N+1 s'effectue explicitement via `select_related()` et `prefetch_related()`, et les transactions reposent sur `@transaction.atomic` couplé à `select_for_update()` (verrou PostgreSQL ignoré par SQLite en local).
3. **Prisma (NestJS)** s'appuie sur un schéma déclaratif (`schema.prisma`) qui génère un client TypeScript entièrement typé, permettant de détecter les incohérences dès la compilation.
4. **Ecto (Phoenix)** adopte une approche explicite sans chargement caché : la validation passe par des *Changesets* et les transactions complexes s'enchaînent dans `Ecto.Multi` avec des rollbacks métier clairs.
5. **GORM vs `sqlc` (Go / Gin)** : lors du TP *Les Bons Comptes*, GORM a permis d'aller vite sur les opérations de base, mais son usage intensif de la réflexion (`reflect`) et son SQL caché s'éloignent de la philosophie Go. En production, les équipes lui préfèrent `sqlc` (qui génère du code Go typé directement depuis le SQL) ou `pgx` avec passage explicite du contexte `*sql.Tx`.
6. **Hibernate / JPA (Spring Boot)** reste l'outil le plus riche pour l'optimisation de caches d'entreprise et les transactions déclaratives via `@Transactional`, mais demande de maîtriser la gestion des sessions, le *lazy loading* et les effets de bord des proxys AOP.

---

## 5. Sécurité native et surface d'attaque

Sur le plan de la sécurité dès le premier déploiement, l'écart est net entre les frameworks complets et les approches modulaires. Spring Security, Rails, Django et Phoenix activent par défaut l'échappement XSS dans les gabarits HTML, les requêtes SQL paramétrées, le hachage robuste des mots de passe (PBKDF2 ou bcrypt) et la protection CSRF sur les sessions par cookies (`{% csrf_token %}` en Django) — étant précisé que les APIs *stateless* par jeton JWT en en-tête `Authorization` ne sont pas exposées au CSRF. Rails ajoute en plus les *Strong Parameters* pour bloquer le *Mass Assignment* dès le contrôleur.

À l'inverse, dans les approches à assembler comme Gin ou NestJS, la surface d'attaque dépend entièrement de la rigueur de l'équipe. Sur Gin, `html/template` neutralise bien le XSS, mais le framework ne fournit ni protection CSRF ni gestion de session : il revient au développeur de configurer `SameSite=Lax`, les en-têtes de sécurité et les *Trusted Proxies*. Le même constat s'applique à NestJS, où l'oubli de `helmet`, d'une politique CORS stricte ou de `ValidationPipe` (`whitelist: true`) expose immédiatement l'application.

---

## 6. Architecture et productivité développeur

### 6.1. Injection de dépendances
L'utilité de l'injection de dépendances varie fortement selon le langage utilisé. En **Java (Spring Boot)**, elle est vitale pour découpler un code statique rigide et substituer des dépendances lors des tests. En **TypeScript (NestJS)**, le mécanisme `@Injectable` joue un rôle structurant en imposant une architecture modulaire (DDD ou hexagonale) dans un écosystème Node historiquement plus permissif. À l'opposé, **Go (Gin)** privilégie un câblage manuel explicite dans `main.go` (`NewExpenseService(repo)`), sans conteneur automatique. Enfin, **Ruby (Rails)** et **Python (Django)** s'en passent grâce au *duck typing* et au mocking dynamique à la volée (`unittest.mock.patch`), tout comme **Elixir (Phoenix)** qui, en programmation fonctionnelle pure, passe explicitement les données et modules aux fonctions.

### 6.2. Outillage d'exploitation
Sur le plan de la productivité quotidienne, Django se distingue par son back-office `/admin/` généré en quelques lignes de code, un gain de temps considérable pour le support interne. Pour les tests automatisés, Phoenix prend l'avantage avec `ExUnit` et sa *SQL Sandbox*, qui exécutent les tests de base de données en parallèle en une à deux secondes, tandis que `go test -race` détecte nativement les conflits d'accès concurrents ; à côté, `@SpringBootTest` reste plus lent à cause du rechargement complet du contexte. Pour les traitements de fond, Spring Batch domine les gros batchs industriels, tandis qu'Oban sur Phoenix tourne directement sur PostgreSQL sans nécessiter de serveur Redis (contrairement à Celery, BullMQ ou Sidekiq). Enfin, la génération de contrats OpenAPI est quasi automatique avec SpringDoc en Java, accessible via `@nestjs/swagger` ou `drf-spectacular`, et plus manuelle sur Rails, Phoenix et Gin.

---

## 7. Observabilité et exploitation SRE

### 7.1. Matrice de maturité OpenTelemetry

| Pilier / Standard SRE | Ruby on Rails (Ruby) | Django (Python) | NestJS (TypeScript) | Phoenix (Elixir) | Gin (Go) | Spring Boot (Java) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Logs structurés (JSON)** | À configurer (`lograge` ou `Semantic Logger`) | À configurer (`structlog` ou `python-json-logger`) | À configurer (intercepteurs `Pino` / `Winston`) | Natif (`Logger` Elixir + formatteurs JSON) | Minimaliste (`log/slog` standard Go 1.21+ à brancher) | Natif (Logback / Log4j2 structuré dès Spring Boot 3.4+) |
| **Métriques (Prometheus / RED)** | Externe (`prometheus_exporter` + sidecar) | Externe (`django-prometheus`) | Externe (`@willsoto/nestjs-prometheus`) | Natif (`:telemetry` BEAM + `Telemetry.Metrics`) | À câbler (`promhttp` + middlewares latence/statut) | Natif (Micrometer + `/actuator/prometheus`) |
| **Traces distribuées (OpenTelemetry)** | Instrumentation manuelle ou auto-agent Ruby | Auto-instrumentation (`opentelemetry-distro`) | SDK Node OTel (sensible au contexte async) | Support natif via pont `:telemetry` → OTel | Instrumentation manuelle (passage explicite de `context.Context`) | Référence (Agent Java zéro-code ou Micrometer Tracing) |
| **Sondes K8s (Health / Readiness)** | Route `/up` native (Rails 7.1+) | Externe (`django-health-check`) | Module dédié (`@nestjs/terminus`) | À exposer via un `Plug` dédié | À coder à la main (`/healthz`, `/readyz` SQL) | Natif (`/actuator/health/liveness` et `readiness`) |
| **Profilage à chaud (Production)** | Coûteux (`rack-mini-profiler`, `stackprof` ou APM) | Externe (`py-spy` ou APM type Sentry/Datadog) | Difficile (heap snapshots V8 lourds sur l'Event Loop) | Excellent (Phoenix LiveDashboard intégré) | Excellent (`net/http/pprof` natif à coût quasi nul) | Référence (Java Flight Recorder (JFR) + Actuator) |

### 7.2. Compromis d'exploitation
Sur le plan opérationnel, Spring Boot (via Actuator et Micrometer) et Phoenix (via `:telemetry` et LiveDashboard) suivent un modèle « out-of-the-box » qui expose dès le démarrage l'état des pools de connexions, la mémoire du runtime et les latences sans polluer le code métier ; l'agent Java OpenTelemetry permet même d'ajouter le traçage distribué sans toucher au code. En Go/Gin, la logique est inverse : le développeur doit propager explicitement `context.Context` jusqu'aux requêtes SQL et coder ses sondes `/readyz`, mais bénéficie en échange de `pprof` intégré à la bibliothèque standard à coût quasi nul. Enfin, NestJS, Django et Rails s'appuient sur des briques tierces qu'il faut standardiser dans les *blueprints* d'équipe (`Terminus`/`Pino`, `django-prometheus`/Sentry, `Lograge`), avec une vigilance particulière sur NestJS où les *heap snapshots* V8 peuvent bloquer brièvement l'Event Loop.

---

## 8. Apports et limites de l'IA générative

La pertinence des assistants IA varie fortement selon que le langage vérifie ou non les types avant l'exécution. Sur **Spring Boot, NestJS et Gin**, le typage statique assure un contrôle strict à la compilation : toute méthode inventée ou erreur de contrat est bloquée dès le build (à l'exception des pointeurs `nil` ou des redirections silencieuses en Go). À l'inverse, sur **Django, Rails et Phoenix**, l'absence de vérification statique à la compilation laisse passer les hallucinations jusqu'à l'exécution ; une faute sur un nom de champ ou l'oubli d'un `select_related()` ne se révèle qu'au *runtime*, ce qui rend une suite de tests automatisés indispensable.

### 8.1. Bilan sur « Les Bons Comptes »

| Axe d'impact | Ce que l'IAg a apporté (Gains) | Là où l'IAg nous a piégés (Limites) |
| :--- | :--- | :--- |
| **Productivité et Boilerplate** | Génération quasi instantanée des migrations Django/Rails, des DTOs NestJS, des contrôleurs REST et des gabarits `html/template` + `htmx` en Go. | Tend à produire du code inutilement verbeux ou des architectures sur-découpées sur des micro-frameworks comme Gin. |
| **Courbe d'apprentissage** | Aide précieuse pour découvrir rapidement des syntaxes idiomatiques (ex. *Changesets* et *Pattern Matching* en Elixir, compréhensions en Python). | Difficulté à déboguer quand l'équipe ne maîtrise pas les concepts sous-jacents générés (ex. goroutines/pointeurs `nil` en Go, pipeline Ecto ou requêtes N+1 cachées en Django). |
| **Versions et APIs récentes** | Très fiable sur les standards historiques stables (Java Streams, ActiveRecord de base, SQL). | Hallucinations fréquentes sur des APIs récentes : anciennes syntaxes *Spring Security 5* au lieu de 6, vieux helpers *Phoenix LiveView* dépréciés ou gems Rails obsolètes. |
| **Sécurité et Concurrence** | Génère proprement les validations de format de base (`@IsPositive`, `validates`, `ModelForm`). | Failles silencieuses critiques : oubli régulier du contrôle d'autorisation métier (`403` sur suppression d'une dépense par un autre membre) ou absence spontanée de verrou transactionnel (`select_for_update` / `$transaction`) sur la clôture simultanée. |

Dans notre pratique sur *Les Bons Comptes*, l'IA s'est révélée très efficace pour accélérer le démarrage et comprendre de nouveaux idiomes comme le *Pattern Matching*, mais dangereuse dès qu'on lui faisait confiance sur les règles d'autorisation ou la concurrence transactionnelle.

---

## 9. Écosystème et bassin d'emploi

* **Java / Spring Boot** : Standard mondial des DSI, banques et ESN, avec un vivier de recrutement et de connecteurs métiers quasi illimité.
* **Python / Django** : Communauté immense portée par la Data Science et l'IA (Instagram, Mozilla, Disqus), offrant un recrutement fluide.
* **TypeScript / NestJS** : Écosystème npm gigantesque et recrutement aisé grâce à React/Node, au prix d'un fort renouvellement des paquets.
* **Ruby on Rails** : Socle solide chez de nombreuses scale-ups françaises (Doctolib, Pennylane, PayFit, Alan) ainsi que Shopify et GitHub, avec des profils seniors plus rares et coûteux.
* **Go / Gin** : Adoption très forte sur les projets Cloud et d'infrastructure (Docker, Kubernetes, Uber, Cloudflare).
* **Elixir / Phoenix** : Écosystème de niche très qualitatif sur Hex (Discord, Remote.com, Duffel ; WhatsApp reposant sur Erlang pur), mais qui oblige souvent les entreprises à former leurs équipes en interne.

---

## 10. Retours d'expérience par technologie

### Ruby on Rails (Ruby)
Lors du TP *Splitly*, Rails s'est démarqué par sa vélocité pour mettre en place un CRUD complet grâce aux conventions, à Hotwire/Turbo et aux *Strong Parameters* qui imposent `Current.user` côté serveur. En revanche, l'atelier a mis en évidence le piège classique de l'addition en mémoire (`@expenses.sum(&:amount)` au lieu d'un `SELECT SUM` SQL), le couplage fort d'ActiveRecord à la base de données et l'absence de vérification des types à la compilation. Rails reste donc un excellent accélérateur pour valider un produit web complet en petite équipe.

### Django (Python)
L'atelier Django a montré l'intérêt d'une approche « batteries incluses » très lisible, avec une architecture MVT claire, des migrations déduites par `makemigrations` et un back-office `/admin/` opérationnel en cinq lignes. Nous avons aussi vu l'importance d'utiliser `DecimalField` pour la précision financière, de bloquer les clôtures simultanées via `@transaction.atomic` et `select_for_update()` (un verrou ignoré par SQLite en local) et de traquer les requêtes N+1 avec `select_related`. C'est un choix pragmatique idéal pour les applications de gestion sûres et les projets liés à la Data ou à l'IA.

### NestJS (TypeScript)
Sur la séance NestJS, le point fort a été la rigueur de son pipeline HTTP (`JwtAuthGuard` `401` → `ValidationPipe` `400` → erreur métier `409 Conflict`), combinée au partage de types TypeScript via Prisma, au stockage en centimes entiers et aux cookies `HttpOnly`. Il faut toutefois accepter la maintenance d'un projet front-end séparé, penser à configurer manuellement `helmet` et CORS, et veiller à ne jamais bloquer l'Event Loop. C'est aujourd'hui le standard le plus naturel pour une équipe Fullstack TypeScript orientée APIs modulaires.

### Phoenix (Elixir)
En préparant et présentant l'atelier Phoenix, nous avons pu constater la puissance des acteurs BEAM (~2 Ko par processus), la clarté du découpage entre *Contexts* métier et couche Web (`Plug` / `LiveView`), ainsi que la synchronisation temps réel par delta binaire sur WebSocket (< 10 ms) via `Phoenix.PubSub` et *Changesets* Ecto (`Ecto.Multi`). La marche d'entrée fonctionnelle reste néanmoins raide, le clustering Kubernetes demande d'intégrer `libcluster` et le bassin de recrutement demeure restreint. Phoenix s'impose dès que le temps réel massif et la résilience sont au cœur du produit.

### Gin (Go)
La séance Gin a démontré la sobriété remarquable de Go : toute l'application embarquée via `go:embed` tient dans une image Alpine de 13 Mo, avec goroutines natives, détection des data races (`go test -race`) et sondes `/healthz`, `/readyz` et `/metrics` Prometheus. En contrepartie, comme rien n'est fourni, l'équipe a dû tout assembler (`http` → `service` → `repository` → `domain`), coder la protection `SameSite=Lax` à la main et contourner plusieurs pièges silencieux (`nil`, redirections `303` vides), tout en notant que `sqlc` ou `pgx` sont préférables à GORM en production. Gin excelle pour les passerelles API et microservices légers.

### Spring Boot (Java — Référentiel socle de comparaison)
Pris comme socle de référence tout au long du module, Spring Boot confirme sa solidité industrielle : typage strict, gestion transactionnelle déclarative (`@Transactional`), Spring Security, Actuator et modernisation Cloud via Java 21+ (Virtual Threads, GraalVM). Son principal coût reste la verbosité du boilerplate (DTOs, mappers), les subtilités d'Hibernate (*lazy loading*, proxys AOP) et une empreinte mémoire élevée sans GraalVM. Il demeure la référence incontournable pour les cœurs bancaires et grands SI critiques.

---

## 11. Gouvernance et architecture d'entreprise

### 11.1. Grille de gouvernance SI

| Critère SI | Ruby on Rails (Ruby) | Django (Python) | NestJS (TypeScript) | Phoenix (Elixir) | Gin (Go) | Spring Boot (Java) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Positionnement Tech Radar** | Hold / Niche (entités autonomes) | Adopt (portails métier, Data et IA) | Adopt (standard BFF et API Web/Mobile) | Trial / Assess (temps réel critique) | Adopt (standard Cloud, Edge et Microservices) | Adopt (Socle Core principal du SI) |
| **Interopérabilité SI (Bus, Legacy)** | REST/AMQP standards ; peu de SOAP/ESB | Excellente sur REST, Python ML/Data et Celery | Bonne via REST, GraphQL, Kafka et gRPC | Excellente sur HTTP/WebSocket ; limitée sur legacy | Excellente sur gRPC, Kafka et REST haute perf | Maximale (Kafka, MQ, SOAP, mainframe) |
| **Standardisation et Blueprints** | *Convention over Configuration* | Structure `apps/` + DRF/Celery standardisés | `@Module()` imposé + Template Repo EA (Prisma, Pino, OTel) | Contexts Phoenix + règles d'équipe strictes | Template Repo EA strict (tout est à assembler) | Custom Spring Starters internes |
| **Observabilité et Run (SRE)** | Effort moyen OTel (voir Section 7) | Effort faible OTel (voir Section 7) | Effort moyen OTel (voir Section 7) | Natif via `:telemetry` (voir Section 7) | Effort manuel explicite OTel (voir Section 7) | Natif / Zéro-code OTel (voir Section 7) |
| **Risque RH (Bus Factor à 10 ans)** | Modéré à élevé (bassin senior restreint) | Très faible (vivier Python/Data massif) | Faible (très large vivier Fullstack JS/TS) | Élevé (niche nécessitant formation interne) | Modéré (vivier fort en Ops/Cloud) | Très faible (bassin mondial illimité) |

### 11.2. Urbanisation du SI
Dans une architecture SI urbanisée, chaque pile trouve sa zone de pertinence : Spring Boot sécurise les cœurs de métier critiques (transactions, batchs, legacy), tandis que Django répond vite aux besoins de portails internes et de briques Data/IA grâce à `/admin/` et au ML Python. NestJS s'impose en couche d'exposition BFF pour unifier les contrats TypeScript avec le front-end, et Gin couvre les passerelles API et services Edge sobres (13 Mo). Enfin, Ruby on Rails convient aux *spin-offs* autonomes lancés en petite équipe, et Phoenix aux briques temps réel critiques nécessitant de nombreux WebSockets persistants.

### 11.3. Stratégie de « Reboot Legacy »
Pour moderniser un vieux monolithe Java EE ou PHP selon le *Strangler Fig Pattern*, Gin et NestJS facilitent une extraction progressive morceau par morceau derrière une API Gateway grâce à leurs conteneurs légers. En termes de réversibilité, sortir d'un monolithe Rails ou Django fortement couplé à son ORM demande un refactoring conséquent, là où les *Contexts* Phoenix, l'architecture hexagonale sous NestJS et les interfaces Spring isolent mieux le domaine métier.

### 11.4. Risque éditeur (Vendor Lock-in)
Sur le plan juridique et financier, Java et Spring Boot imposent une vigilance sur les licences Oracle JDK (souvent contournées par Eclipse Temurin/OpenJDK) et sur l'évolution de la gouvernance VMware sous Broadcom. Go reste piloté par Google sous licence BSD permissive avec rétrocompatibilité garantie depuis Go 1.0, tandis que Rails, Django, NestJS et Phoenix reposent sur des licences open-source permissives (BSD, MIT, Apache 2.0) portées par des fondations indépendantes comme la *Django Software Foundation*.

### 11.5. Maintien en Condition Opérationnelle (MCO) et obsolescence
En phase de RUN, Go et Django offrent le MCO le plus prévisible : le premier grâce à sa rétrocompatibilité stricte lors des recompilations de sécurité, le second grâce à ses versions LTS publiées tous les 2 ans et supportées 3 ans. Rails, Phoenix et Spring Boot demandent un suivi plus outillé (`rails app:update` pour éviter une dette technique importante lors d'une montée de version majeure ; *OpenRewrite* pour automatiser des sauts comme le passage de `javax` à `jakarta`). Enfin, NestJS exige une discipline continue sur la chaîne de dépendances npm via des audits automatisés (Dependabot, Renovate) et un verrouillage strict (`package-lock.json`).

### 11.6. Décommissionnement et fin de vie applicative
Lorsqu'un service arrive en fin de vie, le passage en mode lecture seule (`410 Gone` sur les routes d'écriture) se pilote aisément via l'API Gateway sur les architectures *stateless* (Gin, NestJS, Spring) ou par *Contexts* sur Phoenix, alors qu'un monolithe SSR (Rails, Django) oblige souvent à intervenir dans les gabarits et formulaires. Si les états métier résident dans le code applicatif (*ActiveRecord*, *Changesets*), l'archivage légal doit passer par un export pivot auto-documenté (Parquet ou JSON/OpenAPI) plutôt que par un simple dump SQL. Enfin, l'extinction d'une pile Go/Gin ou Phoenix (Oban sur PostgreSQL) laisse peu d'infrastructure à démanteler, contrairement aux stacks Rails, Django ou NestJS qui imposent de purger conjointement Redis et leurs files *Sidekiq*, *Celery* ou *BullMQ*.

---

## 12. Conclusion : Matrice d'arbitrage DSI

Le choix d'un framework consiste à accepter le compromis le plus adapté face à la contrainte critique du projet :

| Si la contrainte n°1 du projet est... | Le choix recommandé est... | Le compromis que la DSI accepte consciemment |
| :--- | :--- | :--- |
| **La pérennité et l'intégration SI** (cœur bancaire, conformité, maintien sur 10-15 ans) | **Spring Boot (Java)** | Une verbosité initiale plus élevée et un ticket d'entrée architectural exigeant. |
| **Le Time-to-Market complet** (lancer un produit web de bout en bout avec une petite équipe) | **Ruby on Rails (Ruby)** | Un bassin de recrutement senior plus restreint et un couplage fort à l'ORM. |
| **La productivité métier + Data/IA** (back-office de gestion rapide ou exposition de modèles ML) | **Django (Python)** | Des performances CPU brutes limitées en dehors des bibliothèques natives C/Python. |
| **L'unification Fullstack et APIs** (mutualiser les compétences Front/Back en TypeScript) | **NestJS (TypeScript)** | Une vigilance constante sur les dépendances npm, la sécurité manuelle et l'Event Loop. |
| **La sobriété FinOps et Cloud-native** (passerelles à fort trafic, edge, microservices légers) | **Gin (Go)** | L'absence de cadre « batteries incluses » imposant une discipline stricte sur l'architecture. |
| **Le temps réel massif et la résilience** (WebSockets persistants, haute disponibilité sans Redis) | **Phoenix (Elixir)** | Un changement de paradigme fonctionnel et un effort de formation interne des équipes. |

**Enseignement transversal du module :**  
La confrontation pratique sur *Les Bons Comptes* confirme que les frameworks convergent techniquement : Java 21 rattrape Go et Node sur la légèreté des threads, tandis que Django et Rails intègrent l'asynchrone et le rendu réactif sans SPA. Le facteur décisif en entreprise n'est donc plus seulement la performance brute du moteur, mais l'adéquation entre le niveau d'abstraction de l'outil, la maturité de l'équipe et le coût de gouvernance sur le long terme.
