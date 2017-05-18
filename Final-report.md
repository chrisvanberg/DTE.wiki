<img src="https://dte.chrisv.be/dte.svg" alt="DTE Logo" width="100%" height="144">

___
# DTE ( Digital Temperature Equipment )
[EPHEC](http://www.ephec.be/cours-du-jours/nos-formations/informatique-3) - 2016/17 - T207 Digital Electronics, signal management. - Group 05

## Rapport Final :

### Groupe 5 composé de :
- Nathan Dolinski
- Mathieu Rousseau
- Christophe Van Waesberghe
- Amélie Courtin

### Descriptif du PCB et mode d'emploi : 

###### Descriptif 

La température est captée grâce à une sonde de température (_LM35_).     
Nous avons utilisé un ampli-op _LM741_ afin d'amplifier le signal de la sonde de température (_LM35_).      
Celui-ci permet en effet d'avoir une bien meilleure précision en faisant passer le range _[0 - 1V]_ à un range _[0 - 5V]_ 
\(le _PIC 18F458_ travaille sur **5V**).      
En effet, en utilisant une résistance R3 de 4kOhm et une autre R2 de 1kOhm, nous obtenons un gain de 5X : `Gain = 1 + 4/1`

Nous avons choisi de privilégier la gestion par électronique plutôt que par logiciel étant donner le cadre du cours et ainsi  d'utiliser le matériel que nous avions à disposition et que nous avons pu étudier lors des cours.
Ainsi, nous avons utilisés une 555 afin de faire clignoter la led rouge en cas d'alerte.
Une Nand permet de passer la 555 en mode `reset` _(ce qui éteint la led rouge)_ lorsque la led verte allumée.         
     
La _555_ dispose de **2 résistances** (_1k_ et _100k_) ce qui permet d'avoir un rapport de forme de _+/- 50%_. Par conséquent, le temps haut (led allumée) est égale au temps bas (led éteinte).     
Cette puce dispose également d'un **condensateur** _5µF_ qui permet associé aux résistances d'obtenir une fréquence de _1Hz_, soit un clignotement toute les secondes.

Par ailleurs, nous avons utilisé un seul décodeur BCD _4511_ (pour 2 afficheurs) qui, associé avec 2 transistors, permet de multiplexer les 2 chiffres de la température (à savoir les dizaines et les unités). Afin d'obtenir un affichage fluide, nous jouons sur la persistance rétinienne, en effet, les écrans allumés / éteins à la fréquence de _100Hz_ (soit un temps de _10ms_). A cette fréquence, l'oeil est incapable de remarquer le clignotement des écrans.      

Enfin la max232 permet de convertir le `5V` du circuit en `12V` vers le port série et inversement.

###### Mode d'emploi
Afin d'utiliser la carte, il suffit de relier le bornier d'alimentation de la carte en haut à gauche à `+5V / 0V (Terre)` et l'autre bornier de l'ampli-op à `+15V/-15V`.

Ensuite, il suffit de connecter le cable série entre le port série du PCB et un ordinateur contenant l'interface JAVA qui permet le contrôle du PCB.

Sur cette interface,il est possible de modifier le seuil d'alerte de la température mais également voir la température actuelle de la pièce (en plus de l'affichage sur les 7 segments) dans laquelle vous vous situé ainsi que le niveau d'alerte.

