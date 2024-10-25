# Diagramme Restaurant :
![restaurantV2 drawio](https://github.com/user-attachments/assets/90477411-e355-45f9-8668-5c668b139094)

Pour permettre la gestion des **réservation** de **tables** de manière fluide et simple, la team Lasagne à conçut ce diagramme mettant en relation les classes suivantes pour répondre au besoin de notre client.

## Interface
Classe principale du programme, permettant de gérer les **réservations** sur place et à distance, elle propose une liste des **tables** selon leurs status et des méthodes permettant de les afficher ou d'ajouter des **tables**. **L'interface** inclus un système de notification pour les retard et les **tables** prochainement libres. Il est à noter que **l'interface** requiert un mot de passe destiné au personnel étant disposé à interagir avec le système mit en place (Gaston le chef, le maitre d'hôtel et les serveurs).

## Réservation
La classe **réservation** contient les information relatif à une **réservation** classique. Elle définit aussi les **réservation** sur place pour lesquelles des valeur par défaut seront assigner pour le nom ("defaultName"), l'heure (l'heure sur le moment) et la date (aujourd'hui). à chaque **réservation** est associé une **table** au quel cas la **table** passe au status "reserved" si la **réservation** est à distance ou "occupied" si la **réservation** est sur place. On peut associer x **tables** à une **réservation** pour permettre les fusion de **tables** pour les plus grands groupes.

## Table
La classe qui définit une **table** avec son nombre de place et son statut actuel (occupé, réservé ou disponible).On y a associe chaque numéro de commande et à chaque assignation de table le timer est récupéré pour permettre les notifications dans **l'interface**.

### Conclusion
En conclusion, le diagramme conçu par la team Lasagne présente une solution complète et intuitive pour la gestion des réservations dans un restaurant. En structurant le système autour des classes **Interface**, **Réservation**, et **Table**, il répond efficacement aux besoins de suivi et de gestion en temps réel des tables. L'**Interface** facilite la prise en main du système par le personnel grâce à une interface sécurisée, offrant une vue d'ensemble des statuts des tables et un système de notifications. La classe **Réservation** prend en charge la gestion des réservations sur place ou à distance, avec une flexibilité permettant de combiner plusieurs tables pour les grands groupes. Enfin, la classe **Table** fournit les informations essentielles sur le nombre de places et le statut actuel de chaque table, assurant un suivi continu grâce aux numéros de commande et aux notifications automatiques. Ce système garantit ainsi une expérience client optimisée tout en simplifiant le travail du personnel de service.
