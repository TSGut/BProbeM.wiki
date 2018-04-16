`ProbeGetEnergies` is similar to [`ProbeGetGroundstateEnergy`](ProbeGetGroundstateEnergy). The difference is, it does not only return the smallest energy, but all energies of the Laplace or Dirac operator at the input point p in question.

This is basically equivalent to running `Eigenvalues[ProbeGetOperator[]@@N[p]]` for the Laplace and squared Dirac operator. For the non-squared Dirac operator `ProbeGetEnergies` returns the absolute values of the operator eigenvalues since this is necessary for the energy based algorithm of BProbeM. See the example for details.

This method admits no options.

### Arguments

`ProbeGetEnergies` has the following (non-optional) arguments:

Argument | Description
:-------:|:-----------
`point` | A point in the target space ![](http://mathurl.com/jswxa39.png), which must be represented as a [`List`](https://reference.wolfram.com/language/ref/List.html) of d numbers.


### Example

```Mathematica
<< BProbeM`

t = PauliMatrix[{1,2,3}];
(* With no selection made, this will compute the Laplace operator *)
ProbeInit[t];

(* prints out the eigenvalues of the Laplace operator *)
(* in question at the point  *)
p={1,0,0};
Print[ ProbeGetEnergies[p] ];

(* easily verify that the methods are a shortcut to the EVs of the operator *)
Eigenvalues[ProbeGetOperator[]@@N[p]]

(* Now use the non-squared Dirac operator instead *)
ProbeInit[t,Probe->"Dirac"];

(* prints out the energies of the Dirac operator *)
(* note positivity, since absolute values are taken for the non-squared Dirac!  *)
p={1,0,0};
Print[ ProbeGetEnergies[p] ];

(* The other method does not take absolute values and thus returns the list of EVs directly *)
Eigenvalues[ProbeGetOperator[]@@N[p]]
```