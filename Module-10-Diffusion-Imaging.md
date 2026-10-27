Watch these videos for an introduction to diffusion MRI. This will also be covered in class.

Intro:
[https://youtu.be/l5XtngIbehg](https://youtu.be/l5XtngIbehg)


Another resource for those interested:
[https://youtu.be/1shFshj5Tgc](https://youtu.be/1shFshj5Tgc)

For this assignment, you will use an automated and containerized pipeline to preprocess diffusion data. [QSIPrep]https://qsiprep.readthedocs.io/en/latest/index.html) is a pipeline developed at the University of Pennsylvania, which has a rich history with MRI development and analyses. 

"Diffusion-weighted magnetic resonance imaging (dMRI) is the primary method for noninvasively studying the organization of white matter in the human brain. Here we introduce QSIPrep, an integrative software platform for the processing of diffusion images that is compatible with nearly all dMRI sampling schemes. Drawing on a diverse set of software suites to capitalize on their complementary strengths, QSIPrep facilitates the implementation of best practices for processing of diffusion images." ([https://www.nature.com/articles/s41592-021-01185-5](https://www.nature.com/articles/s41592-021-01185-5))

I do not have a walk-through video for this. Please use previously developed skills to finish this assignment.

First, a description of what will happen to the diffusion data.

Think of the QSIPrep container as a highly automated photo-editing and repair shop for your diffusion MRI data. When the raw images come off the scanner, they are naturally noisy, slightly warped, and affected by the participant's movements. This pipeline applies a series of clean-up steps to make the data mathematically sound for studying brain connections.

First, the software tackles noise and basic artifacts. It removes random background static (denoising) and smooths out artificial ripples that can appear near sharp edges, like the boundary between the brain and skull (Gibbs ringing removal). It also evens out the overall "lighting" of the scan so that no part of the brain appears artificially too dark or too bright (bias field correction).

Next, it fixes movement and scanner distortions. MRI scanners use rapidly switching magnetic fields, which creates "eddy currents" that stretch and skew the images. Furthermore, participants inevitably move their heads. The container uses a tool called Eddy to mathematically reverse these distortions and realign the brain frame-by-frame. If it finds a specific slice that is completely ruined by a sudden jerk, it throws out the bad data and intelligently calculates what should have been there (outlier replacement).

The pipeline also performs un-warping. Because the brain sits near air pockets (like your sinuses), the magnetic field bends, causing the nearby brain regions to look squished like a funhouse mirror. By combining images taken with opposite scanner settings, a tool called TOPUP figures out how to "un-squish" the brain back to its true anatomical shape.

Finally, the software calculates precisely how much the participant moved overall and realigns the brain into a standardized, upright 3D grid with uniform 2mm pixels (voxels), perfectly prepped for your analysis!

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

6. **Submit the two scripts from within the `code` directory using the following command:**

   ```bash
   sbatch sub-004_ses-04_qsiprep.sh
   sbatch sub-005_ses-04_qsiprep.sh
   ```

   Before submitting, check `squeue -u "$USER"` and your existing logs. Submit each subject once; do not start another job for a subject that is running or already finished. Each script will require about 1 hour to run. It could be longer depending on queue wait times.

## What to turn in

Submit the image files called:

- `sub-004_ses-04_dir-AP_desc-biascorrpost_dwi.svg`
- `sub-005_ses-04_dir-AP_desc-biascorrpost_dwi.svg`

Because of the `$USER` variable, you can find these in your processed directories here:

```bash
/blue/psb4353c/share/students/$USER/Module10/derivatives/qsiprep/sub-004/ses-04/figures
/blue/psb4353c/share/students/$USER/Module10/derivatives/qsiprep/sub-005/ses-04/figures
```

## Troubleshooting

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
