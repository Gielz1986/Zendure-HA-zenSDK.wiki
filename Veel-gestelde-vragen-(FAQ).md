### Hoe zou mijn NOM er uit moeten zien als alles goed geconfigureerd is?
Is het niet zoals onderstaande grafiek dan is de fout 9/10 keer dat je P1 geen 1 seconden data heeft of überhaupt geen data genereert.

![alt](https://github.com/Gielz1986/Zendure-HA-zenSDK/blob/main/Images/NOM.png)

***

### Ik wil juist meer/minder opladen of ontladen en dus een correctie toepassen.
In de Zendure zenSDK (Gielz) automatisering zit op veel plekken {% set correctie = -2 %} bij ontladen en bij laden {% set correctie_export = 40 %} en deze kun je bij ontladen een min waarde bijvoorbeeld -50 geven dan is het doel -50 watt. Kijk gewoon even in de nacht of je vind dat er 5 of 10 watt af moet en speel een beetje met deze waarde. Heb je grotere afwijkingen dan 50 watt bij ontladen dan is dit niet de oplossing maar is de configuratie fout.

***

### Ik wil niet op 2400 maximaal opladen of ontladen. Wat nu?
In de Zendure zenSDK (Gielz) automatisering zit op veel plekken {% set cap = 2400 %} en deze kun je aanpassen naar wat jij wilt. Hij zal nooit meer kunnen ontladen en opladen dan wat jij in de app als maximum hebt ingesteld. Daarom is de beste optie om dit eenmalig goed in te stellen bij installatie in de APP.

***

### Kan ik nu mijn 2400 AC blokkeren van het internet.
Ja zeker het draait 100% lokaal en jij bent de baas.

![alt](https://github.com/Gielz1986/Zendure-HA-zenSDK/blob/main/Images/offline.png)

***

### Zendure zenSDK (Gielz) staat op 1-4 seconden kan deze ook naar 1-3 seconden?
Optimale is hier op dit moment 1-4 seconden maar wees vrij om dit aan te passen. Wat je zult zien dat het vermogen van de batterij en de P1 out of sync gaan lopen en het een golfbeweging gaat worden op je P1. Bij bijvoorbeeld de Homewizard PiB hanteren ze standaard 2-4 seconden.

***

### Werkt deze API via het Flashgeheugen of het RAM geheugen?
Hij kijkt elke 4 seconden of hij niet toevallig naar het Flashgeheugen gaat wegschrijven. Als dit het geval is zet de Zendure zenSDK (Gielz) automatisering dit goed tenzij je in de Standby modus staat. In de Standby modus moet smartmode uit staan om te voorkomen dat hij permanent 15-30 watt gaat terugleveren.


**Zendure support**

`For the device, each time the output mode is switched, it will be written to the flash. Why is it written? It is designed to ensure that the device can maintain the last state after power failure. For the new 2025 products, you can find a property called smartMode. Once the value is 1, the ac mode setting will no longer be written to the flash, so the flash life will be much longer.
Therefore, for linkage in ct mode, smartmode will be 1, and acmode can be set repeatedly to achieve a balance in overall household energy input and output.`

***

### De sensoren zijn soms allemaal niet beschikbaar. API lijkt offline
Dit kan 2 oorzaken hebben. Of de signaalsterke sensor geeft zwak of slecht aan en je zal het WIFI signaal moeten verbeteren. Of je gebruikt meerdere API calls door bijvoorbeeld de ZenSDK te draaien + de Zendure HA (Fireson).[br][br]