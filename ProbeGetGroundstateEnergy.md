`ProbeGetGroundstateEnergy` returns the ground state energy of the (Laplace-/Dirac-) probe in question for a given point p in ![](http://mathurl.com/jswxa39.png) (as argument). 

This method admits no options.


### Arguments

`ProbeGetGroundstateEnergy` has the following (non-optional) arguments:

Argument | Description
:-------:|:-----------
`point` | A point in the target space ![](http://mathurl.com/jswxa39.png), which must be represented as a [`List`](https://reference.wolfram.com/language/ref/List.html) of d numbers.


### Example

```Mathematica
<< BProbeM`

t = PauliMatrix[{1,2,3}];
ProbeInit[t];

(* prints out smallest eigenvalue of the (Laplace-/Dirac-) operator *)
(* in question at the point {1,0,0} *)
Print[ ProbeGetGroundstateEnergy[{1,0,0}] ];
```