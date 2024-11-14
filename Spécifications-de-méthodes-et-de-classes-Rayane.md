Nom : Ben Lhaj Rayane
Projet : Gestion de Flashcards

# Spécifications de Méthodes
Voici les cinq spécifications de méthodes non triviales dont je m'occupe pour cette évaluation. Elles viennent des classes **SetDeFlashcards**, **Flashcard**, et **SessionDeRevision**.

## Classe Flashcard

**Méthode : afficher_question**

* _Signature_ : def afficher_question(self) -> str
* _Description_ : Retourne la question de la flashcard.
* _Exceptions_ : **ValueError**: Si la question est vide ou None.

**Méthode : afficher_reponse**

* _Signature_ : def afficher_reponse(self) -> str.
* _Description_ : Retourne la réponse de la flashcard.
* _Exceptions_ : **ValueError**: Si la réponse est vide ou None.

## Classe SetDeFlashcards

**Méthode : ajouter_flashcard**

* _Signature_ : def ajouter_flashcard(self, flashcard: Flashcard) -> None. 
* _Description_ : Ajoute une flashcard au set de flashcards en vérifiant qu’il n’y a pas de doublons.
* _Exceptions_ : **ValueError**: Si une flashcard avec la même question existe déjà dans le set.

**Méthode : supprimer_flashcard**

* _Signature_ : def supprimer_flashcard(self, flashcard_id: int) -> None.
* _Description_ : Supprime une flashcard du set en fonction de son identifiant.
* _Exceptions_ : **LookupError**: Si aucune flashcard avec l'identifiant fourni n'est trouvée.

## Classe SessionDeRevision

**Méthode : demarrer_session**

* _Signature_ : def demarrer_session(self) -> None.
* _Description_ : Démarre une session de révision en initialisant les paramètres nécessaires.
* _Exceptions_ : **RuntimeError**: Si une session est déjà en cours.

**Méthode : terminer_session**

* _Signature_ : def terminer_session(self) -> None.
* _Description_ : Termine la session de révision en enregistrant les résultats.
* _Exceptions_ : **RuntimeError**: Si aucune session n'a été démarrée.

**Méthode : afficher_statistiques**

* _Signature_: def afficher_statistiques(self) -> dict
* _Description_ : Retourne un dictionnaire contenant les statistiques de la session (cartes révisées, bonnes réponses, pourcentage de réussite, durée).
* _Exceptions_ : **RuntimeError**: Si la session n'est pas encore terminée.



# Voici le lien vers le code python contenant les spécifications : 

**Lien** : [Code python](https://github.com/rayleiighh/Python-Project-2TM1-3/blob/main/Specs_Rayane_2TM1-3.py)
