Nom : Ben Lhaj Rayane
Projet : Gestion de Flashcards

# 1. Spécifications de Méthodes
Voici les cinq spécifications de méthodes non triviales sélectionnées pour cette évaluation. Elles sont issues des classes SetDeFlashcards, Flashcard, et SessionDeRevision, conformément aux fonctionnalités décrites dans le cahier des charges.

## Classe Flashcard

Méthode : afficher_question

Signature : def afficher_question(self) -> str
Description : Retourne la question de la flashcard.
Exceptions :
ValueError : Si la question est vide ou None.
Méthode : afficher_reponse

Signature : def afficher_reponse(self) -> str
Description : Retourne la réponse de la flashcard.
Exceptions :
ValueError : Si la réponse est vide ou None.

## Classe SetDeFlashcards

Méthode : ajouter_flashcard

Signature : def ajouter_flashcard(self, flashcard: Flashcard) -> None
Description : Ajoute une flashcard au set de flashcards en vérifiant qu’il n’y a pas de doublons.
Exceptions :
ValueError : Si une flashcard avec la même question existe déjà dans le set.
Méthode : supprimer_flashcard

Signature : def supprimer_flashcard(self, flashcard_id: int) -> None
Description : Supprime une flashcard du set en fonction de son identifiant.
Exceptions :
LookupError : Si aucune flashcard avec l'identifiant fourni n'est trouvée.

## Classe SessionDeRevision

Méthode : demarrer_session

Signature : def demarrer_session(self) -> None
Description : Démarre une session de révision en initialisant les paramètres nécessaires.
Exceptions :
RuntimeError : Si une session est déjà en cours.
Méthode : terminer_session

Signature : def terminer_session(self) -> None
Description : Termine la session de révision en enregistrant les résultats.
Exceptions :
RuntimeError : Si aucune session n'a été démarrée.
Méthode : afficher_statistiques

Signature : def afficher_statistiques(self) -> dict
Description : Retourne un dictionnaire contenant les statistiques de la session (cartes révisées, bonnes réponses, pourcentage de réussite, durée).
Exceptions :
RuntimeError : Si la session n'est pas encore terminée.
