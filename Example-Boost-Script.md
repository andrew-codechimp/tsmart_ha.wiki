This script turns on the immersion for 1 hour at 55 degrees.
I have explicitly put in turn on/turn off actions with a short delay as I have found the T-Smart to be a little fussy. 

```
alias: Immersion Hot Water Boost
sequence:
  - action: climate.turn_on
    metadata: {}
    target:
      entity_id: climate.immersion
    data: {}
  - delay:
      hours: 0
      minutes: 0
      seconds: 5
      milliseconds: 0
  - action: climate.set_temperature
    metadata: {}
    data:
      temperature: 55
      hvac_mode: heat
    target:
      entity_id: climate.immersion
  - delay:
      hours: 1
      minutes: 0
      seconds: 0
      milliseconds: 0
  - action: climate.set_temperature
    metadata: {}
    data:
      temperature: 10
      hvac_mode: "off"
    target:
      entity_id: climate.immersion
  - delay:
      hours: 0
      minutes: 0
      seconds: 5
      milliseconds: 0      
  - action: climate.turn_off
    metadata: {}
    target:
      entity_id: climate.immersion
    data: {}
mode: single
icon: mdi:water-boiler
```