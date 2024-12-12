# Projet Flashcards - Reprise et Simplification

## Contexte

Notre groupe a décidé de repartir à zéro sur ce projet Flashcards pour les raisons suivantes :
- **Compétence graphique validée** : Lors d'une itération précédente, la compétence liée à l'interface graphique (Tkinter) a été validée par notre enseignant. Par conséquent, nous avons choisi de simplifier le projet en nous concentrant sur une interface console.
- **Optimisation des efforts** : En nous focalisant sur les fonctionnalités essentielles et en suivant strictement le diagramme UML fourni, nous souhaitons livrer une version plus robuste et conforme aux spécifications initiales.

## Nouvelle Approche

1. **Persistance des données** : Nous avons décidé de maintenir une base de données SQLite pour enregistrer les utilisateurs, sets de flashcards, et flashcards. Cela garantit la sauvegarde des données entre les sessions et facilite leur gestion.
2. **Interface console** : Toutes les interactions utilisateur passent désormais par un menu textuel ergonomique.
3. **Modularité du code** : Le projet est divisé en plusieurs classes clairement définies :
   - `Utilisateur` (gestion des utilisateurs),
   - `SetDeFlashcards` (gestion des sets et des flashcards),
   - `Flashcard` (gestion individuelle des cartes),
   - `SessionDeRevision` (révision et statistiques).

---

## Contributions de Rayane

En tant que membre actif du groupe, j'ai contribué aux fonctionnalités suivantes, en implémentant les classes associées :

### 1. **Classe Flashcard**
Gestion des cartes individuelles :
- **Méthodes implémentées** :
  - `afficher_question()` : Retourne la question de la flashcard.
  - `afficher_reponse()` : Retourne la réponse de la flashcard.
- **Exemple de code :**
  ```python
  def afficher_question(self) -> str:
      if not self.question:
          raise ValueError("La question de la flashcard est vide.")
      return self.question

### 2. Classe SetDeFlashcards
Gestion des sets regroupant plusieurs flashcards :
### Méthodes implémentées :
- `ajouter_flashcard()` : Ajoute une nouvelle flashcard au set.
- `supprimer_flashcard()` : Supprime une flashcard existante à partir de son ID.
- `modifier_flashcard()` : Met à jour la question et/ou la réponse d'une flashcard.

- **Exemple de code :**
  ```python
  def ajouter_flashcard(self, flashcard: Flashcard) -> None:
      if any(fc.question == flashcard.question for fc in self.flashcards):
          raise ValueError("Une flashcard avec cette question existe déjà dans le set.")
      self.flashcards.append(flashcard)

### 3. Classe SessionDeRevision

Gestion des sessions de révision des flashcards :

### Méthodes implémentées :
- `demarrer_session()` : Démarre une session et initialise les statistiques.
- `repondre_a_flashcard()` : Permet à l'utilisateur de répondre à une question et enregistre le résultat.
- `terminer_session()` : Termine la session et affiche les statistiques.

- **Exemple de code :**
  ```python
  def afficher_statistiques(self) -> dict:
      if self.en_cours:
          raise RuntimeError("La session est toujours en cours.")
      duree = self.fin - self.debut if self.fin and self.debut else 0
      total_questions = self.bonnes_reponses + self.mauvaises_reponses
      taux_reussite = (self.bonnes_reponses / total_questions * 100) if total_questions > 0 else 0
      return {
          "cartes_revisees": total_questions,
          "bonnes_reponses": self.bonnes_reponses,
          "pourcentage_reussite": taux_reussite,
          "duree_session": duree
      }

## Objectifs du Projet Refondu

- **Respect strict des spécifications UML.**
- **Simplification et robustesse** : Assurer un code clair et maintenable, sans dépendances inutiles.
- **Validation des compétences techniques** : L'accent est mis sur la modularité, la persistance des données, et la gestion des exceptions.



## Contributions de Mohamed Mokhtar El Mazani


