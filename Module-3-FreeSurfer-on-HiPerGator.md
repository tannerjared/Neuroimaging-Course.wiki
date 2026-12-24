# Module 3: FreeSurfer on HiPerGator – Comprehensive Tutorial

## Overview
This guide covers the process of converting raw MRI data (DICOM) into NIfTI format, organizing it into a simplified BIDS structure, and processing it using FreeSurfer on the HiPerGator supercomputer.

**Prerequisites:**
* Access to HiPerGator.
* Basic familiarity with the command line (Module 2), including submitting a job with `sbatch`.
* The page [Getting a compute session on HiPerGator](Getting-a-compute-session-on-HiPerGator).
* Visual Studio Code (recommended for editing scripts).

---

## Part 1: Setting Up Your Environment

**Crucial Rule:** Do not run heavy processing tasks on the "Login Node" (the screen you see immediately after logging in). You must request a compute node.

### 1. Start an Interactive Session
Instead of queuing a job immediately, we will do our file setup in an "Interactive Session." This gives you a dedicated computer node to work on.

1.  Log in at `ood.rc.ufl.edu`, choose **Clusters**, then **HiPerGator Shell Access**. A terminal opens on a login node.
2.  Paste the following command to request a 2-hour session with 4GB of RAM on a compute node:
    ```
    srun --account=psb4353c --qos=psb4353c --mem=4gb --time=02:00:00 --pty bash -i
    ```
    *Wait for the prompt to change (e.g., from `user@login` to `user@c0123`). This can take a minute or more; while you wait, the terminal says `queued and waiting for resources`. There is a picture of the whole sequence on the page [Getting a compute session on HiPerGator](Getting-a-compute-session-on-HiPerGator).*

### 2. Define Your Directories

We will use one Module3 working directory for the semester. `$USER` is your Gatorlink ID. All examples use `/blue/psb4353c/share/students/$USER`. If the instructor has approved a different location for you, use that location consistently instead. Do not make a second copy to match the examples.

* **Shared inputs:** `/blue/psb4353c/share/data/Module3`
* **Your work:** `/blue/psb4353c/share/students/$USER/Module3`

The class DICOM files are in a folder called `ADNI_T1_dicom`. If that folder is in the shared directory, the steps below read the DICOMs from there and you copy nothing. If the shared directory holds only `ADNI_T1w.zip`, the setup below extracts it into your own temporary working directory. Neither option copies the ZIP.

See [Managing course storage](Managing-course-storage) for the shared-data rules and help if you already started.

### 3. Set up Module3 once

Paste the entire block into your Terminal. It stops if Module3 already exists so a second run cannot overwrite your work or create another nested copy. If you already have Module3 data, keep using them and skip this setup. If an earlier setup failed, ask for help inspecting that folder before trying again.

```bash
bash <<'BASH'
set -euo pipefail
source_dir=/blue/psb4353c/share/data/Module3
base=/blue/psb4353c/share/students/$USER/Module3

if [ -e "$base" ] || [ -L "$base" ]; then
    echo "STOP: $base already exists. Reuse your work; do not copy it again."
    exit 1
fi
if [ ! -d "$source_dir/ADNI_T1_dicom" ] && [ ! -r "$source_dir/ADNI_T1w.zip" ]; then
    echo "STOP: Cannot read the shared DICOM directory or ZIP. Ask the instructor."
    exit 1
fi
mkdir -p "$(dirname "$base")"
mkdir "$base"
if [ -d "$source_dir/ADNI_T1_dicom" ]; then
    echo "Using the shared DICOMs; no student DICOM copy is needed."
else
    mkdir "$base/work"
    unzip -q -n "$source_dir/ADNI_T1w.zip" -d "$base/work"
    test -d "$base/work/ADNI_T1_dicom" || {
        echo "STOP: The ZIP layout differs from the tutorial. Ask the instructor."
        exit 1
    }
fi
echo "Ready: $base"
BASH
```

## Part 2: DICOM to NIfTI Conversion

