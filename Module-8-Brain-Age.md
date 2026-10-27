A more complete background to brain age models will be added later (possibly only available for future years).

In short, there are multiple machine learning models of brain age. These were typically trained on thousands to tens of thousands of images. They can be applied by taking a T1-weighted image (at least for the method we are using), preprocessing it (the methods vary from method to method), and then applying the prediction models.

The method we are using for this module is called Pyment. It was published in 2022: [https://www.sciencedirect.com/science/article/pii/S1053811922003342?via%3Dihub](https://www.sciencedirect.com/science/article/pii/S1053811922003342?via%3Dihub)

Code available here: [https://github.com/estenhl/pyment-public?tab=readme-ov-file](https://github.com/estenhl/pyment-public?tab=readme-ov-file)

I've taken the code and made a Singularity container from it. I also made another container that will be used in the preprocessing steps.

All code and containers used are available in the Module8 directory on the class share drive on HiPerGator. Please do not move or delete anything in there! Run the containers from those shared paths; copy only a script you need to edit. Read `brain.mgz` directly from your existing Module3 FreeSurfer results. Do not copy the subjects or all of Module8.

Use one `pyment` working directory for this module. If it already contains converted images or predictions, inspect and reuse them before running the same steps again. Keep the model weights in one personal cache as shown below; do not make another weights copy inside the module. See [Managing course storage](Managing-course-storage).

Here is the walk-through video:
[https://youtu.be/wlRk8krLdCI?si=04TRrug6dT16_gjM](https://youtu.be/wlRk8krLdCI?si=04TRrug6dT16_gjM)

You can download the commands from the Module8 directory. They are also below. Remember to update paths and anything else that is different for where your data are.

```
#Run the following to create a directory and subdirectories for the pyment analysis
#Before running the following commands, **make sure to replace the path with the paths for your data**

mkdir -p /blue/psb4353c/share/students/{gatorlink}/ADNI_bids/derivatives/pyment/{tmp,in,images,predictions}

cd /blue/psb4353c/share/students/{gatorlink}/ADNI_bids/derivatives/pyment/

#**Run the following to load the freesurfer and fsl modules** `module load freesurfer/7.4.1 fsl`
#Run the following to convert the brain.mgz files to nifti format

mri_convert /blue/psb4353c/share/students/{gatorlink}/ADNI_bids/derivatives/freesurfer/sub-6303/mri/brain.mgz \
/blue/psb4353c/share/students/{gatorlink}/ADNI_bids/derivatives/pyment/tmp/sub-6303_brain.nii.gz

mri_convert /blue/psb4353c/share/students/{gatorlink}/ADNI_bids/derivatives/freesurfer/sub-6367/mri/brain.mgz \
/blue/psb4353c/share/students/{gatorlink}/ADNI_bids/derivatives/pyment/tmp/sub-6367_brain.nii.gz

#Run the following to reorient the images to standard orientation

cd /blue/psb4353c/share/students/{gatorlink}/ADNI_bids/derivatives/pyment/tmp

fslreorient2std sub-6303_brain.nii.gz sub-6303_brain2std

fslreorient2std sub-6367_brain.nii.gz sub-6367_brain2std

#Run the following to align the images with the MNI template using a 6 degrees of freedom transformation
flirt -in sub-6303_brain2std.nii.gz -ref $FSLDIR/data/standard/MNI152_T1_1mm_brain.nii.gz \
-out /blue/psb4353c/share/students/{gatorlink}/ADNI_bids/derivatives/pyment/in/sub-6303_brain2mni -dof 6

flirt -in sub-6367_brain2std.nii.gz -ref $FSLDIR/data/standard/MNI152_T1_1mm_brain.nii.gz \
-out /blue/psb4353c/share/students/{gatorlink}/ADNI_bids/derivatives/pyment/in/sub-6367_brain2mni -dof 6

cd /blue/psb4353c/share/students/{gatorlink}/ADNI_bids/derivatives/pyment

#Run the following to crop the images. **Make sure the paths to the data and container match.**

apptainer run --cleanenv \
--bind /blue/psb4353c/share/students/{gatorlink}/ADNI_bids/derivatives/pyment/in:/in \
--bind /blue/psb4353c/share/students/{gatorlink}/ADNI_bids/derivatives/pyment/images:/out \
/blue/psb4353c/share/data/Module8/crop_pyment_prep.sif /in /out

cd /blue/psb4353c/share/students/{gatorlink}/ADNI_bids/derivatives/pyment

#Run the following command to create a csv file with the labels for the images

cat <<EOF > labels.csv
id,age,
sub-6303_brain2mni_crop,75
sub-6367_brain2mni_crop,70
EOF

#Make sure you have correct weights available. These don't always download correctly. Ideally the weights for the model would be included in the container. That's a fix to be implemented later.
# Reuse a matching personal cache. Stop prediction if preparing weights fails.
prepare_pyment_weights() {
    local shared_weights=/blue/psb4353c/share/data/Module8/regression_sfcn_brain_age_weights.hdf5
    local cached_weights="$HOME/.pyment/models/regression_sfcn_brain_age_weights.hdf5"
    mkdir -p "$HOME/.pyment/models" || return 1
    if [ ! -r "$shared_weights" ]; then
        echo "STOP: Shared model weights are unavailable. Ask the instructor."
        return 1
    fi
    if [ -L "$cached_weights" ]; then
        echo "STOP: The cached weights are a link. Ask the instructor to inspect it."
        return 1
    fi
    if ! cmp -s "$shared_weights" "$cached_weights"; then
        cp --reflink=auto "$shared_weights" "$cached_weights" || return 1
        chmod u+rw "$cached_weights" || return 1
    fi
}

# Predict only after the model weights have been checked successfully.
prepare_pyment_weights && \
apptainer run --cleanenv \
--bind /blue/psb4353c/share/students/{gatorlink}/ADNI_bids/derivatives/pyment:/images \
--bind /blue/psb4353c/share/students/{gatorlink}/ADNI_bids/derivatives/pyment/predictions:/predictions \
/blue/psb4353c/share/data/Module8/pyment.sif
```
**Please make sure you update all paths and names as needed.** Those commands work for my directories on HiPerGator but will not work for you without you editing them first. Most of the changes should be minor (my Gatorlink to yours) if you have similar paths. If you have your FreeSurfer-processed files named differently than what I have mine named and/or in a different relative location, update paths to match. You might have to make more changes to paths and file names on in the mri_convert commands (see the commands.txt file).

If you make sure you have all the files (they should have been processed with FreeSurfer earlier in the semester), following along with the video should be fairly straightforward.

The whole process shouldn't take more than about 30 - 40 minutes, but leave time for troubleshooting when you request a HiPerGator Desktop session.

## What you submit
Predict the brain age of two brains (using our ADNI ones you processed with FreeSurfer is easiest). Upload the logs.txt and predictions.csv files created by the pyment.sif container.

After successful prediction and grading, `tmp` and `in` are candidates for cleanup with the instructor. Keep the cropped images used for prediction, `labels.csv`, scripts, logs, and predictions, and keep your Module3 results for other assignments. Do not delete intermediates during processing.
