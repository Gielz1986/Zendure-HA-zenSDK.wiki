
<img width="256" height="256" alt="image" src="https://github.com/user-attachments/assets/bd158b78-059a-4a5d-a86a-7d4af07740b2" />


### Homewizard P1 API V1
Zorg dat de lokale API aangevinkt is in de Energy APP van Homewizard.

```

rest:
  - resource: http://<IP-HOMEWIZARD-P1>/api/v1/data
    scan_interval: 1
    sensor:
      - name: "P1 Homewizard API v1"
        value_template: "{{ value_json.active_power_w | float }}"
        unique_id: P1_Homewizard_API_V1
        unit_of_measurement: "W"
        state_class: measurement
        device_class: power

```

### Homewizard P1 API V2
Hiervoor moet eerst een token aangemaakt worden; https://api-documentation.homewizard.com/docs/v2/authorization

```
rest:
  - resource: https://<IP-HOMEWIZARD-P1>/api/measurement  
    verify_ssl: false
    scan_interval: 1
    headers:
      Authorization: Bearer <TOKEN>
    sensor:
      - name: "P1 Homewizard API v2"
        value_template: "{{ value_json.power_w | float }}"
        unique_id: P1_Homewizard_API_V2
        unit_of_measurement: "W"
        state_class: measurement
        device_class: power

```

### Zendure P1 API

```

rest:
  - resource: http://<IP-ZENDURE-P1>/properties/report
    scan_interval: 1
    sensor:
      - name: "P1 Zendure API"
        value_template: "{{ value_json.total_power | float }}"
        unique_id: P1_Zendure_API
        unit_of_measurement: "W"
        device_class: power
        state_class: measurement

```

### Ecotracker P1 API
<img width="117" height="171" alt="image" src="https://github.com/user-attachments/assets/947717a0-12ac-4cc8-8c4f-292aba18103f" />

Zorg dat Lokale HTTP-server is ingeschakeld in de Ecotracker app.

```

rest:
  - resource: http://<IP-ECOTRACKER-P1>/v1/json
    scan_interval: 1
    sensor:
      - name: "P1 Ecotracker API"
        value_template: "{{ value_json.power | float }}"
        unique_id: P1_Ecotracker_API
        unit_of_measurement: "W"
        state_class: measurement
        device_class: power

```

### Zendure CT API

```

rest:
  - resource: http://<IP-ZENDURE-CT>/properties/report
    scan_interval: 1
    sensor:
      - name: "CT Zendure API"
        value_template: "{{ value_json.total_power | float }}"
        unique_id: CT_Zendure_API
        unit_of_measurement: "W"
        device_class: power
        state_class: measurement

```