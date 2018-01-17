The method `ProbeInit` expects a list of d matrices as argument. These matrices constitute the quantized embedding functions ![](http://mathurl.com/hedtgtf.png). In this sense they define the fuzzy brane embedded in [](http://mathurl.com/jswxa39.png).

* This method takes care of building the appropriate (Laplace-/Dirac-) operator for you which is needed to perform the rasterizing procedure.

* If no starting point for the rasterizing procedure is given via [options](#options), the method tries to find one for you.

* The gradient and eigenvalues of the Hesse matrix at the starting point are calculated and printed for inspection.

* `ProbeInit` tries to guess the correct dimension of the manifold which constitutes the semi-classical limit and prints it for inspection. This guess can be overridden by the [`ProbeScan`] option [Dimension](ProbeScan#options).

* A guess for an appropriate step size is calculated to get a rough idea of the manifold. The user can (and should) override this guess by the [`ProbeScan`] option [StepSize](ProbeScan#options).

**Note that calling the method `ProbeInit` is absolutely required before methods of this package with the prefix `Probe` can be used!**



### Arguments

`ProbeInit` has the following (non-optional) arguments:

Argument | Description
:-------:|:-------------
`list_of_matrices`     | These matrices constitute the quantized embedding functions ![](http://mathurl.com/hedtgtf.png). They have to be provided in the form of a Mathematica-[`List`](https://reference.wolfram.com/language/ref/List.html).



### Options

`ProbeInit` admits the following options:

Options | Description 
:------:|:------------
`Probe` | Possible option values are "Laplace" or "Dirac" respectively its squared version "DiracSq".<br>**Default:** `Probe->"Laplace"`<br>**Example:** `Probe->"DiracSq"`
`Subspace` | If one is only interested in a certain subspace ![](http://mathurl.com/plpn9q4.png) of the target space ![](http://mathurl.com/jfsg5e4.png), it is possible to specify a [`List`](https://reference.wolfram.com/language/ref/List.html) of numbers ![](http://mathurl.com/halaj5j.png) which selects the subspace ![](http://mathurl.com/j7lgyqb.png). The one-dimensional subspace ![](http://mathurl.com/nmxqdkt.png)  corresponds to the i-th quantized embedding function in the [`List`](https://reference.wolfram.com/language/ref/List.html) which was provided as argument. Of course, the dimension m of the subspace ![](http://mathurl.com/plpn9q4.png) has to be smaller than the dimension d of the target space ![](http://mathurl.com/jswxa39.png). If this option is omitted, no subspace selection takes place.<br>**Example:** `Subspace->{1,3,5}`
`StartingPoint` | In most non-trivial circumstances it makes sense to use different starting points than the automatically determined one, since it might not even be computationally viable to determine a global minimum. In this case the user can specify a point in ![](http://mathurl.com/plpn9q4.png) via a `List` of m values. If such a point is specified, the program will skip the search for a global minimum, speeding up the procedure immensely.<br>**Example:** `StartingPoint->{0.1,0.2,5.}`



### Example

```Mathematica
(* load the package *)
<< BProbeM`

(* generate a list t consisting of the 3 Pauli matrices *)
t = PauliMatrix[{1,2,3}];

(* initialize the package *)
ProbeInit[t, Probe->"Dirac", Subspace->{1,2}];
```

This example loads the package, generates a list of three Pauli matrices and uses them to initialize
the package. In this case the target space is R^3 where a two-dimensional subspace R^2 is selected.

[`ProbeScan`]: ProbeScan