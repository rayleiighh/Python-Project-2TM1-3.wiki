# Projet Flashcards - Wiki du Groupe

## 1. Description Générale du Projet
L'application Flashcards est un outil de révision interactif qui permet aux utilisateurs de créer, gérer et réviser des sets de flashcards. Ce projet vise à valider plusieurs compétences techniques en Python, en développement logiciel collaboratif, et en gestion de projet.

---

## 2. Incrément 1 : Fonctionnalités Implémentées
Pour ce premier incrément, nous avons développé les fonctionnalités suivantes :

### **Gestion des Utilisateurs**
- Ajout d’un nouvel utilisateur avec un nom, un email et un mot de passe.
- Sélection d’un utilisateur actif parmi une liste existante.
- Les opérations suivantes (sets, flashcards) sont liées à l’utilisateur actif.

### **Gestion des Sets de Flashcards**
- Création d’un set de flashcards, lié à l’utilisateur actif.
- Visualisation des sets existants pour l’utilisateur sélectionné.

### **Gestion des Flashcards**
- Ajout de flashcards (question/réponse) à un set spécifique.
- Modification des flashcards existantes.
- Suppression des flashcards d’un set.

### **Révision des Flashcards**
- Révision d’un set spécifique avec enregistrement des statistiques :
  - Nombre de réponses correctes/incorrectes.
  - Mise à jour automatique du champ `dernier_revision`.

### **Statistiques**
- **Statistiques globales :**
  - Total de réponses correctes/incorrectes.
  - Taux de réussite global.
- **Statistiques par set :**
  - Nombre de réponses correctes/incorrectes.
  - Taux de réussite pour chaque set.

### **Notifications**
- Rappel des sets non révisés récemment.
- Notifications affichées via une boîte de dialogue.

### **Interface Graphique**
- Utilisation de Tkinter pour une interface utilisateur :
  - Menus avec icônes pour les actions principales.
  - Sections ergonomiques pour afficher les sets, flashcards et statistiques.
  - Boutons interactifs et listes déroulantes.

---

## 3. Compétences Visées

### **DEV2-PY1 : Écrire un programme en Python en suivant les bonnes pratiques de programmation**
- **PY1.2-OO** : Utilisation des principes orientés objet avec une architecture claire (`FlashcardApp`, `DatabaseManager`). Le fichier `flashcard_app.py` modélise clairement les différentes entités de l'application comme les utilisateurs, les sets de flashcards, et les flashcards elles-mêmes. Cette implémentation montre une bonne maîtrise des principes orientés objet, notamment :

- **Encapsulation** : L'attribut `utilisateur_actif` est protégé et utilisé à travers les méthodes associées.
- **Responsabilités claires** pour chaque méthode (ex. `ajouter_flashcard`, `gerer_flashcards`).

### Exemple de méthode :
```python
def ajouter_flashcard(self):
    if not self.utilisateur_actif:
        messagebox.showerror("Erreur", "Veuillez d'abord sélectionner un utilisateur.")
        return
```
- **PY1.3-clean-code** : Nous avons utilisé un éditeur prenant en charge un linter PEP8 pour garantir un code propre et lisible. Voici les principes suivis :
- **Respect des conventions PEP8** : indentation correcte, variables explicites (`utilisateur_actif`, `set_id`, etc.).
- **Gestion des erreurs** : Utilisation de blocs `try-except` pour des retours d'erreur clairs.
### Exemple de méthode :
```python
try:
    self.db_manager.ajouter_flashcard(question, reponse, set_id)
    messagebox.showinfo("Succès", "Flashcard ajoutée avec succès !")
except Exception as e:
    messagebox.showerror("Erreur", f"Impossible d'ajouter la flashcard : {e}")
```
- **PY1.7-GUI** : L'intégralité des fonctionnalités est accessible via une interface graphique basée sur Tkinter, dont les principales caractéristiques sont :

- **Menus ergonomiques** avec icônes grâce à `Pillow`.
- **Sections claires et interactives**: sélection d'utilisateur, gestion des sets et des flashcards.
Exemple d'utilisation de Tkinter avec icônes :
```python 
self.flashcard_menu.add_command(
    label="Créer un set de flashcards",
    image=self.icone_creer_set,
    compound=tk.LEFT,
    command=self.creer_set_flashcards
)
```

### **DEV2-PROJET : Comprendre et participer à l’organisation d’un projet informatique**
- **PROJET-2** : Chaque membre de l'équipe a contribué activement à différentes parties du projet :
- **Gestion des utilisateurs** : Hippolyte.
- **Révision et statistiques** : Rayane.
- **Interface graphique** : Mohamed.

Une rétrospective a permis d'identifier des axes d'amélioration pour les prochaines itérations, comme l'intégration de branches Git plus spécifiques.

- **PROJET-3** : Utilisation de Git pour le versionnement du code :
  - Les commits sont nommés de manière explicite.
  - Exemple de message de commits : `Added statistics display feature for users`
  - Workflow collaboratif sur un repository commun.

### **DEV2-IMPLEM : Réaliser une application OO sur base d’une spécification détaillée**
- **IMPLEM-OO-1** : Respect des spécifications UML (multi-utilisateur, gestion des sets et flashcards).
  - `utilisateur_actif` :Liaison des actions aux utilisateurs spécifiques.
  - `dernier_revision` : Gestion des dates de révision pour les notifications.
Exemple : 
```python 
self.db_manager.connection.execute("""
    UPDATE sets_de_flashcards
    SET dernier_revision = datetime('now')
    WHERE id = ?;
""", (set_id,))
```
- **IMPLEM-EXCEPTION-2** : Gestion des exceptions (erreurs SQL, vérifications des entrées utilisateur).
  - **Vérification des entrées utilisateur** (ex. `email`, `mot_de_passe`).
  - **Gestion des erreurs SQL** dans le fichier `db_manager.py`.
Exemple : 
```python
try:
    self.connection.execute("""INSERT INTO utilisateurs (...)""")
except sqlite3.IntegrityError:
    raise ValueError("Cet email existe déjà.")

```

### **DEV2-AGILE : Mettre en œuvre des pratiques Agile**
- **AGILE-2** : Les fonctionnalités sont développées selon des User Stories définies :
  - _En tant qu'utilisateur, je veux créer des flashcards pour réviser efficacement._
  - _En tant qu'utilisateur, je veux consulter mes statistiques pour suivre ma progression._
- **AGILE-3** : Ce premier incrément correspond à une version minimale fonctionnelle (MVP).

### **DEV2-INTEG : Intégrer plusieurs éléments dans une application**
- Intégration de la base de données SQLite avec l'interface Tkinter.
- Communication synchrone entre les sets, flashcards et utilisateurs.
Structure simplifiée de la table : 
```sql
CREATE TABLE flashcards (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    question TEXT NOT NULL,
    reponse TEXT NOT NULL,
    set_id INTEGER NOT NULL,
    correct_count INTEGER DEFAULT 0,
    incorrect_count INTEGER DEFAULT 0
);

```

---

## 4. Points Restants ou Améliorations Futures
- **DEV2-PY2** : Ajouter des fonctionnalités avancées de Python (générateurs, décorateurs, lambda).
- **DEV2-DEVOPS** : Intégrer un pipeline CI/CD pour automatiser les tests et le linter.
- **DEV2-PROD** : Préparer un déploiement avec un système de logs.
