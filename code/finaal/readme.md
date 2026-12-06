# Code – LF-01 line follower

Deze map bevat twee versies van de PID-code voor de line follower. Ze gebruiken hetzelfde regelalgoritme, maar **andere pinnen**. Kies de versie die past bij jouw hardware.

| Map | Bestand | Voor welke robot |
|---|---|---|
|`line_follower_pid.ino` | Breadboardrobot (prototype) |
|`line_follower_pid_pcb.ino` | Robot op de LF-01-PCB |

> ⚠️ **Gebruik de juiste versie.** Als je de breadboardcode op de PCB zet, stuurt de robot verkeerd en gaan de IR-leds van de sensoren niet aan.

## Verschil in pinnen

| Functie | Breadboard | PCB |
|---|---|---|
| IR-leds sensoren | D2 | D13 |
| Linkermotor | D5, D6 | D9, D10 |
| Rechtermotor | … | D5, D6 |
| Lijnsensoren | … | A0 – A7 |
| Drukknop | … | D3 |
| EEP (enable motordriver) | … | D8 |
| ULT (fault motordriver) | … | D7 |
| HC-08 Bluetooth | … | D11, D12 |
| Koplampen | … | D2, D4 |

De volledige pinmap van de PCB staat in [`technische tekeningen/elektronisch`](../technische%20tekeningen/elektronisch/).

## Uploaden

1. Open het `.ino`-bestand van de juiste versie in de Arduino IDE.
2. Kies bij **Tools → Board** de optie **Arduino Nano**, met als processor **ATmega328P**. Mislukt de upload, probeer dan **ATmega328P (Old Bootloader)**.
3. Kies de juiste COM-poort en klik op **Upload**.

> Bij de PCB-versie: koppel de HC-08 los of zet hem uit tijdens het uploaden als de upload faalt.
