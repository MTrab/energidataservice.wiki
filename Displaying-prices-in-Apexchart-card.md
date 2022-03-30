
![image](https://user-images.githubusercontent.com/14296463/160409803-31024e4a-1c2f-4cf8-9a0c-581c3aab7727.png)

### Prerequisites
It is required to have the custom apexchart card installed before this will work!
Follow the instructions here: https://github.com/RomRider/apexcharts-card

### How to
Edit your dashboard and select `Add Card`.<br>
Scroll to the bottom and select `Manual`

Replace the code in the window with this:
```
type: custom:apexcharts-card
apex_config:
  chart:
    height: 350px
experimental:
  color_threshold: true
graph_span: 24h
header:
  title: Elpriser pr. time (kr/kWh)
  show: true
span:
  start: hour
  offset: '-2h'
now:
  show: true
  label: Nu
yaxis:
  - min: 0
    apex_config:
      tickAmount: 5
series:
  - entity: sensor.energi_data_service_west_of_the_great_belt
    type: column
    data_generator: |
      var today = entity.attributes.raw_today.map((start, index) => {
        return [new Date(start["hour"]).getTime(), entity.attributes.raw_today[index]["price"]];
      });
      if (entity.attributes.tomorrow_valid) {
        var tomorrow = entity.attributes.raw_tomorrow.map((start, index) => {
          return [new Date(start["hour"]).getTime(), entity.attributes.raw_tomorrow[index]["price"]];
        });

        var data = today.concat(tomorrow);
      } else {
        var data = today
      }
      return data;
    float_precision: 2
    color_threshold:
      - value: 0
        color: green
      - value: 2
        color: orange
      - value: 3.5
        color: red
      - value: 5
        color: darkred
```