Welcome to the Ampera-Volt-Inverter wiki!

Siegeljb Notes and Issues.

R2 for the 3.3 V converter is too low, it should be 14k ohm not 8.2 for the R109 on the schematic (00ps that is a 5V regulator, AOK)
R2=R1/(Vout/0.81-1)=43e3/(5/.81-1)

Need to add a 10 nF capacitor between the BS and SW pins.