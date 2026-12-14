# Synthèses du Module IF (Infrastructures & Frameworks)

Ce dépôt regroupe les rapports individuels de synthèse et les analyses critiques des technologies web étudiées dans le cadre du module **Infrastructures & Frameworks (IF)** en **Master MIAGE** à l'**Université de Lille**.

Chaque synthèse évalue une technologie selon la grille critériée du module, en la comparant à notre base de référence commune (**Java / Spring Boot**).

---

## Informations

* **Module** : Infrastructures & Frameworks (IF)
* **Formation** : Master 2 MIAGE
* **Auteur** : Antonin Deloison (`antonin.deloison.etu@univ-lille.fr`)
* **Groupe** : Groupe 2

---

## Arborescence du projet

```text
IF-syntheses/
├── Ateliers/
│   ├── Django.md                                          # Synthèse de la séance n°5 (Python & Django vs Spring Boot)
│   ├── Gin.md                                             # Synthèse de la séance n°4 (Go & Gin vs Spring Boot)
│   ├── NestJS.md                                          # Synthèse de la séance n°2 (NestJS vs Spring Boot)
│   ├── Phoenix.md                                         # Synthèse de la séance n°3 (Elixir & Phoenix vs Spring Boot)
│   └── Ruby on Rails.md                                   # Synthèse de la séance n°1 (Ruby on Rails vs Spring Boot)
├── Comparaisons/
│   └── Spring Boot vs Rails vs NestJS vs Phoenix vs Gin vs Django.md   # Analyse comparative transversale des 6 technologies
└── README.md                                                           # Présentation du dépôt, informations et structure
```

### Détail des dossiers et fichiers

* **`Ateliers/`** : Contient l'ensemble des synthèses rédigées à l'issue de chaque séance et atelier technique (Ruby on Rails, NestJS, Phoenix, Gin, Django, etc.).
  * **[`Django.md`](Ateliers/Django.md)** : Synthèse de la séance n°5 abordant l'approche « batteries incluses » de Django 5.1 (Python 3.12, `venv`), l'architecture MVT vs MVC, le back-office `/admin/` généré, la prévention des requêtes N+1 (`select_related`/`prefetch_related`), le verrouillage `select_for_update()`, les décimaux exacts et l'impact de l'IAg.
  * **[`Gin.md`](Ateliers/Gin.md)** : Synthèse de la séance n°4 abordant le minimalisme de Go (25 mots-clés, binaire natif, goroutines), le micro-framework Gin (arbre radix, middlewares en oignon), l'image Docker de 13 Mo, l'assemblage manuel (GORM, `htmx`, sécurité CSRF/bcrypt) et les pièges rencontrés.
  * **[`NestJS.md`](Ateliers/NestJS.md)** : Synthèse de la séance n°2 abordant l'architecture en poupées russes (Node, Express, NestJS), le modèle mono-thread asynchrone, la comparaison avec Spring Boot et Rails, la montée en charge ("Think HUGE"), les architectures DDD / Hexagonale, la sécurité des requêtes HTTP et l'impact de l'IAg.
  * **[`Phoenix.md`](Ateliers/Phoenix.md)** : Synthèse de la séance n°3 abordant le paradigme fonctionnel d'Elixir sur la machine virtuelle BEAM, le modèle Plug, LiveView / HEEx temps réel, Ecto, le scaling des WebSockets / PubSub, l'adaptation à Docker/Kubernetes et les enjeux d'une communauté de niche.
  * **[`Ruby on Rails.md`](Ateliers/Ruby%20on%20Rails.md)** : Synthèse de la séance n°1 abordant la productivité, ActiveRecord, l'approche fullstack sans SPA (Hotwire/Turbo), les limites de typage/performance face à la JVM, l'usage de l'IA générative et le retour d'expérience du TP *Splitly*.
* **`Comparaisons/`** : Contient les analyses comparatives transversales et multidimensionnelles entre plusieurs frameworks du module.
  * **[`Spring Boot vs Rails vs NestJS vs Phoenix vs Gin vs Django.md`](Comparaisons/Spring%20Boot%20vs%20Rails%20vs%20NestJS%20vs%20Phoenix%20vs%20Gin%20vs%20Django.md)** : Comparatif complet à 6 colonnes croisant vélocité, conteneurisation moderne (Docker/K8s, image 13 Mo), scaling PubSub/WebSockets, taille des communautés, DI, ORMs (ActiveRecord, Django ORM, Prisma, Ecto, GORM/`sqlc`, Hibernate), sécurité par défaut, gouvernance SI (TOGAF, Tech Radar, Vendor Lock-in) et retours de TP.
* **`README.md`** : Ce fichier de documentation générale.