
# Rapport sur les tests unitaires des méthodes Utilisateur, Recompense et Notifications

## Liens

- **Classe `Utilisateur`** : [Lien vers la classe Utilisateur](https://github.com/rayleiighh/Python-Project-2TM1-3/blob/main/src/utilisateur.py)
- **Classe `Recompense`** : [Lien vers la classe Recompense](https://github.com/rayleiighh/Python-Project-2TM1-3/blob/main/src/recompense.py)
- **Classe `Notification`** : [Lien vers la classe Notification](https://github.com/rayleiighh/Python-Project-2TM1-3/blob/main/src/notification.py)
- **Classes de tests unitaires** : [test-utlisateur](https://github.com/rayleiighh/Python-Project-2TM1-3/blob/main/src/test_utilisateur.py)
[test-recompense](https://github.com/rayleiighh/Python-Project-2TM1-3/blob/main/src/test_recompense.py)
[test-notification](https://github.com/rayleiighh/Python-Project-2TM1-3/blob/main/src/test_notification.py)
---

## Tableau des valeurs de tests identifiées

| Classe        | Méthode                    | Type de test               | Cas testé                                             | Valeur(s) de test                                   |
|---------------|----------------------------|----------------------------|-------------------------------------------------------|----------------------------------------------------|
| `Utilisateur` | `__init__`                | Cas normal                | E-mail et mot de passe valides                      | "test@example.com", "password123"                |
|               |                            | Cas d'erreur              | E-mail invalide                                      | "invalidemail", "password123"                   |
|               |                            | Cas limite                | Mot de passe trop court                              | "test@example.com", "short"                      |
|               | `se_connecter`            | Cas normal                | Identifiants valides                                 | "test@example.com", "password123"                |
|               |                            | Cas d'erreur              | Identifiants invalides                               | "wrong@example.com", "password123"               |
|               | `se_deconnecter`          | Cas normal                | Utilisateur connecté                                |                                                   |
|               |                            | Cas d'erreur              | Utilisateur déjà déconnecté                          |                                                   |
| `Recompense`  | `verifier_condition`       | Cas normal                | Condition présente dans l'historique                | ["condition"]                                    |
|               |                            | Cas limite                | Condition absente de l'historique                   | []                                                |
|               | `debloquer`               | Cas normal                | Condition remplie                                   | ["condition"]                                    |
|               |                            | Cas d'erreur              | Condition non remplie                               | []                                                |
| `Notification`| `envoyer`                 | Cas normal                | Contenu de notification valide                      | "Ceci est un test"                                |
|               |                            | Cas d'erreur              | Contenu vide                                        | ""                                               |
|               | `planifier`               | Cas normal                | Date future valide                                  | datetime.now() + timedelta(days=1)               |
|               |                            | Cas d'erreur              | Date passée                                         | datetime.now() - timedelta(days=1)               |

---

## Bilan des tests

**Résultats des tests :**
- Tous les tests unitaires ont été écrits et exécutés avec succès.
- Aucun test n'a échoué lors de la première exécution.

**Identification des failles :**
- Les tests ont permis de vérifier la robustesse des validations (e.g., format des e-mails et longueur des mots de passe).
- Aucun bug majeur n'a été identifié dans l'implémentation existante.

**Code Coverage :**
- Couverture globale : **83%**
- Détail :
  - `notification.py` : 95%
  - `recompense.py` : 95%
  - `utilisateur.py` : 58%

Les méthodes non couvertes dans `utilisateur.py` concernent principalement la méthode `mettre_a_jour_profil`, qui pourrait bénéficier de tests supplémentaires pour couvrir tous les scénarios possibles (e.g., modifications partielles ou invalides).

---

## Vidéo de démonstration (Facultatif)
Incluez une vidéo de démo montrant :
- L'exécution des tests unitaires.
- Le calcul de la couverture de code.
- Une analyse rapide des résultats de couverture dans le rapport HTML interactif.
