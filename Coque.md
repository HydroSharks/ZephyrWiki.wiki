Cette page est dédiée à la coque !
# Généralités

Pour sa construction, la coque se décompose en 3 parties distinctes : 
* Le **squelette** en contre plaqué marine
* L'**armature** en chevron
* La **forme** de la coque en polystyrène

Ces 3 parties s'assemblent comme un puzzle pour le squelette, avec des vis pour l'armature et avec de la colle pour la forme.

<img src="https://github.com/HydroSharks/ZephyrWiki/blob/main/StructureChevronCoque.png?raw=true" alt="Armature du Zéphyr" width=400/>

<img src="https://github.com/HydroSharks/ZephyrWiki/blob/main/Squelette.png?raw=true" alt="Squelette du Zéphyr" width=400/>

La coque est composée de 5 boites numérotées de **1** à **5** aux sections de coques 

| Boite | N° Section | Description |
|-----|-----|-----|
| 1 | 3 | Matériel informatique et communication |
| 2 | 4 | Voile N°1 et batteries principales |
| 3 | 5 | Puits de dérive, contrôleur de charge et gestionnaire intelligent de la batterie |
| 4 | 6 | Voile N°2 et possiblement batteries (à déterminer) |
| 5 | 8 | Gouvernail et possiblement batterie (à déterminer) |


La boite N°1 sera complètement étanche et séparée des autres boites, une boite d'acquisition devra être faite sur mesure pour acheminer toutes les connectiques et les câbles d'alimentation aux différents éléments de cette boite.

Les boites suivantes, à savoir les boites N°2 à N°5 seront étanches les unes des autres dans le bas. Par contre, elles seront toutes reliées par les câbles d'alimentation électrique d'alimentation et d'information. (Pour plus d'information voir [Page Électricité](Electricite))


# Description plus précise de l'organisation des boites

## Boite N°1

Dans cette boite : tous les équipements peuvent être retrouvés [ici](Equipement#liste-des-équipements-présents-dans-le-zéphyr)
- LattePanda Alpha
  - Ordinateur de bord du Zéphyr
- Jetson Nano
  - Carte graphique du Zéphyr
- MileSight UR35
  - Modem WiFi et 4G avec GPS intégré
- AIS Modem
  - Permet de voir l'activité des bateaux aux alentours s'ils en sont équipés (Les gros bateaux sont obligés de diffuser sur l'AIS (Cf [source](https://www.voileetmoteur.com/voiliers/equipement/lais-en-10-questions/112158)))
- Accéléromètre
- Boussole magnétique
- 

Une station suspendue sur amortisseur afin de remplir de rôle de plateforme anti-choc devra être conçu pour accrocher les composants électroniques du bateau dans cette boite.

| **La réflexion s'est arrêter ici :** |
| ----- |
| Faire une plateforme complètement suspendue est inutile, c'est-à-dire qu'il n'est pas nécessaire d'annuler les mouvements de rotation car cela rajouterais beaucoup de complexité au système alors qu'un PC ne craint pas de fonctionner penché s'il est bien ventilé. La plateforme aura donc pour cahier des charges d'annuler les chocs liés à la retombée du bateau sur l'eau. Il reste donc à dimensionner les amortisseurs en fonction des chocs auxquels le Zéphyr pourrait s'attendre. |

## Boite N°2

- Système de maintien de la voile N°1
- Réducteur du mât (Cf [Page voile](Voile#système-de-commande))
- Moteur du mât (Cf [Page équipement](Equipement#liste-des-équipements-présents-dans-le-zéphyr))
- Batterie principale (Cf [Page équipement](Equipement#liste-des-équipements-présents-dans-le-zéphyr))
- Passage des câbles d'alimentation (Cf [Page électricité](Electricite))
- Passage des câbles d'information (Cf [Page électricité](Electricite))
- Capteur de température
- Capteur hygrométrique
- 

## Boite N°3

- Puis de dérive (Cf [Page coque](Coque#Dérive))
- Système de fixation de la dérive (Cf [Page coque](Coque#Dérive))
- Contrôleur de charges des batteries (Cf [Page équipement](Equipement#liste-des-équipements-présents-dans-le-zéphyr))
- Passage des câbles d'information (Cf [Page électricité](Electricite))
- Capteur de température
- Capteur hygrométrique
- 

## Boite N°4

- Système de maintien de la voile N°2
- Réducteur du mât (Cf [Page voile](Voile#système-de-commande))
- Moteur du mât (Cf [Page équipement](Equipement#liste-des-équipements-présents-dans-le-zéphyr))
- Batterie principale (Cf [Page équipement](Equipement#liste-des-équipements-présents-dans-le-zéphyr))
- Passage des câbles d'alimentation (Cf [Page électricité](Electricite))
- Passage des câbles d'information (Cf [Page électricité](Electricite))
- Capteur de température
- Capteur hygrométrique
- 

## Boite N°5

Partie à réaliser après le projet de 1A



# Dérive

Pour la dérive, on prend 2 mm de marge pour l'étanchéité avec le raccord de stratification et 1 cm de plus pour avoir une marge pour positionner la dérive plus facilement. On arrive donc à une longueur intérieure de 410 mm.

Pour faire une structure plus solide, on assemble les 4 morceaux sur les bords longs (Cf schéma ci-dessous), ainsi, on ajoute donc 30 mm de largeur.

<img src="https://github.com/HydroSharks/ZephyrWiki/blob/main/VueEclateeDerive.png?raw=true" width=400 alt="Vue 3D du puits de dérive" title="Vue 3D du puits de dérive">
