
## 1. Présentation du client
M. Mémorator est un particulier souhaitant développer une application de gestion de flashcards pour améliorer l'efficacité de ses révisions personnelles. M. Mémorator utilise les flashcards pour divers sujets, allant des langues étrangères à l'histoire.

## 2. Présentation du projet
M. Mémorator souhaite une application qui permette de créer, organiser et réviser des flashcards avec des fonctionnalités avancées pour maximiser l'apprentissage. Il veut également intégrer des aspects de gamification pour rendre l'expérience plus engageante.

## 3. Objectif du client
L'objectif de M. Mémorator est de disposer d'une application complète et intuitive pour la gestion de ses flashcards, lui permettant de mieux structurer ses révisions et d'améliorer son taux de rétention des informations.

## 4. Intervenants
Client : Jean-Révise Mémorator.
Prestataire : EPHEC-TI, représenté par Hippolyte Amory, Rayane Ben Lhaj et Mohamed El Mazani, étudiants en 2T.

## 5. Cible / Utilisateurs
Le produit est destiné à un usage personnel par M. Mémorator. Cependant, l'application pourrait éventuellement être partagée avec des amis ou d'autres utilisateurs intéressés par un outil de révision efficace.

## 6. Demandes fonctionnelles
### 6.1 Gestion des flashcards
_a. Création de flashcards :_

L'utilisateur doit pouvoir créer des flashcards avec du texte, des images et des fichiers audio.
Interface intuitive pour faciliter la création de cartes.

_b. Organisation par sets :_

Les cartes doivent pouvoir être regroupées par thèmes, sujets ou catégories.
Interface de gestion des sets (création, modification, suppression).

_c. Import/Export :_

L'application doit permettre l'import et l'export des cartes en formats texte, CSV et Excel.

### 6.2 Répétition espacée (SRS)
_a. Algorithme de répétition espacée :_

L'application doit intégrer un algorithme de répétition espacée qui ajuste automatiquement la fréquence des révisions en fonction des performances de l'utilisateur.

_b. Suivi des performances :_

Affichage de statistiques sur le taux de rétention, les cartes maîtrisées et les erreurs fréquentes.

### 6.3 Modes de révision

_a. Mode standard :_

Révision classique avec recto/verso.

_b. Mode actif :_

L'utilisateur doit écrire ou taper la réponse pour une validation active.

_c. Mode chronométré :_

Révision d'un maximum de cartes dans un temps imparti.


_d. Mode "révision surprise" :_

Mélanger les cartes de différents sets pour une révision variée.

_e. Défis quotidiens :_

Fixer des objectifs quotidiens, comme réviser 50 cartes par jour.

### 6.4 Gamification
_a. Badges et récompenses :_

Déblocage de badges ou de récompenses en fonction des performances.

_b. Progression visible :_

Affichage d'une barre de progression pour chaque set de flashcards.

### 6.5 Statistiques d'apprentissage
_a. Suivi des sessions :_

Temps passé, nombre de cartes révisées, pourcentage de bonnes réponses.

_b. Graphiques :_

Visualisation graphique des performances au fil du temps.

_c. Analyse des erreurs :_

Mise en évidence des cartes souvent oubliées pour des révisions plus efficaces.

### 6.6 Notifications et rappels
_a. Rappels quotidiens :_

Notifications pour rappeler à l'utilisateur de réviser ses cartes.

_b. Alerte de révision optimale :_

Suggestions de révisions basées sur le SRS et les cartes oubliées.

### 6.7 Interface utilisateur (UI)
_a. Interface simple et ludique :_

Éléments interactifs comme des badges, des icônes amusantes, et une barre de progression visible.


_b. Thèmes personnalisables :_

Choix entre plusieurs thèmes pour rendre l’interface plus engageante.

_c. Affichage clair des flashcards :_

Vue simple des flashcards avec options d’affichage par tableau, liste ou aperçu en pleine carte.

_d. Statistiques visibles :_

Tableau de bord clair pour visualiser les progrès.

_e. Animations douces :_

Transitions subtiles entre les cartes et lors du déblocage de badges.

_f. Accessibilité :_

Utilisation de raccourcis clavier pour faciliter la navigation rapide entre les cartes.

## 7. Contraintes Fonctionnelles
_a. Pas d'accès à internet :_

L'application doit fonctionner entièrement hors ligne une fois installée. Aucune connexion internet ne doit être requise pour utiliser l'application.

_b. Application locale :_

Toutes les données (cartes, statistiques) doivent être stockées localement sur l'ordinateur de l'utilisateur.

_c. Conformité avec les performances de l'ordinateur :_

L'application doit être légère et ne pas ralentir l'ordinateur, même s'il n'est pas très puissant. Elle doit fonctionner sur des machines moyennement performantes.





## 8. Contraintes Techniques
_a. Système d'exploitation :_

L'application doit être compatible avec les ordinateurs sous Windows, MacOS, et si possible, Linux.

_b. Installation :_

L'installation doit être simple, via un exécutable pour Windows et un package pour MacOS/Linux. Aucune installation complexe ne doit être nécessaire.

_c. Mise à jour :_

Les mises à jour doivent pouvoir se faire via un fichier téléchargé manuellement, sans requête internet directe depuis l'application.

## 9. Enveloppe Budgétaire
_a. Budget estimé : _

Les 2 partis se sont mis d’accord sur un budget de 3000€ HTVA, correspondant à 30 heures de travail à 100 euros par heure. Néanmoins, si le projet venait à prendre plus ou moins de temps que prévu, le budget sera adapté au nombre d’heures réellement prestées. 

## 10. Échéancier
_a. Conception et modélisation :_ 2 semaines. 

_b. Développement fonctionnel :_ 1 mois. 

_c. Tests utilisateurs et ajustements :_ 1 semaine. 

_d. Derniers réglages et livraison finale :_ 1 semaine.




## 11. Minimum Viable Product (MVP)

_a. Fonctionnement hors ligne : _

L'application doit pouvoir s'installer et fonctionner sur un ordinateur sans nécessiter de connexion internet.

_b. Création et gestion de flashcards : _

L'utilisateur doit pouvoir créer des flashcards avec du texte, les organiser en sets (thèmes ou catégories) et naviguer facilement dans ces sets. Aucune fonctionnalité avancée d’import/export n’est requise à ce stade.

_c. Répétition espacée : _

Un algorithme de répétition espacée simple, ajusté en fonction des performances de l’utilisateur, doit être implémenté pour améliorer la mémorisation. Les cartes doivent réapparaître en fonction de l'évaluation des connaissances de l'utilisateur.

_d. Interface intuitive : _

L’interface doit être simple, fluide et agréable à utiliser, avec des éléments de base pour la navigation entre les sets de flashcards. Elle doit inclure une option de personnalisation minimale (choix d’un thème clair ou sombre).

_e. Suivi de progression : _

L’application doit permettre à l’utilisateur de voir ses progrès au fil du temps via des statistiques de base (par exemple, nombre de cartes maîtrisées, pourcentage de bonnes réponses). Ces statistiques doivent être présentées de manière motivante pour inciter l'utilisateur à poursuivre sa révision.







Conversation avec M. Mémorator: https://chatgpt.com/share/67112d86-8be8-800e-8a73-46588ce256a6































