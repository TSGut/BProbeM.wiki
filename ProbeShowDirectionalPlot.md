`ProbeShowDirectionalPlot` is a simple command that reproduces the automatically created directional scan plot generated from [`ProbeDirectionalScan`](ProbeDirectionalScan). Naturally, it thus requires [`ProbeDirectionalScan`](ProbeDirectionalScan) to be run before being able to be used.

`ProbeShowDirectionalPlot` allows no options or arguments. If you wish to create more customized plots instead of this automatic one, you can obtain the data generated from [`ProbeDirectionalScan`](ProbeDirectionalScan) via the [`ProbeGetDirectionalData`](ProbeGetDirectionalData) command.

## Examples

### Fuzzy 2-sphere

```Mathematica
<< BProbeM`

(* initialization *)
t = PauliMatrix[{1,2,3}];
ProbeInit[t];

ProbeDirectionalScan[0.2,ShowAutoPlot->False];
(* Since we disabled ShowAutoPlot, this will execute without any output. *)

ProbeShowDirectionalPlot[];
(* This will print automatic directional scan ListPlot which we chose to skip above. *)
(* Since the Pauli Matrices exhibit exceptional rotational symmetry *)
(* the scans of all 3 axes will overlap. *)
```

### [Gaussian Unitary Matrix Distribution](http://reference.wolfram.com/language/ref/GaussianUnitaryMatrixDistribution.html)

```Mathematica
<< BProbeM`

(* Generate 5x20x20 random GUE matrices *)
RandoMatrices = ConstantArray[0, 5];
For[i = 1, i <= 5, i++,
    RandoMatrices[[i]] = RandomVariate[GaussianUnitaryMatrixDistribution[20]];
];

ProbeInit[RandoMatrices];

ProbeDirectionalScan[0.1,ShowAutoPlot->False];
(* Since we disabled ShowAutoPlot, this will execute without any output. *)

ProbeShowDirectionalPlot[];
(* This will print automatic directional scan ListPlot which we chose to skip above. *)
(* Since the matrices are Gaussian they will not exhibit strong rotational symmetry. *) 
(* The 5 scans will thus not overlap. *)

```