`ProbeShowDirectionalPlot` is a simple command that reproduces the automatically created directional scan plot generated from [`ProbeDirectionalScan`](ProbeDirectionalScan). Naturally, it thus requires [`ProbeDirectionalScan`](ProbeDirectionalScan) to be run before being able to be used.

`ProbeShowDirectionalPlot` allows no options or arguments. If you wish to create more customized plots instead of this automatic one, you can obtain the data generated from [`ProbeDirectionalScan`](ProbeDirectionalScan) via the [`ProbeGetDirectionalData`](ProbeGetDirectionalData) command.

### Example

```Mathematica
<< BProbe`

(* initialization *)
t = PauliMatrix[{1,2,3}];
ProbeInit[t];

ProbeDirectionalScan[0.2,ShowAutoPlot->False];
(* Since we disabled ShowAutoPlot, this will execute without any output. *)

ProbeShowDirectionalPlot[];
(* This will print automatic directional scan ListPlot which we chose to skip above. *)
(* Since the Pauli Matrices exhibit exceptional rotational symmetry the scans of all 3 axes will overlap. *)

```