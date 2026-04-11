
### Tab 1
<img alt="image" src="https://github.com/user-attachments/assets/1acf97a7-16fc-49ea-ac2a-e2ad604b7c2b" />

| **Entities** | **Information**|  
| --------------------------------------- | ---------------------------------------------------------------------- |
| **Battery** | **Information** |   
| Operation Mode&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;                        | Zie **Modus uitleg bij ✅ Batterij mag aan de slag** |
| Manual Power                      | Gebruikt in modus **Handmatig** |
| Power                     | -2400-2400 watt (vermogen import en vermogen export) |
| Total Electricity Level                          | 5-100% |
| Relay Switches Today    | Hier worden alleen schakelingen geteld wanneer er vermogen op de relais komt. De slijtage is lager dan gebruikelijk omdat het vermogen opbouwend is bij Zendure. 50-100 keer per dag is gebruikelijk bij een relais met direct 100% vermogen. |
| **PV** | **Information** | 
| PV Passthrough                | PV Offline, Batterij of naar Huis |
| PV To Battery                      | Hoeveel watt opwek via offgrid/mppt direct naar de batterij |
| PV To Home           | Hoeveel watt opwek via offgrid/mppt direct naar huis |
| PV Import Daily          | Hoeveel KWH vandaag opgewekt met de aangesloten PV via offgrid/mppt |
| **Control** | **Informatie** | 
| Home Energy Meter Power                  | Homewizard P1 of afwijkende P1 sensor |
| SOC-limit Status                       | Normale werking, Laadlimiet bereikt, en Ontlaadlimiet bereikt |
| Indication Available Energy           | 0 - 16,42 kWh (hierbij wordt rekening gehouden in de berekening met `sensor.zendure_2400_ac_efficientie_export_24u_gemiddelde` en `sensor.zendure_2400_ac_rte_totaal` wat zichtbaar is in de extra attributen) |
| Indication Remaining Discharge Time                 | uur - minuten (⚠️ Foutief door bug in API) |
| Charging Mode                                   | Opladen, Ontladen of Standby |
| Set Discharge Power               | 0-2400 watt |
| Set Charge Power               | 0-2400 watt |
| **Zero import** | **Information** | 
| Home Energy Zero Import Duration Today            | Hoeveel nul import uren heb je vandaag bereikt |
| **Import / Export** | **Information** | 
| RTE Total                              | 0-100% (⚠️ extern meten via HomeWizard kWh Meter is aan te raden) |
| Energie Import                          | KWH |
| Energie Export                          | KWH |
| **Dynamic Today & Tomorrow** | **Information**|  
| Dynamic Nordpool                      | Nordpool prijzen in 15min en 1uur |
| Dynamic Manual Period            | bijvoorbeeld **G11:00;D12:00;G15:00** of **G11:00-13:00** |
| Dynamic Manual Period Tomorrow     | bijvoorbeeld **G11:00;D12:00;G15:00** of **G11:00-13:00** |
| Dynamic Spread Indication              | Berekening spread |
| Dynamic Spread Indication DSC          | Berekening spread NOM, duurste na eerste laadactie |
| Dynamic Spread Indication Tomorrow       | Berekening spread |
| Dynamic Spread Indication DSC Tomorrow   | Berekening spread NOM, duurste na eerste laadactie |
| Dynamic Lowest Price Period           | Ja of Nee |
| Dynamic Highest Price Period               | Ja of Nee |
| Dynamic Lowest Price X Period       | 0-96 |
| Dynamic Highest Price X Period             | 0-96 |
| Dynamic Lowest Price X Period Tomorrow  | 0-96 |
| Dynamic Highest Price X Period Tomorrow      | 0-96 |

### Tab 2
<img alt="image" src="https://github.com/user-attachments/assets/1b3a5e3e-e8f5-433d-9616-d516a57bc57b" />


