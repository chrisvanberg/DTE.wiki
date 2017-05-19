<img src="https://docs.chrisv.be/dte/dte.svg" alt="DTE Logo" width="100%" height="144">

___
# DTE ( Digital Temperature Equipment )
[EPHEC](http://www.ephec.be/cours-du-jours/nos-formations/informatique-3) - 2016/17 - T207 Digital Electronics, signal management. - Group 05

## Final report of [DTE v1.0](https://github.com/KeydownR/DTE/releases/tag/v1.0) :

### Team
- **Chris Van Waesberghe** ([contact@chris.be](mailto:contact@chrisv.be)) - JAVA
- **Nathan Dolinski** ([n.dolinski@students.ephec.be](n.dolinski@students.ephec.be)) - PROTEUS / EAGLE
- **Mathieu Rousseau** ([m.rousseau@students.ephec.be](m.rousseau@students.ephec.be)) - PROTEUS / EAGLE / CCS
- **Amélie Courtin** ([a.courtin@students.ephec.be](a.courtin@students.ephec.be)) - WELDS / JAVA

### PCB description and instructions : 

#### Description 
The temperature is measured by a temperature sensor (_LM35_).
We used an _LM741_ amplifier to amplify the signal from the temperature probe (_LM35_).
This allows such a better accuracy by passing the range _[0 - 1V]_ to a range _[0 - 5V]_ (the PIC _18F458_ works on `5V`).
Indeed, using a resistor R3 of 4kOhm and another R2 of 1kOhm, we obtain a gain of 5X: `Gain = 1 + 4/1`

We chose to focus on management by electronics rather than by software being given the framework of the course and thus to use the material that we had available and that we were able to study during the courses.
Thus, we used a 555 in order to make the red led flash in case of alert.
A Nand allows to pass the 555 in the `reset` mode _(which turns off the red led)_  when the green led is on.        

The _555_ has **2 resistors** (_1k_ and _100k_) which allows to have a form ratio of _+/- 50%_. Therefore, the high time (led on) is equal to the low time (led off).
This chip also has a _5μF_ **capacitor** which allows the resistors to obtain a frequency of 1Hz, or one blink every second.

In addition, we have used a single BCD _4511_ decoder (for 2 displays) which, coupled with 2 transistors, allows multiplexing of the 2 digits of the temperature (ie tens and units). In order to obtain a fluid display, we play on the retinal persistence, indeed, the screens turned on / off at the frequency of _100Hz_ (time of _10ms_). At this frequency, the eye is unable to notice the blinking of the screens.

Finally the max232 can convert the `5V` of the circuit into `12V` to the serial port and vice versa.

###### Manual
In order to use the PCB, simply connect the power supply terminal of the card in the upper left corner to `+5V/0V` (Ground) and the other terminal of the amplifier to `+15V/-15V`.

Then, simply connect the serial cable between the serial port of the PCB and a computer containing the JAVA interface that allows control of the PCB.

On this interface it is possible to modify the temperature alert threshold but also to see the current temperature of the room (in addition to the display on the 7 segments) in which you are located and the alert level .

### Schemes:
###### Proteus
![Schéma Proteus](http://i.imgur.com/MbGR9cL.png)
###### Eagle - Schematic
![Schématic](http://i.imgur.com/YBlt66G.png)
###### Eagle - Board
![Schéma Board](https://dte.chrisv.be/board.png)

### Tests carried out and their results
We first tested the simulation circuit on `Proteus` only with the C code compiled in `.hex` format. The code did not yet contain the part that communicates with the Java interface.

This allowed us to notice that the display worked well and displayed the right temperature and that the signal LEDs were working as expected.

Then we tested a second time in simulation but this time with the full C code. We also used Virtual Serial Port Simulator (`VSPE`) to simulate a serial connection between the plate and the Java interface and `Terminal Emulator` to simulate sending and receiving data to / from the Java interface.
The latter was at that time, being finalized.
This allowed us to see that there was a problem with the C code which caused us not to receive the `threshold` from the Java interface and thus to correct this problem.
We also found a bug in Terminal Emulator. Indeed, there are 2 "fields" one can write text that will be sent to the plate. Only one of these two fields sends the threshold data "badly" which, in the form of a string (except for the first sending), results in the latter once converted to an integer value of 0 (the threshold is sent under Form of a string that is converted into an integer).
We originally thought the problem was at Code C level but it was not.

Concerning the code of the JAVA interface, we have carried out unit tests on the model of our application in order to make sure that the processing and storage of the information sent by the controller is carried out correctly and without processing error.

### Compliance with the specifications
The probe operates in the temperature range from 0 ° C to 100 ° C.
The use of the probe for negative temperatures has not been implemented.
When the temperature reaches or exceeds a `T` threshold, an alert LED (red) flashes, otherwise a green LED remains permanently on.
The temperature is displayed on 2 multiplexed 7-segment common cathode displays.

Concerning the JAVA interface, all the points mentioned in the specifications have been implemented.

### Problems encountered and their solutions

###### First problem 
The realization of the PCB under EAGLE was particularly difficult. Indeed it was not easy to correctly place all the components on the plate while optimizing the routing. Initially we had an optimization of the routing between 60% and 70% and thus many tracks could not be traced. This caused us to lose a little time (about 1 week).

We finally noticed that the problem came from the fact that the _schematic_ was not realized in the sense that the components were not placed in an optimized way.

So we rewrote a lot of the _schematic_ in order to better place the components and then after several `trial errors` we managed to have a routing of` 100% `.  
Finally we used the site [www.eurocircuits.com](www.eurocircuits.com) which allowed us to verify that the PCB had no problem (roads too close to each other, ...) . This let us to detect and correct fifty errors.

###### Second problem 
We unfortunately sent the wrong version of the PC to A.Dewulf. Indeed, the project was on Github and the bash (terminal) indicated that the last version of the branch containing the `board` was retrieved. Only, it was not the case but we only noticed it at the reception of the PCB. Result, we have a plate without ground plane.

There were not so many solutions to this problem. One of it would have been to order a new PCB (the good this time) but the time was too limited because we had to place and weld all the components and test the plate to see if the plate works.

###### Third problem
We had to use the `TinyBootloader` software to load the code (.hex) into the peak. However, the software did not recognize the peak, a problem that was found to be general to most groups. Perhaps a problem due to the cable we buy or a driver problem, we do not know too much.
The solution was to go to Mr. A. Dewulf to inject the code into our micro-controller.

### Limitations and improvements

The PCB is quite small, it is difficult on the one hand to place all the components in an optimized manner but especially to enlarge the tracks. Some tracks are therefore quite small which make them fragile but also more prone to heat which tends to distort them.

For now, negative temperatures are not supported. However, the probe (LM35) does support the negative temperatures. An improvement would be to go modify the C code in order to support them.
We could also retrieve the temperature in a `float` rather than an` int` in order to support the half degrees and thus gain in precision.

Concerning the JAVA interface, we had imagined the implementation of a graph to show the evolution of the temperature over time. Currently, each temperature change and alert level is recorded in a history. There is only the "visual" part to implement in order to achieve this improvement.

The interface is realized according to the MVC pattern. A console interface was also planned, however we had to concentrate on compliance with the specifications in order to complete the project on time.