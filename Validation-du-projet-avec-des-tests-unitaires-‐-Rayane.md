# Validation du Projet : Flashcards

## 1. Lien vers les classes implémentées
### Classe `Flashcard`
[`flashcard.py`](https://github.com/rayleiighh/Python-Project-2TM1-3/blob/main/src/flashcard.py)

**Description** : Contient les méthodes suivantes :
- `afficher_question` : Retourne la question de la flashcard.
- `afficher_reponse` : Retourne la réponse de la flashcard.

### Classe `set_de_flashcard`
[`set_de_flashcard.py`](https://github.com/rayleiighh/Python-Project-2TM1-3/blob/main/src/set_de_flashcard.py)

**Description** : Contient les méthodes suivantes :
- `ajouter_flashcard` : Ajoute une flashcard au set.
- `supprimer_flashcard` : Supprime une flashcard existante.
- `modifier_flashcard` : Modifie la question et la réponse d'une flashcard.

---

## 2. Tableau des valeurs de tests identifiées

### Méthodes de `Flashcard`
| Méthode            | Cas de test         | Entrée                 | Attendu                      | Exception attendue |
|--------------------|---------------------|------------------------|------------------------------|--------------------|
| `afficher_question`| Question valide    | "Quelle est la capitale ?" | "Quelle est la capitale ?" | Aucune             |
|                    | Question vide      | ""                     | -                            | `ValueError`       |
|                    | Question None      | `None`                 | -                            | `ValueError`       |
| `afficher_reponse` | Réponse valide     | "Paris"                | "Paris"                      | Aucune             |
|                    | Réponse vide       | ""                     | -                            | `ValueError`       |
|                    | Réponse None       | `None`                 | -                            | `ValueError`       |

### Méthodes de `SetDeFlashcards`
| Méthode             | Cas de test                        | Entrée                           | Attendu                             | Exception attendue |
|---------------------|------------------------------------|----------------------------------|-------------------------------------|--------------------|
| `ajouter_flashcard` | Ajout valide                      | Flashcard(question="Q1", réponse="R1") | Flashcard ajoutée             | Aucune             |
|                     | Doublon                           | Flashcard(question="Q1", réponse="R1") | -                           | `ValueError`       |
| `supprimer_flashcard`| ID valide                        | Flashcard existante              | Flashcard supprimée                 | Aucune             |
|                     | ID inexistant                     | Flashcard inexistante            | -                                   | `ValueError`       |
| `modifier_flashcard`| Modification valide               | Nouvelle question/réponse        | Question et réponse modifiées       | Aucune             |
|                     | Modification de flashcard inexistante | Flashcard non présente         | -                                   | `ValueError`       |
|                     | Champs vides                      | "", "Nouvelle réponse"           | -                                   | `ValueError`       |

---

## 3. Lien vers les classes de tests unitaires

### Tests de la classe `Flashcard`
[`test_flashcard.py`](https://github.com/rayleiighh/Python-Project-2TM1-3/blob/main/src/test_flashcard.py)

### Tests de la classe `SetDeFlashcards`
[`test_set_de_flashcard.py`](https://github.com/rayleiighh/Python-Project-2TM1-3/blob/main/src/test_set_de_flashcards.py)

---

## 4. Bilan des tests

### Ont-ils réussi du premier coup ?
Non, certaines erreurs ont été identifiées au début :
1. **Pour Flashcard** :
   - Les tests initiaux ne prenaient pas en compte que le constructeur validait la question/réponse dès l'initialisation.
   - **Solution** : Simuler un état invalide après initialisation.

2. **Pour SetDeFlashcards** :
   - Une erreur liée à un argument manquant pour le constructeur (`nom`).
   - **Solution** : Ajuster l'initialisation dans les tests.

---

### Ont-ils aidé à identifier des failles ?
Oui, les tests ont permis d'identifier :
- Les erreurs de validation dans les méthodes `ajouter_flashcard` et `supprimer_flashcard`.
- L'importance de vérifier les cas limites comme des champs vides ou `None`.

---

## 5. Rapport de couverture de code

### Résumé de la couverture
- **Couverture globale des tests** : 96%
- Toutes les branches principales des méthodes ont été couvertes par les tests unitaires.

### Détails de la couverture

| File | statements | missing | excluded | coverage |
| --- | --- | --- | --- | --- |
| flashcard.py | 15 | 1 | 0 | 93% |
| set_de_flashcard.py | 23 | 1 | 0 | 96% |
| test_flashcard.py | 31 | 1 | 0 | 97% |
| test_set_de_flashcards.py | 38 | 1 | 0 | 97% |
| Total | 107 | 4 | 0 | 96% |

### Analyse
Les tests couvrent efficacement :
1. **Cas normaux** : Vérification du comportement attendu des méthodes.
2. **Cas limites** : Gestion des entrées invalides ou exceptions.
3. **Cas d'erreurs** : Validation des levées d'exceptions prévues.


---

## 6. Vidéo
Lien vers la vidéo expliquant les test unitaires [`Vidéo`](https://github.com/rayleiighh/Python-Project-2TM1-3/blob/main/Video%20validation%20Rayane.mkv)
