


```
// domain_sensor_stromsaehler_downsample 0 2 * * FRI

// limit values to a allowed range
minValue = 3000000
maxValue = 50000000

from(bucket: "home_assistant")
  // before 28.07 most data are wrong and shall be ignored
  |> range(start: 2023-07-28T00:00:00Z, stop: now())
  //|> range(start: -duration(v: "8d"))
  |> filter(fn: (r) => r["_measurement"] == "Wh")
  |> filter(fn: (r) => r["_field"] == "value")
  |> filter(fn: (r) => r["domain"] == "sensor")
  |> filter(fn: (r) => r["entity_id"] == "kws_el_smartmeter_zahlerstand_total")
  |> filter(fn: (r) => r._value > minValue and r._value < maxValue)  
  |> drop(columns: ["_field","_measurement","_start","_stop","domain","entity_id"]  )
  |> aggregateWindow(every: 1h, fn: last, createEmpty: false)
  //|> to(bucket: "home_assistant_downsampled", org: "home_assistant_org")
  |> yield(name: "last")

```