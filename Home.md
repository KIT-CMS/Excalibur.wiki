> This Wiki is still under construction, so some information may be incomplete or inaccurate

**Excalibur** is a high energy physics analysis tool for performing
studies using *Z+Jets* data recorded at the CMS experiment at CERN,
and in particular for deriving part of the residual corrections needed
for calibrating the jet energy scale. It is built on top of the event
data processing framework
[Artus](https://github.com/KIT-CMS/Artus "Artus Analysis").

## Repository structure

This repository hosts the source code and configuration files for
*Excalibur* and the associated plotting tool, *Merlin*.
The directory structure is as follows:

- `Compile` (*Excalibur* source code)
- `Plotting` (*Merlin* plotting tool source code and configs)
- `cfg` (configuration files for Excalibur)
- `data` (correction factors, weight files, etc.)
- `docs` (*Excalibur* documentation)
- `scripts` (init scripts and other useful tools)
- `test` (test scripts)

The following directories are created when running *Merlin*
(`merlin.py`):
- `plots` (ouput files created by *Merlin*)
- `websync` (temporary folder for web sync when running with `--www`)

## Input Format

Both **Artus** and **Excalibur** make use of event data stored in
[ROOT](https://root.cern.ch/ "ROOT Data Analysis Framework") files.
These files contain event data extracted from CMS EDM data sets
by the [ĸappa](https://github.com/KIT-CMS/Kappa "Kappa") framework
in a process known as "skimming".

The format of Kappa ROOT files is different from that of the
original EDM formats (RECO, AOD, MINIAOD, etc.).
The interface for accessing the event data stored in these files
is defined in the
[ĸappa](https://github.com/KIT-CMS/Kappa "Kappa") and
[KappaTools](https://github.com/KIT-CMS/KappaTools "KappaTools")
packages.


## See also

The predecessor of this framework was also named *excalibur* and can be
found [here](https://ekptrac.ekp.kit.edu/trac/excalibur "excalibur")
(protected).

Please also have a look at the documentation for
[Artus](https://github.com/KIT-CMS/Artus/blob/master/README.md "Artus Readme")
and
[HarryPlotter](https://github.com/KIT-CMS/Artus/blob/master/HarryPlotter/README.md "HarryPlotter Readme").