MRI scanners produce DICOM files. Neuroimaging software (like FreeSurfer) prefers NIfTI files. Conversion is also a privacy step: DICOM headers can hold identifying details such as names and dates, while a NIfTI file keeps only the image and its geometry. The scan settings are saved beside it in a small JSON text file (the "sidecar"). We will use dcm2niix to read the DICOMs and write compressed NIfTI files into your own folder.

### 1. Load the converter module

On HiPerGator, dcm2niix is bundled with MRIcroGL:

```bash
module load mricrogl gcc/5.2.0 pigz
```

### 2. Convert the images once

Run this block in the same interactive session after loading the module. It refuses to repeat conversion if converted files or your BIDS folder already exist. If you already converted your images, go to Part 3 instead.

```bash
bash <<'BASH'
set -euo pipefail
base=/blue/psb4353c/share/students/$USER/Module3
source_dir=/blue/psb4353c/share/data/Module3
cd "$base"
if [ -e nifti_output ] || [ -L nifti_output ] || [ -e ADNI_bids ] || [ -L ADNI_bids ]; then
    echo "STOP: Conversion or BIDS organization has already started. Inspect your existing files."
    exit 1
fi
if [ -d "$base/work/ADNI_T1_dicom" ]; then
    dicoms="$base/work/ADNI_T1_dicom"   # You extracted the ZIP in the setup step.
elif [ -d "$base/ADNI_T1_dicom" ]; then
    dicoms="$base/ADNI_T1_dicom"        # For students who used the older instructions.
else
    dicoms="$source_dir/ADNI_T1_dicom"  # The shared copy. Nothing was copied for you.
fi
test -d "$dicoms" || { echo "STOP: DICOM directory not found."; exit 1; }
mkdir nifti_output
dcm2niix -z y -o "$base/nifti_output" -f "%p_%i" "$dicoms"
ls -lh nifti_output
BASH
```

`-z y` creates compressed `.nii.gz` images. `-o` sets the output directory, and `-f` sets the filename. Check that the output contains the expected scans for subjects 6303 and 6367 before continuing. Do not run conversion again just because the output names differ from the examples.

