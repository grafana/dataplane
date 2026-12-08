# Numeric data frame kind

Data frames of the kind _numeric_ are generally similar to their corresponding time series type, except that their value is a single number, instead of a series of (time, numeric value). 

In numeric kinds the value of each metric is a single number like 1, 2.3, or NaN. This generally corresponds to a Prometheus instant vector, or to a SQL table with string and number columns and multiple rows.

## Numeric Wide Format (NumericWide)

Version: 0.1

Example:

<table>
  <tr>
   <td>
      <strong>Type: Number</strong><br/>
      <strong>Name: cpu</strong><br/>
      <strong>Labels: &#123;"host":<em> "a"&#125;</em></strong>
   </td>
   <td>
      <strong>Type: Number</strong><br/>
      <strong>Name: cpu</strong><br/>
      <strong>Labels: &#123;"host":<em> "b"</em>&#125;</strong>
   </td>
  </tr>
  <tr>
      <td>1</td>
      <td>6</td>
  </tr>
</table>

Properties:

- There should only be one frame with the type indicator
- There should be no rows or a single row in the frame
- All fields should have a numeric or bool type (e.g. if Go float64, \*int, etc)
- Field Labels are used

Remainder Data:

- Any additional frames without the type indicator or a different one
- Any time or string fields

## Numeric Multi Format (NumericMulti)

Version: 0.1

This logically is no different than NumericWide, except that instead of having one frame with multiple Fields there are multiple frames with a single field.

**Example:**

Frame 0:

<table>
  <tr>
   <td>
      <strong>Type: Number</strong><br/>
      <strong>Name: cpu</strong><br/>
      <strong>Labels: &#123;"host":<em> "a"&#125;</em></strong>
   </td>
  </tr>
  <tr>
      <td>1</td>
  </tr>
</table>

Frame 1:

<table>
  <tr>
   <td>
      <strong>Type: Number</strong><br/>
      <strong>Name: cpu</strong><br/>
      <strong>Labels: &#123;"host":<em> "b"</em>&#125;</strong>
   </td>
  </tr>
  <tr>
      <td>6</td>
  </tr>
</table>

Properties:

- There should be no rows or a single row in the frame
- There should be one value field per frame

Remainder Data:

- Any time or string fields
- Any value fields after the first
- Any additional frames without the type indicator

## Numeric Long Format (NumericLong) [SQL-Table-Like]

Version: 0.1

This is the response one would imagine with a query like `Select Host, avg(cpu) … group by host". This is similar to the TimeSeriesLong format in that dimensions exist in string columns[^9].

Example:

<table>
  <tr>
   <td>
      <strong>Type: Number</strong><br/>
      <strong>Name: cpu</strong><br/>
      <strong>Labels: nil</strong>
   </td>
   <td>
      <strong>Type: String</strong><br/>
      <strong>Name: host</strong><br/>
      <strong>Labels: nil</strong>
   </td>
  </tr>
  <tr>
      <td>1</td>
      <td>a</td>
  </tr>
  <tr>
      <td>6</td>
      <td>b</td>
  </tr>
</table>

Properties:

- There should be a single Frame
- There may be one or more value fields
- If there is more than one row there needs to be one or more string fields
- Each string column is a dimension, where the field/field name is the name of the dimension, and the corresponding values of the field are the dimensions value (e.g. a field with the name "host" would create a dimension like "host=web1" for a row/value in that field containing "web1"
- The Labels property of each Field is unused
- For each value field, the unique combination of item name (value Field Name) and its set of key (String field Name) and value (string field values) pairs form each unique item identifier.

Remainder Data

- Any additional frames with a different or no type indicator
- Any time fields

## Numeric Full Long Format

For [SQL expressions](./contract-spec.md#full-long-in-sql-expressions), data sources return Numeric Wide or Numeric Multi and Grafana generates Numeric Full Long. Grafana sets `Frame.Meta.Type` to `numeric-full-long` and leaves `Frame.Meta.TypeVersion` at its default of `0.0`.

Each row represents one numeric item. Numeric Long uses a separate numeric column for each metric name. Numeric Full Long stores the metric name in `__metric_name__` and puts all metric values in `__value__`.

If a Prometheus **Both** query returns Numeric Multi instant results and Time Series Multi range results together, Grafana converts both to a single [Time Series Full Long](./timeseries.md#time-series-full-long-format) frame with a `time` column.

| `__metric_name__` | `__value__` | `host` | `region` |
| --- | ---: | --- | --- |
| `cpu` | 1 | `a` | `null` |
| `cpu` | 6 | `a` | `""` |
| `memory` | 12 | `a` | `west` |

The first `cpu` item has only the `host` label. The second also has the `region` label, with an empty value. Both items can appear in the same frame and keep their distinct label sets.

## Notes

[^9]: Other than this connection, "Long" is perhaps a bad name in this context, numeric table perhaps?
