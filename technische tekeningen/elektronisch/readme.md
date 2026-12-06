# Elektronisch ontwerp – LF-01 line follower

Deze map bevat het elektronische ontwerp van de line follower: het schema, de PCB-layout (KiCad) en de productiebestanden.

## Bestanden

| Bestand | Inhoud |
|---|---|
| [`Schema.svg`](Schema.svg) | Elektrisch schema (export uit KiCad) |
| [`linefollower.kicad_pcb`](linefollower.kicad_pcb) | PCB-ontwerp (KiCad-bronbestand) |
| [`LF-01_gerbers.zip`](LF-01_gerbers.zip) | Gerber- en boorbestanden voor productie |
| [`PCB_top.png`](PCB_top.png) | Afbeelding van de bovenkant van de PCB |
| [`PCB_bottom.png`](PCB_bottom.png) | Afbeelding van de onderkant van de PCB |

## PCB-specificaties

- 2 lagen
- Afmetingen: 80 × 100 mm
- Bescherming tegen ompolen met een P-MOSFET

## Schema

![Elektrisch schema](Schema.svg)

## PCB-layout

### Bovenkant

![PCB bovenkant](PCB_top.png)

### Onderkant

![PCB onderkant](PCB_bottom.png)

## Pinmap (Arduino Nano)

| Pin | Functie |
|---|---|
| A0 – A7 | Lijnsensoren (8 kanalen) |
| D13 | IR-leds van de sensorarray aan/uit |
| D3 | Drukknop |
| D5, D6, D9, D10 | Motoren (PWM-ingangen motordriver) |
| D8 | EEP – enable/sleep van de motordriver |
| D7 | ULT – foutmelding (fault) van de motordriver |
| D11, D12 | HC-08 Bluetooth-module |
| D2, D4 | Koplampen |

> Let op: deze pinmap hoort bij de **PCB-versie** van de code. De breadboardversie gebruikt andere pinnen.

## Productie

Upload `LF-01_gerbers.zip` zoals hij is bij een PCB-fabrikant (bijvoorbeeld JLCPCB of PCBWay). Kies 2 lagen; de fabrikant leest de afmetingen van 80 × 100 mm zelf uit de gerbers.
