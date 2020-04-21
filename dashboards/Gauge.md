```yaml
width: <int>
type: <string>
title: <string>
queries: [ <query> ]
options: <options>
```

- `width`: Width of the graph in the row. Must be a value between `0` and `100`. The sum of all values in a row should be `100`.
- `type`: The type must be `gauge` for a gauge.
- `title`: Title of the Graph.

## Query

```yaml
query: <string>
label: <string>
```

- `query`: Query to retrieve the data from the selected datasource. The returned value for the query must be between `0` and `100`.
- `label`: This field is not used for gauges.

## Options

```yaml
stats: [ <string> ]
thresholds: [ <float> ]
colors: [ <string> ]
```

- `stats`: Array of stats which should be shown. The default value is `current`. For a gauge only the first value of the array is used.
- `thresholds`: Threshold which are used for the different colors. The length of the array must be the length of `colors - 1`.
- `colors`: Colors for the metrics. The array length must be the length of `thresholds + 1`.
