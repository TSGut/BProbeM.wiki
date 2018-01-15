Since `BProbe` is a [Wolfram Mathematica](https://www.wolfram.com/mathematica/) package, Mathematica is obviously required.

Note that this package was developed using Mathematica version 10.0 and is not tested thoroughly for previous versions. It is therefore highly recommended to use this package with Mathematica version 10.0 or higher.

## Automatic Installation

The fastest way to install this package is by just copying the following command into a local Mathematica notebook and evaluate it:
```Mathematica
Import["https://raw.githubusercontent.com/vootey/BProbe/master/Install/BootstrapInstall.m"];
```


## Manual Installation

If you do not trust the automatic installer script, you can opt for a manual installation of the package. To this end download the latest BProbe tarball from [here](https://github.com/vootey/BProbe/releases/latest) and extract it into Mathematica’s application folder (which can be found by evaluating
```Mathematica
FileNameJoin[{$UserBaseDirectory, "Applications"}]
```
within a Mathematica notebook).


## Loading the package

You can check whether the installation was successful by trying to load the package via the Mathematica command:
```Mathematica
<< BProbe`
```
If no error message is produced, it can be assumed that the package loaded correctly and the
installation was successful.


## Deinstallation
For a full deinstallation of the package, just delete the folder given by the Mathematica command:
```Mathematica
FileNameJoin[{$UserBaseDirectory, "Applications", "BProbe"}]
```
For example on Linux machines `~/.Mathematica/Applications/BProbe`.
