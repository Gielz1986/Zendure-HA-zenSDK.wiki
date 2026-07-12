
### Tabblad 1
<img alt="image" src="https://github.com/user-attachments/assets/314da6c9-58f1-414d-a277-7feca6444d7e" />


| **Entiteiten** | **Informatie** | 
| --------------------------------------- | ---------------------------------------------------------------------- |
| **Batterij** | **Informatie** |   
| Modus Selecteren&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;                        | [Ga naar WIKI](https://github.com/Gielz1986/Zendure-HA-zenSDK/wiki/NL-%E2%80%90-Modussen) voor uitleg over de verschillende modussen. |
| Handmatig Vermogen                      | Gebruikt in modus **Handmatig** |
| Vermogen Aansturing                     | -2400-2400 watt (vermogen import en vermogen export) |
| Vermogen Offgrid Stopcontact            | -2400-2400 watt (vermogen import en vermogen export) |
| Laadpercentage                          | 5-100% |
| Relais Schakelingen Totaal (Vandaag)    | Hier worden alleen schakelingen geteld wanneer er vermogen op de relais komt. De slijtage is lager dan gebruikelijk omdat het vermogen opbouwend is bij Zendure. 50-100 keer per dag is gebruikelijk bij een relais met direct 100% vermogen. |
| **PV** | **Informatie** | 
| PV Doorvoer                  | PV Offline, Batterij of naar Huis |
| PV Naar Batterij                      | Hoeveel watt opwek via offgrid/mppt direct naar de batterij |
| PV Naar Huis           | Hoeveel watt opwek via offgrid/mppt direct naar huis |
| PV Import Dagelijks           | Hoeveel KWH vandaag opgewekt met de aangesloten PV via offgrid/mppt |
| **Aansturing** | **Informatie** | 
| P1 Aansturing Vermogen                  | Homewizard P1 of afwijkende P1 sensor |
| SOC-limiet Status                       | Normale werking, Laadlimiet bereikt, en Ontlaadlimiet bereikt |
| Indicatie Beschikbare Energie           | 0 - 16,42 kWh (hierbij wordt rekening gehouden in de berekening met `sensor.zendure_2400_ac_efficientie_export_24u_gemiddelde` en `sensor.zendure_2400_ac_rte_totaal` wat zichtbaar is in de extra attributen) |
| Indicatie Benodigde Energie           | 0 - 16,42 kWh (hierbij wordt rekening gehouden in de berekening met `sensor.zendure_2400_ac_efficientie_import_24u_gemiddelde` en `sensor.zendure_2400_ac_rte_totaal` wat zichtbaar is in de extra attributen) |
| Resterende Ontlaad Tijd                 | uur - minuten |
| Resterende Oplaad Tijd                 | uur - minuten |
| Modus                                   | Opladen, Ontladen of Standby |
| Ingesteld Ontlaadvermogen               | 0-2400 watt |
| Ingesteld Oplaadvermogen                | 0-2400 watt |
| **Nul import** | **Informatie** | 
| P1 Nul Import Actief                    | Geeft aan dat er op dit moment geen import nodig is |
| P1 Nul Import Duur (Vandaag)            | Hoeveel nul import uren heb je vandaag bereikt |
| **Import / Export** | **Informatie** | 
| RTE Totaal                              | 0-100% (⚠️ extern meten via HomeWizard kWh Meter is aan te raden) |
| Energie Import                          | KWH |
| Energie Export                          | KWH |
| **Dynamisch Vandaag & Morgen** | **Informatie**|  
| Dynamisch Nordpool                      | Nordpool prijzen in 15min en 1uur |
| Dynamisch Handmatige Periode            | bijvoorbeeld **G11:00;D12:00;G15:00** of **G11:00-13:00** |
| Dynamisch Handmatige Periode Morgen     | bijvoorbeeld **G11:00;D12:00;G15:00** of **G11:00-13:00** |
| Dynamisch Spread Indicatie              | Berekening spread |
| Dynamisch Spread Indicatie NOM          | Berekening spread NOM, duurste na eerste laadactie |
| Dynamisch Spread Indicatie Morgen       | Berekening spread |
| Dynamisch Spread Indicatie NOM Morgen   | Berekening spread NOM, duurste na eerste laadactie |
| Dynamisch Goedkoopste Periode           | Ja of Nee |
| Dynamisch Duurste Periode               | Ja of Nee |
| Dynamisch Goedkoopste X Periode         | 0-96 |
| Dynamisch Duurste X Periode             | 0-96 |
| Dynamisch Goedkoopste X Periode Morgen  | 0-96 |
| Dynamisch Duurste X Periode Morgen      | 0-96 |

---

### Tabblad 2
<img alt="image" src="https://github.com/user-attachments/assets/e30c7960-7079-4bb6-818a-ac87f6b25876" />


| **Entiteiten** | **Informatie**| 
| --------------------------------------- | ---------------------------------------------------------------------- |  
| **Globaal** | **Informatie** | 
| Aantal Batterijen &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;                      | 1-6 |
| Totale Capaciteit                  | 1,92 - 17,28 kWh |
| Signaalsterkte                          | Uitstekend, Goed, Zwak of Slecht |
| Error                                   | Geen meldingen of Zie Zendure APP |
| Offgrid Modus                             | Uitgeschakeld, Eco of Normaal |
| PV Export Modus                            | Verboden of Toegestaan |
| Kalibreren                             | Ja tijdens kalibreren en anders Nee |
| Omvormer Max. Oplaadvermogen            | 0-2400 watt |
| Omvormer Max. Ontlaadvermogen           | 0-2400 watt |
| Opslagmodus                             | Opslaan in RAM of Opslaan in Flash |
| Batterijspanning                        | Voltage |
| Minimale Laadpercentage                 | 5-100% |
| Maximale Laadpercentage                 | 5-100% |
| **Relais Schakelingen** | **Informatie** | 
| Relais Schakelingen Totaal (Vandaag)    | Hier worden alleen schakelingen geteld wanneer er vermogen op de relais komt. De slijtage is lager dan gebruikelijk omdat het vermogen opbouwend is bij Zendure. 50-100 keer per dag is gebruikelijk bij een relais met direct 100% vermogen. |
| **Kalibraties** | **Informatie** | 
| Laatste Kalibratie   | Laatste keer dat de batterij tot 100% is geladen. Op dat moment vind kalibratie plaats. |
| Laatste Kalibratie Dagen   | Laatste keer gekalibreerd in dagen. Voor gebruik in eigen automatiseringen. |
| **Omvormer Temperatuur** | **Informatie** | 
| Omvormer Temperatuur                    | 0-100 °C |
| **Per Batterij** | **Informatie** | 
| Batterij 1-6 Temperatuur                | 0-100 °C |
| Batterij 1-6 Laadpercentage             | 5-100% |
| Batterij 1-6 Celbalans | Uitstekend, Goed, Lichte Onbalans en Onbalans. Als de batterij in standby is zullen de cellen in een aantal uren balanceren. |
| **Efficiëntie Import (Indicatief)** | **Informatie** | 
| Vermogen Import (DC)                    | 0-2400 watt |
| Efficiëntie Import                      | 0-100% |
| Efficiëntie Import (24u gemiddelde)     | 0-100% |
| **Efficiëntie Export (Indicatief)** | **Informatie** | 
| Vermogen Export (DC)                    | 0-2400 watt |
| Efficiëntie Export                      | 0-100% |
| Efficiëntie Export (24u gemiddelde)     | 0-100% |

---

### Tabblad 3
<img alt="image" src="https://github.com/user-attachments/assets/add42561-4763-48bc-bc5f-ec4d59b2dfcf" />

---

### Tabblad 4
<img alt="Instellingen-290526" src="https://github.com/user-attachments/assets/0ed533da-85ef-4c80-b624-0fa96135cdc2" />


| **Entiteiten** | **Informatie**| 
| --------------------------------------- | ---------------------------------------------------------------------- |  
| **Gekoppelde Zendure** | **Informatie** |
| Serienummer | Serienummer van de omvormer |
| Gielz Automatisering Laatste Keer Uitgevoerd | Controleert of de automatisering actief is. Zo niet, dan verschijnt er na 2 minuten een rood kruis |
| **Configuratie (Basis)** | **Informatie**|  
| Zendure 2400 AC IP-adres &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;                | bijvoorbeeld **192.168.0.172** – In de Zendure app onder device Information |
| Homewizard P1 IP-adres                  | bijvoorbeeld **192.168.0.192** – In de Homewizard app (lokale API aanzetten) |
| Standby Vertraging                      | 5-30 minuten – Geef hier aan hoe snel de omvormer 100% in standby gaat bij 0 activiteit. Dit voorkomt sluipverbruik van +/- 19 watt |
| Advies Instellingen Overnemen           | Zodra de batterij draait kun je met deze knop het instellingsadvies overnemen. |
| **Configuratie (Opladen)** | **Informatie**|  
| Max. Oplaadvermogen                     | 800-2400 watt – Geef hier aan met hoeveel vermogen hij maximaal mag laden. Bij meerdere omvormers via Node-RED kan dit tot 4800 watt |
| Opladen starten bij                     | -100--1000 watt – hier geef je aan wanneer de batterij exact begint met opladen. Daarna balanceert de batterij naar 0 - de extra oplaadmarge |
| Oplaadmarge                             | 0-250 watt – Geef hier aan hoeveel minder je wilt meenemen tijdens opladen. Als je wat minder wilt opladen, in de zomer met voldoende opwek zou je dit zelfs op 200 kunnen zetten om import overdag 100% te voorkomen. (Zendure zelf hanteert hier 50 watt in HEMS) |
| **Configuratie (Ontladen)** | **Informatie**|  
| Max. Ontlaadvermogen                    | 800-2400 watt – Geef hier aan met hoeveel vermogen hij maximaal mag ontladen. Bij meerdere omvormers via Node-RED kan dit tot 4800 watt |
| Ontladen starten bij                    | 100-500 watt – hier geef je aan wanneer de batterij exact begint met ontladen. Daarna balanceert de batterij naar 0 + de extra ontlaadmarge |
| Ontlaadmarge                            | 0-250 watt – Geef hier aan hoeveel je extra wilt meenemen tijdens ontladen. Als je wat meer wilt ontladen dan noodzakelijk is |
| **Configuratie (Laadpercentage)** |**Informatie**|  
| SOC Bescherming Uitgeschakeld    | Vink dit aan om de dubbele SOC bescherming uit te schakelen. Wanneer de batterij onder het minimaal toegestaan laadpercentage zakt zal er niet meer automatisch bijgeladen worden. Er word gewacht tot de BMS (batterij management systeem) zelf actie onderneemt. |  
| Min. Laadpercentage | **(Instellingsadvies: 10%) 5% t/m 50%** – Geef hier het minimaal toegestaan laadpercentage aan. | 
| Max. Laadpercentage | **(Instellingsadvies: 100%) 70% t/m 100%** – Geef hier het maximaal toegestaan laadpercentage aan. Bij 100% vind er een SOC kalibratie plaats om het laadpercentage goed te kunnen inschatten. |
| **Configuratie (PV)** |**Informatie**|  
| PV Export Uitgeschakeld | Vink dit aan om PV export uit te schakelen. Als de batterij vol is zal er niet langer energie geexporteerd worden van de verbonden zonnepanelen. | 
| **Configuratie (Optioneel)** | **Informatie**|  
| Afwijkende P1 Sensor                    | bijvoorbeeld `sensor.eigen_P1` – je eigen afwijkende P1 sensor toevoegen waarbij +watt afname is en -watt teruglevering (vul je hier je eigen sensor in dan is deze altijd leidend). [Ga naar WIKI](https://github.com/Gielz1986/Zendure-HA-zenSDK/wiki/Global-and-NL-%E2%80%90-P1-CT-meters-(API's)) voor afwijkende P1/CT API's. |
| Batterij Volgorde | **bijvoorbeeld 1;5;3;4;2** – hiermee bepaal je zelf een afwijkende volgorde van de batterijen. De juiste volgorde bepaal je mede aan de hand van `sensor.zendure_2400_ac_batterij_serienummers` en de sticker op de batterij(en). Op deze manier zullen de batterijtemperaturen en het laadpercentage de juiste volgorde hebben zoals die van de batterij(en) in de stapel.| 
| **Configuratie (Dynamisch)** | **Informatie**|  
| Dynamisch Nordpool Sensor               | bijvoorbeeld `sensor.nordpool_kwh_nl_eur_3_09_0` |
| Dynamisch Export Correctie | Stel het aantal cent in dat tijdens het exporteren wordt afgetrokken. Deze waarde wordt gebruikt in de spreadberekening. |
| Dynamisch Minimale Spread               | Gebruikt in modus **Dynamisch NOM**, **Dynamisch NOM (Duur)** en **Dynamisch Handelen**. Boven minimale spread laden |
| Dynamisch 15 Minuten                    | Prijzen in 15 minuten ipv 1 uur prijzen |
| **Configuratie (Dashboard)** | **Informatie**|  
| Help Tonen Op Dashboard | Vink dit aan om de helpteksten te tonen bij de meest relevante onderdelen.  |  
| PV Tonen op Dashboard | Vink dit aan om de verbonden (offgrid/mppt) PV te tonen op het dashboard.  |
| Dynamisch Tonen op Dashboard | Vink dit aan om de dynamische sturing te tonen op het dashboard.  |  
| **Logboek (afgelopen 4 uur)** | **Informatie**|  
| Logboek                   | Toont wat de batterij heeft gedaan van de afgelopen 4 uur. | 
| **Versiebeheer** | **Informatie**|  
| Configuratie Versie                     | Toont de versie van de entiteiten configuratie | 
| GitHub Zendure-HA-zenSDK (Gielz1986) | Laatste release op GitHub  |  
| Releasecheck | Up-to-date, Nieuwe release op GitHub of Pre-release actief  |

---

### Niet op dashboard aanwezig

| **Entiteiten** | **Informatie**| 
| --------------------------------------- | ---------------------------------------------------------------------- |  
| Dynamisch Recent Geladen &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;              | Word automatisch aan en uit gezet. Om te voorkomen dat er laadgedrag van 99>100>99>100 SOC ontstaat |
| Dynamisch Ontladen Loopt                | Word automatisch aan en uit gezet. Noodzakelijk voor de aansturing maar kan ook gebruikt worden om te zien wanneer het heeft gelopen |
| Dynamisch Laden Loopt                   | Word automatisch aan en uit gezet. Noodzakelijk voor de aansturing maar kan ook gebruikt worden om te zien wanneer het heeft gelopen |
| Batterij Serienummers                   | Serienummers van de batterijen om te gebruiken tijdens configuratie van `input_text.zendure_2400_ac_batterij_volgorde` |
| Homewizard P1 Vermogen                  | Vermogen van je Homewizard P1 |
| Vermogen Import                         | 0-2400 watt |
| Vermogen Export                         | 0-2400 watt |
| Relais Stand                            | Oplaadstand of Ontlaadstand |
| PV Import                       | Hoeveel KWH tot nu toe opgewekt met de aangesloten PV via offgrid/mppt |
| Vermogen Van Huis                         | 0-2400 watt |
| Vermogen Naar Huis                        | 0-2400 watt |