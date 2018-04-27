`MatrixRepSU3` returns a specific matrix representation of the group SU(3) with [highest weight] as given via non-optional argument, e.g. for `{1,0}` it will return the [Gell-Mann matrices]. The method returns a [`List`] of eight matrices.

This method admits no options.

### Arguments

`MatrixRepSU3` has the following (non-optional) arguments:

Argument | Description
:-------:|:-----------
`hightest_weight`    | The input argument is the [highest weight] of the desired matrix SU(3) representation. It is represented as [`List`] of two integers.


### Example

```Mathematica
<< BProbeM`

(* The following method returns a 3-dimensional representation, *)
(* namely a list of Gell-Mann matrices in the usual order*)
(* up to a factor of 2. *)
MatrixRepSU3[{1,0}]

(* The following returns the trivial representation. *)
MatrixRepSU3[{0,0}]
```

[`List`]: https://reference.wolfram.com/language/ref/List.html
[highest weight]: https://en.wikipedia.org/wiki/Weight_%28representation_theory%29
[Gell-Mann matrices]: https://en.wikipedia.org/wiki/Gell-Mann_matrices
