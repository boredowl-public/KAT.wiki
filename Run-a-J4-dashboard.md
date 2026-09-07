# Run a J4 dashboard

Dashboards are defined by J4 source running in KAT.

1. Load the project and select its J4 Record.
2. Run the definitions that create callback words.
3. Run the dashboard and widget definitions.
4. Call `render` after structural changes.
5. Feed known test values to the generated widget words.
6. Attach live signal handlers only after the static dashboard behaves correctly.

```forth
2 2 ." Turbine" dashboard
0 1 ." Speed:GAUGE(units=RPM,min=0,max=500)" widget
render

125 Speed
```

For grids, spans, stacked widgets, tabs, properties and multiple graph inputs, see [K4 Book, Chapter 20](https://k4book.online/chapter-20/).

