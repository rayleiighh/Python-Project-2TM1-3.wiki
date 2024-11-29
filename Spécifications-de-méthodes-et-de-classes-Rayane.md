# Spécifications de Méthodes

Voici les cinq spécifications de méthodes non triviales dont je m'occupe pour cette évaluation. Elles viennent des classes `SetDeFlashcards`, `Flashcard`, et `SessionDeRevision`.

---

## Classe Flashcard

### Méthode : `afficher_question`
- **Signature** : `def afficher_question(self) -> str`
- **Description** : Retourne la question de la flashcard.
- **PRE** :  
  - La flashcard a été correctement initialisée.  
  - La question n'est pas vide et n'est pas `None`.
- **POST** :  
  - Retourne une chaîne de caractères représentant la question.
- **RAISES** :  
  - `ValueError` : Si la question est vide ou `None`.

### Méthode : `afficher_reponse`
- **Signature** : `def afficher_reponse(self) -> str`
- **Description** : Retourne la réponse de la flashcard.
- **PRE** :  
  - La flashcard a été correctement initialisée.  
  - La réponse n'est pas vide et n'est pas `None`.
- **POST** :  
  - Retourne une chaîne de caractères représentant la réponse.
- **RAISES** :  
  - `ValueError` : Si la réponse est vide ou `None`.

---

## Classe SetDeFlashcards

### Méthode : `ajouter_flashcard`
- **Signature** : `def ajouter_flashcard(self, flashcard: Flashcard) -> None`
- **Description** : Ajoute une flashcard au set de flashcards en vérifiant qu’il n’y a pas de doublons.
- **PRE** :  
  - `flashcard` est une instance valide de `Flashcard`.  
  - La question de la flashcard n'existe pas déjà dans le set.
- **POST** :  
  - La flashcard est ajoutée au set.
- **RAISES** :  
  - `ValueError` : Si une flashcard avec la même question existe déjà dans le set.

### Méthode : `supprimer_flashcard`
- **Signature** : `def supprimer_flashcard(self, flashcard_id: int) -> None`
- **Description** : Supprime une flashcard du set en fonction de son identifiant.
- **PRE** :  
  - `flashcard_id` est un entier positif.  
  - Une flashcard avec cet identifiant existe dans le set.
- **POST** :  
  - La flashcard correspondant à l'identifiant est supprimée.
- **RAISES** :  
  - `LookupError` : Si aucune flashcard avec l'identifiant fourni n'est trouvée.

---

## Classe SessionDeRevision

### Méthode : `demarrer_session`
- **Signature** : `def demarrer_session(self) -> None`
- **Description** : Démarre une session de révision en initialisant les paramètres nécessaires.
- **PRE** :  
  - Aucune autre session n'est en cours.
- **POST** :  
  - Une nouvelle session de révision est initialisée.
- **RAISES** :  
  - `RuntimeError` : Si une session est déjà en cours.

### Méthode : `terminer_session`
- **Signature** : `def terminer_session(self) -> None`
- **Description** : Termine la session de révision en enregistrant les résultats.
- **PRE** :  
  - Une session de révision est en cours.
- **POST** :  
  - La session de révision est terminée et les résultats sont sauvegardés.
- **RAISES** :  
  - `RuntimeError` : Si aucune session n'a été démarrée.

### Méthode : `afficher_statistiques`
- **Signature** : `def afficher_statistiques(self) -> dict`
- **Description** : Retourne un dictionnaire contenant les statistiques de la session (cartes révisées, bonnes réponses, pourcentage de réussite, durée).
- **PRE** :  
  - La session de révision est terminée.
- **POST** :  
  - Retourne un dictionnaire contenant :  
    - Le nombre de cartes révisées.  
    - Le nombre de bonnes réponses.  
    - Le pourcentage de réussite.  
    - La durée de la session.
- **RAISES** :  
  - `RuntimeError` : Si la session n'est pas encore terminée.
