[Diagramme UML 2TM1-3.pdf](https://github.com/user-attachments/files/17754655/Diagramme.UML.2TM1-3.pdf)
# Texte Explicatif
Le diagramme de classe UML que nous avons réalisé modélise les éléments principaux de l'application de gestion de flashcards. Il se concentre sur la logique applicative du projet. Voici une description de chaque élément et de ses relations :

## Utilisateur :
Cette classe représente l'utilisateur de l'application. Elle stocke les informations d'identification et de connexion de l’utilisateur, ainsi que ses préférences. Chaque utilisateur est lié à plusieurs sets de flashcards, notifications, et récompenses, et possède un ensemble unique de statistiques. L’utilisateur est également lié à StatistiquesManager pour gérer ses statistiques.

## Flashcard :
La classe Flashcard contient les données d'une carte de révision, incluant question, réponse, et éléments multimédia optionnels comme l'image et l'audio. Elle est associée à un set de flashcards via SetDeFlashcards.

## SetDeFlashcards :
Cette classe permet de regrouper plusieurs flashcards sous un même thème ou sujet. Chaque set appartient à un utilisateur unique et contient une liste de flashcards.

## SessionDeRevision :
Modélise une session de révision spécifique, enregistrant des détails comme la date de révision, le mode utilisé (standard, chronométré, etc.), et les résultats de la session. Chaque session utilise un set de flashcards spécifique et est associée à un utilisateur.

## Statistiques :
Cette classe regroupe les données d'apprentissage de l’utilisateur, telles que le nombre total de cartes révisées, les réponses correctes, et le taux de rétention. Elle est liée de manière unique à un utilisateur. Les données de la classe Statistiques sont gérées par StatistiquesManager.

## StatistiquesManager :
Cette classe agit comme un intermédiaire entre Utilisateur et Statistiques. Elle gère la récupération, la mise à jour et le stockage des données statistiques dans la base de données pour chaque utilisateur. StatistiquesManager offre des méthodes comme get_statistiques pour récupérer les statistiques d'un utilisateur, update_statistiques pour mettre à jour les statistiques dans la base de données, et reset_statistiques pour réinitialiser les statistiques d’un utilisateur.

## Récompense :
Cette classe représente les récompenses que l’utilisateur peut obtenir. Chaque récompense est liée à des conditions de déblocage basées sur les performances de l’utilisateur.

## Notification :
Cette classe gère les notifications de rappel pour encourager l’utilisateur à réviser régulièrement. Chaque notification est associée à un utilisateur.

## Relations et Associations
Les relations sont définies de façon à bien représenter les interactions entre les classes :

**Utilisateur** possède plusieurs **SetDeFlashcards**, reçoit des **Notifications**, et accumule des **Récompenses**.
**SetDeFlashcards** contient plusieurs **Flashcards**.[Diagramme UML 2TM1-3](file:///D:/Diagramme%20UML%202TM1-3.pdf)
**SessionDeRévision** utilise un **SetDeFlashcards** et est liée à un **Utilisateur**.
**Statistiques** agrège les données de performance pour chaque **Utilisateur** et est gérée par **StatistiquesManager**.
**StatistiquesManager** interagit avec **Statistiques** pour permettre la gestion des données dans la base de données pour chaque **Utilisateur**.