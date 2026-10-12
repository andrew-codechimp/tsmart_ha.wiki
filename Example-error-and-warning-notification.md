```
alias: Water Heater Error & Warning notification
description: "Raise a persistent notification on errors and warnings with a summary of the issues."
triggers:
  - trigger: state
    entity_id:
      - binary_sensor.YOUR_WATER_HEATER_error
    to:
      - "on"
    id: error
  - trigger: state
    entity_id:
      - binary_sensor.YOUR_WATER_HEATER_warning
    to:
      - "on"
    id: warning
conditions: []
actions:
  - choose:
      - conditions:
          - condition: trigger
            id:
              - error
        sequence:
          - action: persistent_notification.create
            metadata: {}
            data:
              message: "{{ state_attr('binary_sensor.YOUR_WATER_HEATER_error', 'Summary') }}"
              title: ‼️ Water Heater Error
      - conditions:
          - condition: trigger
            id:
              - warning
        sequence:
          - action: persistent_notification.create
            metadata: {}
            data:
              message: "{{ state_attr('binary_sensor.YOUR_WATER_HEATER_warning', 'Summary') }}"
              title: ⚠️ Water Heater Warning
mode: single
```