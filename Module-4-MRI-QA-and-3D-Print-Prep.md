> **Storage:** Reuse the FreeSurfer subjects you already created in Module3. Do not copy the whole Module3 or Module4 folder. Run the shared `.sif` containers from their existing paths. CAT12 needs only the two T1 images copied into your own CAT12 working folder, once. See [Managing course storage](Managing-course-storage).

# View FreeSurfer Output

If you do not know how to view the FreeSurfer output on HiPerGator, watch this video for an extended walk-through (I recommend watching at 1.5 speed). This was recorded in a previous semester so update paths accordingly! Also, logging in to HiPerGator and interacting with files and applications has changed somewhat, but this should be close enough to figure out. 

https://youtu.be/kEZKqIcwIKE

The written steps, for this year's paths:

1. In Open OnDemand (`ood.rc.ufl.edu`), open **Interactive Apps** and choose **HiPerGator Desktop**. Request 2 cores, 8 GB of memory and 2 hours with the class account. See [Getting a compute session on HiPerGator](Getting-a-compute-session-on-HiPerGator).
2. When the desktop opens, start a terminal from the Applications menu.
3. Load FreeSurfer, go to your FreeSurfer results, and open one subject in Freeview:

```bash
module load freesurfer/7.4.1
cd /blue/psb4353c/share/students/$USER/Module3/ADNI_bids/derivatives/freesurfer

freeview -v sub-6303/mri/T1.mgz sub-6303/mri/brainmask.mgz \
  -f sub-6303/surf/lh.white:edgecolor=blue sub-6303/surf/lh.pial:edgecolor=red \
     sub-6303/surf/rh.white:edgecolor=blue sub-6303/surf/rh.pial:edgecolor=red
```

The blue line is the boundary between white and grey matter; the red line is the outer surface of the cortex. Cortical thickness is the distance between them. Scroll through the slices (Page Up and Page Down, or the arrow keys) and check that the red line follows the edge of the brain and does not include skull or membrane.

# FreeSurfer Quality Assessment

There are many ways to assess the quality of FreeSurfer outputs. These would only be a small part of that assessment. We will not cover editing and reprocessing files, although that might need to be done in some instances. There are fairly standardized methods for doing that but we won't cover them.

What we will do for quality assessment is use two semi-automated tools to provide a way to view the images and outputs. These will also provide some metrics of quality that can be considered in analyses.

Doing the first tutorial requires you to have completed the two recon-all commands. Some students had issues with running out of memory. Rather than keeping trying over and over, I've made the two processed brains available to students who need these. Copy only a missing subject that you need, once, into your existing `Module3/ADNI_bids/derivatives/freesurfer` directory. Do not merge it into a partial subject directory; ask me to help resolve that first. These must be private copies because the steps below may rename surface files.

The processed brains are in `/blue/psb4353c/share/data/Module4`

Again, only copy those if your processing for Module 3 failed and I already gave you credit for it.

