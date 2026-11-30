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
│   ├── NestJS.md                                          # Synthèse de la séance n°2 (NestJS vs Spring Boot)
│   ├── Phoenix.md                                         # Synthèse de la séance n°3 (Elixir & Phoenix vs Spring Boot)
│   └── Ruby on Rails.md                                   # Synthèse de la séance n°1 (Ruby on Rails vs Spring Boot)
├── Comparaisons/
│   └── Spring Boot vs Rails vs NestJS vs Phoenix.md       # Analyse comparative transversale des 4 technologies
└── README.md                                              # Présentation du dépôt, informations et structure
```

### Détail des dossiers et fichiers

* **`Ateliers/`** : Contient l'ensemble des synthèses rédigées à l'issue de chaque séance et atelier technique (Ruby on Rails, NestJS, Phoenix, Gin, Django, etc.).
  * **[`NestJS.md`](Ateliers/NestJS.md)** : Synthèse de la séance n°2 abordant l'architecture en poupées russes (Node, Express, NestJS), le modèle mono-thread asynchrone, la comparaison avec Spring Boot et Rails, la montée en charge ("Think HUGE"), les architectures DDD / Hexagonale, la sécurité des requêtes HTTP et l'impact de l'IAg.
  * **[`Phoenix.md`](Ateliers/Phoenix.md)** : Synthèse de la séance n°3 abordant le paradigme fonctionnel d'Elixir sur la machine virtuelle BEAM, le modèle Plug, LiveView / HEEx temps réel, Ecto, le scaling des WebSockets / PubSub, l'adaptation à Docker/Kubernetes et les enjeux d'une communauté de niche.
  * **[`Ruby on Rails.md`](Ateliers/Ruby%20on%20Rails.md)** : Synthèse de la séance n°1 abordant la productivité, ActiveRecord, l'approche fullstack sans SPA (Hotwire/Turbo), les limites de typage/performance face à la JVM, l'usage de l'IA générative et le retour d'expérience du TP *Splitly*.
* **`Comparaisons/`** : Contient les analyses comparatives transversales et multidimensionnelles entre plusieurs frameworks du module.
  * **[`Spring Boot vs Rails vs NestJS vs Phoenix.md`](Comparaisons/Spring%20Boot%20vs%20Rails%20vs%20NestJS%20vs%20Phoenix.md)** : Comparatif complet à 4 colonnes croisant vélocité, conteneurisation moderne (Docker/K8s), scaling PubSub/WebSockets, taille des communautés (niche vs globale), DI, ORMs (ActiveRecord, Prisma, Ecto, Hibernate), FinOps et secteurs d'activité.
* **`README.md`** : Ce fichier de documentation générale.