| **Entities** | **Information**| 
| --------------------------------------- | ---------------------------------------------------------------------- |  
| **Global** | **Information** | 
| Total Batteries                      | 1-6 |
| Total Capacity                  | 1,92 - 17,28 kWh |
| WIFI Signal Strength                         | Uitstekend, Goed, Zwak of Slecht |
| Error                                   | Geen meldingen of Zie Zendure APP |
| Offgrid Mode                             | Uitgeschakeld, Eco of Normaal |
| Calibrating                             | Ja tijdens kalibreren en anders Nee |
| Inverter Max. Charge Power            | 0-2400 watt |
| Inverter Max. Discharge Power           | 0-2400 watt |
| Storage Mode                            | Opslaan in RAM of Opslaan in Flash |
| Battery Voltage                        | Voltage |
| Minimum Electricity Level                 | 5-100% |
| Maximum Electricity Level                | 5-100% |
| **Relay Switches** | **Information** | 
| Relay Switches Today    | Hier worden alleen schakelingen geteld wanneer er vermogen op de relais komt. De slijtage is lager dan gebruikelijk omdat het vermogen opbouwend is bij Zendure. 50-100 keer per dag is gebruikelijk bij een relais met direct 100% vermogen. |
| **Calibrations** | **Information** | 
| Last Calibration   |  |
| Last Calibration Days   |  |
| **Inverter Temperature** | **Information** | 
| Inverter Temperature                   | 0-100 °C |
| **Batteries** | **Information** | 
| Battery 1-6 Temperature                | 0-100 °C |
| Battery 1-6 Electricity Level             | 5-100% |
| **Import Efficiency (Indication)** | **Information** | 
| Power Import DC                    | 0-2400 watt |
| Import Efficiency                      | 0-100% |
| Import Efficiency 24h     | 0-100% |
| **Export Efficiency (Indication)** | **Information** | 
| Power Export DC                    | 0-2400 watt |
| Export Efficiency                      | 0-100% |
| Export Efficiency 24h     | 0-100% |

### Tab 3
<img alt="image" src="https://github.com/user-attachments/assets/4caafbe5-5f6a-42f9-bb61-224dccf45cd4" />



### Tab 4
<img alt="image" src="https://github.com/user-attachments/assets/94b63922-a68d-41e2-a765-a48ae00ae689" />


