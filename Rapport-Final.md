# Rapport Final :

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
![Schéma Board](https://docs.chrisv.be/DTE/board.png)

### Code C

```c
#include <sonde2.h>
#include <math.h>
#include <string.h>
#include <stdlib.h>
#include <LCD.c>

#define CONV_CST 0.48875855327
#define TENS_DISPLAY PIN_E0
#define UNITY_DISPLAY PIN_E1
#define GREEN_LED PIN_C0
#define RED_LED PIN_C1

int treshld = 15;

#int_rda 
void isr() { 
    char treshstr[10];

    // Read string from RS232
    gets(treshstr); 
    
    // convert treshstr in int 
    treshld = atoi(treshstr);
} 

int simpleBCDConverter(value) {
   // Shift tens from 4 bits to the left
   // So we have ([Tens] [Unity]) XXXX XXXX
   return ((value / 10 % 10 << 4) + value % 10);
}

/**
 * Convert a number of 10 bits to its BCD equivalent
 */
void bitsToBCD(int value) {
   int tens = value / 10 % 10;
   int unity = value % 10;

   output_d(tens);
   output_high(TENS_DISPLAY);
   output_low(UNITY_DISPLAY);
   delay_ms(10);

   output_d(unity);
   output_low(TENS_DISPLAY);
   output_high(UNITY_DISPLAY);
   delay_ms(10);
}

/**
 * Check temp level, and switch on the right led
 */
void checkLed(int temp, int treshld) {
   // If temps is greater than treshold
   // Blinking Red LED with 555 (astable)
   if (temp >= treshld) {
      output_low(GREEN_LED);
      output_high(RED_LED);
   } else { // Otherwise, green LED
      output_high(GREEN_LED);
   }
}

void main()
{
   setup_adc_ports(AN0);
   set_adc_channel(0); // A0 connecté à l'entrée analogique
   setup_adc(ADC_CLOCK_INTERNAL);
   setup_timer_0(RTCC_INTERNAL|RTCC_DIV_1|RTCC_8_BIT); // 51,2 us overflow
   setup_timer_1(T1_INTERNAL|T1_DIV_BY_1); // 13,1 ms overflow
   setup_low_volt_detect(FALSE);
   enable_interrupts(GLOBAL);
   enable_interrupts(INT_RDA);
   
   int lastTemperature = -1000;
   int currentTemperature;
   
   // only sends treshold at start
   printf("DTE.tresh:%d\r\n", treshld);

   delay_ms(10);

   while(TRUE) {
      //delay_ms(10);
      // Read the value from A/N converter (10bits [0 => 1023])
      // And convert it to a range from 0 to 100 (°C)
      // 0.48 => (5 / 1023) * 100
      currentTemperature = read_adc() * CONV_CST;
      
      // Check temp level
      checkLed(currentTemperature, treshld);

      // Convert bits to BCD
      // And show temp on 7 segment displays
      bitsToBCD(currentTemperature);
      
      // sends the temperature to JAVA interface when change
      if (currentTemperature != lastTemperature) {
         lastTemperature = currentTemperature;
         printf("DTE.temp:%d\r\n", currentTemperature);
      }
   }
}
```

### Code JAVA
Le code complet de l'interface JAVA est disponible sur notre repo Github : [https://github.com/KeydownR/DTE/](https://github.com/KeydownR/DTE/) 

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

### Caractéristiques techniques 

###### Sonde (LM35)

La sonde est directement calibrée en `degré Celsius`. Le voltage en sortie est linéairement proportionnel à la température (10mV / °C) en entrée.    
La précision est de l'ordre du `demi-degré` (à 25°C) et l'on peut capturer la température sur un range de `-55 °C` à `150 °C`.
Enfin, cette sonde fonctionne entre `4V` et `30V`.

###### PIC (18F458)

Le PIC 18F458 est un microcontrôleur 8bits.
Fonctionne entre une température de `-40 °C` et `125 °C` et une tension de `2V` et `5.5V`.
La fréquence d'horloge max est de `40Mhz` _(nous l'avons fait fonctionner à 20Mhz)_.
Il dispose de 8 canaux convertisseur `analogique-numérique` et la résolution de ce convertisseur est de `10bits`.
Il dispose également de 4 temporisateurs (`1` de 8 bits et `3` de 16 bits) ainsi que d'une mémoire flash de `32kb`.


###### NE555

Circuit intégré utilisé pour la temporisation (minuterie).
Il contient `23` transistors, `2` diodes et `16` résistances mais également `2` ampli-op de type `comparateur`, `1` inverseur et `1` bascule RS.

La 555 peut fonctionner sous 3 montages distincts, `monostable`, `astable` et enfin `bistable` _(nous avons utilisé le montage en mode astable afin de faire clignoter la led d'alerte)_

Elle fonctionne entre une tension de `5V` et `15V`. 

###### NANDS (SN74LS00N)

Le 74AC00 est composé de `4` Nands (2 entrée - 1 sortie / Nand).
Fonctionne entre `2V` et `6V` et une température comprise entre `-0°C` et `70°C`.

###### MAX232CPE

Chaque entrée reçue du port série (RS232) est convertie en TTL `5V`
Fonctionne avec une tension de `5V` et sa vitesse peut atteindre `120kb/s`.

###### Décodeur (4511)

La tension d'alimentation du décodeur se situe entre `2V` et `5.5V`
Le courant de sortie est de `7.5mA`.

La température de fonctionnement se situe entre `-55°C` et `125°C`.

###### Afficheurs 7 segments à cathode commune

Cela signifie que l'on relie la cathode commune à la masse, et on alimente chaque segment par une tension positive

###### Ampli-op (LM741)

Fonctionne avec une tension de `+- 15V`.
La température de fonctionnement se situe entre `-55°C` et `125°C`.

### Planning

| Tâche | Temps | Date de finalisation | Equipe | Resources / Commentaire | Etat |
|:----------------------------|:---------:|:--------------------|:-------------------------|:-----------------------------|:-----------:|
| Simulation | 17 heures | 7 mars 2017 | Mathieu R., Nathan D. | Proteus / CCS | `PASSED` |
| Dessin du PCB | 3 heures | 7 mars 2017 | Mathieu R., Nathan D. | Eagle | `PASSED` |
| Rapport Intermédiaire | 2 heures | 7 mars 2017 | Amélie C., Christophe VW. | Atom (Markdown) | `OK` |
| Code source du PIC | 8 heures | mai 2017 | Mathieu R., Nathan D. | CCS | `OK` |
| Interface Java | 15 heures | mai 2017 | Christophe VW., Amélie C. | Netbeans, RXTX, WindowBuilder, JANSI | `OK` |
| Montage du PCB | 4 heures | mai 2017 | Tous |  | `OK` |
| Documentation Java (JAVADOC) | N/A | mai 2017 | Christophe VW.,  | [https://docs.chrisv.be/DTE/](https://docs.chrisv.be/DTE/) | `OK` |
| Manuel d'utilisation Java | 2 heures | mai 2017 | Christophe VW., Amélie C. | ... | `OK` |
| Soudage | 4 heures | mai 2017 | Amélie C. | ... | ' OK '|
| Test Soudure | 2 heures | mai 2017 | Amélie C. | ... | ' OK ' | 
| Documentation générale | 4 heures | mai 2017 | Tous | ... | `STARTED` |
| Rapport Final | 3 heures | mai 2017 | Tous | ... | `OK` |
| Présentation orale | 4 heures | mai 2017 | Tous | ... | `NOT STARTED` |

- Statuts :  
 - `NOT STARTED`
 - `STARTED`
 - `TESTING`
 - `PASSED` / `OK`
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