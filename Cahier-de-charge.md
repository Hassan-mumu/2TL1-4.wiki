# **Cahier des charges**

#  Demande de Monsieur Gaston Gourmet – 14 octobre 2024

## Présentation du client :

Monsieur Gaston Gourmet, passionné de cuisine depuis toujours, est le chef Cuisto et le propriétaire du restaurant « La Bonne Fourchette » établit en plein cœur de la ville de Lyon en France.  
Avec son équipe, il propose à ses clients une expérience culinaire, mettant à l’honneur des plats traditionnels, le tout dans une ambiance calme et rustique.

## Présentation du projet :

Monsieur Gaston Gourmet rencontre des difficultés dans la gestion des tables de son restaurant. En effet, celui-ci, étant également responsable des activités en cuisine, cette double responsabilité rend complexe la coordination entre l’accueil des clients, la gestion des réservations et l’organisation des tables. En conséquence, il consacre davantage de temps à placer les convives qu’à se consacrer à ses tâches culinaires.
Monsieur Gaston Gourmet, souhaiterait donc disposer d’un système simple et efficace permettant de faciliter la gestion des tables et des réservations, afin d’optimiser son temps et de mieux se concentrer sur son cœur de métier en cuisine.

## Objectif du client : 

L’objectif du client au travers de ce projet est de fluidifier le service permettant à l'équipe de gérer plus facilement les réservations, les disponibilités des tables et d’optimiser le service en salle. 

## Intervenants :

-	Client(s) : Chef Gaston Gourmet et son équipe.
-	Prestataires(s) : Team Lasagna, représenté par Diallo Alhssanesanée, Bouziani Rajae et Mayala-Luneko Loyde

## Cible / Utilisateurs :

Le produit est destiné à l’usage du Chef Gaston Gourmet et de son équipe, plus précisément par le maitre d’hôtel et les serveurs.

## Demandes fonctionnelles :

### Gestion du système :
* Le système doit être accessible via un mot de passe, celui-ci étant attribué au personnel qualifié.
* Le système doit comporter 2 niveau de privilège:
1.  **Maitre d'hôtel et serveurs** : Le premier privilège donne l'accès au système, pour gérer les clients (faire les réservation, assigner les tables)
2.  **Chef Gaston** : Le deuxième privilège possède les même droits que le premier privilège mais donne également la possibilité de changer le mot de passe et d'ajouter ou d'enlever des tables au système.
### Gestion de réservation :
* 	La possibilité de sélectionner une date et une heure pour effectuer une réservation.
*	Les réservations peuvent être faites jusqu’à deux mois avant la date souhaitée.
*	Aucune réservation ne peut être effectuée sur une table dans les deux heures précédant une réservation déjà établie.
### Gestion des notifications :
*	Notifier une table réservée comme ayant du retard après un délai de 15 min. 
*	Notifier qu’une table occupée est bientôt libérable (généralement après une durée de 1h30 d’occupation de la table).
### Gestion des tables :  
*	Les tables que l’utilisateur doit être en mesure de desservir doivent lui être affichées.
*	Pouvoir sélectionner des tables à fusionner en leur attribuant un numéro temporaire.
*	Organiser les tables affichées selon leur ordre de disponibilité.
*	L’utilisateur doit pouvoir changer l’état d’une table en fonction du cas à savoir, si elle est occupée, réservée ou disponible.
*	Associer un numéro de commande au moment de l’assignation d’une table.

## Contraintes : 

Le client souhaite que le système produit puisse être facile d’accès permettant à son équipe de consulter les informations facilement, sans nécessiter de compétences techniques. Le client ayant un inconfort pour la technologie, aimerait que le développement du système puisse privilégier une approche simple.

## Charte graphique / ergonomie : 

Monsieur Gaston Gourmet souhaite une interface incarnant un design simple et élégant, utilisant des couleurs sobres telles que le crème et le beige, embellies par des touches de bordeaux et doré, remémorant les détails de la décoration du restaurant 
Le client attache une importance sur l’ergonomie de l’interface, demandant que les boutons et les éléments de navigations soient suffisamment visibles pour une facilité d’utilisation.  De plus, il souhaite l’intégration du logo représentant “La Bonne Fourchette", afin d’affirmer le style de l’établissement. 
 L'ensemble de ces éléments vise à créer une interface en parfaite adéquation avec l’identité du restaurant. 

## Enveloppe budgétaire : 
Le prestataire et le client se mettent d’accord sur un budget de 28 000€ sur une période de deux mois, pour 3 développeur, ce qui revient à 58,33 € de l'heure par développeur.

## Planification : 

Le projet est prévu sur une période de 2 mois, par itérations de 2 semaines. Chaque itération donnera lieu à une démonstration de l’état d’avancement, les dimanches à 11h et à un ajustement des demandes en fonction de cet avancement.

## Prototype / MVP :
 
 La première itération, constituant le Minimum Viable Product, à savoir un prototype sur une interface en ligne de commande sur laquelle on pourra simuler une réservation, à savoir, prendre le nombre de personnes, pouvoir choisir l'heure et la date, sélectionner une table adéquate, et assigner une table en changeant son état.

