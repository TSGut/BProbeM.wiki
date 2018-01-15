`ProbeGetPoints` returns the [`List`](https://reference.wolfram.com/language/ref/List.html) of already calculated points. A point is itself represented as a [`List`](https://reference.wolfram.com/language/ref/List.html) consisting of d numbers.

If for example [`ProbeScan`](ProbeScan) was not called before, the returned list simply consists of one point (the starting point).

This method admits no arguments nor options.


## Example

### Fuzzy 2-sphere

```Mathematica
<< BProbe`

(* initialization *)
t = PauliMatrix[{1,2,3}];
ProbeInit[t];

(* Activate the scanning procedure *)
ProbeScan[];

(* You can store all the calculated points as follows. *)


(* Create a 3D Plot consisting of the calculated points *)
ListPointPlot3D[ProbeGetPoints[], BoxRatios -> Automatic]

(* when the calculation has finished, you can, of course, *)
(* also just retrieve the plain point list and store *)
(* it in the variable 'pl' in this case *)

```

### Live-updating Fuzzy 2-sphere

The following neat example plots the generated points "on the fly", so that you can watch the calculation. It is not generally recommended to do this unless the matrices in question are relatively small and the computation is thus sufficiently fast, since Mathematica's [Dynamic](http://reference.wolfram.com/language/ref/Dynamic.html) environment comes at a relatively large computational cost.
```Mathematica
<< BProbe`

(* initialization *)
t = PauliMatrix[{1,2,3}];
ProbeInit[t];

(* Create a 3D Plot consisting of the calculated points *)
Dynamic[ListPointPlot3D[ProbeGetPoints[], BoxRatios -> Automatic]]

(* at this point you will just see one point in the plot *)

(* now activate the scanning procedure and watch the plot *)
ProbeScan[];

(* If your computer is not too fast, *)
(* you should see the sphere building up over time *)

(* when the calculation has finished, you can, of course, *)
(* also just retrieve the plain point list and store *)
(* it in the variable 'pl' in this case *)
pl = ProbeGetPoints[];
```
