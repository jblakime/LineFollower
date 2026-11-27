# Instructable – LF-01 Line Follower

Stappenplan om de LF-01 na te bouwen, vertrekkend van de bill of materials (BOM) en de technische tekeningen. Alle bestanden (BOM, Gerbers, KiCad-project, STL/STEP-bestanden en code) staan in `LF-01_line_follower.zip`. De pinmap, schroevenlijst en printinstellingen staan in `README.md`.

## Inhoud

- [Stap 0 – Bestellen](#stap-0--bestellen)
- [Stap 1 – Componenten testen](#stap-1--componenten-testen)
- [Stap 2 – PCB solderen](#stap-2--pcb-solderen)
- [Stap 3 – 3D printen](#stap-3--3d-printen)
- [Stap 4 – Motoren voorbereiden](#stap-4--motoren-voorbereiden)
- [Stap 5 – Mechanische montage](#stap-5--mechanische-montage)
- [Stap 6 – Bedrading](#stap-6--bedrading)
- [Stap 7 – Modules plaatsen](#stap-7--modules-plaatsen)
- [Stap 8 – Code compileren en uploaden](#stap-8--code-compileren-en-uploaden)
- [Stap 9 – Eerste test](#stap-9--eerste-test)
- [Stap 10 – Kalibreren en rijden](#stap-10--kalibreren-en-rijden)

## Stap 0 – Bestellen

1. Bestel de componenten uit de BOM, zoveel mogelijk bij dezelfde leverancier (Tinytronics).
2. Bestel de PCB bij JLCPCB met `LF-01_gerbers.zip`: 2 lagen, 80 × 100 mm, matzwart soldeermasker, ENIG-afwerking. Gebruik enkel de nieuwste Gerber-versie.
3. De onderdelen op de PCB soldeer je zelf. De weerstanden zijn SMD 1206; through-hole weerstanden op de 1206-pads werken ook.

## Stap 1 – Componenten testen

1. Test elk component apart op een breadboard met de proof-of-concept sketches (motoren + DRV8833, sensor, HC-08, START-knop met interrupt).
2. Test de DRV8833 eerst met twee leds in plaats van motoren.
3. Monteer de sensor op een vaste hoogte (2–3 mm) en controleer met `r` dat je een duidelijk verschil ziet tussen zwart en wit.

## Stap 2 – PCB solderen

Soldeer van laag naar hoog:

1. Weerstanden.
2. Leds: witte koplampen (D2 links, D4 rechts) en groene power-LED. Kathode (korte poot, platte kant) volgens de silkscreen.
3. START-knop: werkt in elke stand, zolang hij plat in de 4 gaten zit.
4. Condensator 100 µF (≥ 16 V, diameter 6,3 mm): de streep (−) aan de gearceerde helft van de footprint.
5. Female headers voor de Nano, DRV8833, HC-08 en de sensorheader.
6. JST-batterijconnector en ON/OFF-schakelaar.
7. Controleer met een multimeter op doorgang dat VBAT en GND niet kortgesloten zijn.

## Stap 3 – 3D printen

Print het achterframe (motorhouders + batterijhouderbevestiging) en de spoiler. De STL- en STEP-bestanden zitten in de zip; de STEP-bestanden kan je gebruiken als je zelf aanpassingen wilt maken. Printinstellingen: zie `README.md`.

## Stap 4 – Motoren voorbereiden

1. Soldeer op elke N20-motor een rode draad aan de +-aansluiting en een blauwe aan de andere.
2. Optioneel: soldeer een keramische condensator van 100 nF over de motoraansluitingen (minder storing op de Nano en Bluetooth).
3. Klem de motoren in de kanalen van het achterframe. Is de passing te krap, vijl dan gelijkmatig aan beide kanten bij.

## Stap 5 – Mechanische montage

1. Monteer het achterframe met de motoren onder de PCB.
2. Monteer de batterijhouder (4 bevestigingsgaten) boven de as.
3. Monteer de sensor op M3 × 20 mm afstandsbussen. De koppen van de nylon schroeven onderaan dienen als glijders, zodat de IR-rij 2–3 mm boven de grond hangt.
4. Monteer de spoiler.
5. Gebruik de schroeven uit de schroevenlijst in `README.md`.

## Stap 6 – Bedrading

1. **Motoren:** rode draad naar OUT1, blauwe naar OUT2. Linkermotor aan M1 (J6, links), rechtermotor aan M2 (J7, rechts).
2. **Sensor:** verbind met 11 losse dupontdraden in de volgorde GND, IR, D1 … D8, VCC. Volg de labels op de onderkant van de PCB (een platte kabel moet een halve slag krijgen).
3. **Batterijhouder:** naar de JST-connector, **ROOD = +, ZWART = −**.

> [!CAUTION]
> Controleer de polariteit van de batterijhouder twee keer voor je de batterijen insteekt.

## Stap 7 – Modules plaatsen

1. Zet de schakelaar uit, steek de batterijen in en zet de schakelaar aan zonder modules. Meet de spanning op de VIN-pin van de Nano-header (7–8,4 V). Zet de schakelaar weer uit.
2. Steek de Nano in zijn header volgens de silkscreen.
3. Steek de DRV8833 in met de chip naar boven.
4. Steek de HC-08 in. Controleer eerst dat de VCC-pin van de module in het gat met VCC komt: de module past in beide richtingen.

## Stap 8 – Code compileren en uploaden

1. Installeer de [Arduino IDE](https://www.arduino.cc/en/software) (2.x).
2. Zet `line_follower_pid.ino` in een map met dezelfde naam (`line_follower_pid/`) en open het bestand.
3. Kies **Tools → Board → Arduino Nano** en **Processor → ATmega328P**. Lukt het uploaden niet, kies dan **ATmega328P (Old Bootloader)**.
4. Verbind de Nano via USB, kies de juiste COM-poort en klik op **Upload**.
5. De HC-08 zit op D11/D12 (SoftwareSerial) en mag dus ingeplugd blijven tijdens het uploaden.

## Stap 9 – Eerste test

1. Zet de robot op een blokje zodat de wielen vrij draaien, en zet hem aan. De power-LED, de leds van de Nano en de HC-08 moeten branden.
2. Maak verbinding met de app en stuur `?` (zie [GEBRUIKSAANWIJZING.md](GEBRUIKSAANWIJZING.md)).
3. Stuur `b80` en daarna `s`. Beide wielen moeten vooruit draaien. Draait een wiel achteruit, zet dan `LEFT_MOTOR_REVERSED` of `RIGHT_MOTOR_REVERSED` op `true` in de code en upload opnieuw. Stuur `s` om te stoppen.
4. Stuur `r` boven wit en boven zwart. Zijn de waarden boven zwart lager, zet dan `BLACK_IS_HIGH = false`.

## Stap 10 – Kalibreren en rijden

1. Print het parcours en zet de robot erop.
2. Kalibreer met `c` (zie [GEBRUIKSAANWIJZING.md](GEBRUIKSAANWIJZING.md#kalibratie)).
3. Stel de beginwaarden in: `b80`, `p0.03`, `i0`, `d0`.
4. Stuur `s` of druk op de START-knop. Stuurt de robot van de lijn weg in plaats van ernaar, zet dan `SENSOR_ORDER_REVERSED = true`.
5. Tune de waarden stap voor stap volgens de [gebruiksaanwijzing](GEBRUIKSAANWIJZING.md#settings). Zet de beste waarden daarna als standaard in de code.
