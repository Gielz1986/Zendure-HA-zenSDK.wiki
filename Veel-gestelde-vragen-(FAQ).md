### Hoe is deze sturing tot stand gekomen?
**24 Mei 2025** een 2400 AC verkregen met het doel deze lokaal aan te sturen via MQTT. 

**26 Mei 2025** kwam ik er achter dat er bij Zendure gewerkt werd aan een ZenSDK API; 
<img width="834" height="362" alt="image" src="https://github.com/user-attachments/assets/d81b09f4-763d-4a7f-bebd-88a3c1eee0b8" />

<img width="878" height="472" alt="image" src="https://github.com/user-attachments/assets/2f1e4f82-4341-4480-97b0-db9706d3c204" />

Dit had de voorkeur om de simpele reden dat de tussenpersoon MQTT Broker niet meer nodig was.

**O8 Juni 2025** is alles begonnen met het posten van de eerste sturing genaamd NOM 1.0;
https://gathering.tweakers.net/forum/list_message/82632088#82632088 Wat nu uitgebouwd is tot een volwaardig tool om je batterij netjes zelf aan te sturen.

***

### Hoe vaak komen er updates en waar moet ik rekening mee houden?
De visie is om geen tussentijdse updates uit te brengen, maar te werken met maandelijkse releases. Meestal verschijnt de update in de derde week van de maand. Worden er nieuwe features toegevoegd? Dan starten we direct een testtraject waar je actief aan kunt deelnemen. Zo houden we het samen scherp.

Waarom geen updates tussendoor? Omdat “even snel iets live zetten” in de praktijk vaak betekent dat we er gratis extra bugs bij cadeau doen. En hoewel verrassingen leuk zijn op je verjaardag, zijn ze dat een stuk minder in software.

Kortom: liever één goede release per maand dan drie haastklusjes per week. Snel releasen klinkt stoer, maar stabiel releasen is gewoon slimmer.

***

### Waarom is dit geen HACS integratie?
Om een HACS integratie te zijn moet je deze in python schrijven. Voor deze sturing is bewust voor Jinja2 gekozen om een mooie broer te zijn van de officiële HACS integratie. Het grote voordeel is dat je deze sturing makkelijker zelf kan tweaken en daarom is de visie ook 100% zelf controle, 100% zelf aanpasbaar

***

### Hoe zou mijn NOM er uit moeten zien als alles goed geconfigureerd is?
Is het niet zoals onderstaande grafiek dan is de fout 9/10 keer dat je P1 geen 1 seconden data heeft of überhaupt geen data genereert.

![alt](https://github.com/Gielz1986/Zendure-HA-zenSDK/blob/main/Images/NOM.png)

***

### Ik wil zelf de NOM interval die op 5 seconden staat tweaken, kan dit?
Dit kan zeker. Je kunt de automatisering openklikken en de eerste regel geeft de interval aan. Zet deze eens in plaats van op /5 naar /1. Hopelijk word je niet zeeziek van alle p1 wattage golven! Uit analyse van alle P1 data is gebleken dat 5 seconden optimaal is voor een slimme meter die per seconden data aanlevert. Voor een slimme meter die per 10 seconden data aanlevert zou je dit moeten aanpassen.

```
alias: Zendure zenSDK (Gielz)
description: Configuratie Versie April 2026 (20260216)
triggers:
  - seconds: /5
    id: aansturing_trigger
    trigger: time_pattern
```

***

### Rest_command entiteiten worden niet gevonden na het installeren wat nu?
Dit is helaas zo nu en dan een bug bij het installeren van rest_commands. Een aantal keer Home Assistant opnieuw opstarten lost dit probleem op. Daarna zullen ze nooit meer verdwijnen.

<img width="717" height="161" alt="image" src="https://github.com/user-attachments/assets/e4851b9b-bb4f-499b-922f-7572e2ac9479" />

***

### Kan ik nu mijn 2400 AC blokkeren van het internet.
Ja zeker het draait 100% lokaal en jij bent de baas.

![alt](https://github.com/Gielz1986/Zendure-HA-zenSDK/blob/main/Images/offline.png)

***

### Werkt deze API via het Flashgeheugen of het RAM geheugen?
Hij kijkt elke 4 seconden of hij niet toevallig naar het Flashgeheugen gaat wegschrijven. Als dit het geval is zet de Zendure zenSDK (Gielz) automatisering dit goed tenzij je in de Standby modus staat. In de Standby modus moet smartmode uit staan om te voorkomen dat hij permanent 15-30 watt gaat terugleveren.


**Zendure support**

`For the device, each time the output mode is switched, it will be written to the flash. Why is it written? It is designed to ensure that the device can maintain the last state after power failure. For the new 2025 products, you can find a property called smartMode. Once the value is 1, the ac mode setting will no longer be written to the flash, so the flash life will be much longer.
Therefore, for linkage in ct mode, smartmode will be 1, and acmode can be set repeatedly to achieve a balance in overall household energy input and output.`

***

### De sensoren zijn soms allemaal niet beschikbaar. API lijkt offline
Dit kan 2 oorzaken hebben. Of de signaalsterke sensor geeft zwak of slecht aan en je zal het WIFI signaal moeten verbeteren. Of je gebruikt meerdere API calls door bijvoorbeeld de ZenSDK te draaien + de Zendure HA.