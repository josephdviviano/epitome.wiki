FSL Fix Usage
-------------
In FSL's infinite wisdom, their FIX tool can only be used after using their FEAT GUI. This is pretty much antithetical to the epitome system, so I'm trying to figure out how to hack FIX to work within a command-line only pipelining system.

Personal Rant
-------------
The use of FIX is an unscientific (theoryless) 'noise' removal system, and I strongly suggest you *** DO NOT *** use it. However, I'm working through this because many neuroimagers have no interest in developing theories and will use any tool [Stephen Smith](http://www.fmrib.ox.ac.uk/team/principal-investigators/stephen-smith/portrait/@@images/334b4f0f-bbcf-4758-a6a3-e2bccf2a0262.png) tells them to.

Faking a FEAT Run: Test 1
-------------------------
    . ${DIR_PIPE}/epitome/modules/pre/init_epi high 0 alt+z scale normal >> ${DIR_DATA}/${DIR_EXPT}/${SUB}/cmd_141121_112032_REST-FIX-1.sh
    . ${DIR_PIPE}/epitome/modules/pre/linreg_calc_fsl high corratio 12 >> ${DIR_DATA}/${DIR_EXPT}/${SUB}/cmd_141121_112032_REST-FIX-1.sh
    . ${DIR_PIPE}/epitome/modules/pre/linreg_fs2epi_fsl >> ${DIR_DATA}/${DIR_EXPT}/${SUB}/cmd_141121_112032_REST-FIX-1.sh
    . ${DIR_PIPE}/epitome/modules/pre/gen_regressors scaled >> ${DIR_DATA}/${DIR_EXPT}/${SUB}/cmd_141121_112032_REST-FIX-1.sh
    . ${DIR_PIPE}/epitome/modules/pre/filter scaled 1 off on off on on >> ${DIR_DATA}/${DIR_EXPT}/${SUB}/cmd_141121_112032_REST-FIX-1.sh
    . ${DIR_PIPE}/epitome/modules/pre/linreg_epi2mni_fsl filtered 3.0 >> ${DIR_DATA}/${DIR_EXPT}/${SUB}/cmd_141121_112032_REST-FIX-1.sh

Then in the ica_fix module:

    mkdir MELODIC.${ID}.${NUM}/reg
    mkdir 
    cp anat_EPI_brain.nii.gz MELODIC.${ID}.${NUM}/reg/example_func.nii.gz
    cp anat_T1_brain.nii.gz MELODIC.${ID}.${NUM}/reg/highres.nii.gz
    3dcopy ${DIR_AFNI}/MNI_avg152T1+tlrc ${SESS}/MELODIC.${ID}.${NUM}.ica/reg/standard.nii.gz
    


