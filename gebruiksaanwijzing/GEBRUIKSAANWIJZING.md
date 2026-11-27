# Gebruiksaanwijzing – LF-01 Line Follower

## Inhoud

- [Opladen / vervangen batterijen](#opladen--vervangen-batterijen)
- [Aan- en uitzetten](#aan--en-uitzetten)
- [Draadloze communicatie](#draadloze-communicatie)
  - [Verbinding maken](#verbinding-maken)
  - [Commando's](#commandos)
- [Kalibratie](#kalibratie)
- [Settings](#settings)
- [Start/stop-knop](#startstop-knop)
- [Statusleds en foutmeldingen](#statusleds-en-foutmeldingen)

## Opladen / vervangen batterijen

De robot werkt op twee 18650 Li-ion cellen in serie (2S: 7,4 V nominaal, 8,4 V volgeladen). Laad de cellen enkel op met een lader die specifiek voor 18650 (Li-ion) cellen ontworpen is.

- Zet de ON/OFF-schakelaar altijd **uit** voor je batterijen insteekt of verwijdert.
- Let op de polariteit: de + van de cel naar de + in de houder. De PCB heeft een beveiliging tegen ompolen, maar reken er niet op.
- De snelheid van de robot hangt af van de batterijspanning. Tune en rij daarom altijd met volgeladen cellen, anders kloppen je instellingen niet meer.

## Aan- en uitzetten

De ON/OFF-schakelaar onderbreekt de batterijspanning naar de Nano (VIN) en de motordriver. Na het aanzetten brandt de groene power-LED en stuurt de robot `Line follower ready.` via Bluetooth. De robot start nooit vanzelf: hij wacht altijd op een startcommando of de START-knop.

## Draadloze communicatie

### Verbinding maken

De robot gebruikt een HC-08 module. Die werkt met Bluetooth Low Energy (BLE 4.0) en is dus compatibel met zowel Android als iPhone. Op Android gebruik je de app **Serial Bluetooth Terminal** (Google Play Store). Op iPhone werkt een BLE-terminal-app zoals LightBlue.

1. Zet Bluetooth (en op Android ook locatie) aan op je gsm.
2. Open Serial Bluetooth Terminal → menu → **Devices** → tabblad **Bluetooth LE** → **Scan**.
3. Kies **HC-08** en druk op verbinden. Het lampje op de HC-08 stopt met knipperen zodra de verbinding er is.
4. Zet in **Settings → Send** de newline op **CR+LF**. Elk commando moet met een newline eindigen.

> [!TIP]
> Zet `s`, `?` en `r` op de macroknoppen (M1, M2, M3) van de app. Zo heb je start/stop altijd met één tik bij de hand.

### Commando's

Typ alleen het commando en druk op verzenden: kleine letters, geen spaties of `=`, en een punt als decimaalteken (`p0.04`, niet `p0,04`).

| Commando | Voorbeeld | Functie |
|---|---|---|
| `s` | `s` | Start/stop: start als de robot stilstaat, stopt als hij rijdt |
| `c` | `c` | Kalibratie van 5 seconden (zie [Kalibratie](#kalibratie)) |
| `r` | `r` | Toont de 8 sensorwaarden (0–1023, hoog = zwart) |
| `p<waarde>` | `p0.2` | Stelt Kp in (proportioneel) |
| `i<waarde>` | `i0.01` | Stelt Ki in (integrerend) en zet de integraal terug op 0 |
| `d<waarde>` | `d1` | Stelt Kd in (differentiërend) |
| `b<waarde>` | `b190` | Stelt de basissnelheid in (PWM), begrensd door `MAX_PWM` in de code |
| `?` | `?` | Toont de status (`RUNNING`/`STOPPED`, eventueel `DRIVER FAULT`), alle instellingen en de commandolijst |

Na `p`, `i`, `d`, `b`, `s` of `?` antwoordt de robot met de huidige instellingen, zodat je ziet dat de wijziging is doorgekomen. Bij een onbekend commando antwoordt hij met de commandolijst.

> [!IMPORTANT]
> Instellingen worden niet bewaard. Na een reset of uitschakelen gaat de robot terug naar de standaardwaarden bovenaan de sketch. Heb je goede waarden gevonden, zet ze dan in de code en upload opnieuw.

## Kalibratie

### Uitleg kalibratie

Geen twee IR-sensoren zijn gelijk: door kleine verschillen in hoogte, LED-sterkte en omgevingslicht geeft elke sensor een andere waarde op zwart en op wit. Tijdens de kalibratie onthoudt de robot per sensor de laagste (wit) en hoogste (zwart) waarde. Daarmee schaalt hij elke sensor naar hetzelfde bereik. Zo kan hij uit de 8 sensoren een nauwkeurige lijnpositie berekenen (gewogen gemiddelde), en dat is de fout die de PID-regelaar gebruikt.

### Kalibreren

1. Zet de robot op het parcours, zet hem aan en maak verbinding.
2. Stuur `c`. De koplampen knipperen snel zolang de kalibratie loopt (5 s).
3. Schuif de robot in die 5 seconden rustig zijwaarts heen en weer over de lijn, zodat alle 8 sensoren zowel over het zwart als over het wit gaan.
4. Daarna toont de robot per sensor een min/max. Elk paar moet een paar honderd verschillen. Staat er iets als `880/920`, dan ziet die sensor de lijn niet goed: controleer de hoogte van de sensor (2–3 mm boven de grond).

Kalibreer opnieuw na elke herstart en telkens het licht of het parcours verandert.

## Settings

De laatst geteste stabiele instellingen (prototype, gemeten op het parcours):

| Kp | Ki | Kd | Basissnelheid (`b`) | Snelheid |
|---|---|---|---|---|
| 0.2 | 0 | 1 | 190 | ± 0,65 m/s |

Voor een nieuwe robot begin je veiliger met `b80`, `p0.03`, `i0` en `d0`. De juiste waarden verschillen per robot, dus tune altijd zelf:

1. **Kp:** verhoog in stappen van 20–30% tot de robot op een rechte lijn begint te wiebelen, en ga dan 20–30% terug. Wijkt hij in bochten uit, dan is Kp te laag.
2. **Kd:** verhoog de snelheid tot de robot overshoot in bochten, en voeg dan D toe in kleine stappen (`d0.1`, `d0.2`…). Wordt hij zenuwachtig (snelle kleine schokjes), dan is Kd te hoog.
3. **Snelheid:** verhoog `b` in stappen van 10–20 en stel Kp/Kd telkens wat bij.
4. **Ki:** enkel als de robot blijvend naast de lijn rijdt. Begin met `i0.01`. Slingert hij traag en breed, dan is Ki te hoog.

## Start/stop-knop

De START-knop zit op de PCB en doet hetzelfde als het commando `s`: een keer drukken start de robot, nog eens drukken stopt hem. De knop werkt via een interrupt, dus de robot stopt meteen, ook tijdens het rijden. Stoppen kan dus op twee manieren: de knop indrukken of `s` sturen.

## Statusleds en foutmeldingen

| Led | Betekenis |
|---|---|
| Groene power-LED | Robot staat aan |
| Koplampen snel knipperend | Kalibratie bezig |
| Koplampen aan | Robot rijdt |
| Koplampen uit | Robot staat stil |
| Koplampen afwisselend links/rechts | Fout van de motordriver |
| Lampje L op de Nano continu aan | Normaal: het zit op dezelfde pin als de IR-leds van de sensor |

> [!WARNING]
> **Driverfout:** detecteert de DRV8833 een probleem (overstroom, oververhitting of te lage spanning), dan stopt de robot, stuurt hij `DRIVER FAULT` via Bluetooth en kan hij niet starten tot de fout weg is. Mogelijke oorzaken: een geblokkeerd wiel, een kortsluiting in de motordraden of lege batterijen.