1. This tutorial will cover the two quality checking methods: [https://youtu.be/Ws_hHB8We4A?si=f8ZXF8q3-asGkfpv](https://youtu.be/Ws_hHB8We4A?si=f8ZXF8q3-asGkfpv)

Key commands are as follows (this assumes you are in your freesurfer output directory where the recon-all command saved the processed images). This will need to be changed to match what you called your subjects (some of you have done 011_S_6303 or sub-6303 or something like that -- pay attention to names and paths). Again, **remember that where files are in the video might not match where yours are. Update paths to match where your data are**.

Do not run this on the login node. Use the terminal in your HiPerGator Desktop session, or start an `srun` session with 8 GB of memory (see [Getting a compute session on HiPerGator](Getting-a-compute-session-on-HiPerGator)).

If you want to copy and paste commands or text to and from HiPerGator Desktop, watch this video for a guide: [https://youtu.be/ySCf4VEERMk](https://youtu.be/ySCf4VEERMk). I also go through that briefly in the video linked previously.

```
#This mkdir command assumes you are where you want to make this directory. I was in my freesurfer output directory so you'll want to run something like this first (update as appropriate to match where your freesurfer output directory is):

cd /blue/psb4353c/share/students/$USER/Module3/ADNI_bids/derivatives/freesurfer

mkdir fsqc_out

apptainer run -B $PWD:/in -B $PWD/fsqc_out:/out /blue/psb4353c/share/data/neurotools/fsqc.sif --subjects_dir /in --subjects sub-6303 sub-6367 --output_dir /out --skullstrip-html --surfaces-html --screenshots-html --fornix-html

#In the previous command $PWD is a variable that holds the path of your current directory. Only use this if you are in the directory where the data are. Otherwise put in the full path (usually safer). Something like: apptainer run -B /blue/psb4353c/share/students/$USER/Module3/ADNI_bids/derivatives/freesurfer:/in

#Pay attention to spaces in the apptainer command. There are places where there are no spaces. Also, pay attention to the dashes. Some of them are single and some are double.
```
**Important**: If you receive an error like this when trying to run the fsqc.sif container, you either have an incomplete FreeSurfer processing or your lh.pial and rh.pial files are named something different.

```
[WARNING: warnings.py:  109]: /app/fsqc/fsqc/fsqcMain.py:1203: UserWarning: Could not find /in/sub-6303/surf/lh.pial for subject sub-6303
  warnings.warn(
```
In that case, first check that `recon-all` finished (your Module 3 log ends with "finished without error"). If it did, make a real copy of each surface under the name FSQC expects. This keeps the original `.T1` files in place (update paths as needed):
```
cd /blue/psb4353c/share/students/$USER/Module3/ADNI_bids/derivatives/freesurfer/sub-6303/surf/
cp --remove-destination lh.pial.T1 lh.pial
cp --remove-destination rh.pial.T1 rh.pial
cd /blue/psb4353c/share/students/$USER/Module3/ADNI_bids/derivatives/freesurfer/sub-6367/surf/
cp --remove-destination lh.pial.T1 lh.pial
cp --remove-destination rh.pial.T1 rh.pial
```
Then run the `apptainer` command again.

### Reading the FSQC report

Open `fsqc_out/fsqc-results.html` (in the Open OnDemand **Files** view, or download it). For each subject, look at:

- **Skull strip:** the outline should follow the brain, with no skull or eye included and no brain cut off.
- **Surfaces:** the white and pial lines should follow the anatomy on every slice shown.
- **Holes and defects** (in `fsqc-results.csv`): counts of topological errors in the first-pass surface. More defects usually mean more motion or noise in the scan.
- **Signal-to-noise columns:** higher is better; compare your two subjects with each other.

# Assessing Structural MRI Image Quality with CAT12

**If you follow along with the video [https://youtu.be/Ws_hHB8We4A?si=f8ZXF8q3-asGkfpv](https://youtu.be/Ws_hHB8We4A?si=f8ZXF8q3-asGkfpv), update paths accordingly. Also, do Step 1 below first.**

This tutorial covers how to assess T1-weighted image quality using the CAT12 toolbox. This process runs on MATLAB using SPM12 (Statistical Parametric Mapping) and should be performed on NIfTI files that have been converted from DICOMs. You can run this pipeline either in parallel with FreeSurfer or prior to it, using the output to decide if the data quality is sufficient for further processing.

## Step 1: File Preparation in HiPerGator
Set up a working folder and copy your two T1 NIfTI files into it. CAT12 writes its results beside its input files, which is why this one small copy is needed. Paste these lines into a HiPerGator terminal:

```bash
cd /blue/psb4353c/share/students/$USER/Module3/ADNI_bids
mkdir -p derivatives/CAT12
cp -n sub-*/ses-01/anat/*_T1w.nii.gz derivatives/CAT12/
ls -lh derivatives/CAT12
```

You should see two files, one per subject. `cp -n` will not overwrite a file that is already there, so running this twice is harmless. You do not need the JSON files for this step. The `CAT12` folder is both your input and your output directory.

## Step 2: Launching MATLAB
CAT12 needs more resources than a terminal session, so we use the MATLAB app with the class burst QOS.

1. Return to the HiPerGator OnDemand dashboard (`ood.rc.ufl.edu`).
2. Go to **Interactive Apps** and select **MATLAB**.
3. Configure your session with the following settings:
   * **MATLAB Version:** R2024b (the same version as Module 7)
   * **CPU Cores:** 6
   * **RAM:** 24 GB
   * **Account:** `psb4353c`
   * **QoS:** type `psb4353c-b` (the burst QOS, which keeps the dedicated class cores free for others)
   * **Time:** 4 hours
   * **Partition:** Default
4. Click **Launch** and wait for the resources to become available (this may take a few minutes with the burst QOS). Once ready, click to launch the MATLAB interface. MATLAB can take a few minutes to start. Be patient: once "Initializing" no longer shows in the lower left of the MATLAB window, you are ready to proceed.

<!-- INSTRUCTOR: this page previously said R2025b and 8 hours, while Module 7 said 2025b was unstable. Both pages now say R2024b. Please confirm by running this module once on that version. -->

## Step 3: Tell MATLAB where SPM12 and CAT12 are
MATLAB needs to know where the SPM12 software is located. CAT12 is inside it.

In the MATLAB Command Window, type this line and press Enter:

```matlab
addpath('/blue/psb4353c/share/data/neurotools/spm12')
```

This lasts until you close MATLAB. In a new MATLAB session, type it again.

If you prefer menus: click **Set Path** in the top menu, click **Add Folder**, browse to `/blue/psb4353c/share/data/neurotools/`, select the `spm12` folder, then click **Close**. If MATLAB asks whether to save the path for future sessions, choose **No**. If the file browser cannot see `/blue/psb4353c`, use the `addpath` line instead.

## Step 3 Alternative: Errors with SPM
If you type `spm` and there is an error opening the software, check that you typed the `addpath` line exactly, including the quotation marks. If it still fails, tell the instructor before doing anything else.

### Use a private software installation only if the instructor directs you to

A path or permissions error usually should be fixed in the shared installation, rather than creating a full software copy for every student. If a private installation is needed, create it once and reuse it for Modules 4, 7, and 9. Do not copy software into each module.

1. Log into the HiPerGator OnDemand service via your web browser.
2. Open a Terminal session.
3. If instructed to install a private copy, paste this block into the Terminal. It extracts directly from the shared archives and stops if your `neurotools` folder already exists. If it stops, inspect that folder with the instructor instead of installing another copy.

    ```bash
    bash <<'BASH'
    set -euo pipefail
    base=/blue/psb4353c/share/students/$USER/neurotools
    source_dir=/blue/psb4353c/share/data/neurotools
    test -r "$source_dir/spm12.zip"
    test -r "$source_dir/cat12_latest.zip"
    if [ -e "$base" ] || [ -L "$base" ]; then
        echo "STOP: $base already exists. Reuse or inspect the existing installation."
        exit 1
    fi
    mkdir -p "$(dirname "$base")"
    mkdir "$base"
    unzip -q "$source_dir/spm12.zip" -d "$base/spm12"
    unzip -q "$source_dir/cat12_latest.zip" -d "$base/cat12"
    test -d "$base/spm12/toolbox"
    if [ -e "$base/spm12/toolbox/cat12" ]; then
        echo "STOP: CAT12 is already present. Ask the instructor to check the archive layout."
        exit 1
    fi
    mv "$base/cat12" "$base/spm12/toolbox/cat12"
    BASH
    ```
4. In MATLAB, use your private copy in place of the shared one. Type this line with your own Gatorlink ID (MATLAB does not understand `$USER`):

    ```matlab
    addpath('/blue/psb4353c/share/students/YOUR_GATORLINK/neurotools/spm12')
    ```
5. Proceed with Steps 4 and 5.

## Step 4: Running the CAT12 Pipeline
1. In the MATLAB Command Window, type `spm` (all lowercase) and press Enter.
2. When the SPM menu appears, click on **PET & VBM**. SPM12 will initialize in the background.
3. In the new SPM12 window, click the **Toolbox** dropdown menu and select **cat12**.
4. Click on **Segment**. The Batch Editor window will open.
5. In the Batch Editor, find the setting **Split job into separate processes**. It should show the number of cores you requested (6).
6. Under the **Volumes** section, double-click to specify your files.
7. Navigate to your CAT12 folder. Type your actual Gatorlink ID in the path: `/blue/psb4353c/share/students/YOUR_GATORLINK/Module3/ADNI_bids/derivatives/CAT12`. Make sure you are where you have the data!
8. Select the two T1 NIfTI files you copied earlier (Shift-click to select multiple) and click **Done**.
9. *(Optional but recommended)* Scroll down to the Atlas settings and change **Atlas: Hammers - Free Academic Use** to **Yes**.
10. Leave all other settings as default.
11. Click the green **Play** button (Run Batch) at the top of the window to start processing.

## Step 5: Monitoring and Reviewing Results
1. Processing begins. CAT12 starts one background process per brain, so your two brains run at the same time, and the main MATLAB window may look idle while they work.
2. This process takes approximately 50 to 60 minutes per brain. You can safely close your browser tab, leave the job running, and return later to check the progress via the MATLAB output logs.
3. **Once the job finishes successfully**, close MATLAB. **Closing MATLAB will automatically end the HiPerGator session and free up resources.**
4. To view your visual reports, log on to ood.rc.ufl.edu.
5. Navigate back to your `derivatives/CAT12` folder using the **Files** menu (not in a terminal or HiPerGator Desktop session). You will see four new folders generated by the pipeline: `mri`, `report`, `label`, and `surf`.
6. Open the `report` folder. You can download and open the generated PDF or JPEG file directly to your computer to view them.

### Interpreting the CAT12 Report
The report gives several measures that you can use to judge a scan and, in research, to include as covariates:
* **Image Quality Rating (IQR):** a single score that combines the scan's noise, bias (uneven brightness) and resolution. The report prints it as a percentage with a letter grade from A (best) to F; the CAT12 manual gives the meaning of each grade. Look at the three component ratings to see what is pulling a score down.
* **Surface Euler number / defect measures:** a count of topological errors (holes and handles) in the first version of the cortical surface. More defects usually mean more motion or noise. FSQC reports the FreeSurfer equivalent as holes and defects, so you can compare the two tools on the same brain.
* **Tissue Volumes:** the volumes of grey matter, white matter and cerebrospinal fluid (CSF), each also given as a percentage of **total intracranial volume (TIV)**, the space inside the skull. A high CSF percentage (for example 34% compared with 23%) together with enlarged ventricles can indicate atrophy, older age, or conditions like dementia. You will use TIV again as a covariate in Module 7.
* **Cortical Thickness:** the average thickness of the cortex (e.g., 2.34 mm vs 2.16 mm) alongside thickness maps.

### Check your understanding
1. Which of your two brains has the lower quality rating, and which component (noise, bias or resolution) drives it?
2. One brain has a noticeably higher CSF percentage than the other. Give two explanations, one biological and one technical.
3. Would you include both brains in a cortical thickness study? Support your answer with one number and one image from your reports.

**For the homework, submit the PDF or JPEG of the image quality report**

# Preparing for 3D Printing

This is more for fun, but will give you additional experience with scripting and working with FreeSurfer output. You only need to prepare one brain for the homework.

**The updated exporter reads your completed FreeSurfer subject directly.**

The exporter uses `mri/orig.mgz`, `mri/aseg.mgz`, and the two cortical surfaces in `surf`. It accepts either `lh.pial`/`rh.pial` or `lh.pial.T1`/`rh.pial.T1`. You do not need to rename those files for printing. If you copied a subject with symbolic links, make sure their target files are included and resolve within the mounted subjects directory. FreeSurfer processing must be complete; the original T1 image by itself is not enough.

Use a FreeSurfer subject you already created in Module 3. **Do not copy the subject into Module 4 or create another FreeSurfer reconstruction just for printing.** The input subject is read without modification, and the STL files go into a separate output directory.

## Step 1: Get the script

The [exporter, container recipe, and instructions](https://github.com/tannerjared/Neuroimaging-Course/tree/main/tools/freesurfer-to-stl) are in the course repository. The [student batch script](https://github.com/tannerjared/Neuroimaging-Course/blob/main/tools/freesurfer-to-stl/3dprintprep-student.sbatch) is also available there.

On HiPerGator, students use one shared container. **The instructor will finish the [one-time container setup](https://github.com/tannerjared/Neuroimaging-Course/blob/main/tools/freesurfer-to-stl/INSTRUCTOR-SETUP.md) and test a class subject before students submit jobs.** The container includes everything you need to complete this. If the container is missing or something isn't working, ask the instructor for assistance. The shared image used below is `/blue/psb4353c/share/data/neurotools/3dprintprep-direct-1.0.0.sif`.

Copy the small batch script into your own working directory, or save the block below as `3dprintprep-student.sbatch`. **Update your email address, username, subject ID, and paths.** Pay attention to the names you used in Module 3: `sub-6303` is only an example. Keep the existing account and QoS unless I tell you to change them.

## Step 2: Submit the print-preparation job

Do not run the export on the login node. Submit the script with `sbatch`, or run the exporter inside an allocated interactive compute session.

```bash
#!/bin/bash
#SBATCH --job-name=3dprintprep-student
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=USER@ufl.edu #EDIT THIS TO BE YOUR EMAIL
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=2
#SBATCH --mem=8gb
#SBATCH --time=00:40:00
#SBATCH --account=psb4353c
#SBATCH --qos=psb4353c
#SBATCH --output=3dprintprep_%j.log

set -euo pipefail

# EDIT: Your username, subject IDs, and paths. Also change the email above.
USERNAME="your_username"
SUBJECTS=("sub-6303")  # One brain is enough for the homework.
BASE_DIR="/blue/psb4353c/share/students/${USERNAME}/Module3/ADNI_bids/derivatives/freesurfer"
OUT_DIR="${BASE_DIR}/3dprint-direct"
IMAGE="/blue/psb4353c/share/data/neurotools/3dprintprep-direct-1.0.0.sif"

if [[ "$USERNAME" == "your_username" ]]; then
    echo "STOP: Edit USERNAME, SUBJECTS, BASE_DIR, and the email before submitting."
    exit 1
fi
command -v apptainer >/dev/null || { echo "STOP: Apptainer is not available. Ask the instructor."; exit 1; }
[[ -r "$IMAGE" ]] || { echo "STOP: Shared container is missing: $IMAGE. Ask the instructor."; exit 1; }
[[ -d "$BASE_DIR" ]] || { echo "STOP: Subject directory does not exist: $BASE_DIR"; exit 1; }
[[ ${#SUBJECTS[@]} -gt 0 ]] || { echo "STOP: List at least one subject."; exit 1; }
# Commas and colons are Apptainer bind delimiters; avoid them in these paths.
for path in "$BASE_DIR" "$OUT_DIR"; do
    [[ "$path" != *:* && "$path" != *,* ]] || { echo "STOP: Bind paths cannot contain commas or colons."; exit 1; }
done
THREADS="${SLURM_CPUS_PER_TASK:-2}"
RUN=(apptainer run --cleanenv --containall --pwd /tmp
    --env "OMP_NUM_THREADS=$THREADS,OPENBLAS_NUM_THREADS=$THREADS,MKL_NUM_THREADS=$THREADS"
    --bind "$BASE_DIR:/in:ro")

# Check every input and destination before starting any exports.
for SUBJ in "${SUBJECTS[@]}"; do
    [[ "$SUBJ" != */* && "$SUBJ" != "." && "$SUBJ" != ".." && -n "$SUBJ" ]] || {
        echo "STOP: Invalid subject ID: $SUBJ"; exit 1;
    }
    "${RUN[@]}" "$IMAGE" /in --subject "$SUBJ" --check-input
    if [[ -e "$OUT_DIR/$SUBJ.stl" || -L "$OUT_DIR/$SUBJ.stl" || -e "$OUT_DIR/${SUBJ}_surfaces" || -L "$OUT_DIR/${SUBJ}_surfaces" ]]; then
        echo "STOP: Output for $SUBJ already exists. Review it before choosing a new OUT_DIR."
        exit 1
    fi
done

mkdir -p "$OUT_DIR"
date
for SUBJ in "${SUBJECTS[@]}"; do
    echo "Exporting $SUBJ directly from FreeSurfer..."
    "${RUN[@]}" --bind "$OUT_DIR:/out:rw" "$IMAGE" \
        /in "/out/$SUBJ.stl" --subject "$SUBJ"
done
echo "Finished. Check $OUT_DIR for your STL files and source manifests."
date
```

From the directory where you saved your edited script:

```bash
bash -n 3dprintprep-student.sbatch
sbatch 3dprintprep-student.sbatch
squeue -u "$USER"
```

`bash -n` checks shell syntax; it does not run the export. After submission, check `3dprintprep_JOBID.log`, replacing `JOBID` with the job number printed by `sbatch`. Wait for the job to finish and check the log before resubmitting. The script stops if input files or the shared software are missing, or if outputs already exist. If it stops, read the message and inspect the existing files rather than repeatedly submitting it.

## Step 3: Find and inspect your STL

With the example settings, your final model is:

```text
/blue/psb4353c/share/students/YOUR_GATORLINK/Module3/ADNI_bids/derivatives/freesurfer/3dprint-direct/sub-6303.stl
```

The adjacent `sub-6303_surfaces` folder contains individual and combined components, versions before and after smoothing, and `source_manifest.json`. The manifest records the input files, coordinate transform, included structures, and checks of the saved meshes. Keep it with your output. `cortex.stl` in that folder preserves the original cortical surface geometry before print smoothing.

The whole-brain model includes cortex, cerebellum, brainstem, and selected non-cortical structures. Generic CSF and ventricles are excluded. The meshes stay aligned at their original size in millimetres, with no triangle reduction. The exporter applies the documented smoothing settings and checks that the final surfaces are closed and consistently wound.

Open the STL in ParaView on HiPerGator or download it to your own computer for viewing in a 3D-modeling program or slicer (Preview on a Mac also works). Check that it looks reasonable. This isn't necessary for this assignment, but a note about 3D printing: a completed export does not guarantee a successful print. The model contains multiple anatomical shells, and you still need to check for intersections, choose an orientation, and set supports in your slicer.

## Using the exporter on your own computer

You can use the same exporter with any completed, compatible FreeSurfer subject. You do not need FreeSurfer installed on the computer doing the export. Download the [course repository ZIP](https://github.com/tannerjared/Neuroimaging-Course/archive/refs/heads/main.zip), extract it, and open a terminal in `tools/freesurfer-to-stl`. Keep `3Dprintprep.py` and `subject_input.py` together. With Python 3.12 installed, the macOS/Linux commands are:

```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python 3Dprintprep.py "/path/to/subject01" "/path/to/exports/subject01.stl"
```

Replace both paths. Put output outside the source subject folder. On Windows, use `py -3.12 -m venv .venv` and `.\.venv\Scripts\python.exe` in place of `.venv/bin/python`. The [README](https://github.com/tannerjared/Neuroimaging-Course/blob/main/tools/freesurfer-to-stl/README.md) has input checks, output details, and validation limits. The Linux container has been tested locally; SIF conversion and the shared HiPerGator image still need the instructor's cluster test. The README also explains how to use Docker on your own computer instead of installing Python packages.

The [older print-preparation video](https://youtu.be/ROm5F_075ac) shows the former FSQC/BrainPrint workflow. Follow the written instructions above for the updated workflow.

# What you submit
The goal of this module is to use two semi-automated software packages to run quality assessment on T1 NIfTI files and on FreeSurfer processed images.

1. The fsqc-results.html and fsqc-results.csv files in the fsqc output directory you created.
2. The two .jpg or .pdf reports from the CAT12 processing (this processing is run on the original T1 NIfTI images and not any FreeSurfer-processed ones). These should be in your CAT12 output directory you created within the report subdirectory.
3. You only need to do the 3D printing preparation on one brain. If you ran a script, submit the .log file and/or a screenshot of the open .stl file (in Paraview on HiPerGator or, you can download the file and open in Preview on a Mac or 3D Viewer or similar on Windows).
