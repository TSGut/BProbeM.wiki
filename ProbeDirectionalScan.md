### Options

`ProbeDirectionalScan` admits the following options:

Options | Description
:------:|:------------
`StepNumber`| Set how many steps of length determined by input stepsize are taken in each direction. If a non-natural number is entered, the program takes its absolute value and then its ceiling function to arrive at a natural number.<br>**Detault:** `StepNumber->100`<br>**Example:** `StepNumber->500`
`ShowAutoPlot` | If set to True this will automatically print a ListPlot of the directional scan data. Regardless of this setting, this autoplot can be printed again using the the [`ProbeShowDirectionalPlot[]`](ProbeShowDirectionalPlot) command. More customized plots should be created using the [`ProbeGetDirectionalData[]`](ProbeGetDirectionalData) command.<br>**Detault:**`True`