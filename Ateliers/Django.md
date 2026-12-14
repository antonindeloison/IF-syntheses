# Synthèse : Python & Django (comparé à Spring Boot)

Auteur : Antonin DELOISON  
Groupe 2  

---

## 1. Qu'est-ce que Python & Django et comment ça tourne ?

### 1.1. Python : concision, typage dynamique et isolement (`venv`)
* **Langage interprété à typage dynamique fort** : Pas de compilation, pas de points-virgules ni d'accolades — c'est l'indentation qui structure le code. On retrouve les concepts de Java avec une syntaxe beaucoup plus compacte (ex: les compréhensions de liste `[e.amount for e in expenses if e.amount > 10]` à la place d'un `.stream().filter().map().toList()`, ou les décorateurs `@login_required` proches de `@PreAuthorize`).
* **Outillage d'isolation (`venv`, `pip`, `PyPI`)** : Comme chaque projet peut utiliser une version différente de Django, on crée un environnement virtuel isolé (`.venv`) pour éviter les conflits entre projets sur la même machine, avec les dépendances figées dans `requirements.txt`.

### 1.2. Django : « Le framework web pour les perfectionnistes soumis à des délais serrés »
* **Origine (2003, salle de rédaction)** : Né au journal *Lawrence Journal-World* pour publier très vite des applications fiables. Propulse aujourd'hui de grands services grand public (**Instagram, Mozilla, Disqus**).
* **Approche « batteries incluses » (tout compris dès l'installation)** : Contrairement à Gin ou NestJS où l'on assemble ses briques, Django fournit tout d'origine :
  * Comptes utilisateurs, sessions et droits d'accès.
  * ORM intégré + générateur automatique de migrations (`makemigrations` / `migrate` à partir des modèles Python, sans outil tiers comme Flyway).
  * **Back-office Admin généré en 5 lignes** (`@admin.register(Expense)`) : interface complète pour consulter, filtrer et corriger les données en interne sans coder d'écran.
  * Validation de formulaires (`ModelForm`) et moteur de gabarits HTML côté serveur.
* **Piège de vocabulaire : MVT vs MVC** :
  * En **Spring / Rails (MVC)** : *Model* = données, *View* = affichage HTML, *Controller* = logique métier.
  * En **Django (MVT)** : **Model** = tables/requêtes, **Template** = gabarit HTML, **View** = la logique et la décision (l'équivalent du Contrôleur !).

---

## 2. Django (Python) vs Spring Boot (Java) : Le match

| Critère | Django (Python) | Spring Boot (Java) |
| :--- | :--- | :--- |
| **Philosophie** | **Tout compris (« batteries incluses »)** : on livre vite | **Modulaire d'entreprise** : on assemble et configure ses briques |
| **Langage & Typage** | Python interprété, typage dynamique (vérifié au runtime) | Java compilé (JVM / GraalVM), typage statique strict |
| **Accès aux données & Migrations** | **Django ORM** + `makemigrations`/`migrate` déduits des modèles | **Hibernate / JPA** + Flyway/Liquibase à brancher |
| **Back-office d'administration** | **Généré automatiquement** (`/admin/` prêt en 5 lignes) | **À coder soi-même** de zéro |
| **Sécurité par défaut** | **Élevée dès l'installation** (CSRF `{% csrf_token %}`, XSS, SQLi, PBKDF2) | **Élevée mais verbeuse** (configuration Spring Security) |
| **Calcul brut & Concurrence** | Modeste (Python interprété, GIL ; temps réel via *Channels + Redis*) | **Très élevée** (JVM JIT, Virtual Threads Java 21+ / Loom) |
| **Écosystème spécifique** | **Roi de la Data Science et de l'IA** (connexion directe au ML Python) | **Roi des SI d'entreprise**, banques et batchs industriels |

---

## 3. Ce que la séance sur « Les Bons Comptes » nous a montré

### 3.1. Performance et pièges de l'ORM (N+1, SQL et Décimaux)
* **Le piège des requêtes N+1** : Faire une boucle `for e in Expense.objects.all()` et lire `e.payer.username` déclenche **101 requêtes SQL** pour 100 dépenses. Django corrige cela proprement avec :
  * `select_related("payer")` (jointure SQL en 1 requête pour les liens directs),
  * `prefetch_related("expenses")` (2 requêtes groupées pour les listes liées),
  * `aggregate(total=Sum("amount"))` pour déléguer les totaux au moteur SQL plutôt que d'additionner en boucle Python.
* **Intégrité financière** : Proscrire les flottants (`0.1 + 0.2 = 0.30000000000000004`). Utiliser `DecimalField(max_digits=10, decimal_places=2)` (avec `Decimal("0.1")`) ou des centimes entiers.
* **Concurrence (`select_for_update()`)** : Combiner `@transaction.atomic` et `.select_for_update()` pose un verrou exclusif en base pour empêcher deux utilisateurs (Alice et Bob) de clôturer le même porte-monnaie en même temps. *(Attention : ce verrou fonctionne sur PostgreSQL mais est ignoré par SQLite en local !)*

### 3.2. Sécurité et Observabilité natives
* Protections actives par défaut sans configuration lourde : jeton CSRF dans les formulaires, échappement XSS automatique dans les templates HTML (`{{ title }}`), requêtes ORM paramétrées anti-injection SQL, et hachage PBKDF2.
* Supervision simple : logs structurés natifs, endpoint `/health` léger et intégration directe avec **Sentry** pour capturer les exceptions avec leur contexte.

### 3.3. Les exercices du TP (guidés par les tests)
* **Exercice 1** : Création du modèle `Expense`, génération/application des migrations et personnalisation du back-office `/admin/`.
* **Exercice 2** : Cycle complet MVT avec `ModelForm`, vue GET/POST, route `urls.py` et gabarit HTML sécurisé par `{% csrf_token %}`.
* **Exercice 3** : Contrôle strict des droits de suppression côté serveur (`403` si non autorisé, `405` sur GET, blocage si pot déjà clos).

---

## 4. L'impact de l'IA générative (IAg) sur Python / Django

* **Où l'IA est très forte** : Grâce au cadre très prévisible de Django et à l'énorme volume de code Python public, les LLMs génèrent en quelques secondes des modèles, formulaires, vues d'admin et tests unitaires propres, tout en diagnostiquant très bien les erreurs Python ou conflits de migrations.
* **Les points de vigilance obligatoires à relire** :
  * L'IA oublie souvent d'ajouter `select_related()` / `prefetch_related()`, générant des boucles N+1 cachées.
  * Elle ajoute rarement `@transaction.atomic` et `select_for_update()` spontanément sur les actions critiques.
  * En l'absence de compilation stricte des types, une option inventée ou un contrôle de permission manquant (`403`) passe inaperçu sans suite de tests complète.

---

## 5. En résumé : quand choisir quoi ?

* **On choisit Django (Python)** pour **livrer très vite une application de gestion complète, sûre et structurée** (comptes, formulaires, back-office admin inclus) ou pour **connecter directement un produit web à l'écosystème Python (Data / IA)**, et exposer si besoin une API JSON avec *Django REST Framework*.
* **On regarde ailleurs (Spring Boot, Go, Phoenix)** si l'application exige du **temps réel massif natif** (Django nécessite d'ajouter *Channels + Redis* là où Phoenix l'a de base), des **calculs CPU intensifs**, ou une **très grande équipe** où le typage statique compilé sécurise mieux les refactorings.

