* solder resistor to the board
* solder transistor to the board
* solder connector to the board

### resistor calculation
resistor for the color. [See here for more details](http://www.electronique-radioamateur.fr/elec/schema/commande-led.php)
(input voltage - current drop of the transistor + current drop of the led)/(number of led * current of the led )
(12 - 2,5 + 3)/(16 * 0,02)=39 ohms

the nearest standard resistor is a 47ohm resistor.

resistor for the command

(output voltage of the arduino - current drop of the transistor)/(number of led * current of the led) * DC current gain of the transistor

(5 - 2,5)/(16 * 0,02) * 750 = 5859 ohms we took a 3kohms resistor to have a good saturation. [See online calculator](http://nononux.free.fr/index.php?page=elec-brico-outils#!elec-brico-outil-transistor-bipolaire-commutation)

[next finish the lamp](Finish-lamp)

[back to walkthrough](Walkthrough)