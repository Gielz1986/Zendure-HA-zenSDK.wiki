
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
| Total Batteries &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;                     | 1-6 |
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
| **Configuration (Basic)** | **Information**|  
| Zendure IP-address &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;             | **e.g. 192.168.0.172** – Found in the Zendure app under device informatio |
| Homewizard P1 IP-address                 | **e.g. 192.168.0.192** – Enable local API in the Homewizard app |
| Standby Delay                    |  **(Recommended: 15 minutes) 5–30 minutes** – Defines how quickly the inverter goes into full standby at 0 activity. Prevents ~19W idle consumption |
| Set Default Settings           | Once the battery is running, you can use this to apply the recommended settings below |
| **Configuration (Charging)** | **Information**|  
| Maximum Charge Power                     | **800–2400W** – Maximum charging power (up to 4800W with multiple inverters via Node-RED) |
| Start Charging At                     | **(Recommended: -300W) -1000 to -100W** – Defines when charging starts |
| Charge Buffer                            | **(Recommended: 50W) 0–250W** – Determines how much less to include during charging. In summer you can increase this (e.g. 200W) to prevent daytime grid import |
| **Configuration (Discharging)** | **Information**|  
| Maximum Discharge Power                    | **800–2400W** – Maximum discharge power (up to 4800W with multiple inverters via Node-RED) |
| Start Discharging At                   | **(Recommended: 100W) 100–500W** – Defines when discharging starts |
| Discharge Buffer                            | **(Recommended: 5W) 0–250W** – Extra margin for discharging |
| **Configuration (Optional)** | **Information**|  
| Home Energy Meter Sensor                    | **e.g. sensor.custom_energy** – Add your own home energy sensor (+watt import / -watt export). This will take priority. [Go to WIKI](https://github.com/Gielz1986/Zendure-HA-zenSDK/wiki/Global-and-NL-%E2%80%90-P1-CT-meters-(API's))) for P1/CT API's. |
| Battery Order | **e.g. 1;5;3;4;2** – Manually define battery order based on serial numbers and physical stacking | 
| **Configuration (Dynamic)** | **Information**|  
| Dynamic Nordpool Sensor               | **e.g. sensor.nordpool_kwh_nl_eur_3_09_0** – Your Nordpool (HACS) sensor |
| Dynamic Minimal Spread               | **e.g. 25%** – Minimum price spread before dynamic charging/discharging activates |
| Dynamic 15 Minutes Interval                    | Enable this if you want to use 15-minute intervals |
| **Configuration (Dashboard)** | **Information**|  
| Show Help On Dashboard | Enable to show help text on the dashboard |  
| Show PV On Dashboard | Enable to show connected (offgrid/mppt) PV on the dashboard |
| Show Dynamic On Dashboard | Enable to show dynamic control on the dashboard |  
| **Version** | **Information**|  
| Configuration Version                     | Toont de versie van de entiteiten configuratie | 
| GitHub Zendure Gielz1986 | Laatste release op GitHub  |  
| Releasecheck | Up-to-date, Nieuwe release op GitHub of Pre-release actief  |
| **Logbook (last 4 hours)** | **Information**|  
| Logbook                   | Toont wat de batterij heeft gedaan van de afgelopen 4 uur. | 

### Not present on dashboard

| **Entities** | **Information**| 
| --------------------------------------- | ---------------------------------------------------------------------- |  
| Dynamic Recently Charged &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;| Word automatisch aan en uit gezet. Om te voorkomen dat er laadgedrag van 99>100>99>100 SOC ontstaat |
| Dynamic Discharging Running                | Word automatisch aan en uit gezet. Noodzakelijk voor de aansturing maar kan ook gebruikt worden om te zien wanneer het heeft gelopen |
| Dynamic Charging Running                   | Word automatisch aan en uit gezet. Noodzakelijk voor de aansturing maar kan ook gebruikt worden om te zien wanneer het heeft gelopen |
| Serienumber                             | Serienummer van de omvormer |
| Battery Serienumbers                   | Serienummers van de batterijen om te gebruiken tijdens configuratie van `input_text.zendure_2400_ac_batterij_volgorde` |
| Homewizard P1 Power                  | Vermogen van je Homewizard P1 |
| Power Import                         | 0-2400 watt |
| Power Export                         | 0-2400 watt |
| Relay Mode                            | Oplaadstand of Ontlaadstand |
| PV Import                       | Hoeveel KWH tot nu toe opgewekt met de aangesloten PV via offgrid/mppt |