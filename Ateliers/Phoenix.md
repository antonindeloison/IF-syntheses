# Synthèse : Elixir & Phoenix (comparé à Spring Boot)

Auteur : Antonin DELOISON  
Groupe 2  

---

## 1. Qu'est-ce qu'Elixir & Phoenix et comment ça tourne ?

### 1.1. Une rupture totale : le paradigme fonctionnel sur la BEAM
* **Elixir (créé en 2012 par José Valim, ancien membre clé de Ruby on Rails)** : C'est un langage **purement fonctionnel**. Ici, il n'y a **aucune classe, aucun objet, aucune boucle `for` ou `while`**, et les données sont **strictement immuables**. On ne modifie jamais une variable en mémoire, on transforme des données d'une fonction à l'autre avec l'opérateur Pipe (`|>`).
* **La machine virtuelle BEAM (Erlang, 1986)** : Elixir est compilé en bytecode exécuté sur la BEAM, créée à l'origine par Ericsson pour les télécoms (avec 99,9999999 % de disponibilité).
  * Contrairement à Java qui alloue des threads système lourds (1 à 2 Mo par thread), la BEAM fait tourner des **micro-processus isolés de ~2 Ko**. On peut en lancer des millions sur un simple ordinateur.
  * **Zéro mémoire partagée** : Chaque micro-processus a son propre petit tas mémoire et son propre ramasse-miettes (GC). Il n'y a jamais de gel global (*Stop-The-World*) ni de verrou (*mutex*).
  * **Philosophie « Let it crash »** : On ne met pas de `try/catch` partout. Si un processus plante, il meurt proprement sans toucher aux autres, et un *Superviseur* le relance à neuf en quelques microsecondes.

### 1.2. Phoenix : le framework web temps réel sans JavaScript lourd
* **Le modèle Plug (`f(conn) = conn`)** : Une requête HTTP traverse une suite de fonctions pures (un tuyau) qui transforment une structure immuable `%Plug.Conn{}`.
* **Les Contexts (architecture propre)** : Phoenix oblige nativement à séparer la logique métier (`lib/mon_app/`) de la couche web (`lib/mon_app_web/`).
* **Phoenix LiveView & HEEx** : Au lieu de recharger toute une page HTML (comme Thymeleaf en Spring) ou de coder une lourde application React/Vue séparée, LiveView maintient une connexion WebSocket ouverte. Quand une donnée change, Phoenix calcule côté serveur le **strict différentiel binaire (quelques octets)** et l'envoie au navigateur pour mettre à jour la page en direct (< 10 ms).

---

## 2. Phoenix (Elixir) vs Spring Boot (Java) : Le match

