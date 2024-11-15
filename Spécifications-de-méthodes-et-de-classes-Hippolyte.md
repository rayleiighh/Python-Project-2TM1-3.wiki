# Classe StatistiquesManager

## Méthode : get_statistiques
* Signature : def get_statistiques(self, utilisateur_id: int) -> Statistiques
* Description : récupère les statistiques d'un utilisateur spécifique.
* Paramètre : utilisateur_id : L'identifiant unique de l'utilisateur.
* Exceptions : ValueError : si l'utilisateur avec l'ID spécifié n'existe pas; DatabaseError : si une erreur survient lors de la récupération des données de la base de données.

## Méthode : update_statistiques
* Signature : def update_statistiques(self, statistiques: Statistiques) -> None
* Description : met à jour les statistiques pour un utilisateur.
* Paramètre : statistiques : un objet Statistiques contenant les nouvelles valeurs à mettre à jour.
* Exceptions : ValueError : si les statistiques fournies ne sont pas valides; DatabaseError : si une erreur survient lors de la mise à jour des données dans la base de données.

## Méthode : reset_statistiques
* Signature : def reset_statistiques(self, utilisateur_id: int) -> None
* Description : réinitialise les statistiques d'un utilisateur spécifique.
Paramètre : utilisateur_id : l'identifiant unique de l'utilisateur.
* Exceptions : ValueError : si l'utilisateur avec l'ID spécifié n'existe pas; DatabaseError : si une erreur survient lors de la réinitialisation des données dans la base de données.


# Classe Statistiques
## Méthode : calculer_taux_retention
* Signature : def calculer_taux_retention(self) -> float
* Description : calcule le taux de rétention basé sur les bonnes réponses et les cartes révisées.
* Exception : ZeroDivisionError : si le nombre total de cartes révisées est zéro, empêchant le calcul du taux de rétention.

## Méthode : afficher_graphique
* Signature : def afficher_graphique(self) -> None
* Description : affiche un graphique des statistiques de révision.
Exceptions : ValueError : si les données nécessaires pour afficher le graphique sont manquantes ou invalides.

## Lien du code: 
[Code python specs Hippolyte](https://github.com/rayleiighh/Python-Project-2TM1-3/blob/main/Specs_Hippolyte_2TM1-3.py)