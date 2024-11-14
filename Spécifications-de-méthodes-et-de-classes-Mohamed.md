

Nom : El Mazani Mohamed Mokhtar
Projet : Gestion de Flashcards

# Spécifications de Méthodes
Voici les spécifications de méthodes non triviales dont je m'occupe pour cette évaluation. Elles viennent des classes **Utilisateur**, **Notification**, et **Recompense**.

## Classe Utilisateur

**Méthode : se_connecter**

* _Signature_ : def se_connecter(self) -> bool.
* _Description_ : Authentifie l'utilisateur avec les informations fournies.
* _Return_ : True si la connexion est réussie, False sinon.
* _Exceptions_ : **ValueError**: Si les informations d'identification sont manquantes et **ConnectionError**: Si une erreur de connexion au serveur survient.

**Méthode : se_deconnecter**

* _Signature_ : def se_deconnecter(self) -> bool.
* _Description_ : Termine la session de l'utilisateur.
* _Return_ : True si la déconnexion est réussie, False sinon.
* _Exceptions_ : **RuntimeError**: Si l'utilisateur n'est pas connecté.

**Méthode : mettre_a_jour_profil**

* _Signature_ : def mettre_a_jour_profil(self) -> bool.
* _Description_ : Met à jour les informations du profil de l'utilisateur.
* _Return_ : True si la mise à jour a réussi, False sinon.
* _Exceptions_ : **ValueError**: Si les informations fournies ne sont pas valides et **PermissionError**: Si l'utilisateur n'a pas les droits pour effectuer la mise à jour.

## Classe Notification

**Méthode : envoyer**

* _Signature_ : def envoyer(self) -> bool.
* _Description_ : Envoie une notification à l'utilisateur.
* _Return_ : True si la notification a été envoyée avec succès, False sinon.
* _Exceptions_ : **ValueError**: Si le destinataire ou le contenu de la notification est invalide et **NotificationError**: Si une erreur survient lors de l'envoi de la notification.

**Méthode : planifier**

* _Signature_ : def planifier(self) -> bool.
* _Description_ : Planifie une notification pour être envoyée ultérieurement.
* _Return_ : True si la notification a été planifiée avec succès, False sinon.
* _Exceptions_ : **ValueError**: Si la date d'envoi est dans le passé ou si les informations sont invalides et **NotificationError**: Si une erreur survient lors de la planification de la notification.

## Classe Recompense

**Méthode : verifier_condition**

* _Signature_ : def verifier_condition(self) -> bool.
* _Description_ : Vérifie si l'utilisateur remplit les conditions pour débloquer une récompense.
* _Return_ : True si la condition est remplie, False sinon.
* _Exceptions_ : **ValueError**: Si les informations de l'utilisateur sont invalides ou manquantes.

**Méthode : debloquer**

* _Signature_ : def debloquer(self) -> bool.
* _Description_ : Débloque la récompense pour l'utilisateur si les conditions sont remplies.
* _Return_ : True si la récompense a été débloquée avec succès, False sinon.
* _Exceptions_ : **PermissionError**: Si les conditions de déblocage ne sont pas remplies et **DatabaseError**: Si une erreur survient lors de la mise à jour en base de données.


# Voici le lien vers le code python contenant les spécifications : 

**Lien** : [Code python](https://github.com/rayleiighh/Python-Project-2TM1-3/blob/main/Specs_MohamedMokhtar_2TM1-3.py.py)


