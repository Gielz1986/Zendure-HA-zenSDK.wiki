### Homewizard P1 API V1
<img width="101" height="120" alt="image" src="https://github.com/user-attachments/assets/047f7192-5374-4f91-85d0-3e58b56ba0c4" />


⚠️ Zorg dat de **lokale API** aangevinkt is in de Energy APP van Homewizard.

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
<img width="101" height="120" alt="image" src="https://github.com/user-attachments/assets/2e737f7a-8e27-47e5-bda0-ecb56aaf1c55" />

⚠️ Hiervoor moet eerst een token aangemaakt worden; https://api-documentation.homewizard.com/docs/v2/authorization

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
<img width="156" height="170" alt="image" src="https://github.com/user-attachments/assets/8535dff6-60c9-42e2-bbe5-dc6c3bef6a07" />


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

⚠️ Zorg dat **Lokale HTTP-server** is ingeschakeld in de Ecotracker app.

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
<img width="104" height="159" alt="image" src="https://github.com/user-attachments/assets/5aef4d5f-da7c-4261-965d-2851b58920f4" />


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

### Shelly Pro 3EM API
<img width="90" height="122" alt="image" src="https://github.com/user-attachments/assets/d9831247-1d88-4a3a-b49d-dd831a2b28ed" />

```

rest:
  - resource: http://<IP-SHELLY_PRO_3EM-CT>/rpc/EM.GetStatus?id=0
    scan_interval: 1
    sensor:
      - name: "CT Shelly Pro 3EM API"
        value_template: "{{ value_json.total_act_power }}"
        unique_id: CT_Shelly_Pro_3EM_API
        unit_of_measurement: "W"
        device_class: power
        state_class: measurement

```