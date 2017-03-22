# Le modèle mécanique 
## Les différents dégrées de libertés qu'un corps humain pour une marche


Dans un premier temps Définissons la motion capture. De nos jours, les jeux vidéo, les animations des dessins animées, des animations plus générales sont de plus en plus réalistes. Pour parfaire le mouvement d'un être humain nous utilisons la motion capture qui est un terme anglais, capture les mouvements d’un être réel. Différents types  de motion capture existent :  
* optique
* mécanique
* magnétique  
  
Nous travaillerons sur un procédé Optique il consiste à placer de petites sphères réfléchissantes (markers) sur les personnages réels, et ceux ci sont libres de leur mouvement. Des caméras sont disposées autour, on peut utiliser un nombre important de camera pour récupérer les informations des capteurs du corps et au même moment 1 à 2 caméras pour les expressions du visage qui sont fixées à une distance raisonnable du visage.  
  
Notre première animation sera la représentation des mouvement d'un humain.  
Pour pouvoir crée un modèle fidèle d'un être humain il faut pouvoir modéliser et capturer tout les mouvement que l'ont peux faire.  
Il existe déjà un premier plugin actif directement dans nexus avec le placement exact des différents capteurs a placer.
Plug-In Gait c'est l’application par Vicon du modèle conventionnel de la marche (CGM -Conventional Gait Model) utilisé dans la communauté d’analyse de la marche.  
  
![](http://img03.imgland.net/jV99Gc.png)
  
Toute la description des différents capteur sont disponible sur ce document [Placement des marqueurs](https://github.com/AmigoCap/Visual_MoCap/blob/master/Documentation/Placement%20des%20marqueurs.pdf)
  
Dans le cadre de notre travail de recherche nous devons au mieux capturer les mouvement faits par un homme, nos premiers test se limiterons à la marche d'un être humain, mais par la suite pourra être généralisé à différents mouvements spécifiques que ce soit un mouvement de la vie de tout les jours, ou un mouvement sportif.  
Notre projet est de pouvoir trouver une technique généraliste pouvant automatiser toute la partie entre la récupération des capteur et l'affichage d'un squelette "propre" sur une animation sans que l'humain entre en action avec le système.
  
C'est pour cela qu'il faudra a terme ce défaire de ce plugin pour permettre de récupérer toutes les informations de n'importe quel corps en mouvement (marche course danse etc .. ainsi que pour le visage).  
Notre étude est donc allé plus loin pour trouver un placement précis pour chacun des capteurs mais qu'il soit efficace pour tout les mouvements.
Prenons exemple sur l'analyse faite par Saifeddine ALOUI dans sa [Thèse](https://tel.archives-ouvertes.fr/tel-00951381/document), un modèle Human36 et qui est constitué de 19 segments corporels modélisés par des corps rigides (7 pour la partie basse et 12 pour la partie haute) et de 16 articulations anatomiques. Les 36 degrés de liberté, du modèle Human36 sont toutes des rotations correspondant à ces 16 articulations anatomiques: 2 cheville, 2 genou, 2 hanche, 1 thorax, 1 sternoclaviculaire, 2 épaule, 2 coude, 2 poignet et une tête. Chacune de ces articulations ont des dégrées de libertés plus ou moins limitées propre à chaque individus, en fonction de son état physique, de son age etc...

![Architecture cinematique](http://img04.imgland.net/3xtplmg.png)
  
Cette hypothèse sera a vérifier lors des test pour récupérer les différents mouvement, ainsi que pour l'analyse. 


