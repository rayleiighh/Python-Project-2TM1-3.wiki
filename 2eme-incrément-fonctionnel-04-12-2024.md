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

J'ai contribué aux fonctionnalités suivantes, en implémentant les classes associées :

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
## Contributions de Mohamed Mokhtar El Mazani

J'ai contribué aux fonctionnalités suivantes en implémentant les classes associées :

### 1. Classe Utilisateur
Gestion des utilisateurs, y compris l'authentification et la gestion du profil :

#### Méthodes implémentées :
- **se_connecter(email: str, mot_de_passe: str) -> bool**  
  Authentifie l'utilisateur en vérifiant ses informations d'identification.
  
  Exemple de code :
  ```python
  def se_connecter(self, email, mot_de_passe):
      if email == self.email and mot_de_passe == self.mot_de_passe:
          self.session_active = True
          return True
      return False
  ```

- **se_deconnecter() -> bool**  
  Met fin à la session utilisateur active.

  Exemple de code :
  ```python
  def se_deconnecter(self):
      if self.session_active:
          self.session_active = False
          print("Déconnexion réussie.")
          return True
      print("Aucune session active.")
      return False
  ```

- **mettre_a_jour_profil() -> bool**  
  Permet à l'utilisateur de modifier son profil avec vérification des nouvelles informations.

  Exemple de code :
  ```python
  def mettre_a_jour_profil(self):
      if not self.session_active:
          print("Vous devez être connecté pour mettre à jour votre profil.")
          return False
      nouveau_email = input("Entrez un nouvel email : ")
      if not re.match(r"^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$", nouveau_email):
          print("Email invalide. Modification annulée.")
          return False
      self.email = nouveau_email
      print("Profil mis à jour avec succès.")
      return True
  ```

### 2. Classe Recompense
Gestion des récompenses et des critères de déblocage :

#### Méthodes implémentées :
- **verifier_condition(historique: list) -> bool**  
  Analyse si l'utilisateur répond aux critères de déblocage.

  Exemple de code :
  ```python
  def verifier_condition(self, historique):
      return self.condition_deblocage in historique
  ```

- **debloquer(historique: list) -> bool**  
  Attribue une récompense si les critères sont remplis.

  Exemple de code :
  ```python
  def debloquer(self, historique):
      if self.verifier_condition(historique):
          self.debloquee = True
          return True
      raise PermissionError("Critères non remplis pour débloquer la récompense")
  ```

### 3. Classe Notification
Gestion des notifications et de leur planification :

#### Méthodes implémentées :
- **envoyer() -> bool**  
  Envoie une notification à l'utilisateur.

  Exemple de code :
  ```python
  def envoyer(self):
      if not self.contenu:
          raise ValueError("Le contenu de la notification est vide")
      print(f"Notification envoyée à {self.utilisateur.nom}: {self.contenu}")
      return True
  ```

- **planifier(date: datetime) -> bool**  
  Définit un horaire pour l'envoi d'une notification.

  Exemple de code :
  ```python
  def planifier(self, date):
      if not isinstance(date, datetime.datetime) or date < datetime.datetime.now():
          raise ValueError("Date invalide pour la planification")
      print(f"Notification planifiée pour le {date.strftime('%Y-%m-%d %H:%M:%S')}")
      return True
  ```
## Contributions de Hippolyte

J'ai contribué aux fonctionnalités suivantes, en implémentant les classes associées :

### 1. **Classe Statistiques**
Gestion des statistiques utilisateur, avec calculs et visualisation :
- **Méthodes implémentées** :
  - `calculer_taux_retention()` : Calcule le taux de rétention basé sur les bonnes réponses et les cartes révisées.
  - `afficher_graphique()` : Génère une représentation graphique des statistiques de révision.
  
- **Exemple de code :**
  ```python
  def calculer_taux_retention(self) -> float:
      if self.cartes_revisees == 0:
          raise ZeroDivisionError("Le nombre total de cartes révisées est zéro.")
      return (self.bonnes_reponses / self.cartes_revisees) * 100
``````python
  def afficher_graphique(self) -> None:
    if self.cartes_revisees == 0:
        raise ValueError("Pas de données disponibles pour afficher le graphique.")
    bonnes_reponses_ratio = self.bonnes_reponses / self.cartes_revisees
    mauvaises_reponses_ratio = 1 - bonnes_reponses_ratio

    graphique = [
        f"Bonnes Réponses: {'#' * int(bonnes_reponses_ratio * 50)} {self.bonnes_reponses} ({bonnes_reponses_ratio:.1%})",
        f"Mauvaises Réponses: {'#' * int(mauvaises_reponses_ratio * 50)} {self.cartes_revisees - self.bonnes_reponses} ({mauvaises_reponses_ratio:.1%})"
    ]

    print("\n".join(graphique))
``````
### 2. **Classe StatistiquesManager**
Gestion et manipulation des statistiques des utilisateurs via une base de données simulée :

- **Méthodes implémentées** :
  - `get_statistiques()` : Récupère les statistiques d'un utilisateur spécifique.
  - `update_statistiques()` : Met à jour les statistiques pour un utilisateur.
  - `reset_statistiques()` : Réinitialise les statistiques d'un utilisateur spécifique.

- **Exemple de code** :
  ```python
  def get_statistiques(self, utilisateur_id: int) -> Statistiques:
      if utilisateur_id not in self._db:
          raise ValueError(f"L'utilisateur avec l'ID {utilisateur_id} n'existe pas.")
      return self._db[utilisateur_id]
