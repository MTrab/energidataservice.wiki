Copy the `custom_templates/CheapestPeriod.jinja` to the `custom_templates` directory in your config folder (if it doesn't exist then create the folder)
Reload Home Assistant and use the Jinja template by inserting the example below in a template sensor helper

```yaml
  - sensor:
      - name: "Cheapest 3 hours"
        icon: "mdi:home-lightning-bolt-outline"
        unique_id: "cheapest_3_hours"
        state: >
          {% from 'CheapestPeriod.jinja' import CheapestPeriod %}
          {% set earliestStartTime = now() %}
          {% set latestStartTime = now() + timedelta(days=7) %}
          {% set periodLength = timedelta(minutes=180) %}
          {{ CheapestPeriod(earliestStartTime , latestStartTime , periodLength, false) }}
```