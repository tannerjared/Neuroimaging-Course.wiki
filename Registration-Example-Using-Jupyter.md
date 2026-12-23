# psb4353c Lab: Brain Image Registration (HiPerGator + JupyterLab)

## Goal
Learn how we align an individual brain to a shared "average" brain (**MNI space**) so we can compare neuroimaging and neuropsychological data across people.

**In class, the instructor runs this notebook on the projector** and you predict what each cell will do. The setup steps below are for running it yourself afterward. If you do, please share one session per team: the demonstration takes about 15 minutes and does not need 60 separate sessions.

---

## Phase 1: Set up your HiPerGator workspace (OOD)

1. Log in to **ood.rc.ufl.edu**.
2. Open **Clusters → HiPerGator Shell Access**.
3. Copy/paste the commands below **one at a time** (press Enter after each).

### A) Create a shortcut to the class share directory
Skip this if you already made the `blue_psb4353c` shortcut in Module 2.
```bash
ln -s /blue/psb4353c/share ~/blue_psb4353c
```

### B) Install the psb4353c Jupyter kernel (one-time setup)
```bash
/blue/psb4353c/share/data/neurotools/envs/psb4353c/bin/python -m ipykernel install --user --name psb4353c --display-name "psb4353c Class Kernel"
```

You should see a line that begins `Installed kernelspec psb4353c`. If you see `No such file or directory` instead, stop and tell the instructor: the class Python environment is not where this page expects it.

<!-- INSTRUCTOR: last year's class data folder holds this environment as neurotools/envs/psy4930, and the notebook's file paths and kernel name still say psy4930. The cleanup script (cleanup_class_share.sh) adds neurotools/envs/psb4353c as a link to it and updates the notebook. Run every notebook cell once as a test student before class. -->

### C) Create a folder for this lab and copy the notebook
This creates the folder (if needed) inside your class directory and copies the notebook you will run:
```bash
mkdir -p /blue/psb4353c/share/students/$USER/registration
cp /blue/psb4353c/share/data/registration/class_image_registration_demo.ipynb /blue/psb4353c/share/students/$USER/registration/
```

**Sanity check (optional):**
```bash
ls -lh /blue/psb4353c/share/students/$USER/registration/class_image_registration_demo.ipynb
```

---

## Phase 2: Launch JupyterLab

1. In **ood.rc.ufl.edu**, go to **Interactive Apps → JupyterLab**.
2. Use these resources:
   - **Cores:** 2
   - **Memory:** 8 GB
   - **Time:** 1 hour
3. Click **Launch**, then **Connect to Jupyter**.

---

## Phase 3: Open the notebook and select the correct kernel

1. In JupyterLab's left sidebar, open:
   - `blue_psb4353c` → `students` → your GatorLink ID → `registration`
2. Open **class_image_registration_demo.ipynb**.
3. **CRITICAL:** In the top-right kernel selector, choose:
   - **psb4353c Class Kernel**

If you do not select the class kernel, cells may fail due to missing Python packages.

---

## Three kinds of registration

| Kind | What it may do to the image | Typical use |
| --- | --- | --- |
| **Rigid** (6 parameters in 3D) | Shift and rotate only. Size and shape do not change. | Aligning two scans of the same person; the `flirt -dof 6` step in Module 8 |
| **Affine** (12 parameters in 3D) | Shift, rotate, resize and shear. Still one change applied to the whole image. | First step toward a template; the FLIRT step inside `fsl_anat` in Module 6 |
| **Non-linear** (thousands of parameters) | Different stretching and squeezing in different places | Matching local anatomy to a template; the FNIRT step in Module 6 and the warps in Module 7 |

Rigid and affine are both called **linear** registration. They are not the same thing: rigid is the special case of affine that cannot change size or shape.

---

## Phase 4: Interactive lesson (instructor script)

### 1) The misaligned cat (baseline)
**What to say:**
"We start with my cat, Melody. She moved between two photos. Run Cell 1."

**What students should notice:**
- Red/green "ghosts" (halos) show **raw misalignment error**.
- The goal is to reduce the halos until the images overlap.

---

### 2) The linear fix (affine registration)
**What to say:**
"Run Cell 2. This is affine registration. Think of taking a printed photo and sliding it, turning it, and enlarging or stretching the whole print to match the other one."

**What students should notice:**
- Differences that affect the whole image (shift, rotation, size) are corrected.
- For the cat, the result may look much like Cell 1, because most of the mismatch is local: parts of her moved independently.
- No single whole-image change can fix *local* differences.

<!-- INSTRUCTOR: the original bullet read "but this looks like the output of the first cell". The second bullet above is my reading of it; please check it against what Cell 2 actually shows. -->

---

### 3) The "clay" warp (diffeomorphic / nonlinear registration)
**What to say:**
"Run Cell 3. Now we treat the image like clay. Diffeomorphic registration can warp local regions while keeping the overall mapping smooth and reversible, with no tearing or folding."

**What students should notice:**
- Local alignment improves (halos reduce further).
- The deformation grid/field shows where space was "pulled" and "pushed."

---

### 4) Brain normalization (the research standard: mapping to MNI152)
**What to say:**
"Now we apply the same idea to a human brain, mapping an individual to the **MNI152 template**. This can take about 60 seconds because it's doing many computations."

**What students should notice (typical progression):**
- **Raw:** strong red/green halos (misalignment).
- **Linear:** brain is in roughly the right location/size, but internal anatomy is still blurry/misaligned.
- **Nonlinear (diffeomorphic):** structures overlap much better; colors move toward **yellow** (red + green = yellow), indicating stronger agreement between images.

**Two points to make:**
- Mapping to a template is how **research** compares many people. Clinical reads and surgical planning are usually done on the patient's own, unwarped images.
- MNI152 is an average of 152 **young adult** brains. Brains that differ from that average, such as those of older adults with atrophy or of young children, are harder to match to it, which is one reason to check registration quality (Module 4).

---

## Troubleshooting (quick)
- **Kernel not found:** Re-run Phase 1B, then refresh JupyterLab.
- **A cell fails with `No such file or directory`:** the notebook reads its images from the shared class folder (`/blue/psb4353c/share/data/registration` and `/blue/psb4353c/share/data/neurotools/templateflow`). Tell the instructor which path the error names.
- **Permission/path issues:** Confirm you opened the notebook from your own `students/` folder and not from the read-only shared `data` folder.
- **Out of memory/time:** Relaunch JupyterLab with the requested resources (or higher if instructed).