`````python
def reset_statistiques(self, utilisateur_id: int) -> None:
    if utilisateur_id not in self._db:
        raise ValueError(f"L'utilisateur avec l'ID {utilisateur_id} n'existe pas.")
    try:
        self._db[utilisateur_id] = Statistiques(utilisateur_id, 0, 0)
    except Exception as e:
        raise DatabaseError("Erreur lors de la réinitialisation des données dans la base de données.") from e
`````

# Acquis d'Apprentissage Validés et Restants

## 1. Acquis Validés avec Exemples de Code
Voici les compétences validées sur base des classes de Rayane, Mohamed et Hippolyte:

### **DEV2-PY1 – Écrire un programme en Python en suivant les bonnes pratiques de programmation**

#### **PY1.2-OO : Utilisation des principes Orienté-Objet**

- **Encapsulation et structuration :**
  - Chaque classe (Flashcard, SetDeFlashcards, SessionDeRevision, Notification, Utilisateur, Recompense) est bien définie avec des responsabilités claires.
  - Exemple :
    ```python
    class Flashcard:
        def __init__(self, question, reponse):
            self.question = question
            self.reponse = reponse
    ```
- **Héritage ou relations entre classes :**
  - Bien que l'héritage ne soit pas utilisé directement, les relations entre classes (ex : Notification et Utilisateur) montrent une modélisation efficace.

#### **PY1.3-clean-code : Respect des bonnes pratiques de programmation**

- **Lisibilité et robustesse :**
  - Les exceptions et erreurs sont bien gérées avec des `try-except`.
  - Exemple (classe Notification) :
    ```python
    def envoyer(self):
        if not self.contenu:
            raise ValueError("Le contenu de la notification est vide")
    ```
- **Utilisation des conventions PEP8 :**
  - Respect de l'indentation, des noms explicites pour les variables et méthodes.

#### **PY1.6-shell : Programme Python interactif en ligne de commande**

- Les classes actuelles peuvent être intégrées dans un programme interactif via des entrées utilisateur, comme montré dans la méthode `mettre_a_jour_profil` de la classe `Utilisateur`.

---

### **DEV2-IMPLEM – Réaliser une application OO sur base d’une spécification détaillée**

#### **IMPLEM.1-OO : Respect des spécifications UML**

- Les classes implémentées (Utilisateur, Notification, Recompense, Flashcard, etc.) respectent les entités et relations du diagramme UML.
- Exemple (classe Utilisateur) :
  ```python
  class Utilisateur:
      def __init__(self, nom, email, mot_de_passe):
          self.nom = nom
          self.email = email
          self.mot_de_passe = mot_de_passe
### **IMPLEM.2-excep : Gestion des exceptions**

- Les erreurs utilisateur ou de validation sont gérées proprement.
- Exemple (classe Recompense) :
  ```python
  def debloquer(self, historique=None):
      if self.verifier_condition(historique):
          self.debloquee = True
      else:
          raise PermissionError("Critères non remplis pour débloquer la récompense")
### **DEV2-PROJET – Comprendre et participer à l’organisation d’un projet informatique**

#### **PROJ2-team : Travail d’équipe**
- Chaque membre a des classes spécifiques assignées :
  - **Rayane :** Flashcard, SetDeFlashcards, SessionDeRevision.
  - **Mohamed :** Notification, Utilisateur, Recompense.
  - **Hippolyte :** Statistiques et Statistiques manager.

#### **PROJ3-git : Utilisation d’un gestionnaire de code source**
- Utilisation de **Git** et **GitHub** pour le versionnement et la gestion collaborative du code.

## Objectifs du Projet Refondu

- **Respect strict des spécifications UML.**
- **Simplification et robustesse** : Assurer un code clair et maintenable, sans dépendances inutiles.
- **Validation des compétences techniques** : L'accent est mis sur la modularité, la persistance des données, et la gestion des exceptions.