This is what a successful conversion prints (the instructor's run of the same block on the class DICOMs):

![Screenshot of a terminal after dcm2niix has run. It reports its version, Found 416 DICOM file(s), then Convert 208 DICOM as nifti_output/Accelerated_Sagittal_MPRAGE_011_S_6367 (240x256x208x1) and the same for 011_S_6303, each followed by a Compress line, and Conversion required 16.6 seconds. The listing below shows four files: a .json and a .nii.gz of about 13 MB for each of the two subjects.](images/m3-dcm2niix.jpg)

*Reading it: 416 DICOM files were found, 208 for each person (one file per slice). `240x256x208x1` is the size of each image in voxels: 240 by 256 by 208, and one volume. The "Compress" lines are the `-z y` option at work. The listing at the bottom is the check: one `.nii.gz` image of about 13 MB and one small `.json` sidecar for each subject, with the subject number (`6303`, `6367`) in the name.*

## Part 3: BIDS Formatting
BIDS (Brain Imaging Data Structure) is the standard for organizing data. We will create a simplified version: Subject -> Session -> Type -> File.

Goal Structure:
```
Module3/
└── ADNI_bids/
    ├── sub-6303/
    │   └── ses-01/
    │       └── anat/
    │           └── sub-6303_ses-01_T1w.nii.gz
    └── sub-6367/
        └── ses-01/
            └── anat/
                └── sub-6367_ses-01_T1w.nii.gz
```

Steps to organize:

Move the images into BIDS folders; do not copy them. This also moves any matching JSON sidecars. The block checks that there is exactly one image for each subject and refuses to overwrite an existing destination. If it stops, inspect the filenames and ask for help rather than making another copy of the data.

```bash
bash <<'BASH'
set -euo pipefail
shopt -s nullglob
cd "/blue/psb4353c/share/students/$USER/Module3"

# Check both subjects before moving either one.
for id in 6303 6367; do
    images=(nifti_output/*"$id"*.nii.gz)
    if [ "${#images[@]}" -ne 1 ]; then
        echo "STOP: Expected one converted image for $id; found ${#images[@]}."
        exit 1
    fi
    dest="ADNI_bids/sub-$id/ses-01/anat/sub-${id}_ses-01_T1w"
    for suffix in .nii.gz .json; do
        if [ -e "$dest$suffix" ] || [ -L "$dest$suffix" ]; then
            echo "STOP: $dest$suffix already exists. Reuse your organized data."
            exit 1
        fi
    done
done
for id in 6303 6367; do
    images=(nifti_output/*"$id"*.nii.gz)
    image=${images[0]}
    dest="ADNI_bids/sub-$id/ses-01/anat/sub-${id}_ses-01_T1w"
    mkdir -p "$(dirname "$dest")"
    mv -n "$image" "$dest.nii.gz"
    sidecar="${image%.nii.gz}.json"
    if [ -f "$sidecar" ]; then
        mv -n "$sidecar" "$dest.json"
    fi
done
BASH
```

## Part 4: FreeSurfer Processing Script
Now we will write the script to process the data. This script submits a "Job" to the cluster so you don't have to keep your computer on while it runs.

### 1. Create the Script

Open VS Code (or a text editor). Copy the code below. **You must change one line: your email address** (marked `<--- CHANGE THIS`). The paths use `$USER`, which fills in your Gatorlink ID automatically, so change them only if your data are somewhere other than the location used on this page.

```
#!/bin/bash
#SBATCH --job-name=recon-all_sub-6303    # Job name
#SBATCH --mail-type=END,FAIL             # Mail events (NONE, BEGIN, END, FAIL, ALL)
#SBATCH --mail-user=YOUR_EMAIL@ufl.edu   # <--- CHANGE THIS: Where to send mail
#SBATCH --ntasks=1                       # Run on a single CPU task
#SBATCH --cpus-per-task=4                # Use 4 cores on node
#SBATCH --mem=36gb                       # Job memory request (Using 36gb to reduce chance of receiving out of memory error)
#SBATCH --time=24:00:00                  # Time limit hrs:min:sec (a ceiling; most runs finish sooner)
#SBATCH --account=psb4353c                # Allocation name
#SBATCH --qos=psb4353c-b                  # Burst allocation
#SBATCH --output=recon-all_sub-6303_%j.log   # Standard output log
set -euo pipefail
pwd; hostname; date

# Load FreeSurfer
module load freesurfer/7.4.1

# --- DEFINING PATHS ---

# 1. Your Module3 directory (where you did your work in Parts 1 to 3).
#    $USER is your Gatorlink ID. Change this line only if your Module3 folder is somewhere else.
export BASE_DIR="/blue/psb4353c/share/students/$USER/Module3"

# 2. Where FreeSurfer saves its results (derivatives). No change needed.
export SUBJECTS_DIR="$BASE_DIR/ADNI_bids/derivatives/freesurfer"

# Check if output directory exists. If not, create it
if [ ! -d "$SUBJECTS_DIR" ]; then
  echo "Directory $SUBJECTS_DIR does not exist. Creating it now."
  mkdir -p "$SUBJECTS_DIR"
else
  echo "Directory $SUBJECTS_DIR already exists."
fi

# 3. Define the Input Image (NIfTI file)
#    This is the file you created in Part 3. No change needed if you followed Part 3.
INPUT_IMG="$BASE_DIR/ADNI_bids/sub-6303/ses-01/anat/sub-6303_ses-01_T1w.nii.gz"

# Refuse to start a second full run over an existing subject.
test -r "$INPUT_IMG" || { echo "Missing input: $INPUT_IMG"; exit 1; }
if [ -e "$SUBJECTS_DIR/sub-6303" ] || [ -L "$SUBJECTS_DIR/sub-6303" ]; then
    echo "STOP: sub-6303 already exists. Check its log before resubmitting."
    exit 1
fi

# --- RUNNING FREESURFER ---

echo "Starting Recon-all for sub-6303..."

# -s: Subject ID (name of the output folder)
# -i: Input NIfTI file
# -all: Run the full pipeline
# -qcache: Also map thickness and other measures onto the average brain (fsaverage)
#          and smooth them, ready for the group analysis in Module 5
# -parallel -openmp 4: Use 4 CPUs (matches --cpus-per-task above)

recon-all -s sub-6303 \
          -i "$INPUT_IMG" \
          -all \
          -qcache \
          -parallel \
          -openmp 4

echo "Finished."
date
```

### 2. Save the Script

Save this file as recon-all_sub-6303.sh. The name must not contain spaces.

### 3. Create Script for Subject 2

Save a copy of the script as recon-all_sub-6367.sh

Find and replace every instance of 6303 with 6367 in the new file.

### 4. Upload and Fix Format (Crucial for Windows Users)

Upload your .sh files to your Module3 directory on HiPerGator:

1. In Open OnDemand (`ood.rc.ufl.edu`), choose **Files**.
2. Go to `/blue/psb4353c/share/students/`, open the folder named with your Gatorlink ID, then `Module3`.
3. Click **Upload** and choose the two `.sh` files.

You can also create the scripts on HiPerGator directly: in the same **Files** view click **New File**, name it, then choose **Edit** from the menu beside it and paste the script. Files made this way do not have the Windows problem described next.

If you edited these files on Windows, you must run a special command to fix hidden formatting characters that break Linux scripts:

Run inside your Module3 directory on HiPerGator
```
dos2unix recon-all_sub-6303.sh
dos2unix recon-all_sub-6367.sh
```

## Part 5: Submit and Verify
### 1. Submit the Jobs

First enter your Module3 directory. Submit each subject once, and check `squeue -u "$USER"` before submitting again. Do not run two jobs for the same subject at the same time.

```bash
cd "/blue/psb4353c/share/students/$USER/Module3"
sbatch recon-all_sub-6303.sh
sbatch recon-all_sub-6367.sh
```
The system will give you a Job ID (e.g., Submitted batch job 1234567).

### 2. Monitor

You can check if they are running by typing:

```squeue -u $USER```

In the `ST` column, `PD` means the job is waiting and `R` means it is running. A waiting job is not an error; do not submit it again. If you want to see what `sbatch` and `squeue` print, there is a picture at the end of [Module 2](Module-2:-Bash-Basics-for-MRI-Neuroimaging), Section 18.

### 3. Verify Success

FreeSurfer takes several hours (6-12 hours usually). Once the squeue command shows nothing, the job has either finished or failed. The next two checks tell you which.

Check the Logs: Look for a file named recon-all_sub-6303_XXXXXXX.log in your directory. Open it (using cat or less) and scroll to the very bottom. You must see this line: recon-all -s sub-6303 finished without error

A quicker way to see only the end of a long log is `tail`, which you met in Module 2. FreeSurfer also keeps its own copy of the log inside the subject's `scripts` folder:

```bash
tail -n 4 ADNI_bids/derivatives/freesurfer/sub-6303/scripts/recon-all.log
```

![Screenshot of a terminal. The tail command prints four lines: Started at, Ended at, recon-all-run-time-hours 2.627, and recon-all -s sub-011S6303 finished without error with a date. Below, ls of the subject folder prints label, mri, scripts, stats, surf, tmp, touch and trash, and ls of the scripts folder prints about fifteen files, among them recon-all.log, recon-all.done and recon-all-status.log.](images/m3-recon-all-log.jpg)

*The end of a finished run, from the instructor's copy of the class subject. The last line is the one you are looking for. (In this older run the subject was named `sub-011S6303`; yours will say `sub-6303`.) The two listings show what "the data are populated" means in the next check: the subject folder holds `label`, `mri`, `scripts`, `stats`, `surf` and a few others, and `scripts` holds the logs, including a file named `recon-all.done`.*

Check the Output Data: Check your BIDS derivatives folder:

```ls ADNI_bids/derivatives/freesurfer/sub-6303/scripts/``` # <--- You might need to CHANGE THIS to match your path. This assumes you are in # the directory containing ADNI_bids
Ensure the data are populated.

## Troubleshooting / Common Errors
**The log stops without the "finished without error" message:**

First find out why the job ended. Replace `JOBID` with the number in your log file's name:

```bash
sacct -j JOBID --format=JobID,JobName,State,Elapsed,MaxRSS,ReqMem
```

Look at the `State` column:

- `OUT_OF_MEMORY`: the job needed more than the 36 GB it asked for.
- `TIMEOUT`: the job reached its time limit before FreeSurfer finished.
- `FAILED`: FreeSurfer stopped with an error. The end of the log usually says why: `tail -n 20 recon-all_sub-6303_JOBID.log`

In every case, send the instructor the `sacct` output and the last 20 lines of the log.

Keep the log and ask the instructor whether the existing subject can be resumed. The script above deliberately stops when that subject directory already exists. Do not remove that check, rename the failed directory to make room for another copy, or delete a subject while a job is running. If a clean restart is needed, the instructor will help identify only the failed subject output that can be removed.

**Command not found:**

Did you run dos2unix on your script?

Did you ensure module load freesurfer/7.4.1 is in the script?

**Path errors:**

Run `ls /blue/psb4353c/share/students/$USER/Module3/ADNI_bids` in a terminal. If that fails, your data are somewhere else, and `BASE_DIR` in the script must be changed to match.

## Where FreeSurfer puts its results

When a subject has finished, list its folder (use your own subject ID):

```bash
ls /blue/psb4353c/share/students/$USER/Module3/ADNI_bids/derivatives/freesurfer/sub-6303
```

The folders you will use most are:

- `mri`: image volumes, such as the brain image and the labeled segmentation (`aseg.mgz`)
- `surf`: the cortical surfaces (`lh.white`, `lh.pial`) and maps of a measure at every point on them (`lh.thickness`)
- `stats`: text tables of measurements, such as the volumes of structures (`aseg.stats`) and the thickness of each cortical region (`lh.aparc.stats`)
- `scripts`: FreeSurfer's own record of the run (`recon-all.log`)

## Check your understanding

1. Open one JSON sidecar (`cat` or `less` it). What are the field strength, the repetition time and the slice thickness? Why would a study that uses many scanners record them?
2. Name two things `recon-all` produced that you could measure, and the folder inside the subject directory that holds each.

## Deliverables for Homework
A screenshot of your ADNI_bids directory structure (showing the sub/ses/anat hierarchy). From your Module3 directory, this command lists your T1 images and their JSON files with their folders, and stays short even after FreeSurfer has filled `derivatives`:

```bash
find ADNI_bids -name '*T1w*'
```

The .log files generated by SLURM (the text files proving the job finished without error).

**Understanding check (part of this assignment).** Also complete the **Module 3 understanding check** in Canvas by the same due date. It has five multiple-choice questions on the main ideas of this page and two short answers about your own results, so do it after both subjects have finished. Keep this page open while you answer, along with one JSON sidecar, your Slurm log and a listing of one finished subject folder. The "Check your understanding" questions on this page are practice for it.

## Keep these results for later modules

Modules 4, 5, 6, and 8 reuse your Module3 images or FreeSurfer results. Keep the BIDS NIfTIs and JSON files, the complete FreeSurfer subject directories, scripts, and logs in their existing locations. Point later tools to these paths rather than copying all of Module3.

After both images have been checked, FreeSurfer has completed successfully, and the shared DICOM folder or ZIP is still available, the instructor can help you remove your private extracted DICOM folder, if you have one (`Module3/work/ADNI_T1_dicom`, or `Module3/ADNI_T1_dicom` from older instructions) and any redundant private ZIP. Do not delete the shared source or your BIDS/FreeSurfer results. Empty `nifti_output` folders take very little space; inspect any remaining files before removing them.
