# Page Wiki - MVP : Application de Flashcards

## 1. Description du MVP
L'application de flashcards est un outil interactif développé en Python permettant aux utilisateurs de créer, organiser et réviser des flashcards. L'objectif est de faciliter l'apprentissage via des fonctionnalités telles que :
- Création de sets de flashcards avec des questions et réponses.
- Révision des flashcards avec suivi de progression.
- Gamification à travers des statistiques de réussite.

## 2. Lien vers le commit MVP
Le commit correspondant à cette version du projet est disponible ici :  
[Commit MVP](https://github.com/rayleiighh/Python-Project-2TM1-3/blob/main/mvp%20test.py)

## 3. Instructions pour exécuter le MVP

### Pré-requis
- **Python 3.7 ou plus récent** installé sur votre machine.
- Un terminal ou un IDE (comme PyCharm, VSCode ou Thonny).

### Étapes d'exécution
1. Clonez ou téléchargez le repository du projet depuis GitHub.
2. Naviguez dans le répertoire du projet en ligne de commande :
   ```bash
   cd nom_du_projet
# Mode d'emploi

### 1. Créer un set de flashcards
- Sélectionnez l'option **1** dans le menu principal.
- Donnez un nom au set, puis entrez des questions et réponses jusqu'à ce que vous tapiez `stop`.

### 2. Ajouter une question à un set existant
- Sélectionnez l'option **2**, entrez le nom du set souhaité, puis ajoutez une nouvelle question et réponse.

### 3. Réviser un set
- Sélectionnez l'option **3**, entrez le nom du set à réviser, et répondez aux questions affichées.

### 4. Afficher la progression d'un set
- Sélectionnez l'option **4** pour voir :
  - Le nombre de réponses correctes.
  - Le nombre de réponses incorrectes.
  - Le pourcentage de réussite.

### 5. Lister les sets existants
- Sélectionnez l'option **5** pour afficher tous les sets disponibles.

### 6. Quitter l'application
- Sélectionnez l'option **6** pour fermer l'application.

---

# Retour du client

### Commentaire du client
> "Le code que vous proposez est une très bonne base pour une application de flashcards, mais il manque certaines des fonctionnalités et des spécifications décrites dans le cahier des charges. Voici quelques suggestions d'améliorations pour mieux répondre aux besoins exprimés :

#### 1. Interface utilisateur ludique et intuitive
- Ajouter une interface graphique (ex. via une bibliothèque comme Tkinter ou PyQt) pour rendre l’application plus attrayante.
- Intégrer des thèmes personnalisables et un mode "nuit".

#### 2. Gamification
- Ajouter un système de badges ou de récompenses pour les progrès, comme "Maître de l’histoire" ou "Pro des mathématiques".
- Mettre en place des défis quotidiens, comme réviser un certain nombre de cartes.

#### 3. Répétition espacée (SRS)
- Remplacer le système de révision basé sur un délai fixe (1 minute ou 30 secondes) par un algorithme de répétition espacée, par exemple inspiré de SM2 (utilisé par Anki).
- Permettre à l’utilisateur de voir les cartes à réviser chaque jour en fonction de l’algorithme.

#### 4. Personnalisation des cartes
- Ajouter la possibilité d’associer des images ou des fichiers audio aux flashcards.
- Autoriser l’import/export des cartes au format CSV pour les sauvegarder ou les partager.

#### 5. Statistiques détaillées
- Créer un tableau de bord pour afficher des graphiques ou des données claires sur les progrès : taux de rétention, erreurs fréquentes, etc.
- Afficher une barre de progression visible pour chaque set.

#### 6. Mode hors ligne et stockage local
- S’assurer que toutes les données (cartes, statistiques, progression) sont enregistrées localement et accessibles sans connexion.

#### 7. Améliorations de la structure du code
- Séparer la logique de gestion des données (flashcards, sets) et l’interface utilisateur pour une meilleure modularité.
- Préparer des tests unitaires pour s’assurer que chaque fonctionnalité fonctionne comme prévu."

---

# Améliorations envisagées

### Actions prioritaires pour répondre aux retours du client :

#### 1. Interface utilisateur
- Ajouter une interface graphique avec Tkinter ou PyQt.
- Intégrer des thèmes personnalisables, y compris un mode nuit.

#### 2. Répétition espacée (SRS)
- Implémenter un algorithme inspiré de SM2 pour des révisions optimisées.
- Ajouter une fonctionnalité pour afficher les cartes à réviser chaque jour.

#### 3. Statistiques avancées
- Créer un tableau de bord affichant des graphiques sur les progrès (taux de réussite, rétention).
- Intégrer une barre de progression visible pour chaque set.

#### 4. Gamification
- Ajouter un système de badges et des défis quotidiens pour motiver l’utilisateur.

#### 5. Personnalisation et partage
- Ajouter la possibilité d’attacher des images ou des fichiers audio aux flashcards.
- Permettre l’import/export des flashcards en format CSV.

#### 6. Stockage local
- S’assurer que toutes les données (cartes, statistiques, progression) sont enregistrées localement.
