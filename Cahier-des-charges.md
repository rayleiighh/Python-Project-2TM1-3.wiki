# 1. Présentation du client
M. Mémorator est un particulier souhaitant développer une application de gestion de flashcards pour améliorer l'efficacité de ses révisions personnelles. M. Mémorator utilise les flashcards pour divers sujets, allant des langues étrangères à l'histoire.

# 2. Présentation du projet
M. Mémorator souhaite une application qui permette de créer, organiser et réviser des flashcards avec des fonctionnalités avancées pour maximiser l'apprentissage. Il veut également intégrer des aspects de gamification pour rendre l'expérience plus engageante.

# 3. Objectif du client
L'objectif de M. Mémorator est de disposer d'une application complète et intuitive pour la gestion de ses flashcards, lui permettant de mieux structurer ses révisions et d'améliorer son taux de rétention des informations.

# 4. Intervenants
**Client** : Jean-Révise Mémorator.  
**Prestataire** : EPHEC-TI, représenté par Hippolyte Amory, Rayane Ben Lhaj et Mohamed El Mazani, étudiants en 2T.

# 5. Cible / Utilisateurs
Le produit est destiné à un usage personnel par M. Mémorator. Cependant, l'application pourrait éventuellement être partagée avec des amis ou d'autres utilisateurs intéressés par un outil de révision efficace.

# 6. Demandes fonctionnelles

## 6.1. Gestion des flashcards
- **Création de flashcards** : Permettre la création de flashcards avec texte, images et audio via une interface intuitive.
- **Organisation par sets** : Implémenter un système pour regrouper les cartes par thèmes, avec options de gestion.
- **Import/Export** : Ajouter l'import/export des cartes en formats texte, CSV et Excel.

## 6.2. Répétition espacée (SRS)
- **Algorithme SRS** : Intégrer un algorithme ajustant automatiquement la fréquence des révisions selon les performances.
- **Suivi des performances** : Fournir des statistiques claires sur la rétention, les cartes maîtrisées et les erreurs fréquentes.

## 6.3. Modes de révision
- **Mode standard** : Révision classique avec affichage recto/verso.
- **Mode actif** : Validation active par saisie de la réponse.
- **Mode chronométré** : Révision rapide avec limite de temps.
- **Mode "révision surprise"** : Mélange des cartes de plusieurs sets.
- **Défis quotidiens** : Fixer et suivre des objectifs de révision personnalisés.

## 6.4. Gamification
- **Badges et récompenses** : Débloquer des badges en fonction des performances.
- **Progression visible** : Afficher une barre de progression pour chaque set.

## 6.5. Statistiques d’apprentissage
- **Suivi des sessions** : Historique des sessions avec temps, nombre de cartes et pourcentage de réussite.
- **Graphiques** : Visualisation des performances dans le temps.
- **Analyse des erreurs** : Identifier les cartes oubliées pour des révisions ciblées.

## 6.6. Notifications et rappels
- **Rappels quotidiens** : Notifications pour réviser régulièrement.
- **Alerte de révision optimale** : Suggestions basées sur le SRS et les erreurs.

## 6.7. Interface utilisateur (UI)
- **Interface simple et ludique** : Ajouter des éléments interactifs et engageants.
- **Thèmes personnalisables** : Proposer plusieurs styles d’interface.
- **Affichage clair des flashcards** : Offrir plusieurs vues (tableau, liste, pleine carte).
- **Statistiques visibles** : Tableau de bord clair et accessible.
- **Animations douces** : Transitions subtiles et fluides.
- **Accessibilité** : Navigation rapide via raccourcis clavier.

# 7. Contraintes Fonctionnelles

### a. Pas d'accès à internet
L'application doit fonctionner entièrement hors ligne une fois installée. Aucune connexion internet ne doit être requise pour utiliser l'application.

### b. Application locale
Toutes les données (cartes, statistiques) doivent être stockées localement sur l'ordinateur de l'utilisateur.

### c. Conformité avec les performances de l'ordinateur
L'application doit être légère et ne pas ralentir l'ordinateur, même s'il n'est pas très puissant. Elle doit fonctionner sur des machines moyennement performantes.

# 8. Contraintes Techniques

### a. Système d'exploitation
L'application doit être compatible avec les ordinateurs sous Windows, MacOS, et si possible, Linux.

### b. Installation
L'installation doit être simple, via un exécutable pour Windows et un package pour MacOS/Linux. Aucune installation complexe ne doit être nécessaire.

### c. Mise à jour
Les mises à jour doivent pouvoir se faire via un fichier téléchargé manuellement, sans requête internet directe depuis l'application.

# 9. Enveloppe Budgétaire

### a. Budget estimé
Les deux parties se sont mises d’accord sur un budget de 3000€ HTVA, correspondant à 30 heures de travail à 100 euros par heure. Néanmoins, si le projet venait à prendre plus ou moins de temps que prévu, le budget sera adapté au nombre d’heures réellement prestées.

# 10. Échéancier

### a. Conception et modélisation
2 semaines.

### b. Développement fonctionnel
1 mois.

### c. Tests utilisateurs et ajustements
1 semaine.

### d. Derniers réglages et livraison finale
1 semaine.

---

# MVP - Application de Révision avec Flashcards

## Description Générale
Ce projet est une application de gestion de flashcards permettant aux utilisateurs de créer, gérer, et réviser des cartes éducatives. Le but est de fournir un outil simple et efficace pour apprendre de nouvelles informations via des sessions de révision interactives.

---

## Fonctionnalités Clés

### 1. Gestion des Flashcards
- **Création de Flashcards** :  
  Les utilisateurs peuvent ajouter des cartes contenant une **question** et une **réponse**.
- **Consultation des Flashcards** :  
  Les utilisateurs peuvent afficher les questions et les réponses des cartes existantes.
- **Modification des Flashcards** :  
  Les utilisateurs peuvent mettre à jour la question ou la réponse d'une carte existante.
- **Suppression des Flashcards** :  
  Les utilisateurs peuvent supprimer des cartes individuellement en fonction de leur identifiant unique.

### 2. Gestion de Sets de Flashcards
- **Ajout de Flashcards au Set** :  
  Un utilisateur peut ajouter une nouvelle flashcard à un set sans duplication (pas de questions identiques).
- **Suppression de Flashcards du Set** :  
  Permet de retirer une carte spécifique d’un set basé sur un identifiant unique.
- **Consultation des Flashcards dans un Set** :  
  Les utilisateurs peuvent afficher toutes les flashcards associées à un set.

### 3. Sessions de Révision
- **Démarrage d'une Session** :  
  Permet de lancer une session de révision à partir d'un set de flashcards.  
  - Les flashcards sont présentées une par une.
  - L’utilisateur répond aux questions et valide sa réponse.
- **Statistiques en Temps Réel** :  
  Pendant une session, des statistiques sur les bonnes réponses et les questions restantes sont mises à jour.
- **Fin de Session** :  
  À la fin, des statistiques globales sont affichées : nombre total de questions, pourcentage de réussite, durée de la session.