| **Entities** | **Information**| 
| --------------------------------------- | ---------------------------------------------------------------------- |  
| **Configuratie (Basis)** | **Information**|  
| Zendure 2400 AC IP-adres                | bijvoorbeeld **192.168.0.172** – In de Zendure app onder device Information |
| Homewizard P1 IP-adres                  | bijvoorbeeld **192.168.0.192** – In de Homewizard app (lokale API aanzetten) |
| Standby Vertraging                      | 5-30 minuten – Geef hier aan hoe snel de omvormer 100% in standby gaat bij 0 activiteit. Dit voorkomt sluipverbruik van +/- 19 watt |
| Advies Instellingen Overnemen           | Zodra de batterij draait kun je met deze knop het instellingsadvies overnemen. |
| **Configuratie (Opladen)** | **Information**|  
| Max. Oplaadvermogen                     | 800-2400 watt – Geef hier aan met hoeveel vermogen hij maximaal mag laden. Bij meerdere omvormers via Node-RED kan dit tot 4800 watt |
| Opladen starten bij                     | -100--1000 watt – hier geef je aan wanneer de batterij exact begint met opladen. Daarna balanceert de batterij naar 0 - de extra oplaadmarge |
| Oplaadmarge                             | 0-250 watt – Geef hier aan hoeveel minder je wilt meenemen tijdens opladen. Als je wat minder wilt opladen, in de zomer met voldoende opwek zou je dit zelfs op 200 kunnen zetten om import overdag 100% te voorkomen. (Zendure zelf hanteert hier 50 watt in HEMS) |
| **Configuratie (Ontladen)** | **Information**|  
| Max. Ontlaadvermogen                    | 800-2400 watt – Geef hier aan met hoeveel vermogen hij maximaal mag ontladen. Bij meerdere omvormers via Node-RED kan dit tot 4800 watt |
| Ontladen starten bij                    | 100-500 watt – hier geef je aan wanneer de batterij exact begint met ontladen. Daarna balanceert de batterij naar 0 + de extra ontlaadmarge |
| Ontlaadmarge                            | 0-250 watt – Geef hier aan hoeveel je extra wilt meenemen tijdens ontladen. Als je wat meer wilt ontladen dan noodzakelijk is |
| **Configuratie (Optioneel)** | **Information**|  
| Afwijkende P1 Sensor                    | bijvoorbeeld `sensor.eigen_P1` – je eigen afwijkende P1 sensor toevoegen waarbij +watt afname is en -watt teruglevering (vul je hier je eigen sensor in dan is deze altijd leidend). [Ga naar WIKI](https://github.com/Gielz1986/Zendure-HA-zenSDK/wiki/2-%E2%80%90-Afwijkende-P1-CT-meters-(API's)) voor afwijkende P1/CT API's. |
| Batterij Volgorde | **bijvoorbeeld 1;5;3;4;2** – hiermee bepaal je zelf een afwijkende volgorde van de batterijen. De juiste volgorde bepaal je mede aan de hand van `sensor.zendure_2400_ac_batterij_serienummers` en de sticker op de batterij(en). Op deze manier zullen de batterijtemperaturen en het laadpercentage de juiste volgorde hebben zoals die van de batterij(en) in de stapel.| 
| **Configuratie (Dynamisch)** | **Information**|  
| Dynamisch Nordpool Sensor               | bijvoorbeeld `sensor.nordpool_kwh_nl_eur_3_09_0` |
| Dynamisch Minimale Spread               | Gebruikt in modus **Dynamisch NOM**, **Dynamisch NOM (Duur)** en **Dynamisch Handelen**. Boven minimale spread laden |
| Dynamisch 15 Minuten                    | Prijzen in 15 minuten ipv 1 uur prijzen |
| **Configuratie (Dashboard)** | **Information**|  
| Help Tonen Op Dashboard | Vink dit aan om de helpteksten te tonen bij de meest relevante onderdelen.  |  
| PV Tonen op Dashboard | Vink dit aan om de verbonden (offgrid/mppt) PV te tonen op het dashboard.  |
| Dynamisch Tonen op Dashboard | Vink dit aan om de dynamische sturing te tonen op het dashboard.  |  
| **Versiebeheer** | **Informatie**|  
| Configuratie Versie                     | Toont de versie van de entiteiten configuratie | 
| GitHub Zendure-HA-zenSDK (Gielz1986) | Laatste release op GitHub  |  
| Releasecheck | Up-to-date, Nieuwe release op GitHub of Pre-release actief  |
| **Logboek (afgelopen 4 uur)** | **Information**|  
| Logboek                   | Toont wat de batterij heeft gedaan van de afgelopen 4 uur. | 

### Not present on dashboard

| **Entities** | **Information**| 
| --------------------------------------- | ---------------------------------------------------------------------- |  
| Dynamisch Recent Geladen                | Word automatisch aan en uit gezet. Om te voorkomen dat er laadgedrag van 99>100>99>100 SOC ontstaat |
| Dynamisch Ontladen Loopt                | Word automatisch aan en uit gezet. Noodzakelijk voor de aansturing maar kan ook gebruikt worden om te zien wanneer het heeft gelopen |
| Dynamisch Laden Loopt                   | Word automatisch aan en uit gezet. Noodzakelijk voor de aansturing maar kan ook gebruikt worden om te zien wanneer het heeft gelopen |
| Serienummer                             | Serienummer van de omvormer |
| Batterij Serienummers                   | Serienummers van de batterijen om te gebruiken tijdens configuratie van `input_text.zendure_2400_ac_batterij_volgorde` |
| Homewizard P1 Vermogen                  | Vermogen van je Homewizard P1 |
| Vermogen Import                         | 0-2400 watt |
| Vermogen Export                         | 0-2400 watt |
| Relais Stand                            | Oplaadstand of Ontlaadstand |
| PV Import                       | Hoeveel KWH tot nu toe opgewekt met de aangesloten PV via offgrid/mppt |