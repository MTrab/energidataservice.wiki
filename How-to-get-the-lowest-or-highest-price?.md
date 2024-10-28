To get the lowest or highest price for today or tomorrow, simply use one of these templates<br>
Remember this is an example - replace the sensor name with the name of your sensor

### Lowest price today
`{{ state_attr('sensor.energi_data_service','today_min').price }}`

### Highest price today
`{{ state_attr('sensor.energi_data_service','today_max').price }}`

### Lowest price tomorrow
`{{ state_attr('sensor.energi_data_service','tomorrow_min').price }}`

### Highest price tomorrow
`{{ state_attr('sensor.energi_data_service','tomorrow_max').price }}`