# Rapport Projet Electronique
### Groupe 5 composé de :
- Nathan Dolinski
- Mathieu Rousseau
- Christophe Van Waesberghe
- Amélie Courtin

## Objectifs
Réaliser un PCB permettant d'obtenir la température ambiante. Une alerte doit être déclenchée si la température dépasse le seuil d'alerte. A travers une interface série (RS232) le PCB réalisé doit pouvoir communiquer avec une application développée en JAVA. Cette application reçoit d'une part, la température ambiance, le seuil actuellement configuré et indique si une alerte est en cours ou non. D'autre part, l'application doit pouvoir communiquer un autre seuil de température en fonction du choix de l'utilisateur.

## Répartition du travail:
Voir le [planning](https://github.com/KeydownR/DTE/wiki/Planning)
## Schémas:
![Schématic](http://i.imgur.com/YBlt66G.png)
![Schéma Board](https://docs.chrisv.be/DTE/board.png)

## Etat d'avancement générale:
Le projet dans son ensemble à très bien démarré. La simulation à été testée et respecte le cahier des charges. Le dessin du PCB avec EAGLE à été rendu avec ce rapport et est prête à être imprimée. Le développement du code source du PIC est terminé. Il est actuellement testé en parallèle avec le développement de l'application JAVA afin de vérifier que le protocole de communication PIC<->Interface JAVA est complet et fonctionnel.
L'application JAVA est en cours de développement. Réalisée suivant l'architecture MVC, une interface graphique et console seront proposé au client afin de donner une flexibilité d'utilisation et une possibilité future d'amélioration du projet.

## Etat d'avancement de la simulation:

En ce qui concerne Proteus, le schéma est finalisé.    

![Schéma Proteus](http://i.imgur.com/MbGR9cL.png)

Nous avons premièrement utilisé un ampli-op _LM741_ afin d'amplifier le signal de la sonde de température (_LM35_).      
Celui-ci permet en effet d'avoir une bien meilleure précision en faisant passer le range _[0 - 1V]_ à un range _[0 - 5V]_ 
\(le _PIC 14F458_ travaille sur **5V** ndlr).      
En effet, en utilisant une résistance R3 de 4kOhm et une autre R2 de 1kOhm, nous obtenons un gain de 5X : `Gain = 1 + 4/1`

Ensuite, nous avons utilisés une 555 afin de faire clignoter la led rouge en cas d'alerte. Il est en effet, de plus propre d'utiliser le matériel que nous avons à disposition et que nous avons de plus étudier au cours plutôt que de gérer le clignotement de manière logiciel.         
     
La _555_ dispose de **2 résistances** (_1k_ et _100k_) ce qui permet d'avoir un rapport de forme de _+/- 50%_. Par conséquent, le temps haut (led allumée) est égale au temps bas (led éteinte).     
Cette puce dispose également d'un **condensateur** _5µF_ qui permet, associé aux résistances d'obtenir un fréquence de _1Hz_, soit un clignotement toute les secondes.

Par ailleurs, nous avons utilisé un seul décodeur BCD (pour 2 afficheurs) qui, associé avec 2 transistors, permet de multiplexer les 2 chiffres de la température (à savoir les dizaines et les unités). Afin d'obtenir un affichage fluide, nous jouons sur la persistance rétinienne, en effet, les écrans allumés / éteins à la fréquence de _100Hz_ (soit un temps de _10ms_). A cette fréquence, l'oeil est incapable de remarquer le clignotement des écrans.     

Toutefois, il est important de noter que cette dernière affirmation n'est vraie seulement en condition réelle. Lors de la simulation sur Proteus, nous n'avons pas été capable d'obtenir un affichage fluide dû à la lenteur de cette première. D'ailleurs, souvent, un message d'avertissement apparaît dans Proteus indiquant que la simulation ne fonctionne pas en "temps réel" dû à une surcharge du processeur.     
 
## Etat d'avancement de la programmation:

### Contrôleur PIC (C): 

Pour programmer le contrôleur, nous avons utiliser **CCS**, un compilateur C.
Celui-ci dispose d'une fonction plutôt intéressante, le PIC Wizard qui permet d'initialiser facilement le contrôleur de notre PIC sans devoir le faire "manuellement" dans le code C.

Pour l'instant, le code servant à la simulation (clignotement / allumage des LEDS, lecture / affichage de la température) est complet et fonctionne.         
Par contre, le code servant à la communication avec l'interface JAVA n'est pas complet.        
_C'est pourquoi nous avons dans un premier temps hardcodé le seuil de température._

Premièrement, on lit l'entrée du convertisseur analogique/numérique.      
Toutefois, il faut faire attention à plusieurs points :    

- `sonde2.h` nous indique que l'entrée ADC est codée sur **10bits** : `#device ADC=10`.
- **10bits**, ça veut dire que nous recevons un nombre entre 0 et 1023.
- Nous voulons travailler sur un range entre **0°C et 100°C**.
- N'oublions pas que nous travaillons sur une tension de **5V**.

La formule est donc la suivante `((ADC * 5 * 1024) / 100)` où `ADC: entrée du CAN, 5: 5V, 1024: 2^10`.     
Or **5 * 1024 / 100** correspond à la constante **0.48875855327**.     
C'est pourquoi celle-ci figure dans le code du contrôleur. 


Deuxièmement, on vérifie quelle LED il faut allumer / faire clignoter.
Pour cela, si la température passe un certains seuil, on met la sortie de la LED verte au niveau bas et celle de la LED rouge au niveau haut. le circuit 555 s'occupe de faire clignoter la bonne LED.
Par contre, si la température ne dépasse pas ce seuil, on place simplement la sortie de la LED verte à l'état haut.     
Cette dernière, à l'état haut, place le **circuit 555 en mode reset**, la LED rouge est donc constamment éteinte lorsque l'autre est allumée.

Troisièmement, il faut envoyer à la sortie d _(output_d)_ la température. 
Pour rappel, on utilise seulement un décodeur donc il faut envoyer par intervalle les dizaines puis les unités.

a) On récupère les dizaines et les unités de notre température :     
    - **dizaines** : `temperature / 10 % 10`.     
    - **unités** : `temperature % 10`.     
 
b) On envoie d'abord les dizaines à la _sortie d_.             
c) On allume l'afficheur des dizaines en plaçant à **l'état haut** la sortie allant vers le transistor relié à cet afficheur.     
d) On éteint l'afficheur des unités en plaçant à **l'état bas** la sortie allant vers le transistor relié à cet afficheur    
e) On laisse le nombre affiché pendant 10ms : `delay_ms(10)`.

f) On suit le même schéma que les étapes b, c, d, e pour l'affichage des unités. 