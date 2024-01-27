
# Energie

```
// domain_sensor_stromsaehler_downsample 0 2 * * FRI

import "math"

// limit values to a allowed range
minValue = 3000000
maxValue = 50000000

mystart = 2023-07-28T00:00:00Z

sdev = from(bucket: "home_assistant")
  |> range(start: mystart, stop: now())
  |> filter(fn: (r) => r["_measurement"] == "Wh")
  |> filter(fn: (r) => r["_field"] == "value")
  |> filter(fn: (r) => r["domain"] == "sensor")
  |> filter(fn: (r) => r["entity_id"] == "kws_el_smartmeter_zahlerstand_total")
  |> filter(fn: (r) => r._value > minValue and r._value < maxValue)
  |> stddev()
  |> findColumn(
	          fn: (key) => key._measurement == "Wh", column: "_value"
       )

avg = from(bucket: "home_assistant")
  |> range(start: mystart, stop: now())
  |> filter(fn: (r) => r["_measurement"] == "Wh")
  |> filter(fn: (r) => r["_field"] == "value")
  |> filter(fn: (r) => r["domain"] == "sensor")
  |> filter(fn: (r) => r["entity_id"] == "kws_el_smartmeter_zahlerstand_total")
  |> filter(fn: (r) => r._value > minValue and r._value < maxValue)
  |> mean()
  //|> median()
  |> findColumn(
	          fn: (key) => key._measurement == "Wh", column: "_value"
       )            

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
  |> map(fn: (r) => ({ r with StandardDev: sdev[0] }))
  |> map(fn: (r) => ({ r with Average: avg[0] }))
  |> map(fn: (r) => ({ r with ZScore: math.abs(x:(r._value-avg[0])/sdev[0]) }))
  |> filter(fn: (r) => r["ZScore"] < 0.05)
  //|> to(bucket: "home_assistant_downsampled", org: "home_assistant_org")
  |> yield(name: "last")

```


```
// domain_sensor_stromsaehler_downsample 0 2 * * FRI

import "math"

// limit values to a allowed range
minValue = 3000000
maxValue = 50000000

// before 28.07 most data are wrong and shall be ignored
mystart = 2023-07-28T00:00:00Z

sdev = from(bucket: "home_assistant")
  |> range(start: -duration(v: "30d"))
  |> filter(fn: (r) => r["_measurement"] == "Wh")
  |> filter(fn: (r) => r["_field"] == "value")
  |> filter(fn: (r) => r["domain"] == "sensor")
  |> filter(fn: (r) => r["entity_id"] == "kws_el_smartmeter_zahlerstand_total")
  |> filter(fn: (r) => r._value > minValue and r._value < maxValue)
  |> stddev()
  |> findColumn(
	          fn: (key) => key._measurement == "Wh", column: "_value"
       )

avg = from(bucket: "home_assistant")
  |> range(start: -duration(v: "30d"))
  |> filter(fn: (r) => r["_measurement"] == "Wh")
  |> filter(fn: (r) => r["_field"] == "value")
  |> filter(fn: (r) => r["domain"] == "sensor")
  |> filter(fn: (r) => r["entity_id"] == "kws_el_smartmeter_zahlerstand_total")
  |> filter(fn: (r) => r._value > minValue and r._value < maxValue)
  |> mean()
  |> findColumn(
	          fn: (key) => key._measurement == "Wh", column: "_value"
       )            

from(bucket: "home_assistant")
  // before 28.07 most data are wrong and shall be ignored
  //|> range(start: mystart, stop: now())
  |> range(start: -duration(v: "8d"))
  |> filter(fn: (r) => r["_measurement"] == "Wh")
  |> filter(fn: (r) => r["_field"] == "value")
  |> filter(fn: (r) => r["domain"] == "sensor")
  |> filter(fn: (r) => r["entity_id"] == "kws_el_smartmeter_zahlerstand_total")
  |> filter(fn: (r) => r._value > minValue and r._value < maxValue)  
  |> aggregateWindow(every: 1h, fn: last, createEmpty: false)
  |> map(fn: (r) => ({ r with StandardDev: sdev[0] }))
  |> map(fn: (r) => ({ r with Average: avg[0] }))
  |> map(fn: (r) => ({ r with ZScore: math.abs(x:(r._value-avg[0])/sdev[0]) }))
  |> filter(fn: (r) => r["ZScore"] < 1.5)
  |> to(bucket: "home_assistant_downsampled", org: "home_assistant_org")


```



```
// domain_sensor_pvstromsaehler_downsample 0 2 * * FRI
from(bucket: "home_assistant")
  |> range(start: 2023-01-01T00:00:00Z, stop: now())
  //|> range(start: -duration(v: "8d"))
  |> filter(fn: (r) => r["_measurement"] == "kWh")
  |> filter(fn: (r) => r["domain"] == "sensor")
  |> filter(fn: (r) => r["entity_id"] == "sz_pv_zahler_dauer")
  |> filter(fn: (r) => r["_field"] == "value")
  |> aggregateWindow(every: 1d, fn: mean, createEmpty: false)
  |> to(bucket: "home_assistant_downsampled", org: "home_assistant_org")

```

# Leistung

```



```
