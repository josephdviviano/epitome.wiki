FIX Pre-processing Requirements
-------------------------------
To use FIX, you need to use FSL registration tools and closely approximate the pre-processing of the training file used (FSL only wants people to use their FEAT GUI, so I had to work around this in a somewhat ungraceful way). Please see the FSL FIX documentation for more info. Below is a sample pre-processing pipeline to be used with the 'Standard.RData' training data for FIX:

    . ${DIR_PIPE}/epitome/modules/pre/init_epi high 0 alt+z scale normal
    . ${DIR_PIPE}/epitome/modules/pre/linreg_calc_fsl high corratio 12
    . ${DIR_PIPE}/epitome/modules/pre/linreg_fs2epi_fsl
    . ${DIR_PIPE}/epitome/modules/pre/gen_regressors scaled
    . ${DIR_PIPE}/epitome/modules/pre/filter scaled 1 off on off on on
    . ${DIR_PIPE}/epitome/modules/pre/volsmooth filtered EPI_mask 5.0
    . ${DIR_PIPE}/epitome/modules/pre/ica volsmooth EPI_mask
