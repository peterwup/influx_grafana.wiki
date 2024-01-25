Using InfluxDB 2.x with Flux
Visualizing the data by Grafana

# Visualising of data from motion sensors


## Prepare data

* Homeassistant put movment as value "1" in the database and "0" if there is no movement anymore:
> <img width="832" alt="image" src="https://github.com/peterwup/influx_grafana/assets/19516460/0e05b8d4-f79c-4f26-b78c-f49d5e62594d">



```
// domain_binarysensor_motion_downsample 0 2 * * FRI
from(bucket: "home_assistant")
  //|> range(start: 2023-01-01T00:00:00Z, stop: now())
  |> range(start: -duration(v: "9d"))
  |> filter(fn: (r) => r["domain"] == "binary_sensor")
  |> filter(fn: (r) => r["_field"] == "value")
  |> filter(fn: (r) => r["entity_id"] =~ /.*_motionsensor_occupancy/ or  r["entity_id"] =~ /.*_motion_motion/)
  |> aggregateWindow(every: 1h, fn: sum, createEmpty: false)
  |> to(bucket: "home_assistant_downsampled", org: "home_assistant_org")
```


```

import "date"

from(bucket: "home_assistant_downsampled")
  // select data which shall be used
  |> range(start: v.timeRangeStart, stop: v.timeRangeStop)
  |> filter(fn: (r) => r["_field"] == "value")
  |> filter(fn: (r) => r["domain"] == "binary_sensor")
  // depending on the integration there are two types: "...motionsensor_occupancy" and "..._motion_motion"
  // ${MotionSensorSource} is a variable out of garafana which stand for the room and will lead to "dl_motion_motion" as i took 
  // always 2-3 letters for the rooms
  |> filter(fn: (r) => r["entity_id"] == "${MotionSensorSource}_motionsensor_occupancy" or r["entity_id"] == "${MotionSensorSource}_motion_motion")
  // calculate the amount of motion detection per day in the first step 
  |> aggregateWindow(every: 1d, fn: sum, createEmpty: false)
  // add a column named "_weekday" where the weekday for the current time stamp is calculated (0 = sunday .. 6)
  |> map(fn: (r) => ({ r with "_weekday": date.weekDay(t: r._time) }))
  // grouping the data by weekday 
  |> group(columns: ["_weekday"])`
  // sum up the amount of motions per weekday
  |> sum()  
  // put everything back to a common list which consists on the column "_weekday" and "_value"
  |> group()
  |> yield(name: "last")

```

