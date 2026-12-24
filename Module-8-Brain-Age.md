# Module 8: Brain Age

## What is brain age?

A brain-age model is a machine-learning model trained on brain scans from thousands of people of known age. Give it a new T1-weighted image and it returns the age that brain most resembles. Subtracting the person's actual age gives the **brain-age gap**:

```text
brain-age gap = predicted age - actual age
```

A positive gap means the brain looks older than the person is. Researchers use the gap as a single summary of structural brain health and ask which factors go with a larger or smaller gap across groups of people.

Three cautions before you interpret a number:

- **The models are not exact.** Even good models are off by several years on average for a healthy person, so a gap of two or three years in one individual is within the model's ordinary error.
- **Scanner and preprocessing matter.** A different scanner, sequence or preprocessing step can shift predictions.
- **It describes groups better than individuals.** Findings such as "this factor is linked to lower brain age" are statements about group averages.

The method we use in this module is called Pyment. It was published in 2022: [https://www.sciencedirect.com/science/article/pii/S1053811922003342?via%3Dihub](https://www.sciencedirect.com/science/article/pii/S1053811922003342?via%3Dihub)

The developers' code is here: [https://github.com/estenhl/pyment-public](https://github.com/estenhl/pyment-public). **Note:** that repository has since been updated and its current instructions describe a newer workflow. The class containers hold the 2022 version, so follow this page and not the repository's README.

I've taken the code and made a container from it. I also made another container that is used in the preprocessing steps.

## Before you start

- All code and containers are in the Module8 directory on the class share drive on HiPerGator: `/blue/psb4353c/share/data/Module8`. Please do not move or delete anything in there! Run the containers from those shared paths.
- You need the two FreeSurfer subjects you processed in Module 3. This module reads their `brain.mgz` files directly. Do not copy the subjects or all of Module8.
- Use one `pyment` working directory. If it already contains converted images or predictions, inspect and reuse them before running the same steps again. See [Managing course storage](Managing-course-storage).
- **Do not run this on the login node.** Start a HiPerGator Desktop session (2 cores, 8 GB of memory, 2 hours is enough) and open a terminal, or use an `srun` session. See [Getting a compute session](Getting-a-compute-session-on-HiPerGator).

**Everything you need is written on this page.** You paste five blocks of commands into a terminal, one after another, and check the result of each before going on. The whole process shouldn't take more than about 30 to 40 minutes, but leave time for troubleshooting.

Here is what the five steps do to each brain:

| Step | What happens | Why |
| --- | --- | --- |
| 1 | Load the software and name your folders | So the later commands are short and cannot point to the wrong place |
| 2 | Convert the FreeSurfer brain image to NIfTI, turn it to the standard orientation, and line it up with the MNI template | The model was trained on brains in this position; a brain that is tilted or off-center looks unfamiliar to it |
| 3 | Crop the image to a fixed size | The model accepts only one image size |
| 4 | Write down each person's actual age | So the output can report the gap between predicted and actual age |
| 5 | Run the model | It reads each cropped image and returns one number: the predicted age |

## Step 1: Load the software and set your paths

Paste these lines into your terminal. They load FreeSurfer and FSL and store three paths in variables so that you do not have to retype them. `$USER` is filled in with your Gatorlink ID automatically.

```bash
module load freesurfer/7.4.1 fsl

BIDS=/blue/psb4353c/share/students/$USER/Module3/ADNI_bids
FS=$BIDS/derivatives/freesurfer
PY=$BIDS/derivatives/pyment

ls "$FS/sub-6303/mri/brain.mgz" "$FS/sub-6367/mri/brain.mgz"
```

**Check:** the last command must list both files. If it says "No such file or directory", your Module 3 data are in a different place or have different subject names. Change the `BIDS=` line (and the subject names in the later steps) to match, then run the block again. Do not continue until both files are listed.

These variables last only for this terminal session. If you close the terminal and come back later, run Step 1 again before any other step.

## Step 2: Convert, reorient and align the images (once)

This block makes your working folders, converts each `brain.mgz` to NIfTI, turns it to the standard orientation, and aligns it with the MNI template using a 6-parameter (rigid) registration: the image is moved and rotated but not stretched.

```bash
bash <<'BASH'
set -euo pipefail
BIDS=/blue/psb4353c/share/students/$USER/Module3/ADNI_bids
FS=$BIDS/derivatives/freesurfer
PY=$BIDS/derivatives/pyment

for s in sub-6303 sub-6367; do
    test -r "$FS/$s/mri/brain.mgz" || { echo "STOP: Cannot read $FS/$s/mri/brain.mgz. Check Step 1."; exit 1; }
done
if [ -e "$PY/in/sub-6303_brain2mni.nii.gz" ] || [ -e "$PY/in/sub-6367_brain2mni.nii.gz" ]; then
    echo "STOP: Aligned images already exist in $PY/in. Reuse them and go to Step 3."
    exit 1
fi

mkdir -p "$PY"/{tmp,in,images,predictions}

for s in sub-6303 sub-6367; do
    echo "Converting $s"
    mri_convert "$FS/$s/mri/brain.mgz" "$PY/tmp/${s}_brain.nii.gz"
    fslreorient2std "$PY/tmp/${s}_brain.nii.gz" "$PY/tmp/${s}_brain2std"
    flirt -in "$PY/tmp/${s}_brain2std" \
          -ref "$FSLDIR/data/standard/MNI152_T1_1mm_brain" \
          -out "$PY/in/${s}_brain2mni" -dof 6
done
ls -lh "$PY/in"
BASH
```

**Check:** the listing at the end shows two files, `sub-6303_brain2mni.nii.gz` and `sub-6367_brain2mni.nii.gz`.

The block takes a few minutes; most of that is the alignment, during which nothing is printed. A complete run looks like this:

![Screenshot of a terminal after Step 2. For each subject it prints Converting and the subject name, the mri_convert command with a few lines about the image, then Final result followed by four rows of four numbers. At the end, a listing shows two files of about 1.5 MB and 1.3 MB: sub-6303_brain2mni.nii.gz and sub-6367_brain2mni.nii.gz.](images/m8-step2-output.jpg)

*Step 2 in the instructor's test. The four rows of numbers under "Final result" are printed by `flirt`: they are the rotation and shift it applied to line that brain up with the template, and you do not need to do anything with them. The two files in the listing at the bottom are the check. (The folder names differ from yours because this was run in a test folder.)*

If you changed the `BIDS=` line in Step 1, make the same change on the `BIDS=` line inside this block.

## Step 3: Crop the images

The model expects images cut to a fixed size. The first container does that.

```bash
apptainer run --cleanenv \
    --bind "$PY/in:/in" \
    --bind "$PY/images:/out" \
    /blue/psb4353c/share/data/Module8/crop_pyment_prep.sif /in /out

ls -lh "$PY/images"
```

`--bind` connects one of your folders to a folder name inside the container. Here your `in` folder appears inside the container as `/in` and your `images` folder as `/out`.

**Check:** `images` now holds two cropped files whose names end in `_crop`.

## Step 4: Tell the model the actual ages

The model compares its prediction with each person's actual age so that it can report the error. This creates a small text file listing each image and the participant's age at the scan.

```bash
cd "$PY"

cat <<EOF > labels.csv
id,age,
sub-6303_brain2mni_crop,75
sub-6367_brain2mni_crop,70
EOF

cat labels.csv
```

## Step 5: Get the model weights and predict

The first part copies the trained model's weights into your home folder once (they do not always download correctly by themselves). The second part runs the prediction only if the weights are in place. Paste the whole block.

```bash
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
    --bind "$PY:/images" \
    --bind "$PY/predictions:/predictions" \
    /blue/psb4353c/share/data/Module8/pyment.sif

ls -lh "$PY/predictions"
```

**Check:** `predictions` now holds `predictions.csv` and `logs.txt`.

While the model runs, the screen fills with long lines that look like errors. **They are not.** The model is built to use a graphics card (GPU) if one is present; your session has none, so it says so several times and then runs on the ordinary processor, which takes a few seconds per brain:

![Screenshot of a terminal after Step 5. About ten long lines begin with a date and the word tensorflow. They include Could not load dynamic library libcudart.so.11.0, Ignore above cudart dlerror if you do not have a GPU set up on your machine, failed call to cuInit: UNKNOWN ERROR (303), and no NVIDIA GPU device is present. Then a progress bar reaches 100 percent, 2/2, and a listing shows logs.txt and predictions.csv.](images/m8-step5-output.jpg)

*Step 5 in the instructor's test. Every line that mentions `tensorflow`, `libcudart`, `libcuda`, `cuInit` or `NVIDIA GPU` can be ignored. What matters is the progress bar reaching `100%` with `2/2` (two brains done) and the two files in the listing. The same messages are saved in `logs.txt`, so the file you submit will contain them too.*

Open the predictions with:

```bash
cat "$PY/predictions/predictions.csv"
```

![Screenshot of a terminal showing the three lines of labels.csv, which are id,age, then sub-6303_brain2mni_crop,75 and sub-6367_brain2mni_crop,70, followed by the first line of predictions.csv, which is ,age,prediction.](images/m8-predictions.jpg)

*`labels.csv` (the first three lines) and the header line of `predictions.csv` (the fourth), from the instructor's test. The result rows are left out of this picture on purpose.*

Under the header, the file has one row per brain. Each row holds three things separated by commas: the image name from Step 4, the actual age you typed into `labels.csv` (column `age`), and the age the model predicted (column `prediction`). The first column has no name in the header, which is why the header line starts with a comma. A row looks like `sub-6303_brain2mni_crop,75,` followed by the predicted age. The predicted age has decimals; that is expected. Compare it with the actual age.

<!-- INSTRUCTOR: run on 2026-12-24 in a 2-core HiPerGator Desktop session with the archive copies of both subjects and the class containers; all five steps ran as written, about 5 minutes in total. The predicted ages are not written on this page because they are what students hand in; they are in the course review notes. ~/.pyment/models already held the weights, so the copy in Step 5 was skipped; the first-time copy was not exercised. -->

## Troubleshooting

- **`mri_convert: command not found` or `flirt: command not found`:** the modules are not loaded in this terminal. Run Step 1 again.
- **A path error mentioning an empty folder name, such as `/in: No such file`:** the `$PY` variable is empty because this is a new terminal. Run Step 1 again.
- **"STOP: Aligned images already exist":** Step 2 already ran. Go on to Step 3.
- **Subject names differ:** if you named your FreeSurfer subjects something other than `sub-6303` and `sub-6367`, change those names in Steps 1, 2 and 4.
- **Lines about `tensorflow`, `libcudart`, `cuInit` or "no NVIDIA GPU device" in Step 5:** not an error. See the picture in Step 5.

## Optional video

You do not need it. It was recorded in an earlier year, so its paths differ from this page; where they disagree, follow this page: [https://youtu.be/wlRk8krLdCI?si=04TRrug6dT16_gjM](https://youtu.be/wlRk8krLdCI?si=04TRrug6dT16_gjM)

## Check your understanding

1. Compute the brain-age gap (predicted minus actual) for each participant. Which is larger?
2. The model's typical error is several years. Is either gap clearly outside that range?
3. Give one clinical and one technical reason an older adult could have a positive gap.

## What you submit
Predict the brain age of two brains (using our ADNI ones you processed with FreeSurfer is easiest). Upload the `logs.txt` and `predictions.csv` files created by the pyment.sif container.

**Understanding check (part of this assignment).** Also complete the **Module 8 understanding check** in Canvas by the same due date. It has five multiple-choice questions on the main ideas of this page and two short answers about your own results, so do it after the prediction step. Keep this page open while you answer, along with your `predictions.csv` and `labels.csv` files. The "Check your understanding" questions on this page are practice for it.

After successful prediction and grading, `tmp` and `in` are candidates for cleanup with the instructor. Keep the cropped images used for prediction, `labels.csv`, scripts, logs, and predictions, and keep your Module3 results for other assignments. Do not delete intermediates during processing.
