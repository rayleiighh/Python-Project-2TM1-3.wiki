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
- **PY1.2-OO** : Utilisation des principes orientés objet avec une architecture claire (`FlashcardApp`, `DatabaseManager`).
- **PY1.3-clean-code** : Code respectant PEP8, bien structuré, avec une gestion robuste des erreurs.
- **PY1.7-GUI** : Interface graphique fonctionnelle et ergonomique.

### **DEV2-PROJET : Comprendre et participer à l’organisation d’un projet informatique**
- **PROJET-3** : Utilisation de Git pour le versionnement du code :
  - Les commits sont nommés de manière explicite.
  - Workflow collaboratif sur un repository commun.

### **DEV2-IMPLEM : Réaliser une application OO sur base d’une spécification détaillée**
- **APP-OO-1** : Respect des spécifications UML (multi-utilisateur, gestion des sets et flashcards).
- **APP-OO-2** : Gestion des exceptions (erreurs SQL, vérifications des entrées utilisateur).

### **DEV2-AGILE : Mettre en œuvre des pratiques Agile**
- **AGILE-2** : Les fonctionnalités sont développées selon des User Stories définies :
  - _En tant qu'utilisateur, je veux créer des flashcards pour réviser efficacement._
  - _En tant qu'utilisateur, je veux consulter mes statistiques pour suivre ma progression._
- **AGILE-3** : Ce premier incrément correspond à une version minimale fonctionnelle (MVP).

### **DEV2-INTEG : Intégrer plusieurs éléments dans une application**
- Intégration de la base de données SQLite avec l'interface Tkinter.
- Communication synchrone entre les sets, flashcards et utilisateurs.

---

## 4. Points Restants ou Améliorations Futures
- **DEV2-PY2** : Ajouter des fonctionnalités avancées de Python (générateurs, décorateurs, lambda).
- **DEV2-DEVOPS** : Intégrer un pipeline CI/CD pour automatiser les tests et le linter.
- **DEV2-PROD** : Préparer un déploiement avec un système de logs.
