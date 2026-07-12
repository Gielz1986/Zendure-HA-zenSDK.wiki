## Tab 1
<img alt="image" src="https://github.com/user-attachments/assets/baebcdf4-249e-4d83-9c39-b42c0ff74415" />

| **Entities** | **Information**|
|----------------------------------------|-----------------------------------------------------------------------|
| **Battery** | **Information** |
| Operation Mode &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | [Go to WIKI](https://github.com/Gielz1986/Zendure-HA-zenSDK/wiki/Global-%E2%80%90-Operation-modes) for an explanation of the different modes. |
| Manual Power | Used in **Manual** mode |
| Power | -2400–2400 watt (import power and export power) |
| Power Offgrid Outlet | -2400–2400 watt (import power and export power) |
| Total State Of Charge | 5–100% |
| Relay Switches Today | Only switches are counted when power is applied to the relays. Wear is lower than usual because Zendure ramps up power gradually. 50–100 times per day is common for a relay with direct 100% power. |
| **PV** | **Information** |
| PV Passthrough | PV Offline, Battery or Home |
| PV To Battery | How many watts generated via offgrid/mppt directly to the battery |
| PV To Home | How many watts generated via offgrid/mppt directly to the home |
| PV Import Daily | How many kWh generated today with the connected PV via offgrid/mppt |
| **Control** | **Information** |
| Home Energy Meter Power | Homewizard P1 or alternative P1 sensor |
| SOC-limit Status | Normal operation, Charge limit reached, and Discharge limit reached |
| Indication Available Energy | 0 – 16.42 kWh (calculation includes `sensor.zendure_export_efficiency_24h` and `sensor.zendure_rte_total`, visible in extra attributes) |
| Indication Required Energy | 0 – 16.42 kWh (calculation includes `sensor.zendure_import_efficiency_24h` and `sensor.zendure_rte_total`, visible in extra attributes) |
| Indication Remaining Discharge Time | hours – minutes |
| Indication Remaining Charge Time | hours – minutes |
| Charging Mode | Charging, Discharging or Standby |
| Set Discharge Power | 0–2400 watt |
| Set Charge Power | 0–2400 watt |
| **Zero import** | **Information** |
| Home Energy Zero Import Duration Today | How many zero-import hours achieved today |
| **Import / Export** | **Information** |
| RTE Total | 0–100% (⚠️ external measurement via HomeWizard kWh Meter is recommended) |
| Energie Import | kWh |
| Energie Export | kWh |
| **Dynamic Today & Tomorrow** | **Information** |
| Dynamic Nordpool | Nordpool prices in 15 min and 1 hour intervals |
| Dynamic Manual Period | e.g. **G11:00;D12:00;G15:00** or **G11:00-13:00** |
| Dynamic Manual Period Tomorrow | e.g. **G11:00;D12:00;G15:00** or **G11:00-13:00** |
| Dynamic Spread Indication | Spread calculation |
| Dynamic Spread Indication DSC | Spread calculation for Direct Self Consumption (DSC), most expensive after first charge action |
| Dynamic Spread Indication Tomorrow | Spread calculation |
| Dynamic Spread Indication DSC Tomorrow | Spread calculation for Direct Self Consumption (DSC), most expensive after first charge action |
| Dynamic Lowest Price Period | Yes or No |
| Dynamic Highest Price Period | Yes or No |
| Dynamic Lowest Price X Period | 0–96 |
| Dynamic Highest Price X Period | 0–96 |
| Dynamic Lowest Price X Period Tomorrow | 0–96 |
| Dynamic Highest Price X Period Tomorrow | 0–96 |

---

## Tab 2

<img alt="image" src="https://github.com/user-attachments/assets/eebb5b87-08ca-4ff1-9644-01ed472a6ec6" />

| **Entities** | **Information**|
|----------------------------------------|-----------------------------------------------------------------------|
| **Global** | **Information** |
| Total Batteries &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | 1–6 |
| Total Capacity | 1.92 – 17.28 kWh |
| WIFI Signal Strength | Excellent, Good, Weak or Bad |
| Error | No notifications or See Zendure App |
| Offgrid Mode | Turned Off, Eco or Normal |
| PV Export Mode | Allowed or Forbidden |
| Calibrating | Yes during calibration, otherwise No |
| Inverter Max. Charge Power | 0–2400 watt |
| Inverter Max. Discharge Power | 0–2400 watt |
| Storage Mode | RAM Memory or Flash Memory |
| Battery Voltage | Voltage |
| Minimum State Of Charge | 5–100% |
| Maximum State Of Charge | 5–100% |
| **Relay Switches** | **Information** |
| Relay Switches Today | Only switches are counted when power is applied to the relays. Wear is lower than usual because Zendure ramps up power gradually. 50–100 times per day is common for a relay with direct 100% power. |
| **Calibrations** | **Information** |
| Last Calibration | Last time the battery was charged to 100% and being calibrated. |
| Last Calibration Days | Last time calibrated in days. For use in own automations. |
| **Inverter Temperature** | **Information** |
| Inverter Temperature | 0–100 °C |
| **Batteries** | **Information** |
| Battery 1-6 Temperature | 0–100 °C |
| Battery 1-6 State Of Charge | 5–100% |
| Battery 1-6 Cell Balance | Excellent, Good, Slight Imbalance and Imbalanced. When the battery is in standby the cells will be balanced in a couple of hours. |
| **Import Efficiency (Indication)** | **Information** |
| Power Import DC | 0–2400 watt |
| Import Efficiency | 0–100% |
| Import Efficiency 24h | 0–100% |
| **Export Efficiency (Indication)** | **Information** |
| Power Export DC | 0–2400 watt |
| Export Efficiency | 0–100% |
| Export Efficiency 24h | 0–100% |

---

## Tab 3

<img alt="image" src="https://github.com/user-attachments/assets/4caafbe5-5f6a-42f9-bb61-224dccf45cd4" />

---

## Tab 4

<img alt="Global-Settings-290526" src="https://github.com/user-attachments/assets/dc3bd2cc-6709-4235-95e0-2bdd6a48050f" />

| **Entities** | **Information**|
|----------------------------------------|-----------------------------------------------------------------------|
| **Connected Zendure** | **Information** |
| Serial Number | Serial number of the inverter |
| Gielz Automation Last Time Executed | Checks whether the automation is running. If it is not, a red cross will appear after 2 minutes |
| **Configuration (Basic)** | **Information** |
| Zendure IP-address &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | **e.g. 192.168.0.172** – Found in the Zendure app under device information |
| Homewizard P1 IP-address | **e.g. 192.168.0.192** – Enable local API in the Homewizard app |
| Standby Delay | **(Recommended: 15 minutes) 5–30 minutes** – Defines how quickly the inverter goes into full standby at 0 activity. Prevents ~19W idle consumption |
| Set Default Settings | Once the battery is running, you can use this to apply the recommended settings below |
| **Configuration (Charging)** | **Information** |
| Maximum Charge Power | **800–2400W** – Maximum charging power (up to 4800W with multiple inverters via Node-RED) |
| Start Charging At | **(Recommended: -300W) -1000 to -100W** – Defines when charging starts |
| Charge Buffer | **(Recommended: 50W) 0–250W** – Determines how much less to include during charging. In summer you can increase this (e.g. 200W) to prevent daytime grid import |
| **Configuration (Discharging)** | **Information** |
| Maximum Discharge Power | **800–2400W** – Maximum discharge power (up to 4800W with multiple inverters via Node-RED) |
| Start Discharging At | **(Recommended: 100W) 100–500W** – Defines when discharging starts |
| Discharge Buffer | **(Recommended: 5W) 0–250W** – Extra margin for discharging |
| **Configuration (State Of Charge)** |**Information**|  
| SOC Protection Disabled | Check this to disable the dual SOC protection. When the battery drops below the minimum allowed charge percentage, it will no longer automatically recharge. It will wait until the BMS (Battery Management System) takes action. |  
| Min. State Of Charge | **(Recommended: 10%) 5% to 50%** – Set the minimum allowed state of charge percentage here. | 
| Max. State Of Charge | **(Recommended: 100%) 70% to 100%** – Set the maximum allowed state of charge percentage here. At 100%, an SOC calibration is performed to accurately estimate the state of charge level. | 
| **Configuration (PV)** |**Information**|  
| PV Export Disabled    | Check this to disable the pv export. When the battery is full it will no longer export the energy of connected solarpanels. | 
| **Configuration (Optional)** | **Information** |
| Home Energy Meter Sensor | **e.g. sensor.custom_energy** – Add your own home energy sensor (+watt import / -watt export). This will take priority. |
| Battery Order | **e.g. 1;5;3;4;2** – Manually define battery order based on serial numbers and physical stacking |
| **Configuration (Dynamic)** | **Information** |
| Dynamic Nordpool Sensor | **e.g. sensor.nordpool_kwh_nl_eur_3_09_0** – Your Nordpool (HACS) sensor |
| Dynamic Export Correction | Specify how many cents should be subtracted during export. This value is used in the spread calculation. |
| Dynamic Minimal Spread | **e.g. 25%** – Minimum price spread before dynamic charging/discharging activates |
| Dynamic 15 Minutes Interval | Enable this if you want to use 15-minute intervals |
| **Configuration (Dashboard)** | **Information** |
| Show Help On Dashboard | Enable to show help text on the dashboard |
| Show PV On Dashboard | Enable to show connected (offgrid/mppt) PV on the dashboard |
| Show Dynamic On Dashboard | Enable to show dynamic control on the dashboard |
| **Logbook (last 4 hours)** | **Information** |
| Logbook | Shows what the battery has done over the past 4 hours |
| **Version** | **Information** |
| Configuration Version | Shows the version of the entity configuration |
| GitHub Zendure Gielz1986 | Latest release on GitHub |
| Releasecheck | Up-to-date, New release on GitHub or Pre-release active |

---

## Not present on dashboard

| **Entities** | **Information**|
|----------------------------------------|-----------------------------------------------------------------------|
| Dynamic Recently Charged | Automatically toggled on and off to prevent charging behavior of 99>100>99>100 SOC |
| Dynamic Discharging Running | Automatically toggled on and off. Necessary for control but can also be used to see when it has run |
| Dynamic Charging Running | Automatically toggled on and off. Necessary for control but can also be used to see when it has run |
| Battery Serial Numbers | Serial numbers of the batteries to use during configuration of `input_text.zendure_setting_battery_order` |
| Homewizard P1 Power | Power of your Homewizard P1 |
| Power Import | 0–2400 watt |
| Power Export | 0–2400 watt |
| Relay Mode | Charging mode or Discharging mode |
| PV Import | How many kWh generated so far with the connected PV via offgrid/mppt |
| Power To Home | 0–2400 watt |
| Power From Home | 0–2400 watt |