### Schémas:
###### Proteus
![Schéma Proteus](http://i.imgur.com/MbGR9cL.png)
###### Eagle - Schematic
![Schématic](http://i.imgur.com/YBlt66G.png)
###### Eagle - Board
![Schéma Board](https://dte.chrisv.be/board.png)

### Tests effectués et leurs résultats  

Nous avons testé premièrement le circuit en simulation sur `Proteus` uniquement avec le code C compilé au format `.hex`. Le code ne contenait alors pas encore la partie qui communique avec l'interface Java.

Cela nous a permis de remarquer que l'affichage fonctionnait bien et affichait la bonne température et que les leds de signalisations fonctionnaient comme prévu.

Ensuite, nous avons testé une seconde fois en simulation mais cette fois-ci avec le code C complet. Nous avons à ce titre également utilisés `VSPE` (Virtual Serial Port Simulator) afin de simuler une connexion série entre la plaque et l'interface Java et `Terminal Emulator` afin de simuler l'envoi et la réception de données vers / de l'interface Java.    
Cette dernière était à ce moment là, en cours de finalisation.
Cela nous a permis de constater qu'il y avait un problème avec le code C qui faisait que nous ne recevions pas le `seuil` depuis l'interface Java et donc de corriger ce problème. 
Nous avons également trouvé un bug dans Terminal Emulator. En effet, il y a 2 "champs" on l'on peut écrire du texte que l'on va envoyé vers la plaque. Seulement, 1 de ces 2 champs envoie "mal" les données du seuil qui, sous forme de chaîne de caractères (excepté lors du premier envoi), a pour conséquence que ce dernier une fois convertis en entier vaut 0 (on envoie le seuil sous forme d'un string que l'on convertis en entier).
Nous avons au départ pensé que le problème se situait au niveau du code C mais ce n'était pas le cas. 

Concernant le code de l'interface JAVA, nous avons effectué des test unitaires sur le modèle de notre application afin de nous assurez que le traitement et le stockage des informations envoyée par le contrôleur est réalisée correctement et sans erreur de traitement.

### Conformité au cahier des charges

La sonde fonctionne dans la gamme de température allant de 0°C à 100°C.
L'utilisation de la sonde pour les températures négatives n'a pas été implémenté.
Lorsque la température atteint ou dépasse un seuil `T`, une led d'alerte (rouge) clignote sinon une led verte reste en permanence allumée.
La température est affichée sur 2 afficheurs 7 segments à cathode commune multiplexés .

Concernant l'interface JAVA, l'ensemble des points mentionnés dans le cahier des charges ont été implémentés.  

### Problèmes rencontrés et leurs solutions

###### 1er problème 

La réalisation de la plaque sous EAGLE fut particulièrement difficile. En effet il était pas aisée de placer correctement tout les composants sur la plaque tout en optimisant le routage. Au départ nous avions une optimisation du routage entre 60% et 70% et ainsi beaucoup de pistes ne pouvaient être tracées. Cela nous fit perdre un peu de temps (environ 1 semaine).     

Nous avons finalement remarqué que le problème venait du fait que le _schématic_ n'était pas bien réalisé dans le sens ou les composants n'était pas placés de manière optimisée.     

Nous avons donc refait une grosse partie du _schématic_ afin de mieux placer les composants et ensuite à coup de plusieurs `essais erreurs` nous avons réussi à avoir un routage de `100%`. Enfin Nous avons utilisé le site [www.eurocircuits.com](www.eurocircuits.com) qui nous a permis de vérifier que la plaque n'avais aucun problème (routes trop proches l'une de l'autre,...). Cela nous a notamment permis de détecter et corrigé un cinquantaine d'erreurs.

###### 2ème problème 
Nous avons malencontreusement envoyé la mauvaise version de la plaque à A.Dewulf. En effet, le projet se trouvait sur Github et le bash (terminal) indiquait que la dernière version de la branche contenant le `board` était récupérée. Seulement, ce n'était pas le cas mais nous l'avons seulement remarqué à la réception de ce dernier. Résultat, nous avons une plaquette sans plan de masse.    

Il n'y avait pas tellement de solutions à ce problème. Une d'elle aurait été de commander une nouvelle plaquette (le bon cette fois ci) avec nos propres moyens mais le temps nous était trop limité car nous devions placer et souder tout les composants et tester la plaque afin de voir si la plaque reçu fonctionne bien.

###### 3ème problème 
Nous devions utilisé le logiciel `TinyBootloader` afin de charger le code (.hex) sur le pic. Toutefois, le logiciel ne reconnaissait pas le pic, un problème qui s'est avéré général à la plupart des groupes. Peut-être un problème dû au câble que nous avons acheter ou un problème de driver, nous ne savons pas trop. 
La solution fut d'aller chez Monsieur A. Dewulf afin qu'il injecte le code dans notre pic.

### Limites et améliorations 

La plaque étant assez petites, il est difficile d'une part de placer tout les composants d'une manière optimisée mais surtout d'agrandir les pistes. Certaines pistes sont donc assez petites ce qui les rendent fragiles mais également plus enclin à chauffer ce qui à tendance à les déformer.

Dans l'état actuelle des choses, les températures négatives ne sont pas supportées. Or, la sonde (LM35) supporte bel et bien les températures négatives. Une amélioration serait d'aller modifier le code C afin de les supporter. 
Nous pourrions également récupérer la température dans un `float` plutôt qu'un `int` afin de supporte les demi degrés et donc de gagner en précision.

Concernant l'interface JAVA, nous avions imaginé l'implémentation d'un graphique pour montrer l'évolution de la température au cours du temps. Actuellement chaque changement de température et de niveau d'alerte est enregistré dans un historique. Il n'y à plus que la partie "visuel" à implémenter pour pouvoir réaliser cet amélioration.

L'interface étant réalisée en fonction du pattern MVC. Une interface console était également prévue, cependant nous avons dus nous concentrer sur le respect du cahier des charge afin de terminer le projet à temps. 