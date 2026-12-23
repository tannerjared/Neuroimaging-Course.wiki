Watch these videos for an introduction to diffusion MRI. This will also be covered in class.

Intro:
[https://youtu.be/l5XtngIbehg](https://youtu.be/l5XtngIbehg)


Another resource for those interested:
[https://youtu.be/1shFshj5Tgc](https://youtu.be/1shFshj5Tgc)

For this assignment, you will use an automated and containerized pipeline to preprocess diffusion data. [QSIPrep](https://qsiprep.readthedocs.io/en/latest/index.html) is a pipeline developed at the University of Pennsylvania, which has a rich history with MRI development and analyses. 

"Diffusion-weighted magnetic resonance imaging (dMRI) is the primary method for noninvasively studying the organization of white matter in the human brain. Here we introduce QSIPrep, an integrative software platform for the processing of diffusion images that is compatible with nearly all dMRI sampling schemes. Drawing on a diverse set of software suites to capitalize on their complementary strengths, QSIPrep facilitates the implementation of best practices for processing of diffusion images." ([https://www.nature.com/articles/s41592-021-01185-5](https://www.nature.com/articles/s41592-021-01185-5))

QSIPrep does not replace the tools named in the syllabus for this week; it runs them for you. Inside the container it calls MRtrix (denoising, removal of ringing), FSL (TOPUP and Eddy) and ANTs (registration) in the right order.

I do not have a walk-through video for this. You will use skills from earlier modules: saving a script in a folder (Module 3), submitting it with `sbatch`, checking it with `squeue`, and reading a log (Modules 2 and 3).

First, a description of what will happen to the diffusion data.

Think of the QSIPrep container as a highly automated photo-editing and repair shop for your diffusion MRI data. When the raw images come off the scanner, they are naturally noisy, slightly warped, and affected by the participant's movements. This pipeline applies a series of clean-up steps to make the data mathematically sound for studying brain connections.

First, the software tackles noise and basic artifacts. It removes random background static (denoising) and smooths out artificial ripples that can appear near sharp edges, like the boundary between the brain and skull (Gibbs ringing removal). It also evens out the overall "lighting" of the scan so that no part of the brain appears artificially too dark or too bright (bias field correction).

Next, it fixes movement and scanner distortions. MRI scanners use rapidly switching magnetic fields, which creates "eddy currents" that stretch and skew the images. Furthermore, participants inevitably move their heads. The container uses a tool called Eddy to mathematically reverse these distortions and realign the brain frame-by-frame. If it finds a specific slice that is ruined by a sudden jerk, Eddy can discard the bad data and fill in its best estimate of what should have been there (outlier replacement), when the configuration file turns that option on.

The pipeline also performs un-warping. Because the brain sits near air pockets (like your sinuses), the magnetic field bends, causing the nearby brain regions to look squished like a funhouse mirror. By combining images acquired with opposite **phase-encoding directions** (the `dir-AP` and `dir-PA` you will see in the filenames), a tool called TOPUP figures out how to "un-squish" the brain back to its true anatomical shape.

Finally, the software calculates how much the participant moved overall and writes the cleaned data on a tidy, upright 3D grid with uniform 2 mm voxels (set by `--output-resolution 2` in the script). **This grid is aligned to the participant's own anatomy** (their T1 image, leveled along the line between two landmarks called the anterior and posterior commissures). It is *not* warped to a template such as MNI, so each person's brain keeps its own size and shape.

## Steps to accomplish

1. **Create your own Module10 output directory; keep the raw data shared.**

   QSIPrep accepts separate input, output, and work directories. We will mount the class Module10 data read-only and save results in your own Module10 directory. There is no need to copy `sub-004`, `sub-005`, or the container. See [Managing course storage](Managing-course-storage).

   Paste this whole block into your Terminal once. It copies only the small Eddy configuration file needed by the command below. If you already started Module10, reuse your existing directory and inspect its outputs before resubmitting; do not create another copy or delete active work.

   ```bash
   bash <<'BASH'
   set -euo pipefail
   source_dir=/blue/psb4353c/share/data/Module10
   base=/blue/psb4353c/share/students/$USER/Module10
   test -r "$source_dir/derivatives/eddy_params.json"
   test -d "$source_dir/sub-004"
   test -d "$source_dir/sub-005"
   if [ -e "$base" ] || [ -L "$base" ]; then
       echo "STOP: $base already exists. Reuse your existing workspace."
       exit 1
   fi
   mkdir -p "$(dirname "$base")"
   mkdir "$base"
   mkdir "$base/code" "$base/derivatives" "$base/work"
   cp "$source_dir/derivatives/eddy_params.json" "$base/code/eddy_params.json"
   chmod u+rw "$base/code/eddy_params.json"
   BASH
   ```

2. **Your workspace now contains `code`, `derivatives`, and `work`.**

   Raw subjects stay in the shared directory. `code` holds your scripts and small configuration file; `derivatives` holds results; `work` holds temporary processing files. Each subject gets its own work directory so concurrent jobs do not share temporary files.

3. **Save the script below in your own `code` directory.**

   Use the updated script here rather than an older copy on the class drive or in a video. `$USER` is expanded inside the Bash script. Replace the email placeholder yourself: `#SBATCH` directives do not expand `$USER`.

   Here is the updated script for `sub-005`. This will use the GPU and CUDA to accelerate processing. It uses the `hpg-turin` partition, so it will grab an available GPU. It might take a little while for your job to start depending on cluster traffic, but once running, it should only take about 1 hour to finish.

   ```bash
   #!/bin/bash
   #SBATCH --time=3:00:00
   #SBATCH --job-name=Module10-005_qsiprep
   #SBATCH --output=Module10-005_qsiprep_%j.log
   #SBATCH --mem=64GB
   #SBATCH --ntasks=1
   #SBATCH --cpus-per-task=10
   #SBATCH --account=psb4353c
   #SBATCH --qos=psb4353c
   #SBATCH --mail-type=END,FAIL
   #SBATCH --mail-user=YOUR_GATORLINK@ufl.edu
   #SBATCH --partition=hpg-turin
   #SBATCH --gpus=1

   set -euo pipefail
   pwd; hostname; date
   module load cuda gcc/5.2.0

   subject=sub-005
   source_dir=/blue/psb4353c/share/data/Module10
   base=/blue/psb4353c/share/students/$USER/Module10
   work_dir="$base/work/$subject"
   test -r "$base/code/eddy_params.json"
   test -d "$source_dir/$subject"
   # Reuse this subject's work directory for an instructor-guided resume.
   # Never run two jobs for the same subject at the same time.
   mkdir -p "$work_dir/tmp" "$base/derivatives"

   apptainer run --cleanenv --containall --nv \
       -B "$source_dir:/in:ro" \
       -B "$base/derivatives:/out" \
       -B "$base/code:/config:ro" \
       -B "$work_dir:/work" \
       -B "$work_dir/tmp:/tmp" \
       -B "$work_dir/tmp:/var/tmp" \
       -B /apps/freesurfer/license/license.txt:/opt/freesurfer/license.txt:ro \
       /blue/psb4353c/share/data/neurotools/qsiprep-1.1.1.sif /in /out/qsiprep participant \
       --participant-label "$subject" \
       --skip-bids-validation \
       --nprocs 10 \
       --omp-nthreads 5 \
       --mem 60000 \
       --fs-license-file /opt/freesurfer/license.txt \
       --output-resolution 2 \
       --unringing-method mrdegibbs \
       --eddy-config /config/eddy_params.json \
       --stop-on-first-crash \
       -w /work -v -v

   date
   ```

   Update `base` if you have been using a different personal directory. `source_dir` must remain the instructor-provided dataset path. This input/output separation follows the [QSIPrep 1.1.1 usage documentation](https://qsiprep.readthedocs.io/en/1.1.1/usage.html).

4. **Save the file as `sub-005_ses-04_qsiprep.sh` in your own `code` directory.**

   Then, make a copy of that script in the same `code` directory and name it:

   ```bash
   sub-004_ses-04_qsiprep.sh
   ```

5. **Edit the new `sub-004_ses-04_qsiprep.sh` file so it runs the other participant.**  
   Change `005` to `004` in these three places:

   - two in the `#SBATCH` section at the top
   - the `subject=sub-005` assignment (used for both the participant label and its work directory)

6. **Submit one subject, check it, then submit the other.** From within the `code` directory:

   ```bash
   sbatch sub-005_ses-04_qsiprep.sh
   squeue -u "$USER"
   ```

   Each job asks for 10 cores, 64 GB of memory and a GPU, and the whole class shares the allocation, so **jobs will often wait in the queue (state `PD`) before they start**. A waiting job is not an error. Do not submit it again; a second copy only makes everyone's wait longer. Once running, a job takes about 1 hour.

   When the first job has finished and its figure exists (see "What to turn in"), submit the second:

   ```bash
   sbatch sub-004_ses-04_qsiprep.sh
   ```

   Before submitting anything, check `squeue -u "$USER"` and your existing logs. Submit each subject once; do not start another job for a subject that is running or already finished.

7. **Read the report.** QSIPrep writes a web page for each participant that summarizes everything it did. In Open OnDemand, choose **Files**, go to your `Module10/derivatives/qsiprep` folder, and open `sub-005.html` (download it together with the `sub-005` folder's `figures` if the pictures do not show). Look for:

   - the **before-and-after figures**. Several steps have one; each flickers between the image before and after that step, so you can see what changed. The figure you submit has `biascorrpost` in its name: it shows the bias-field correction, the step described above as evening out the "lighting";
   - the **distortion correction** figure, which shows the "un-squishing" done by TOPUP;
   - the **motion** plot (framewise displacement), which shows how much the head moved from one volume to the next;
   - any **color FA** image, in which color shows the main direction of the fibers: red is left to right, green is front to back, blue is up and down.

<!-- INSTRUCTOR: I could not open a QSIPrep 1.1.1 report, so the list above is from the figure's file name and general knowledge of QSIPrep reports. Please check it against a real report and trim it to what is there. -->

## What to turn in

Submit the image files called:

- `sub-004_ses-04_dir-AP_desc-biascorrpost_dwi.svg`
- `sub-005_ses-04_dir-AP_desc-biascorrpost_dwi.svg`

Because of the `$USER` variable, you can find these in your processed directories here:

```bash
/blue/psb4353c/share/students/$USER/Module10/derivatives/qsiprep/sub-004/ses-04/figures
/blue/psb4353c/share/students/$USER/Module10/derivatives/qsiprep/sub-005/ses-04/figures
```

**Understanding check (part of this assignment).** Also complete the **Module 10 understanding check** in Canvas by the same due date. It has five multiple-choice questions on the main ideas of this page and two short answers about your own results, so do it after both participants have finished. Keep this page open while you answer, along with the two figures you are submitting and the QSIPrep report for each participant. The "Check your understanding" questions on this page are practice for it.

## Check your understanding

1. In the before-and-after figure you are submitting, what changed between the two versions, and which processing step does it show? In the distortion correction figure, where did the image change most, and why there?
2. From the report, did either participant move much? How can you tell?
3. On a color FA image (from your report or from class), name one structure that is red, one that is green and one that is blue.

## Troubleshooting

### The job has been waiting a long time
Check its state with `squeue -u "$USER"`. `PD` means it is waiting for a GPU and memory to become free, which is normal when many classmates submit at once. Leave it. Contact the instructor only if it has been waiting for more than a day.


If your job started but the required `.svg` figures do not exist in your output directory, there was likely a processing error. Here are the most common culprits and how to fix them:

### Typos
Double-check your scripts for any typos in the file paths, participant IDs, or missing spaces.

### Incomplete Data
Check that you can read the shared `Module10/sub-004` and `Module10/sub-005` data and that your private `code/eddy_params.json` exists. Report missing shared files to the instructor; copying the dataset again will not fix a missing source file.

### Out of Memory (OOM) Errors
Occasionally, the script can fail because the GPU ran out of memory during processing. You can check for this by opening the `.log` file created in your `code` directory.

Look for an error message like:

```text
parallel_for failed: cudaErrorMemoryAllocation: out of memory
```

#### How to fix it
Keep the log and the subject-specific work directory and ask the instructor about resuming the failed subject. Do not delete or rename the full dataset, make a new copy, or resubmit while that subject is still running. The other subject does not need to be reprocessed if it completed successfully.

#### If it keeps happening
Send the log and script to the instructor. A CUDA memory error concerns GPU memory; increasing the host RAM request (`--mem`) does not increase GPU memory. If the log instead reports a host-memory limit, the instructor can help adjust both the Slurm RAM request and QSIPrep's memory setting before resuming.

If processing still fails after troubleshooting, send me both of your scripts, and I will give you credit for the assignment.

## After successful processing

Keep the QSIPrep derivatives, HTML reports and figures, scripts, configuration, and logs through grading. Once a subject has completed successfully, you have inspected its reports, and no job for that subject is running, its `Module10/work/sub-004` or `Module10/work/sub-005` folder is a candidate for instructor-guided cleanup. Removing it discards cached work needed for a quick resume. Do not delete the shared input data or your `derivatives/qsiprep` results. No automatic deletion is performed by the script.
