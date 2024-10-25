[Diagramme UML final groupe 2TM1-3.pdf](https://github.com/user-attachments/files/17521615/Diagramme.UML.final.groupe.2TM1-3.pdf)
# Texte Explicatif
Le diagramme de classe UML que nous avons réalisé modélise les éléments principaux de l'application de gestion de flashcards. Il se concentrer sur la logique applicative du projet. Voila une description de chaque élément et de ses relations :

## Utilisateur : 
Cette classe représente l'utilisateur de l'application. Elle stocke les informations d'identification et de connexion de l’utilisateur, ainsi que ses préférences. Chaque utilisateur est lié à plusieurs sets de flashcards, notifications, et récompenses, et possède un ensemble unique de statistiques.

## Flashcard : 
La classe Flashcard contient les données d'une carte de révision, incluant question, réponse, et éléments multimédia optionnels comme l'image et l'audio. Elle est associée à un set de flashcards via SetDeFlashcards.

## SetDeFlashcards : 
Cette classe permet de regrouper plusieurs flashcards sous un même thème ou sujet. Chaque set appartient à un utilisateur unique et contient une liste de flashcards.

## SessionDeRevision : 
Modélise une session de révision spécifique, enregistrant des détails comme la date de révision, le mode utilisé (standard, chronométré, etc.), et les résultats de la session. Chaque session utilise un set de flashcards spécifique et est associée à un utilisateur.

## Statistiques : 
Cette classe regroupe les données d'apprentissage de l’utilisateur, telles que le nombre total de cartes révisées, les réponses correctes, et le taux de rétention. Elle est liée de manière unique à un utilisateur.

## Récompense : 
Cette classe représente les récompenses que l’utilisateur peut obtenir. Chaque récompense est liée à des conditions de déblocage basées sur les performances de l’utilisateur.

## Notification : 
Cette classe gère les notifications de rappel pour encourager l’utilisateur à réviser régulièrement. Chaque notification est associée à un utilisateur.




# Relations et Associations
Les relations sont définies de façon à bien représenter les interactions entre les classes :

**Utilisateur** possède plusieurs **SetDeFlashcards**, reçoit des **Notifications**, et accumule des **Récompenses**.
**SetDeFlashcards** contient plusieurs **Flashcards**.
**SessionDeRévision** utilise un **SetDeFlashcards** et est liée à un **Utilisateur**.
**Statistiques** agrège les données de performance pour chaque **Utilisateur**.