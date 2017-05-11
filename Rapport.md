![](http://i.imgur.com/JmQ9bnU.png)![](http://i.imgur.com/I7FDilM.png)

# VISUALISATION DE MOUVEMENTS 3D
# ACQUIS PAR MOTION CAPTURE

DAUJAT BENJAMIN 11411297  
FAUROBERT EMERIC 11508845  

### Résumé :  
Ce document présente notre travail dans le cadre de notre projet d’orientation en master, réalisé en collaboration avec l’Université Lyon 1 et l’école Centrale de Lyon. Notre sujet consistait à mettre en place une nouvelle interface de visualisation de mouvements acquis par Motion capture avec la plateforme AmigoCap. La visualisation de ces données était jusqu’alors réalisée via une application très limitée réalisée en python. Nous avons choisi de concevoir une interface plus simple en JavaScript et consultable à l’aide d’un simple navigateur web. Ce projet contient également nos efforts de recherches préalables et de documentation.  
### Mots clés :  
Motion capture, mocap, mouvements, web, navigateur, javascript, html.  
  
## Introduction :  
Ce projet a été réalisé dans le cadre du second semestre de master 1 Informatique à l’université Lyon 1 et en vue d’intégrer le master 2 Image, Développement et technologies 3D. Nous avons également étroitement collaboré avec l’Ecole Centrale de Lyon qui possède la plateforme AmigoCap que nous avons utilisée. Tout au long de ce projet nous avons été encadrés par Romain Vuillemot, membre du LIRIS, assistant professeur à l’école Centrale et co-responsable de la plateforme AmigoCap.  
L’objectif de ce projet d’orientation était de construire un outil de visualisation le plus simple d’utilisation possible tout en restant suffisamment souple pour qu’il puisse être maintenu et adapté par la suite. Dans un second temps nous devions y ajouter un module capable de débruiter les éventuelles imprécisions acquises lors de la capture.  
  
## Travail de recherche :  
### Le modèle mécanique   
Les différents degrés de libertés qu'un corps humain  
De nos jours, les jeux vidéo, les animations des dessins animées, des animations plus générales sont de plus en plus réalistes. Ceci est notamment permis grâce à un procédé qui s’appelle « motion capture ». Il s’agit d’un terme anglais signifiant littéralement « capture de mouvements ». Pour ce faire, différents types de technologies existent :  
-	Optique  
-	Mécanique  
-	Magnétique  
Nous avons travaillé sur le type de motion capture le plus courant : à savoir l’optique. Il consiste à placer de petites sphères réfléchissantes (appelées des marqueurs (cf Figure 1)) sur les personnages réels, libres de leurs mouvements. Des caméras disposées manière circulaire dans une salle de permettent ensuite de distinguer et d’enregistrer les positions successives de tous ces marqueurs. Plus le nombre de caméras est grand et plus les données récupérées pourront être précises. En outre il est également possible d’accrocher une caméra supplémentaire en face du visage d’un acteur pour ne récupérer que ses expressions faciales.  
  
![](http://i.imgur.com/KPRNHbf.png)  
Figure 1 (Capteur réfléchissant utilisée dans la salle de motion capture  Amigo)  
  
Nous avons eu le privilège d’avoir accès à une plateforme de motion capture appelée AmigoCap.                     
Celle-ci est composée de 6 caméras infrarouge (cf Figure 2) à très hautes définition.  
Pour la capture, le traitement des données est réalisé par le logiciel Nexus de Vicom. Celui-ci est directement livré avec le plug-In Gait (qui indique précisément comment les différents marqueurs doivent être placés). Ce positionnement correspond au modèle conventionnel de la marche (CGM -Conventional Gait Model) utilisé par les communautés scientifique et médicale (cf Figure 3). L’avantage de ce plug-in est qu’il intègre déjà la position des différents marqueurs ainsi que les nommages des jointures. Mais son utilisation nous restreint à ces stricts mouvements, et a une position bien précise des capteurs à mettre sur un homme. Nous sommes donc très limités quand à capturer une multitude de mouvements ainsi que la position des capteurs.  
  
![](http://i.imgur.com/vLsxBHs.jpg)  
Figure 2 Camera VICON infrarouge  
  
Dans la suite de notre projet nous sommes inspiré de cette convention sans pour autant la respecter complétement afin de pouvoir expérimenter divers placements de marqueurs.  
Pour plus d’informations sur ce plug-in un document a été créé pour la description des positions très précises de ces différents marqueurs, ainsi que des segments correspondants. [doc01]   
  
![](http://i.imgur.com/CxRpl3G.png)  
Figure 3 Position des capteurs avec nomage  
  
Nos jeux de données que nous avons capturés nous-mêmes se limitent à quelques mouvements d’un squelette entier (avec plus ou moins de points). Cependant notre outil de visualisation à été conçu de façon suffisamment générale pour pouvoir afficher tout type de mouvements (mouvements du quotidien/sportifs, squelette entier ou seulement en partie, capture d’un visage…)  
La seconde partie de notre projet consistait à créer un module d’export capable de corriger les imprécisions acquises lors de la capture. Après avoir réalisé une première séance de capture nous avons pu constater que les données sont d’une infime précisions et n’ont aucunement besoin d’être débruité aboutissant à l’abandon pur et simple de cette partie du projet.  
Dans le cadre de notre travail de recherche nous devons au mieux capturer les mouvements faits par un homme, nos premiers test se limiterons à la marche d'un être humain, mais par la suite pourra être généralisé à différents mouvements spécifiques que ce soit un mouvement de la vie de tous les jours, ou un mouvement sportif.  
Notre projet est de pouvoir trouver une technique généraliste pouvant automatiser toute la partie entre la récupération des capteurs et l'affichage d'un squelette "propre" sur une animation sans que l'humain entre en action avec le système.
Notre projet est de pouvoir trouver une technique généraliste pouvant automatiser toute la partie entre la récupération des capteurs et l'affichage d'un squelette "propre" sur une animation sans que l'humain entre en action avec le système.
Pour permettre une compréhension des difficultés associées à cette prise de capture nous  avons fait 2 séances de captures en début et en fin de projet pour appliquer les différents moyens de placer des capteurs, ainsi que ces difficultés à pouvoir traiter ces données à la main suivant le nombre de capteurs.  
Un des plus gros problèmes avec la capture de mouvement via des camera fixes est la perte d’un point par toutes les caméras, en effet dans le logiciel NEXUS, quand une capture est faite il n’y a seulement que les points qui sont capturées. De notre cotées nous devons nommer ces points et les relier par des jointures. Lorsqu’un point est perdu, la jointure n’est plus possible entre ces points, lors de la réapparition de ce point le logiciel réfléchis « bêtement » et crée un nouveau point.  A nous par la suite de dire au logiciel quel point correspond à celui qu’on a défini précédemment.
Notre étude est donc allé plus loin pour trouver un placement précis pour chacun des capteurs mais qu'il soit efficace pour tous les mouvements, sans avoir un nombre très important de capteurs, ceci dans un but de pouvoir limiter le temps de traitement après capture. Prenons exemple sur l'analyse faite par Saifeddine ALOUI dans sa Thèse [SA14], un modèle Human36 et qui est constitué de 19 segments corporels modélisés par des corps rigides (7 pour la partie basse et 12 pour la partie haute) et de 16 articulations anatomiques. Les 36 degrés de liberté, du modèle Human36 sont toutes des rotations correspondant à ces 16 articulations anatomiques: 2 cheville, 2 genou, 2 hanche, 1 thorax, 1 sternoclaviculaire, 2 épaule, 2 coude, 2 poignet et une tête. Chacune de ces articulations ont des dégrées de libertés plus ou moins limitées propre à chaque individus, en fonction de son état physique, de son age etc...  

  
![](http://i.imgur.com/jRMY12c.png)
Figure 4 Architecture cinematique de Humain36  
  






Lors de nos différentes captures, que ce soit avec le positionnement des données type HUMAIN 36, ou lors d’une autre séance ou nous avons essayé de se rapprocher du positionnement des capteurs du Plugin NEXUS, nous arrivons à une conclusion commune. La position des caméras dans la pièce ne permet pas une vue entièrement 360°, dans tous les cas lors d’un mouvement précis, d’un saut, ou quelconques mouvement pouvant perdre un ou plusieurs capteur en vue de la camera, le traitement par la suite est long. Le moyen d’arriver à un traitement allégé serait de mettre en place les mêmes options qua dans la correction de nexus :  
-	La mise en place de capteurs (groupées) qui auraient +/- le même mouvement  
Ceux-ci pourront se corriger si l’un d’entre eux se perdent, avec leur mouvement presque identique lors des pertes d’un capteur par la suite avec la direction des autres on peut savoir quelle serais la région ou rechercher le capteur précédemment perdu et le relier.  
Cette technique poserait un problème que l’on a rencontré lors de nos tests avec un nombre de capteur important. En effet si, plusieurs de ces capteurs venaient à être perdu en même temps on ne pourrait pas avoir de direction pour rechercher le point, plus on a de perte, plus dans la suite de l’animation nous manquerons de points d’ancrage.  
Le test de cette méthode est difficile du fait que NEXUS n’est pas habilité à exporter des points sans jointure. Il faudrait développer un module qui serait interne à NEXUS.  
  

### Le visage :   
Pour l’acquisition du visage il y a aujourd'hui plusieurs modes de captures.  
Un des premier est la capture via directement des camera 3D (cf figure 5) Si la capture de mouvements est de mieux en mieux intégrée dans les studios, grâce à des caméras spécifiques, il n’en va pas de même pour les expressions du visage. Leur acquisition demande de placer des marqueurs sur la tête des acteurs, de conserver leur position d’une prise à l’autre, est légèrement plus compliqué. On ne peut pas mettre des capteurs partout, ni au niveau des yeux, ni au niveau de la bouche. C'est donc un bon compromis.  
  
![](http://i.imgur.com/KLGr8hT.png)  
Figure 5 Exemple de capture via caméra  
  
Dans une de nos premières recherches nous trouvons un premier modèle pour placer les différents capteurs [BIO01]
Il nous est dis dans ce document que le visage est constitué de très nombreuses surfaces qui réagissent en fonction d'un simple clignement de l’œil, une émotion etc..  
Le fait d'utiliser une capture de mouvement simplement avec des capteurs nous perdons de nombreuses informations. Pour pouvoir perdre le moins d'informations on devrait utiliser un nombre très grand de capteurs.
Une solution à été trouvé pour que la capture ne nécessite qu'un petit nombre de marqueurs de capture du visage (~ 32) (cf Figure 6) pour obtenir des résultats de haute qualité.  
  
![](http://i.imgur.com/T8KqzM5.jpg)  
Figure 6 Positionnement des capteurs sur le visage  
  
La taille des capteurs devra être plus petite que nos capteurs utilisées lors de la capture de mouvement d’un squelette entier, la mise en place d’une telle capture ne peut être faite que face à une rangée de camera. Lors des différents tests de positions de capteurs nous arrivons très rapidement à un problème lorsque les capteurs sont face à un coté qui ne contient pas de camera, et ceci sur des capteurs faisant 1 cm de diamètre. La mise en place de capteurs + fins ainsi que les mouvements + fins à détecter seront inopérants lors des mouvements hors face à une ranger de camera.
Sur les différents articles universitaires nous avons trouvé une technique pour permettre une détection des émotions via différentes techniques. Une qui s’apparenterais des plus proche et que l’on adaptera pour notre cas serais celle de « Ilias Maglogiannis » [IDC06] Dans son article, il définit et applique la détection des émotions avec une caméra, mais penchons-nous ici sur l’idée qui est montrée, pas la technique utilisée.  La couleur est utilisée dans cet article mais pour avoir un résultat de forme dans les algorithmes. La surface du blanc des dents annonce une personne souriante, pour comparer avec notre squelette, un écart entre la position des capteurs de la lèvre supérieur et de la lèvre inferieur, ainsi qu’une courbe positive sur les cotées des lèvres annoncerais ce même résultat.
Ceci marcherais avec les yeux, du fait du placement du capteur en haut et en bas des paupières on aurait la distance qui séparerais ces 2 capteurs, ainsi définir si le sujet ferme ces yeux ou les ouvres. Ainsi après une création de données pour une multitude de données un algorithme pourrait définir un pourcentage de correspondance avec tel ou tel émotion et définir un résultat.  
Pour la mise en place d’un visualiser de ces émotion après capteurs nos recherches nous ont dirigé vers l’utilisation de webGl avec threeJs.  
Le but est de pouvoir lier les points qui ont étés préalablement capturées sur un visage sur des points de mouvement sur l’animation présentée ci-dessous. Il en conviendra donc que pour toutes les prochaines captures la position des capteurs ainsi que le nombre sera très important. Dans un premier temps il ne sera pas possible de généraliser une telle animation avec des points qui ont une position différente.  
  
![](http://i.imgur.com/c4LzJ5T.png)  
Figure 6 différentes émotions démo : https://sv-ginger.appspot.com/    
  
Hélas à la suite de ces recherches nous n’avons pas eu le temps de pouvoir démontrer et de tester ces différents cas d’utilisations et d’avoir un résultat.  
### Outils utilisées :  
Tout au long de notre projet nous avons utilisées différents logiciels qui nous étaient inconnu dans le précédent. Un des premiers qui est en lien direct avec notre projet est en lien avec la sale de motion capture AMICO installée à l’Ecole Centrale, ce logiciel est NEXUS. Un logiciel de Vicon pour les Applications Cliniques et Scientifiques. Il permet la Reconstruction 3D et la Labellisation des Marqueurs en Temps Réel à partir des données des Caméras Vicon et peut être utilisé comme Centrale d’Acquisition de Données Analogique. Il est très utilisé dans le milieu médical, les captures que nous faisons sont appelées des « patients »  
Le logiciel Blender a été utilisé pour afficher les animations capturées après exportation nous a été présentée au milieu de notre projet via les cours à l’université, ainsi nous avons pu découvrir un autre moyen d’afficher des données. Une présentation a été mise en place par un autre projet en lien avec Romain Vuillemot pour la visualisation sous Blender lien du projet   
https://github.com/AmigoCap/sportcapture  

## Visualisation de donnés :  
  
Un visualiseur de donnée a été programme en javascript avec la bibliothèque Three.js, cette bibliothèque est une bibliothèque javascript pour crée des scènes  3D dans un navigateur web. Elle peut être utilisé dans la balise canvas du HTML5 sans avoir de plugin. Nous avons utilisé cette librairie en différence avec D3, que nous avons marqué dans le cahier des charges, car three nous apporte beaucoup plus de liberté dans le déplacement de camera (introduction à la vraie 3D).
Nos premiers développements nous a permis de se familiariser avec la motion capture, et permettre de découvrir la limite de cette librairie pour l’affichage d’éléments en 3D. Cette première application nous montre les différents points frame par frame d’une animation général d’une personne. Chaque nœuds correspond à une couleur pour bien différencier ceux-ci (cf Figure 7).  
  
![](http://i.imgur.com/A3a3e0h.png)  
Figure 7 démo animation mouvement D3.js  
  
Un bouton lecture nous permet de pouvoir faire jouer l’animation, dans cette première application la notion de temps n’est pas appliquée donc avec un pc performant la rapidité de l’animation pourra être très rapide, et au contraire très lente pour une machine moins performante.  
Par la suite nous avons développé une nouvelle application sous three.js   
Concernant le format d'export de nos données, bien que Three.js soit capable de gérer par défaut les fichiers BVH nous lui avons préféré le format .csv que nous trouvons beaucoup plus simple. Celui-ci commence par 5 lignes nous donnant diverse informations (comme le nom de nos différents points) que nous avons cependant choisi de ne pas exploiter. Toutes les lignes suivantes correspondent chacune a une frame et contiennent les coordonnées de nos différents points pour la frame en question. (cf Anexe N°1 )  
Nous avons donc commencé par parser la totalité du fichier ligne par ligne avant de parser individuellement chacune de ces ligne.  Nous stockons toutes ces coordonnées dans un tableau multidimensionnel nommé positions afin de pouvoir accéder à n'importe quel frame à tout instant. La première dimension de ce tableau correspond à une frame tandis que la seconde nous donne le point concerné (nous avons choisi de ne pas les nommer). L'exemple suivant illustre cette structure en assignant les coordonnées (10/20/30) au point n°2 de la frame n°100 :  
  
positions[100][2] = {x : 10, y : 20, z : 30}  
  
Cependant il est tout à fait possible que nos fichiers .csv ne commencent pas à la frame n°1 (par exemple s'il manque certains points au lancement de la capture). Nous avons donc choisi de ne plus faire correspondre le numéro de frame réel à l'index de notre tableau mais de compter nous-même (en commençant par 0) le nombre de frame lors du parsing . Ainsi l'exemple précédent correspond donc en réalité au 3ème point de la 101ème frame.  
  
Une seconde variable nommée points stocke nos différents mesh (dans notre cas des spheres) pour pouvoir se contenter de mettre a jour leur position plutôt que de devoir effacer puis redessiner complètement la scène à chaque frame. Comme nos différents coordonnées n'ont pas de noms, il est indispensable de garder pour nos points exactement le même ordre que celui décrit dans le fichier .csv.  
  
Enfin concernant les os nous avons gardé la même logique a savoir une variable skeleton stockant notre structure ainsi qu'une autre variable bones stockant quant à elle nos meshs (ici des cylindres). Bien que cela soit très certainement possible, nous n'avons pas trouvé le moyen d'exporter de fichier au format .ske lors de nos séances de capture. Nous avons donc été obligés d'écrire ces fichiers "à la main", il s'agit simplement de tableaux contenant les paires de points (càd d'autres tableaux avec exactement 2 éléments) correspondant à nos différents joints.  
Ce tableau correspond a un fichier qui nous a été présenté lors du projet comme étant un fichier exportée par le logiciel NEXUS, hélas de nombreux problèmes techniques nous ont limitées sur cette partie. Un tutoriel d’exportation visant à régler ce problème a été mis en place par un autre projet [MSO17]  
  
Au niveau de l’interface de l’application, elle a été développée en html et javascript, elle est entièrement responsive (adaptée à la taille des écrans en fonction de leurs résolutions) .  
Deux modes sont disponibles, un premier avec seulement les nœuds capturés, comme présentées plus haut elles sont importées via le fichier exporté de NEXUS  
   
![](http://i.imgur.com/e2GOqsS.png)  
Figure 8 : silhouette de la capture avec seulement les nœuds  
  
Mais par la suite un fichier de jointure peut être ajoutée à ces nœud (figure 9, celui-ci contiendra comme expliqué plus haut la liaison entre les points lors de l’ajout de ce fichier l’animation se mettra a jours instantanément.  
  
![](http://i.imgur.com/g4kuR6d.png)  
Figure 9 : Silhouette de la capture avec nœuds + jointures  
  
Une barre de navigation a été mise en place pour se déplacer facilement dans l’animation, pour ne sélectionner qu’une seule frame d’un mouvement précis, elle est pourvue d’une fonction de rapidité pour réduire ou accélérer l’animation générale.  
L’utilisation ainsi que la documentation des possibles modifications qui pourront être apportées par la suite, sont toutes disponibles dans le readme du projet Github https://github.com/AmigoCap/Visual_MoCap  

  



## Conclusion :  
Durant ce projet nous avons été mené à utiliser de nombreuses ressources sur des anciens projets qui ont étés crée par le passées, des documents d’analyse de mouvement pour différents modèles capturées. La partie de ce projet a été très concentrée sur la recherche et une première expérience dans celle-ci, hélas les résultats ainsi que les façons d’arriver à mener à bien un tel projet a été bien au-dessous de nos attentes.  
Nos captures au sein de l’école Centrale nous ont permis de montrer certaines hypothèses et certaines limites que nous ne pouvons pas échapper. Un développement plus profond en lien avec la société qui édite le logiciel NEXUS pourrait mener à un résultat plus approfondis sur la mise en place de correction de la perte de ces capteurs.
Pour la partie de la visualisation, nous avons mis en place un système améliorant une visualisation déjà en place, celle-ci n’est qu’une première pierre a un édifice, de nombreux modules pourront être développées à la suite de celui-ci. Le code a entièrement été développée et commentée en vue de possibles rajouts comme la créations de graphiques, ou d’autres outils utiles à d’autres groupes ou utilisateurs de la plateforme Amigo.  
L’utilisation de la motion capture dans ce projet nous a été bénéfique dans le cursus du Master à l’Université Lyon 1 car certains cours d’images portaient sur des données capturées par motion capture, et ainsi faire une modélisation via un moteur de rendu c++ Opengl, hélas un peu trop tard pour notre projet.  
   
## Références :   
  
[BIO01] BIOMETRICS France, [Plug in Gait](https://github.com/AmigoCap/Visual_MoCap/blob/master/Documentation/Placement%20des%20marqueurs.pdf)    
[SA14] Saifeddine Aloui , Capture de mouvement par mesure de distances dans un réseau corporel hétérogène [https://tel.archives-ouvertes.fr/tel-00951381/document](https://tel.archives-ouvertes.fr/tel-00951381/document), 24 Fevrier 2014  
[IDC06] Ilias Maglogiannis, Demosthenes Vouyioukas, Chris Aggelopoulos Face detection and recognition of natural human emotion using Markov random ﬁelds, 25 Juillet 2006  
[MSO17] Projet mso 3A [https://github.com/AmigoCap/sportcapture](https://github.com/AmigoCap/sportcapture), 2017  
