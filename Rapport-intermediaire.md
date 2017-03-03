# Rapport Projet Electronique
### Groupe 5 composé de :
- Nathan Dolinski
- Mathieu Rousseau
- Christophe Van Waesberghe
- Amélie Courtin

## Objectifs:

## Répartition du travail:

## Schéma:

## Etat d'avancement générale:

## Etat d'avancement de la simulation:

En ce qui concerne Proteus, le schéma est finalisé.    

Nous avons premièrement utilisé un ampli-op _LM741_ afin d'amplifier le signal de la sonde de température (_LM35_).
Celui-ci permet en effet d'avoir une bien meilleure précision en faisant passer le range [_0 - 1V_] à un range [_0 - 5V_] 
\(le _PIC 14F458_ travaille sur **5V** ndlr).    

Ensuite, nous avons utilisés une 555 afin de faire clignoter la led rouge en cas d'alerte. Il est en effet, de plus propre d'utiliser le matériel que nous avons à disposition et que nous avons de plus étudier au cours plutôt que de gérer le clignotement de manière logiciel.
La _555_ dispose de **2 résistances** (_1k_ et _100k_) ce qui permet d'avoir un rapport de forme de _+/- 50%_. Par conséquent, le temps haut (led allumée) est égale au temps bas (led éteinte). 
Cette puce dispose également d'**un condensateur** _5µF_ qui permet, associé aux résistances d'obtenir un fréquence de _1Hz_, soit un clignotement toute les secondes.

Par ailleurs, nous avons utilisé un seul décodeur BCD (pour 2 afficheurs) qui, associé avec 2 transistors, permet de multiplexer les 2 chiffres de la température (à savoir les dizaines et les unités). Afin d'obtenir un affichage fluide, nous jouons sur la persistance rétinienne, en effet, les écrans allumés / éteins à la fréquence de _100Hz_ (soit un temps de _10ms_). A cette fréquence, l'oeil est incapable de remarquer le clignotement des écrans.
Toutefois, il est important de noter que cette dernière affirmation n'est vraie seulement en condition réelle. Lors de la simulation sur Proteus, nous n'avons pas été capable d'obtenir un affichage fluide dû à la lenteur de cette première. D'ailleurs, souvent, un message d'avertissement apparaît dans Proteus indiquant que la simulation ne fonctionne pas en "temps réel" dû à une surcharge du processeur.

## Etat d'avancement de la programmation:
