Epitome Now
-----------
Epitome, now, is a mix of BASH scripts and Python scripts. There is a very small epitome module that contains some useful functions shared across these python scripts, but the overall structure is pretty fragile.

Epitome + Ninet: A Future You Can Count On
------------------------------------------
Ninet is a very new and under-developed python package for doing network analysis on fMRI data. It seems that the plotting and time-series manipulation scripts in python could rely on Ninet. By turning these scripts into a set of functions, the epitome script would simply be a python program that depends on ninet and calls a set of ninet functions.

Ninet would also have the capability of producing these wonderful QC plots. Epitome would handle the production of the experiment-wide plots, but ninet would contain the code for the individual plots. This way, people could use these plots ad-hoc on their own data (or write their own QC omnibus scripts around them).

Therefore, Epitome would only contain the scripting bits that it currently contains.   Like AFNI, FSL, Freesurfer, etc., Epitome would rely on Ninet to do any actual data manipulation.