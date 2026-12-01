## Definition

*TODO*

## Default behavior

The tooltip follows some default behavior depending on the chart type.

### Cartesian charts
The tooltip lists the series available at the current cursor position in the projection area. With more than 10 series (`maxTooltipItems` on the `<Tooltip>` component), it shows only the series under the cursor when there is one. The list scrolls after 10 rows (`maxVisibleTooltipItems`).

<img width="287" alt="Screenshot 2022-10-12 at 11 39 24" src="https://user-images.githubusercontent.com/1421091/195308310-a0b7c494-5b99-412c-aa4d-b6cf477aaa54.png">


It shows a formatted `HEADER` that follows the [X-axis formatting configuration](#axis-tick-format-configuration).

The body of the tooltip is defined as a list of labels and values.

The `LABEL` that represent the series name. Its default value depends, in cascade, from these configured props:
  1. `id`
  2. `name` as string
  3. one of the previous dash-concatenated with the values retrieved by each `splitSeriesAccessors`
  4. one of the previous dash-concatenated with the values retrieved by each `yAccessors`
  5. `name` as function

```tsx
<BarSeries id="overall name fallback" name="name" splitSeriesAccessors={["first","second"]} yAccessors={["y1", "y2"]} />
```

The `VALUE` represents the value on the Y axis of each series. Is formatted using, in cascade, one of the following:

1. `tickFormat` in an `<Axis>` component
```tsx
<Axis tickFormat={(d) => `prefix ${d} postfix`} .../>
```

2. the `tickFormat` in the `<Series>` component
```tsx
<BarSeries tickFormat={(d) => `prefix ${d} postfix`} .../>
```

3. the `labelFormat` in the `<Series>` component
```tsx
<BarSeries labelFormat={(d) => `prefix ${d} postfix`} .../>
```


### Partition charts

Shows the entire hierarchy from the root element to the element right below the cursor position.

<img width="628" alt="Screenshot 2022-10-12 at 12 02 07" src="https://user-images.githubusercontent.com/1421091/195313856-3d57ee93-8444-4813-96bf-f9c62db62dfd.png">


It shows each hierarchy element name, formatted via the `nodeLabel` defined in
```tsx
<Partition layers={[{ nodeLabel: (d) => `${d}` }]} />
```

The `ABSOLUTE VALUE` is retrieved via the `valueAccessor` and formatted with the `valueFormatter`:

```tsx
<Partition valueAccessor={(d: Datum) => d.value} valueFormatter={(v: number) => `${d/1000}K`}} />
```

The `ABSOLUTE % VALUE` is visible if a formatter is configured in the `percentFormatter` prop:

```tsx
<Partition percentFormatter={(v: number) => `${d.toFixed(1)}%`}} />
```

By default, if present, the `ABSOLUTE % VALUE` is presented within parenthesis right after the `ABSOLUTE VALUE`: `ABSOLUTE VALUE (ABSOLUTE % VALUE)`.


#### Linear partition charts

Charts like *flamegraph* and *icicle charts* are called Linear Partition charts. For those charts, we follow the same default pattern described in the [partition charts](#partition_charts) with the exception that we just show only the last element of the hierarchy.
This behavior is dictated by the fact that such charts can represent a very deep hierarchy and the tooltip will become useless in such a context.

<img width="350" alt="Screenshot 2022-10-12 at 12 05 25" src="https://user-images.githubusercontent.com/1421091/195314737-62b073f4-e936-4961-b8ad-f4c28a338112.png">

In the example above, the absolute value is hidden (by returning an empty string in the `valueFormatter` function).

### Goal/Gauge/Bullet graph

<img width="424" alt="Screenshot 2022-10-12 at 12 07 57" src="https://user-images.githubusercontent.com/1421091/195315177-ce74f0e2-1ce5-4088-b55b-369d4576bf36.png">

The `VALUE` is formatted via:
```tsx
<Goal tooltipValueFormatter={(d) => `${d} KB`} .../>
```
The `LABEL` instead is currently hardcoded to `Actual`. This is subject to change in [#1845](https://github.com/elastic/elastic-charts/issues/1845)

### Heatmap

The tooltip shows the 3 dimensions used to represent the data: two `DIMENSION VALUES` and the cell `VALUE`.

<img width="571" alt="Screenshot 2022-10-12 at 12 44 17" src="https://user-images.githubusercontent.com/1421091/195322847-1e7c693f-aded-4429-bdd3-05d52c9813fa.png">

The `VALUE` is retrieved via the `valueAccessor` prop and formatted via the `valueFormatter` prop.

```tsx
<Heatmap valueAccessor={d => d.value} valueFormatter={d => `${d.toFixed(0)} K`} ... />
```


The `VALUE LABEL` is retried by `name` or from the `id` if `name` is not available.

```tsx
<Heatmap id="spec_id" name="heatmap value name" ... />
```

The `DIM. LABELS` are configured through the following props:
```tsx
<Heatmap xAxisLabelName="X" yAxisLabelName="Y" ... />
```

The `DIM. VALUES` are formatted through the following props:
```tsx
<Heatmap xAxisLabelFormatter={(d) => `${d}`} yAxisLabelFormatter={(d) => `${d}`}}
```

### Metric

no tooltip available

### Wordcloud

No tooltip available

## Available configurations

The default behaviour of the tooltip can be configured by changing a set of available parameters in its main configuration component:

```tsx
<Tooltip type={} />
```
*TODO*


### Visibility and placement

*TODO*

### External cursor events

*TODO*




