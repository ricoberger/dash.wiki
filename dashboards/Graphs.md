dash support multiple graph/visualization types. These are `singlestat`, `gauge`, `donut`, `sparkline`, `linechart` and `table`.

  - [[Singlestat|singlestat]]
  - [[Gauge|gauge]]
  - [[Donut|donut]]
  - [[Sparkline|sparkline]]
  - [[Linechart|linechart]]
  - [[Table|table]]

## Stats

Multiple graph types are supporting a `stats` array, to calulate the shown values. The `stats` array supports the following options:

- `min`: The smallest value in the series.
- `max`: The largest value in the series.
- `avg`: The average of all the non-null values in the series.
- `current`: The last value in the series.
- `total`: The sum of all the non-null values in the series.
- `first`: The first value in the series.
- `diff`: The difference between `first` and `current` (last value).
- `range`: The difference between `max` and `min`.
