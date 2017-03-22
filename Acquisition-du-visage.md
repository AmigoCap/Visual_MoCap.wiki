# Acquisition du visage

Pour l’acquisition du visage il y a aujourd'hui plusieurs modes de captures.  
Un des premier est la capture via directement des camera 3D Si la capture de mouvements est de mieux en mieux intégrée dans les studios, grâce à des caméras spécifiques, il n’en va pas de même pour les expressions du visage. Leur acquisition demande de placer des marqueurs sur la tête des acteurs, de conserver leur position d’une prise à l’autre, est légèrement plus compliqué.  On ne peut pas mettre des capteurs partout, ni au niveau des yeux, ni au niveau de la bouche. C'est donc un bon compromis.  
![Exemple de capture via une camera](https://www.industrie-techno.com/mediatheque/7/6/3/000005367_imageArticlePrincipaleLarge.bmp)

  
Nous utiliserons les capteurs mis a notre disposition pour permettre la récupération des mouvement du visage.
Dans une de nos premières recherches nous trouvons un premier modèle pour placer les différents capteurs cf: [face motion capture process](http://softimage.wiki.softimage.com/xsidocs/face_act_TheMotionCaptureProcess.htm)  
  
Il nous est dis dans ce document que le visage est constitué de très nombreuses surfaces qui réagissent en fonction d'un simple clignement de l’œil, une émotion etc..   
Le fait d'utiliser une capture de mouvement simplement avec des capteur nous perdons de nombreuses informations. Pour pouvoir perdre le moins d'informations on devrait utiliser un nombre très grand de capteurs.  
Une solution à été trouvé pour que la capture ne nécessite qu'un petit nombre de marqueurs de capture du visage (~ 32) pour obtenir des résultats de haute qualité.

![](http://softimage.wiki.softimage.com/xsidocs/do0b3cb6.jpg)  
  
