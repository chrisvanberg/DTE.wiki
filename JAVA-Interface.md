<img src="https://docs.chrisv.be/DTE/DTE.svg" alt="DTE Logo" width="100%" height="144">

# Interface JAVA

## Cahier des charges
* **Interface JAVA** : 
  * Doit afficher si une alerte est en cours ou pas. 
  * Doit permettre d’envoyer au PIC la valeur de la température au-delà de laquelle l’alerte est déclenchée.
  * Elle communique avec le PIC via le port RS232 du PC.
    * L’API « [RxTx](http://users.frii.com/jarvi/rxtx/) » sera utilisée pour piloter le port RS232 en java ([WIKI](http://rxtx.qbang.org/wiki/index.php/Main_Page))

## Implémentation
* L'interface JAVA est implémentée en suivant le pattern MVC.
 * Une interface console
 * Une interface graphique 
* Pour les deux interfaces, les informations suivantes seront affiché
 * Température actuelle
 * Seuil D'alerte
 * Port de connection COM
 * Affichage du niveau d'alerte
 * Status de la connection
* Interaction possible
 * Changer le seuil d'alerte
 * Changer le port COM