| Critère | Phoenix (Elixir) | Spring Boot (Java) |
| :--- | :--- | :--- |
| **Paradigme** | Fonctionnel pur, immuable, *Pattern Matching* (`=`) | Orienté Objet strict, classes, état mutable |
| **Machine Virtuelle** | **BEAM** (1 scheduler par cœur CPU, micro-processus ~2 Ko) | **JVM** (threads OS ~1 à 2 Mo, JIT HotSpot) |
| **Typage** | Dynamique fort (pas de conversion implicite, `@spec` optionnel) | Statique strict et nominal (vérifié à la compilation) |
| **Injection de Dépendances** | **Absente** (fonctions pures + modules passés en paramètres) | **Vitale** (`@Autowired`, conteneur IoC obligatoire) |
| **Front-End & Temps réel** | **Fullstack réactif natif** (LiveView sur WebSocket sans JS) | Back-end API + Front React séparé (ou Thymeleaf statique) |
| **Tolérance aux pannes** | **Native** (*Let it crash* + Superviseurs BEAM) | Moyenne (gestion manuelle par `try/catch`, threads isolés) |
| **Calculs lourds CPU** | Faible (la BEAM n'est pas faite pour du calcul matriciel/vidéo) | **Excellente** (optimisation CPU brute de la JVM) |

---

## 3. Les 3 vrais défis de Phoenix à l'échelle (Conteneurisation, PubSub, Communauté)

### 3.1. Un framework pensé en 1986/2012 face au monde Docker / Kubernetes
* **Le constat historique** : La machine virtuelle BEAM (1986) a été conçue à l'époque des gros serveurs télécoms fixes (*bare-metal*), pour tourner en continu pendant des années avec des mises à jour à chaud (*hot code reloading*). Aujourd'hui, le monde tourne sur **Docker et Kubernetes** avec des conteneurs éphémères qui démarrent et meurent en permanence.
* **Est-ce facile à conteneuriser aujourd'hui ?**
  * **Pour un conteneur simple : Oui.** L'outil `mix release` génère un binaire autonome prêt pour Docker (comme dans notre TP avec Elixir 1.17 sur Alpine).
  * **Pour le clustering Kubernetes : C'est moins naturel.** La magie distribuée de la BEAM suppose que les serveurs connaissent les adresses des autres nœuds. Dans Kubernetes où les IPs des pods changent tout le temps, il faut configurer des outils supplémentaires (comme la librairie `libcluster`) pour que les conteneurs se découvrent automatiquement via le DNS de Kubernetes. De plus, le célèbre *hot code reloading* d'Erlang n'est presque plus utilisé avec Docker, car on préfère simplement redéployer un nouveau conteneur neuf (*immutable infrastructure*).

### 3.2. Le scaling des WebSockets et du PubSub en multi-serveurs
* **Le problème** : Avec LiveView, chaque utilisateur a une connexion WebSocket persistante ouverte sur **un** serveur précis. Si Alice est connectée sur le **Serveur A** et Bob sur le **Serveur B**, quand Alice ajoute une dépense sur *Les Bons Comptes*, le Serveur A doit prévenir le Serveur B pour que l'écran de Bob se mette à jour.
* **Comment connecter tout le monde ensemble ?**
  * **Dans Spring Boot ou NestJS** : Les serveurs ne savent pas se parler nativement. On est **obligé d'installer et de payer une brique externe comme Redis Pub/Sub (ou Kafka/RabbitMQ)** au milieu pour diffuser les messages d'un serveur à l'autre.
  * **Dans Phoenix** : `Phoenix.PubSub` est intégré de base. Tant que les conteneurs sont reliés en cluster BEAM (via `libcluster`), tous les serveurs s'envoient les messages directement sans aucun serveur Redis. *Bémol* : si l'hébergeur bloque les connexions directes entre conteneurs (certaines plateformes PaaS), on retombe sur la méthode classique en activant l'adaptateur `Phoenix.PubSub.Redis`.

### 3.3. La taille de la communauté : une techno de niche
* **Niche vs Globale** : Soyons réalistes, comparé aux géants mondiaux que sont **Java/Spring Boot** ou **TypeScript/Node (NestJS)**, Elixir/Phoenix reste une **technologie de niche** (même si elle est très appréciée dans le classement StackOverflow).
* **Le risque en entreprise ("être seul face à un problème")** :
  * **Moins d'aide rapide** : En cas de bug tordu ou de problème d'intégration avec une vieille API métier, on trouve beaucoup moins de solutions toutes faites sur StackOverflow ou GitHub qu'en Java.
  * **Écosystème Hex plus restreint** : Si on cherche une librairie ultra spécifique (ex. un lecteur de format comptable bancaire français ou un SDK d'un fournisseur cloud exotique), il faut parfois la coder soi-même en Elixir là où elle existe déjà sur Maven ou npm.
  * **Recrutement difficile** : En France, trouver des développeurs Elixir expérimentés est très compliqué. Une entreprise qui choisit Phoenix doit accepter de former ses développeurs en interne.
  * *Le bon côté* : La communauté est petite mais composée de développeurs souvent très expérimentés (peu de packages abandonnés ou cassés comme dans la jungle npm).

---

## 4. Ce que le TP « Les Bons Comptes » nous a montré

* **Ecto & les Changesets** : Contrairement à ActiveRecord (Rails) qui valide dans le modèle un peu magiquement, Ecto sépare les données de la validation explicite via des *Changesets* (`Expense.changeset/2`). Chaque modification passe par un pipeline clair.
* **Le Pipe `|>` et les Contexts** : Enchaîner `list_expenses_for_wallet/1 |> Pagination.paginate/3` rend le code métier ultra lisible et facile à tester avec `ExUnit` (en mode TDD avec rollback automatique de la base PostgreSQL entre chaque test).
* **L'effet LiveView** : Sans écrire de code JavaScript côté client, la suppression d'une dépense ou la pagination met à jour la page instantanément via WebSocket.

---

## 5. L'impact de l'IA générative (IAg) sur Elixir / Phoenix

* **Moins de volume d'entraînement** : Comme Elixir est un langage de niche, les LLMs ont vu beaucoup moins de code Elixir que de code Java ou TypeScript.
* **Le piège du réflexe objet** : L'IA a parfois tendance à oublier l'immuabilité d'Elixir (elle oublie de réassigner la variable retournée par une fonction) ou génère des syntaxes obsolètes des vieilles versions de Phoenix (avant les templates HEEx ou `~p`).
* **Pas de filet de compilation sur les types** : Contrairement à Java ou TypeScript, si l'IA hallucine un champ inexistant dans une Map, le compilateur ne le bloque pas toujours avant l'exécution. Les tests `ExUnit` sont donc obligatoires.

---

## 6. En résumé : quand choisir quoi ?

* **On choisit Elixir / Phoenix** pour des applications avec du **temps réel massif** (chats, tableaux de bord collaboratifs, notifications live, jeux multijoueurs) ou des API devant encaisser énormément de connexions simultanées avec très peu de serveurs (ex. Discord, WhatsApp sur Erlang), à condition d'avoir une équipe prête à monter en compétences sur un langage de niche.
* **On garde Spring Boot** pour les **systèmes d'entreprise classiques (banques, assurances)** où la priorité absolue est d'avoir une armée de développeurs faciles à recruter, des tonnes de librairies prêtes à l'emploi et de la puissance de calcul CPU brute.

