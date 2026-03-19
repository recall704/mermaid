# XY Chart Beta

Use `xychart-beta` for simple plotted series when axes matter more than percentages.

## XY Chart

```mermaid
xychart-beta
    title "Sales Revenue"
    x-axis [jan, feb, mar, apr, may, jun, jul, aug, sep, oct, nov, dec]
    y-axis "Revenue (in $)" 4000 --> 11000
    bar [5000, 6000, 7500, 8200, 9500, 10500, 11000, 10200, 9200, 8500, 7000, 6000]
    line [5000, 6000, 7500, 8200, 9500, 10500, 11000, 10200, 9200, 8500, 7000, 6000]
```

## Guidance

- Keep series names short.
- Use explicit axis labels and small datasets.
- Avoid decorative styling.
- If parsing fails, consider `pie`, `timeline`, or `flowchart` depending on intent.
