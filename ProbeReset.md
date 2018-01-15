`ProbeReset` resets the package in a way, so that the [`ProbeScan`](ProbeScan) starts a completely new calculation. Additionally it is possible to set a new starting point via [StartingPoint](#options). If the option [StartingPoint](#options) is not specified, the starting point isn't changed.
If you want it to change it back to a global minimum of the displacement energy, you can do this by specifying `StartingPoint->"GlobalMinimum".

After the initialization of the package with [`ProbeInit`](ProbeInit), a call of `ProbeReset` is not necessary.

### Options

`ProbeReset` admits the following options:

Options | Description
:------:|:------------
`StartingPoint` | If you want to change the starting point of the calculation, you can change it with this option. In this case you can specify a point in ![](http://mathurl.com/plpn9q4.png) via a [`List`](https://reference.wolfram.com/language/ref/List.html) of m values.<br>**Example:** `StartingPoint->{0.1,0.2,5.}`


### Example

```Mathematica
<< BProbe`

t = PauliMatrix[{1,2,3}];
ProbeInit[t];

Print[ ProbeGetPoints[] ];
(* the result is a list with one point (the starting point) *)

(* do the calculations *)
ProbeScan[];

Print[ ProbeGetPoints[] ];
(* the result is a list consisting of a lot of points *)

(* reset the calculation status *)
ProbeReset[];

Print[ ProbeGetPoints[] ];
(* the result is a list with one point again *)
```