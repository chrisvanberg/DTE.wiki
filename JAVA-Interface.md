<img src="https://docs.chrisv.be/DTE/DTE.svg" alt="DTE Logo" width="100%" height="144">

<img src="https://docs.chrisv.be/dte/dte.svg" alt="DTE Logo" width="100%" height="144">

___
# DTE ( Digital Temperature Equipment )
[EPHEC](http://www.ephec.be/cours-du-jours/nos-formations/informatique-3) - 2016/17 - T207 Digital Electronics, signal management. - Group 05

## JAVA Interface

### Specifications
* **JAVA Interface** : 
   * Must display whether an alert is in triggered or not.
   * Must be able to send to the PIC the value of the threshold temperature which the alert is triggered.
   * It communicates with the PIC via the RS232 port on the PC.
     * The API "[RxTx] (http://users.frii.com/jarvi/rxtx/)" will be used to control the RS232 port in java ([WIKI] (http://rxtx.qbang.org/wiki /index.php/Main_Page))

### Implementation
* The JAVA interface is implemented by following the MVC pattern.
  * A console interface (Not implemented yet)
  * A graphical interface
* For both interfaces, the following information will be displayed
  * Current temperature
  * Alert threshold
  * COM port
  * Alert level display
  * Status of the connection
* Possible interaction
  * Change the alert threshold
  * Connect to a selected COM port

The documentation is available here: [https://dte.chrisv.be](https://dte.chrisv.be)
