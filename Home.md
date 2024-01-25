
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
  // add a column named "_weekday" where the 
  |> map(fn: (r) => ({ r with "_weekday": date.weekDay(t: r._time) }))
  |> group(columns: ["_weekday"])`
  |> sum()  
  |> group()
  |> yield(name: "last")
```

