Using InfluxDB 2.x with Flux
Visualizing the data by Grafana

# Visualising of data from motion sensors


## Prepare data

* Homeassistant put movment as value "1" in the database and "0" if there is no movement anymore:
> > <img width="832" alt="image" src="https://github.com/peterwup/influx_grafana/assets/19516460/0e05b8d4-f79c-4f26-b78c-f49d5e62594d">
* With the following script, the data from the home assistant db wekly is downsampled for all sensors by calculating the amount of movements per hour:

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

## Preparing data in Grafana for visualization

* Naming of the motion sensors is in my case always "2-3 letters for the room" + "_motionsensor_occupancy" or "_motion_motion" (dependig on the integration)
* In Grafana a variable is created for the dashboard which is used to select all motion sensors
> > <img width="546" alt="image" src="https://github.com/peterwup/influx_grafana/assets/19516460/86e98777-a21f-4bfc-99bf-23bcbcd8d1fc">

* In the dashboard the variable is used to select one or all rooms to show the statistic

### Statistic per weekday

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
### Statistic per hour of the day


```

import "date"

from(bucket: "home_assistant_downsampled")
  |> range(start: v.timeRangeStart, stop: v.timeRangeStop)
  |> filter(fn: (r) => r["_field"] == "value")
  |> filter(fn: (r) => r["domain"] == "binary_sensor")
  // depending on the integration there are two types: "...motionsensor_occupancy" and "..._motion_motion"
  // ${MotionSensorSource} is a variable out of garafana which stand for the room and will lead to "dl_motion_motion" as i took 
  // always 2-3 letters for the rooms
  |> filter(fn: (r) => r["entity_id"] == "${MotionSensorSource}_motionsensor_occupancy" or r["entity_id"] == "${MotionSensorSource}_motion_motion")
  // add a column "myhour" with the hour of the day (0..23) depending of the current time in "_time"
  |> map(fn: (r) => ({ r with "myhour": date.hour(t: r._time) }))
  // group all data by the hour of the day
  |> group(columns: ["myhour"])
  // sum data for each hour
  |> sum()
  // ungroup and make a complete picture
  |> group()
  |> yield(name: "last")

```
