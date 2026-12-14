# Synthèse : Go & Gin (comparé à Spring Boot)

Auteur : Antonin DELOISON  
Groupe 2  

---

## 1. Qu'est-ce que Go & Gin et comment ça tourne ?

### 1.1. Go : « Less is exponentially more »
* **Créé par Google en 2009** (pour remplacer du C++ trop lent à compiler et trop complexe à maintenir en grosse équipe).
* **Un langage volontairement minimaliste** : Seulement **25 mots-clés**. Il n'y a **ni classes, ni héritage, ni exceptions (`try/catch`)**, et une seule boucle (`for`).
* **Gestion explicite des erreurs** : Toute fonction renvoie `(resultat, err)`. On ne lève pas d'exception cachée, on teste l'erreur à chaque appel (`if err != nil`).
* **Compilé en un seul binaire natif** : Pas besoin d'installer une machine virtuelle (JVM) ni un moteur (Node.js/Ruby) sur le serveur. Un seul fichier exécutable contient toute l'application (y compris les fichiers SQL de migration grâce à `go:embed`).
* **Concurrence native** : Le mot-clé `go` lance une *goroutine* (beaucoup plus légère qu'un thread système Java). L'outillage intégré (`go test -race`) permet même de détecter les accès concurrents dangereux dès les tests.

### 1.2. Gin : un micro-framework (« Vous assemblez tout »)
* **Né en 2014 contre Martini** (trop lent à cause de la réflexion et d'une injection de dépendances magique). Gin est jusqu'à 40x plus rapide grâce à `httprouter` (un routeur par **arbre radix**, où le temps de recherche dépend de la longueur de l'URL et non du nombre de routes).
* **Dans la boîte Gin** : Un routeur rapide, des middlewares en « oignon » (`c.Next()` / `c.Abort()`), le binding/validation JSON par tags sur les structs, le rendu HTML/JSON, et un logger/recovery (`gin.Default()`).
* **Pas dans la boîte** : **Aucun ORM, aucune migration, aucune authentification, aucune injection de dépendances, aucune structure de dossiers imposée**. Il faut tout choisir et câbler soi-même (dans *Les Bons Comptes* : choix de **GORM**, `html/template` + **htmx**, `bcrypt` + sessions en base, et découpage `http` $\rightarrow$ `service` $\rightarrow$ `repository` $\rightarrow$ `domain`).

---

## 2. Gin (Go) vs Spring Boot (Java) : Le match

| Critère | Gin (Go) | Spring Boot (Java) |
| :--- | :--- | :--- |
| **Philosophie** | **Micro-framework** : on assemble ses briques, contrôle total | **Batteries incluses** : tout est intégré et standardisé |
| **Langage & Typage** | Go compilé, 25 mots-clés, structs + interfaces implicites | Java compilé (JVM), POO stricte, annotations omniprésentes |
| **Injection de Dépendances** | **Absente** : câblage explicite à la main dans `main.go` | **Centrale (`@Autowired`)** : conteneur IoC automatique |
| **Image Docker finale** | **~13 Mo** (binaire statique sur Alpine, zéro runtime) | **~250 à 400 Mo** (JVM + Fat JAR) |
| **Empreinte RAM & Démarrage** | **Ultra sobre (~15 à 50 Mo)**, démarrage en quelques millisecondes | Lourde (~512 Mo à 1 Go), démarrage en plusieurs secondes |
| **Sécurité par défaut** | XSS géré (`html/template`), **pas de CSRF par défaut** (à coder) | Spring Security complet (CSRF, sessions, OAuth2 prêts) |
| **Vitesse pour un CRUD** | Plus long au départ (tout assembler soi-même) | Moyenne (beaucoup de boilerplate mais générateurs/JPA intégrés) |

---

## 3. Ce que la séance sur « Les Bons Comptes » nous a montré

### 3.1. L'avantage imbattable en infrastructure (Docker & Observabilité)
* **Image de 13 Mo** : Grâce au build multi-stage sur Alpine (`CGO_ENABLED=0`), l'image finale ne contient qu'un binaire de quelques mégaoctets (attention toutefois au piège `--platform=linux/amd64` quand on compile depuis un Mac ARM vers une VM x86).
* **Prêt pour la prod / Kubernetes** : Mise en place très propre des endpoints `/healthz` (processus vivant), `/readyz` (renvoie `503` si PostgreSQL est coupé) et `/metrics` pour Prometheus.

### 3.2. Le revers du minimalisme : « Le mur des pièges »
Quand le framework ne fait rien à votre place, il faut être très vigilant :
* **Sécurité à la main** : Gin ne fournit pas de jeton CSRF par défaut (l'équipe a dû sécuriser les cookies avec `HttpOnly` et `SameSite=Lax`, et calculer un `bcrypt` factice sur les e-mails inconnus pour garder un temps de réponse constant de ~82 ms).
* **Erreurs silencieuses** : Un champ oublié dans une struct Go vaut `nil` ou `0` sans erreur de compilation ; appeler `c.AbortWithStatus(303)` avant `c.Header("Location", ...)` envoie une redirection vide ; `len("été")` compte 5 octets au lieu de 3 caractères.

### 3.3. Calcul financier et tests sans serveur
* Stockage des montants en **centimes entiers `int64`** pour éviter les bugs de flottants (avec gestion du reste lors de la division : `1 € / 3` $\rightarrow$ `34 + 33 + 33`).
* Des fonctions métier pures (`MinimiserVirements`) testées sans base de données ni serveur HTTP avec `go test` sur **500 porte-monnaies aléatoires** pour vérifier les invariants mathématiques.

---

## 4. L'impact de l'IA générative (IAg) sur Go / Gin

* **Points forts avec l'IA** : Go ayant une syntaxe minuscule et un formatage unique imposé (`gofmt`), les LLMs produisent du code Go très propre et idiomatique. De plus, **le compilateur Go est impitoyable** : un import inutilisé ou un mauvais type bloque instantanément la compilation.
* **Le piège avec Gin** : Comme Gin n'impose ni ORM ni architecture officielle, l'IA a tendance à mélanger les approches d'un prompt à l'autre (SQL brut vs GORM, validation dans le handler vs dans le service) ou à oublier de vérifier un pointeur `nil`.

---

## 5. En résumé : quand choisir quoi ?

* **On choisit Gin (Go)** pour des **microservices, des APIs haute performance ou des services cloud très légers** où l'on veut une empreinte mémoire minuscule (image de 13 Mo, démarrage instantané) et un contrôle total sans « magie » cachée.
* **On préfère Spring Boot (ou Rails/Django)** si l'on doit livrer vite un gros **CRUD métier complet** avec sécurité CSRF, ORM, migrations et authentification prêts à l'emploi sans vouloir réinventer la plomberie.

