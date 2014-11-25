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


Personal Rant
-------------
The use of FIX is a 'noise' removal system, and I strongly suggest you *** DO NOT *** use it until it is better validated. However, I'm working through this because many neuroimagers aren't very interested in this validation and will use any tool [Stephen Smith](http://www.fmrib.ox.ac.uk/team/principal-investigators/stephen-smith/portrait/@@images/334b4f0f-bbcf-4758-a6a3-e2bccf2a0262.png) tells them to.

