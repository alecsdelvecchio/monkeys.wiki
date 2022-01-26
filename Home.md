**Welcome to the monkeys motor unit wiki!**

The raw EMG and cuff nerve stimulations (intensity and responses) were recorded and stored in .dat files with the Intan system (https://intantech.com/) (see Methods in the paper for more information, https://www.biorxiv.org/content/biorxiv/early/2021/12/08/2021.12.07.471592.full.pdf). 

The general architecture and workflow of the softwares follows this schematic:

raw (.dat) files -> MATLAB (.mat) -> offline filtering and decomposition -> motor unit tracking -> motor unit analysis

# 

Conversion from .dat to .mat

#

Motor unit decomposition

Motor units were identified through convolutive blind source separation, see Negro et al. J Neural Engineering https://iopscience.iop.org/article/10.1088/1741-2560/13/2/026027/meta

All the codes below and analysis will be applied to the processed EMG signals (after convolutive blind source separation). We 

