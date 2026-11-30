# Comparatif transversal : Spring Boot vs Ruby on Rails vs NestJS vs Phoenix

Auteur : Antonin DELOISON  
Groupe 2  

Ce document met en perspective les quatre technologies étudiées dans le cadre du module **Infrastructures & Frameworks (IF)** :
* **Java / Spring Boot** : Notre socle commun et base de référence d'entreprise.
* **Ruby on Rails** : Le framework Fullstack orienté productivité maximale (Séance n°1).
* **NestJS** : L'architecture Back-end modulaire en TypeScript (Séance n°2).
* **Phoenix (Elixir)** : Le framework temps réel et haute disponibilité sur la BEAM (Séance n°3).

---

## 1. Tableau comparatif synthétique

| Dimension | Ruby on Rails | NestJS | Phoenix (Elixir) | Spring Boot |
| :--- | :--- | :--- | :--- | :--- |
| **Langage sous-jacent** | **Ruby** (2004 / 1995) | **TypeScript** (2017 / Node 2009) | **Elixir** (2012 / Erlang BEAM 1986) | **Java** (2014 / JVM 1995) |
| **Paradigme & Spécificités** | Objet pur, dynamique fort, métaprogrammation, *duck typing* | Objet/Modulaire, typage statique structurel sur JS, `async/await` | **Fonctionnel pur**, immuable, *Pattern Matching*, pipe `\|>` | Objet strict, typage statique nominal fort, compilé bytecode |
| **Injection de Dépendances (DI)** | **Absente** (inutile grâce au duck typing) | **Centrale (`@Injectable`)** (cadre l'écosystème JS) | **Absente** (fonctions pures et passage explicite de modules) | **Vitale (`@Autowired`)** (fondement du framework) |
| **Avantage clé du langage** | **Concision extrême** (zéro boilerplate, code lisible) | **Unification Front + Back** (même langage TypeScript partout) | **Résilience & Concurrence** (micro-processus isolés ~2 Ko) | **Robustesse & CPU** (JVM ultra optimisée, compilateur strict) |
| **Périmètre applicatif** | **Fullstack tout-en-un** (SSR + Hotwire/ERB) | **Back-end pur (API)** (nécessite un Front React/Vue) | **Fullstack temps réel** (LiveView + HEEx ou API pure) | **Back-end pur** (API REST ; Thymeleaf peu utilisé) |
| **Modèle d'exécution** | Multi-processus (Puma) limité par le verrou GVL | **Mono-thread asynchrone** (Event Loop) | **Acteurs BEAM** (1 scheduler par cœur, zéro mémoire partagée) | **Multi-thread préemptif** (1 thread OS par requête) |
| **Accès aux données (ORM)** | **ActiveRecord** (l'objet est la table SQL) | **Prisma** (schéma déclaratif et client 100 % typé) | **Ecto** (explicite, *Changesets* de validation, pas de magie) | **Hibernate / JPA** (Data Mapper lourd, complexe à régler) |
| **Conteneurisation (Docker / K8s)** | Simple, mais images un peu lourdes et migration de gems C | **Native et très fluide** (pensé pour l'ère cloud/micro-services) | Facile en solo (`mix release`), mais clustering K8s à câbler (`libcluster`) | Simple (`Fat JAR`), mais lent à démarrer à froid sur K8s |
| **Scaling WebSocket & PubSub** | Nécessite **Redis** pour relier plusieurs serveurs (ActionCable) | Nécessite **Redis Pub/Sub** (ou Kafka) en multi-serveurs | **Natif via cluster BEAM** (`Phoenix.PubSub` sans Redis) ou adaptateur Redis | Nécessite un **Broker externe** (Redis, RabbitMQ, Kafka) |
| **Comportement au crash** | Processus Puma redémarré | **Risque élevé** : une erreur non gérée gèle/tue le fil unique | **Exemplaire (*Let it crash*)** : le micro-processus redémarre en microsecondes | **Robuste** : le thread meurt, le reste du serveur continue |
| **Empreinte Cloud & FinOps** | Moyenne (~250-400 Mo RAM) | **Légère** (~150-200 Mo RAM) | **Ultra légère** (~50-150 Mo RAM, ~2 Ko par client connecté) | Lourde (~512 Mo à 1 Go RAM par conteneur JVM) |
| **Communauté & Écosystème** | Mature, stable, taille moyenne (tendance déclinante en France) | **Énorme et très active** (écosystème JavaScript/npm géant) | **De niche** (petite mais très experte et soudée sur Hex) | **Colossale et mondiale** (le standard industriel n°1) |
| **Tâches de fond (Background Jobs)** | Sidekiq (Redis) ou Solid Queue (SQL natif Rails 8) | **BullMQ** (nécessite Redis) | **Oban** (sur PostgreSQL sans Redis) ou `Task`/`GenServer` | **Spring Batch** (roi des gros batchs de nuit), `@Async`, Kafka |
| **Vitesse & Parallélisme des tests** | Rapide (`Minitest`), mais tests BDD souvent séquentiels | Rapide avec mocks (`Jest`), plus lourd en E2E | **Ultra rapide** (`ExUnit` + SQL Sandbox en **parallèle**) | Lente (`@SpringBootTest` recharge le contexte Spring) |
| **Courbe d'apprentissage** | Rapide au début, puis piégeuse à cause de la « magie » | Douce si on connaît Angular/Spring ou TypeScript | **Raide au début** (il faut désapprendre l'objet et penser fonctionnel) | Raide au départ (annotations, Maven, Hibernate), puis standardisée |
| **Débogage & Inspection à chaud** | Logs lisibles, console interactive (`rails console`) | DevTools / Source maps, outils externes (Datadog, Sentry) | **LiveDashboard natif** & Observer (vue en direct sur chaque processus) | **IntelliJ Debugger + Spring Actuator** (référence industrielle) |
| **Contrats d'API (OpenAPI/Swagger)** | Via gems tierces (`rswag`), orienté SSR plutôt qu'API | `@nestjs/swagger` (double les décorateurs sur les DTOs) | Via libs tierces (`OpenApiSpex`), priorité au LiveView | **Automatique** (SpringDoc génère le Swagger sans effort) |
| **Secteurs d'activité types** | Startups, SaaS B2B, Marketplaces (Shopify, Doctolib) | E-commerce, Retail connecté, Médias, Fintechs (Décathlon, Intermarché) | Temps réel massif, Télécoms, Chats, Jeux (Discord, WhatsApp) | Banques, Assurances, Défense, Secteur Public (BNP, AXA, Airbus) |

---

## 2. L'évolution historique face aux paradigmes de conteneurisation (Docker / Kubernetes)

Un framework est toujours le produit de son époque. Entre la création d'Erlang en 1986, Java en 1995, Rails en 2004 et NestJS en 2017, le monde de l'infrastructure a complètement changé pour passer aux conteneurs éphémères (**Docker et Kubernetes**).

* **NestJS (né à l'ère du Cloud)** : Pensé nativement pour tourner en petits conteneurs sans état (*stateless*). Il démarre en 2 secondes, consomme peu de RAM et s'intègre sans friction dans Kubernetes.
* **Spring Boot (adapté au Cloud)** : La JVM historique était pensée pour de gros serveurs monolithiques qui ne redémarraient jamais. Même si les conteneurs fonctionnent très bien avec un *Fat JAR*, Spring reste lourd en mémoire et lent au démarrage à froid (*cold start*) quand Kubernetes veut créer des instances en urgence.
* **Ruby on Rails (historique)** : Conçu bien avant Docker. Les builds Docker peuvent être alourdis par la compilation de dépendances C natives des gems, mais des outils récents (comme Kamal intégré à Rails 8) simplifient le déploiement conteneurisé.
* **Phoenix / Elixir (le choc des générations)** :
  * La machine virtuelle **BEAM (1986)** a été conçue pour des serveurs télécoms fixes (*bare-metal*) où les nœuds se connaissent par leurs adresses IP fixes, et où l'on met à jour le code à chaud sans jamais couper la machine (*hot code reloading*).
  * Aujourd'hui avec Docker (`mix release`), empaqueter une appli Phoenix est très simple. En revanche, dans **Kubernetes**, les conteneurs ont des IPs qui changent tout le temps : il faut ajouter une librairie comme `libcluster` pour que les conteneurs se découvrent automatiquement via le DNS. De plus, le *hot code reloading* est quasiment abandonné en production : avec Docker, on préfère détruire le conteneur et en démarrer un neuf.

---

## 3. Le défi du Scaling : WebSockets et PubSub en multi-serveurs

Avec des fonctionnalités temps réel (comme les notifications ou la synchronisation live dans *Les Bons Comptes*), le client maintient une connexion **WebSocket** ouverte sur un serveur précis.

**Le problème du scaling horizontal** : Si on déploie l'application sur 3 conteneurs derrière un Load Balancer :
* Alice se connecte au **Serveur 1**.
* Bob se connecte au **Serveur 2**.
Quand Alice supprime une dépense, le Serveur 1 est au courant, mais le Serveur 2 ne le sait pas : **comment prévenir Bob ?**

```text
[ Approche classique : NestJS / Spring Boot / Rails ]
Alice ──(WebSocket)──► [Serveur 1] ──┐
                                     ├──► [ Redis Pub/Sub ] (Brique externe obligatoire)
Bob   ──(WebSocket)──► [Serveur 2] ──┘

[ Approche distribuée : Phoenix (Elixir) ]
Alice ──(WebSocket)──► [Serveur 1 (BEAM)] ◄══(Cluster natif)══► [Serveur 2 (BEAM)] ◄──(WebSocket)── Bob
```

* **En NestJS, Spring Boot et Rails** : Les instances applicatives sont aveugles et isolées les unes des autres. Il est **obligatoire d'ajouter, configurer et payer une brique tierce** au milieu (le plus souvent **Redis Pub/Sub**, ou Kafka/RabbitMQ) pour faire circuler les événements entre tous les serveurs.
* **En Phoenix (Elixir)** : `Phoenix.PubSub` est directement intégré dans la machine virtuelle BEAM. Si les conteneurs sont reliés en cluster (via `libcluster`), les nœuds BEAM communiquent directement entre eux sur le réseau pour diffuser les messages à tous les clients connectés, **sans avoir besoin de serveur Redis**. *(Si l'hébergeur bloque les échanges inter-conteneurs, Phoenix permet quand même de basculer sur Redis en changeant 2 lignes de configuration).*

---

## 4. Communauté du langage : Niche vs Globale

En cas de bug bloquant en production, de faille de sécurité ou de besoin d'intégration métier spécifique, la taille de la communauté est un critère stratégique majeur : **vaut-il mieux être entouré ou être seul ?**

* **Java / Spring Boot (Communauté Colossale & Globale)** :
  * *Avantage* : On n'est jamais seul. Sur StackOverflow ou GitHub, n'importe quel bug a déjà été rencontré et résolu il y a 5 ans. Il existe un connecteur officiel pour tout (banques, formats PDF, protocoles industriels).
* **TypeScript / NestJS (Communauté Énorme & Hyperactive)** :
  * *Avantage* : L'écosystème npm est le plus grand du monde. La documentation et les tutoriels abondent.
  * *Revers* : Beaucoup de bruit, des librairies abandonnées rapidement ou présentant des failles de sécurité.
* **Ruby on Rails (Communauté Mature mais Réduite en Europe)** :
  * *Bilan* : Des gems très solides et éprouvées depuis 20 ans, mais le renouvellement de la communauté ralentit et les profils seniors sont chers en France.
* **Elixir / Phoenix (Communauté de Niche)** :
  * *Le risque d'isolement* : Comparé à Java ou JS, la communauté est **très petite**. Si un projet nécessite un SDK propriétaire rare (ex. une vieille API administrative française ou un outil de paiement exotique), il n'existera pas sur *Hex* et l'équipe devra le développer de zéro. De même, trouver des développeurs Elixir déjà formés sur le marché du travail est difficile.
  * *La contrepartie positive* : C'est une niche d'ingénieurs très passionnés et expérimentés : le niveau moyen de qualité des librairies sur Hex est très élevé.

---

## 5. Spécificités des langages et Injection de Dépendances (DI)

L'utilité de l'injection de dépendances varie du tout au tout selon le langage :
* **Java (Spring Boot)** : **Vitale**. Le typage strict compilé rend impossible le découplage et les tests unitaires (mocks) sans un conteneur IoC (`@Autowired`).
* **TypeScript (NestJS)** : **Très utile**. Elle impose une structure rigoureuse (`@Injectable`) à un langage JavaScript historiquement désordonné.
* **Ruby (Rails)** : **Absente**. Grâce au *duck typing* et à la métaprogrammation, on peut modifier et mocker n'importe quelle méthode à la volée dans les tests sans conteneur de DI.
* **Elixir (Phoenix)** : **Absente (par conception fonctionnelle)**. Comme il n'y a ni classes ni objets, pas besoin d'injecter des instances. Les fonctions sont pures et on passe explicitement les données ou les modules en paramètres.

---

## 6. Accès aux données et persistance : Quatre approches de l'ORM

1. **ActiveRecord (Rails)** : Le plus rapide et naturel (`@wallet.expenses.sum(:amount)`). Le modèle hérite de la base, ce qui crée un couplage fort.
2. **Prisma (NestJS)** : Le meilleur compromis de sécurité moderne grâce au client 100 % typé généré depuis `schema.prisma`.
3. **Ecto (Phoenix)** : **Pas un ORM classique, mais un outil de requêtage explicite**. Pas de magie ni de chargement caché (fini le N+1 involontaire) : on passe par des *Changesets* pour valider les données explicitement avant d'écrire en SQL.
4. **Hibernate / JPA (Spring Boot)** : Le plus complexe à configurer (sessions détachées, lazy loading), mais taillé pour les optimisations poussées en entreprise.

---

## 7. L'impact de l'IA générative (IAg) sur les quatre technologies

| Technologie | Efficacité de l'IA (ChatGPT / Claude) | Garde-fou contre les hallucinations |
| :--- | :--- | :--- |
| **Spring Boot** | Génère énormément de boilerplate verbeux, mais maîtrise parfaitement les classiques Java. | **Filet absolu** : le compilateur Java refuse immédiatement tout code invalide. |
| **NestJS** | Très fort pour générer modules, DTOs et schémas Prisma en quelques secondes. | **Filet immédiat** : TypeScript souligne l'erreur dès la sauvegarde. |
| **Ruby on Rails** | Code ultra court et propre, mais mélange souvent les vieilles versions (Rails 5/6 vs 8). | **Aucun filet** : le bug n'apparaît qu'à l'exécution en test ou en prod. |
| **Phoenix / Elixir** | Moins de code d'entraînement public : l'IA oublie parfois l'immuabilité ou invente des syntaxes de vieux Phoenix. | **Filet partiel** : `mix compile` attrape les variables non utilisées ou syntaxes cassées, mais pas les types dynamiques (nécessite `ExUnit`). |

---

## 8. Exploitabilité, Expérience Développeur (DX) et Outillage avancé

Au-delà de la syntaxe du code, la vie quotidienne d'une équipe de développement et d'exploitation repose sur cinq aspects très concrets :

1. **La gestion des tâches de fond (Background Jobs & Batchs)** :
   * Toute application réelle doit traiter des tâches lourdes en arrière-plan (envoi massif d'e-mails, génération de factures PDF, calculs nocturnes).
   * **Spring Boot** reste le roi absolu pour les gros traitements industriels avec **Spring Batch**.
   * **Phoenix** brille par sa sobriété : avec **Oban** (qui tourne directement sur PostgreSQL) ou des `GenServer` natifs, on gère des files de tâches persistantes et supervisées **sans avoir besoin d'ajouter Redis**, contrairement à **NestJS (BullMQ)** ou **Rails (Sidekiq)**.

2. **La vitesse et le parallélisme de la suite de tests** :
   * **Phoenix (`ExUnit`)** possède un atout redoutable : la *SQL Sandbox* d'Ecto isole chaque test dans une transaction annulée automatiquement, ce qui permet d'exécuter **tous les tests de base de données en parallèle**. Une suite complète tourne en 1 ou 2 secondes.
   * À l'inverse, **Spring Boot (`@SpringBootTest`)** souffre souvent de temps de démarrage lourds (15 à 30 secondes) à cause du chargement du contexte d'injection.

3. **La courbe d'apprentissage et l'Onboarding** :
   * Intégrer un développeur junior sur **NestJS** ou **Rails** est rapide s'il a déjà fait du Web classique.
   * Sur **Phoenix / Elixir**, la marche d'entrée est plus haute : il faut **désapprendre la programmation orientée objet et impérative** (adieu les boucles `for`, l'héritage et les mutations en mémoire) pour adopter le *Pattern Matching* et les transformations fonctionnelles pures.

4. **L'outillage de débogage et d'inspection à chaud** :
   * **Spring Boot** (avec **IntelliJ + Spring Actuator + JProfiler**) offre l'outillage le plus complet du marché pour tracer les threads et la mémoire.
   * **Phoenix** intègre nativement **Phoenix LiveDashboard** (et l'outil Erlang Observer), permettant de visualiser en direct la RAM et la boîte aux lettres de chaque micro-processus en production sans outil payant externe.

5. **La génération de contrats d'API (OpenAPI / Swagger)** :
   * Pour des architectures API-first avec plusieurs équipes clientes (mobile, partenaires), **Spring Boot (SpringDoc)** génère la documentation OpenAPI quasi automatiquement par réflexion Java.
   * **NestJS** le fait bien avec `@nestjs/swagger`, mais au prix d'une lourdeur d'écriture (il faut souvent doubler les décorateurs de validation et de documentation sur chaque propriété des DTOs).
   * **Rails et Phoenix** sont moins outillés par défaut sur ce point car ils privilégient le rendu serveur temps réel (Hotwire / LiveView).

6. **FinOps (coût mémoire) et tolérance aux pannes en production** :
   * **Empreinte RAM** : Faire tourner des dizaines de conteneurs **Spring Boot** coûte cher en mémoire cloud (512 Mo à 1 Go/conteneur), là où **NestJS** (~150-200 Mo) et surtout **Phoenix** (~50-150 Mo avec ~2 Ko par WebSocket) réduisent drastiquement la facture d'hébergement.
   * **Résilience au crash** : Une exception non rattrapée sur **NestJS** peut faire tomber le processus Node entier pour tout le monde. À l'inverse, **Spring Boot** isole l'erreur sur un seul thread, et **Phoenix** applique le principe *« Let it crash »* : seul le micro-processus fautif meurt et est relancé à neuf en microsecondes par son superviseur sans aucun impact sur les autres utilisateurs.

---

## 9. Retours d'expérience concrets sur le cas pratique « Les Bons Comptes »

La mise en œuvre de la même application métier à travers les ateliers a mis en évidence des réflexes propres à chaque pile :

* **Ruby on Rails (TP Splitly)** :
  * *Performance SQL* : Piège classique lors du calcul du total des dépenses — faire `@expenses.sum(&:amount)` charge toutes les lignes en mémoire Ruby, là où `@wallet.expenses.sum(:amount)` délègue un unique `SELECT SUM` à PostgreSQL.
  * *Sécurité* : Exclusion du champ `creator` des *Strong Parameters* (`params.require(:expense).permit(...)`) pour imposer `Current.user` côté serveur.
* **NestJS** :
  * *Pipeline HTTP strict* : Chaîne claire `JwtAuthGuard` (`401`) $\rightarrow$ `ValidationPipe + DTO` (`400`) $\rightarrow$ `Service` (`403` si non-membre, `409 Conflict` si portefeuille déjà clôturé).
  * *Fiabilité financière & Auth* : Stockage des montants en **centimes entiers** (pour éliminer les erreurs d'arrondi des flottants) et placement du *Refresh token* dans un cookie `HttpOnly` protégé contre le XSS.
* **Phoenix (Elixir)** :
  * *Découpage pur* : Séparation stricte entre `Contexts` métier et couche Web (`Plug` / `LiveView`), avec validation explicite via les *Changesets* Ecto.
  * *Temps réel* : Synchronisation instantanée entre utilisateurs connectés via `Phoenix.PubSub` et mise à jour de l'interface par envoi du strict différentiel binaire sur WebSocket, sans écrire de JavaScript client.

---

## 10. Guide de décision final : Quel framework pour quel projet ?

* **Choisir Ruby on Rails** pour **la vitesse pure de lancement (MVP / SaaS)** par une petite équipe, sans vouloir gérer deux projets (Front + Back).
* **Choisir NestJS** pour **unifier une équipe sur TypeScript (Front React/Mobile + Back API)** dans des architectures cloud/Docker modernes.
* **Choisir Phoenix (Elixir)** pour **le temps réel massif, la tolérance aux pannes extrême et les connexions persistantes (WebSockets / LiveView)** avec un coût serveur minimal, à condition d'accepter le recrutement difficile d'une techno de niche.
* **Choisir Spring Boot** pour **les systèmes critiques d'entreprise (banque, assurance)** exigeant du gros calcul parallèle sur CPU, une pérennité à 15 ans et un vivier de développeurs illimité.

