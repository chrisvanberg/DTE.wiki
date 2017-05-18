<img src="https://dte.chrisv.be/dte.svg" alt="DTE Logo" width="100%" height="144">

___
# DTE ( Digital Temperature Equipment )
[EPHEC](http://www.ephec.be/cours-du-jours/nos-formations/informatique-3) - 2016/17 - T207 Digital Electronics, signal management. - Group 05

## Components

### Probe (LM35)
The probe is directly calibrated in `celsius degrees`. The output voltage is linearly proportional to the temperature (10mV / ° C) at the input.
The accuracy is of the order of `half degree` (at 25 ° C) and the temperature can be captured in a range of `-55 ° `C to `150 ° C`.
Finally, this probe operates between `4V` and `30V`.

### PIC (18F458)
The PIC is a 8-bit microcontroller.
Operates between `-40 ° `C and `125 ° C` and a voltage of `2V` and `5.5V`.
The max clock frequency is `40Mhz` _(we have it running at 20Mhz)_.
It has 8 `analog-to-digital` converter channels and the resolution of this converter is `10bits`.
It also has 4 timers (`1` of 8 bits and `3` of 16 bits) as well as a `32kb` flash memory.

### NE555
Integrated circuit used as a timer.
It contains `23` transistors,` 2` diodes and `16` resistors but also` 2` comparator`, '1` inverter and `1` RS flip-flop.

The 555 can be operated in 3 different montages, `monostable`,` astable` and finally `bistable` _(we used the astable mounting to flash the alert led)_

It operates between a voltage of `5V` and `15V`.

### NANDS (SN74LS00N)
The 74AC00 is composed of `4` Nands (2 input - 1 output / Nand).
Operates between `2V` and` 6V` and a temperature between `-0°C` and `70°C`.

### MAX232CPE
Each input received from the serial port (RS232) is converted to TTL `5V`
Operates with a voltage of 5V and its speed can reach `120kb / s`.

### Decoder (4511)
The decoder supply voltage is between `2V` and `5.5V`
The output current is `7.5mA`.

The operating temperature is between `-55°C` and `125°C`.

### 7-segment displays with common cathode
This means that the common cathode is connected to ground, and each segment is supplied with a positive voltage

### Ampli-op (LM741)
Operates with a voltage of `+/- 15V`.
The operating temperature is between `-55 ° C` and `125 ° C`.