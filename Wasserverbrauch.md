
```
// domain_sensor_wasserzaehler_downsample 0 2 * * FRI
from(bucket: "home_assistant")
  //|> range(start: 2023-01-01T00:00:00Z, stop: now())
  |> range(start: -duration(v: "8d"))
  |> filter(fn: (r) => r["_measurement"] == "L")
  |> filter(fn: (r) => r["domain"] == "sensor")
  |> filter(fn: (r) => r["entity_id"] == "wasserzaehler")
  |> filter(fn: (r) => r["_field"] == "value")
  |> aggregateWindow(every: 1d, fn: last, createEmpty: false)
  |> to(bucket: "home_assistant_downsampled", org: "home_assistant_org")
```