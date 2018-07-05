## What is `BProbeM`?

`BProbeM, a fuzzy quantum geometry scanner`, is a [Wolfram Mathematica](https://www.wolfram.com/mathematica/) package. It is the implementation of an algorithm which rasterizes the semi-classical limit of a fuzzy brane described by a set of matrices. 

BProbeM is a [fork](https://en.wikipedia.org/wiki/Fork_(software_development)) of [BProbe](https://github.com/lschneiderbauer/BProbe), adding several features for scanning such as the newly added directional scans, improves and completes missing documentation and improves typical scenario computation times by changing how some internal procedures are handled.

The underlying theory is not described in this documentation, and for a comprehensive treatment is referred to [the paper introducing the original BProbe](https://arxiv.org/abs/1601.08007).

For the purposes of citing use of this package: [![DOI](https://zenodo.org/badge/113610208.svg)](https://zenodo.org/badge/latestdoi/113610208)

## Installation & Getting Started

How to install and use this package is described in [Installation & Getting-Started](Installation-&-Getting-Started).

## How to use this package

The methods constituting this package can be divided into four categories:

* Initialization
	* [`ProbeInit`](ProbeInit) ([arguments](ProbeInit#arguments), [options](ProbeInit#options), [example](ProbeInit#example))
* Directional scanning in preparation for the 'actual' scan
	* [`ProbeDirectionalScan`](ProbeDirectionalScan) ([options](ProbeDirectionalScan#options), [example](ProbeDirectionalScan#example))
	* [`ProbeGetDirectionalData`](ProbeGetDirectionalData)([example](ProbeGetDirectionalData#example))
	* [`ProbeShowDirectionalPlot`](ProbeShowDirectionalPlot)([example](ProbeGetDirectionalData#example))
* 'Actual' scanning using quasi-coherent state algorithm
	* [`ProbeScan`](ProbeScan) ([options](ProbeScan#options), [example](ProbeScan#example))
	* [`ProbeReset`](ProbeReset) ([options](ProbeReset#options), [example](ProbeReset#example))
	* [`ProbeGetPoints`](ProbeGetPoints) ([example](ProbeGetPoints#example))
	* [`ProbeGetTangentspaces`](ProbeGetTangentspaces) ([example](ProbeGetTangentspaces#example))
* Helper functions
	* [`ProbeGetOperator`](ProbeGetOperator)([example](ProbeGetOperator#example))
	* [`ProbeGetGroundstateEnergy`](ProbeGetGroundstateEnergy) ([arguments](ProbeGetGroundstateEnergy#arguments), [example](ProbeGetGroundstateEnergy#example))
	* [`ProbeGetEnergies`](ProbeGetEnergies) ([arguments](ProbeGetEnergies#arguments), [example](ProbeGetEnergies#example))
	* [`ProbeGetGroundstate`](ProbeGetGroundstate) ([arguments](ProbeGetGroundstate#arguments), [example](ProbeGetGroundstate#example))
	* [`ProbeGetGroundstates`](ProbeGetGroundstates) ([arguments](ProbeGetGroundstates#arguments), [example](ProbeGetGroundstates#example))
	* [`ProbeGetExpectedLocation`](ProbeGetExpectedLocation) ([arguments](ProbeGetExpectedLocation#arguments), [example](ProbeGetExpectedLocation#example))
	* [`MatrixRepSU2`](MatrixRepSU2) ([arguments](MatrixRepSU2#arguments), [example](MatrixRepSU2#example))
	* [`MatrixRepSU3`](MatrixRepSU3) ([arguments](MatrixRepSU3#arguments), [example](MatrixRepSU3#example))

[`ProbeScan`](ProbeScan) is the primary scanning utility. It implements the algorithm to rasterize the semi-classical limit of the brane configuration defined by a set of matrices as submanifold of the target space ![](http://mathurl.com/jswxa39.png). After scanning, the coordinates of the collected points can be retrieved with the method [`ProbeGetPoints`](ProbeGetPoints). Optionally, information about their tangent spaces is obtainable via [`ProbeGetTangentspaces`](ProbeGetTangentspaces).

The commands [`ProbeDirectionalScan`](ProbeDirectionalScan), [`ProbeGetDirectionalData`](ProbeGetDirectionalData), [`ProbeShowDirectionalPlot`](ProbeShowDirectionalPlot) are used for preliminary directional scanning which is very useful for helping with the appropriate selection of starting points and parameters in preparation for the actual scan. Getting familiar with this procedure will be crucial for the sensible use of the package on non-trivial examples. On trivial examples, [`ProbeScan`](ProbeScan) can manage on its own, but with more complicated structures manual focusing can increase scan quality quite drastically.

The commands [`ProbeGetOperator`](ProbeGetOperator),[`ProbeGetGroundstateEnergy`](ProbeGetGroundstateEnergy), [`ProbeGetEnergies`](ProbeGetEnergies), [`ProbeGetGroundstate`](ProbeGetGroundstate), [`ProbeGetGroundstates`](ProbeGetGroundstates) and [`ProbeGetExpectedLocation`](ProbeGetExpectedLocation) are helper functions which have nothing to do with the actual scanning procedure. However, they can be used to get specific information of certain points in the target space ![](http://mathurl.com/jswxa39.png).

Before the methods with the `Probe` prefix can be used, the package *has to be initialized* by calling the method [`ProbeInit`](ProbeInit).

In addition, this package provides matrix representations of SU(2) and SU(3) through the methods [`MatrixRepSU2`](MatrixRepSU2) and [`MatrixRepSU3`](MatrixRepSU3) for convenience, since they exhibit a class of more or less well known fuzzy branes.

For a detailed description of the methods and examples please visit the associated Wiki-pages. They are accompanied with small examples. Two larger examples that go through a typical application process including the thought process of BProbeM are provided in the [Examples](#examples)-section.

## Large Example Notebooks

### Fuzzy 2-sphere

See the attached [Wolfram Mathematica notebook on the Fuzzy 2-sphere (Right Click + Save As)](fuzzy_sphere.nb).

### [Gaussian Unitary Matrix Distribution](http://reference.wolfram.com/language/ref/GaussianUnitaryMatrixDistribution.html)

See the attached [Wolfram Mathematica notebook on GUE matrices (Right Click + Save As)](gue_matrices.nb).

## A Training Notebooks

As an additional service for learning how to use this package, we include a sort of "exercise" notebook here as well. In this notebook we will provide a set of matrices and it is up to you to study its semi-classical limit. Since the notebook provides the matrices explicitly, it is easy to check if you correctly identified what is going on in the matrix set but we also provide a helper notebook which walks you through this exercise as well. Remember: The challenge is to understand the structure of an unknown matrix geometry, so try to approach it as such.

[The exercise notebook with very little guidance (Right Click + Save As)](exercise_nohelp.nb).

[The exercise notebook with a bit of help (Right Click + Save As)](exercise_withhelp.nb).