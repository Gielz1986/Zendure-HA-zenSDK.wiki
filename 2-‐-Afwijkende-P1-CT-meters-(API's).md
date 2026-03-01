### Homewizard P1 API
Zorg dat de lokale API aangevinkt is in de Energy APP van Homewizard.

```

rest:
  - resource: http://<IP-HOMEWIZARD-P1>/api/v1/data   # IP-adres van je P1 voor V1 API
    scan_interval: 1
    sensor:
      - name: "P1 Homewizard API v1"
        value_template: "{{ value_json.active_power_w | float }}"
        unique_id: P1_Homewizard_API_V1
        unit_of_measurement: "W"
        state_class: measurement
        device_class: power

```

### Zendure P1 API

```

WIP

```

### Ecotracker P1 API

```

WIP

```

### Zendure CT API

```

WIP

```