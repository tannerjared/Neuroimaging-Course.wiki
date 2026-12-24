# Bash Basics for MRI Neuroimaging (about 2 to 3 hours, in two sittings)

**Audience:** Students with **zero** experience using terminals, command lines, or Bash.  
**Goal:** Build a practical foundation for MRI neuroimaging work (Linux/HPC workflows, BIDS datasets, running pipelines, reading logs, and scripting safely).

**Plan two sittings.** The section estimates add up to between two and three hours for someone who is new to this.

- **Sitting 1, Sections 0 to 11** (about 75 to 100 minutes): moving around, files, wildcards, searching.
- **Sitting 2, Sections 12 to 18** (about 50 to 75 minutes): variables, loops, scripts, and your first HiPerGator job.

---

## How to use this tutorial

- **Type commands exactly** as shown inside code blocks.
- **Do not type the leading `$`** if you see it in examples; it represents the prompt.
- After most sections, there is a **checkpoint**. If you can do it, you’re on track.

Time estimates are approximate. If you are brand new, take your time. Don’t rush through commands. **Understand what each command does before you move on.**

---

## 0) Setup: choose your terminal (3–8 minutes)

For this course, you will typically run commands on **UF’s Open OnDemand (OOD)** site using its built-in terminal. This avoids local installation and keeps everyone in the same environment.

Choose the option that applies to you:

1) **UF Open OnDemand (recommended for this class)**  
   Log in at `ood.rc.ufl.edu`, choose **Clusters**, then **HiperGator Shell Access** (that is how the menu spells it). A terminal opens in a new browser tab.  
   - This is the **default** workflow for nearly everyone in this class.
   - You will be running commands on a UF server, not your personal computer.

   ![Screenshot of the top of the Open OnDemand page. The orange menu bar holds Apps, Files, Jobs, Clusters and Interactive Apps. The Clusters menu is open and shows one entry, HiperGator Shell Access.](images/gs-ood-clusters-menu.jpg)

   *Where to click on the Open OnDemand dashboard.*

2) **macOS Terminal (local terminal)**  
   Open **Terminal** (Applications → Utilities → Terminal).  
   - This is fine for practicing basic commands locally.
   - For real course datasets and pipelines, you will still use OOD/HPC.

3) **Windows: MobaXterm (local Bash + SSH client)**  
   Use **MobaXterm (Free Edition)**. It provides:  
   - A **local terminal** that supports many Unix-like commands  
   - An **SSH client** to connect to UF systems (if/when you need it)  
   For this class, you will usually still work in **OOD**, but MobaXterm is a reasonable local option if you want one.

**What you should see:** a terminal window with a cursor where you can type. On HiPerGator it looks like this:

![Screenshot of the HiPerGator terminal in a browser tab, with white text on a black background. Three short notices are headed Welcome to UFIT Research Computing, Backup Policy and UFIT Policy Notice. The last line is the prompt, which reads jjtanner@login11 and a tilde inside square brackets, then a dollar sign and a cursor.](images/m2-ood-shell.jpg)

*The HiPerGator terminal just after it opens. The notices are printed every time. The last line is the **prompt**: it shows your username (here the instructor's, `jjtanner`), the computer you are on (`login11`, a login node) and the folder you are in (`~`, your home folder). Type after the `$`.*

---

## 1) Absolute essentials: what you are looking at (3 minutes)

### Prompt
A prompt might look like:
```text
student@machine:~$
```

- `student` is your username.
- `machine` is the computer/server name.
- `~` means “your home directory.”
- `$` indicates you are a normal user (not an administrator).

On HiPerGator the prompt looks a little different, for example `[gatorlink@login5 ~]$`, but the parts mean the same: your username, the computer you are on, and the folder you are in.

### Command format
A typical command looks like:
```text
command  options  arguments
```

Example:
```
ls -lah data
```

- `ls` is the command.
- `-lah` are options (also called flags).
- `data` is an argument (a folder name).

---

## 2) Safety rules that prevent expensive mistakes (5 minutes)

### Rule 1: There is no undo
Many terminal actions (especially deletion) do **not** go to a recycle bin.

### Rule 2: Spaces split words
`my file.txt` is treated as two separate words. To include a space:

- Quote it: `"my file.txt"`
- Or escape the space: `my\ file.txt`

Best practice: **avoid spaces** in filenames for research computing.

### Rule 3: Get help *before* running unknown commands
If you are not sure what a command does, check help first. (In this tutorial, `command` is just a placeholder name.)

```
command --help
```

Notes:
- `--help` exists for many commands, but not all.
- Sometimes typing the command with no arguments prints help.

If `--help` is not available, use the manual system:

```
man ls
```

- Use arrow keys / Page Up / Page Down to scroll.
- Press `q` to quit.

We will go over these help options later in the tutorial. It's always best to understand what a command will or should do before trying to run it. It's also a good idea to perform a web search or use an AI tool to explain what a command does or will/might do before running it. **When in doubt, check before running something!**

---

## 3) Where am I? What is here? (8–10 minutes)

### `pwd` — print working directory
```
pwd
```
**What it does:** prints the full path of your current directory.

---

### `ls` — list directory contents
```
ls
```
**What it does:** lists files and folders in the current directory.

Common options (you will use these constantly):

```
ls -l
```
- `-l` (“long”): shows details (permissions, owner, size, date).

```
ls -a
```
- `-a` (“all”): includes hidden items (names starting with `.`).

```
ls -h
```
- `-h` (“human-readable”): prints file sizes in readable units (K, M, G).  
  **Note:** `-h` matters most with `-l`.

A very common combination:
```
ls -lah
```
- `-l` long format  
- `-a` include hidden  
- `-h` readable sizes

---

### `whoami` — show your username
```
whoami
```

Here is what `pwd`, `whoami` and three kinds of `ls` print in a real HiPerGator terminal. This example was run inside a practice folder like the one you will make in Section 5, which is why there is something to list. Your own output will show your username and your folders.

![Screenshot of a HiPerGator terminal. The command pwd prints the path of the current folder, which ends in bash_mri_tutorial. The command whoami prints jjtanner. The command ls prints four names in a row: data, participants.csv, results and scripts. The command ls -lah prints the same items one per line with permissions, owner, size and date, plus two extra entries named dot and dot-dot. The command cat participants.csv prints two lines of comma-separated text.](images/m2-shell-commands.jpg)

*Reading the `ls -lah` lines from left to right: the permissions (a leading `d` marks a directory), the number of links, the owner, the group, the size, the date last changed, and the name. The entries `.` and `..` are the folder itself and the folder above it; `-a` is what makes them show.*
**What it does:** prints the account name you are logged in as.

---

### Checkpoint (1 minute)
Run:
```
pwd
ls -lah
whoami
```
You should be able to explain what each command output means.

---

## 4) Moving around: `cd` and paths (8–10 minutes)

### `cd` — change directory
```
cd
```
**What it does:** moves you to your **home directory**.

```
cd ~
```
**What it does:** also moves you to your home directory (`~` is a shortcut).

```
cd /
```
**What it does:** moves you to the filesystem root directory (`/`).

---

### Absolute vs relative paths
- **Absolute path:** starts with `/` (example: `/home/student/data`)
- **Relative path:** does *not* start with `/` (example: `data`) and is interpreted from where you are now.

---

### Special directory shortcuts
```text
.   means “this directory”
..  means “parent directory” (one level up)
```

Try:
```
pwd
cd ..
pwd
```
**What it does:** `cd ..` moves you up one level.

---

### `cd -` — go back to the previous directory
```
cd -
```
**What it does:** returns you to the directory you were in immediately before the last `cd`.

---

### Checkpoint (1–2 minutes)
Do this sequence and explain each step:
```
cd ~
pwd
cd ..
pwd
cd -
pwd
```

---

## 5) Create a safe practice workspace (4 minutes)

We will create a folder for this tutorial in your home directory.

```
cd ~
mkdir -p bash_mri_tutorial
cd bash_mri_tutorial
pwd
```

### `mkdir` — make directory
- `mkdir NAME` creates a new directory.
- `-p` means “parents”: create any missing parent directories, and do not error if it already exists.

Create common neuroimaging-style subfolders:
```
mkdir -p data scripts results
ls -lah
```

---

## 6) Creating and viewing files (10–12 minutes)

### `echo` — print text
```
echo "hello"
```
**What it does:** prints text to the screen.

---

### Redirection: `>` and `>>`
Redirection sends text into a file.

Create a small CSV file:
```
echo "subject_id,session,run" > participants.csv
echo "sub-001,ses-01,run-01" >> participants.csv
echo "sub-002,ses-01,run-01" >> participants.csv
```

- `>` writes to a file **and overwrites** it if it already exists. _Be careful with this because it can delete what you already have._
- `>>` appends to the end of a file (adds more lines).

---

### `cat` — print a file’s contents
```
cat participants.csv
```
**What it does:** prints the full file to the terminal.

---

### `less` — view a file page-by-page (recommended for larger files)
```
less participants.csv
```

Inside `less`:
- Press `q` to quit
- Press `/`, type a word, press Enter to search
- Press `n` to jump to the next match

---

### Checkpoint (1 minute)
Answer:
- What is the difference between `>` and `>>`?
- When should you use `less` instead of `cat`?

---

## 7) Copying, moving, and deleting (8–10 minutes)

### `cp` — copy
```
cp participants.csv data/
```
**What it does:** copies `participants.csv` into the `data/` directory.

---

### `mv` — move (also used to rename)
```
mv participants.csv data/participants_original.csv
```
**What it does:** moves the file and renames it.

---

### `rm` — remove (delete) (**dangerous**)
Safer practice for beginners:
```
rm -i data/participants_original.csv
```

- `-i` means “interactive”: asks you to confirm before deleting.

**What it does:** deletes the file if you confirm.

---

### Checkpoint (1 minute)
Explain what each command does:
```
cp file1 data/
mv file1 file2
rm -i file2
```

---

## 8) Wildcards: work with many files at once (6–8 minutes)

Neuroimaging datasets often contain many similarly named files. Bash helps you match file patterns.

### `touch` — create an empty file (or update timestamp)
Create MRI-like filenames:
```
touch data/sub-001_ses-01_T1w.nii.gz
touch data/sub-001_ses-01_task-rest_bold.nii.gz
touch data/sub-002_ses-01_T1w.nii.gz
touch data/sub-002_ses-01_task-rest_bold.nii.gz
```

Now list them:
```
ls -lah data
```

---

### `*` — match “any number of characters”
```
ls data/*.nii.gz
```
**What it does:** lists all files in `data/` that end with `.nii.gz`.

```
ls data/*T1w*
```
**What it does:** lists files that contain `T1w` anywhere in the filename.

---

### `?` — match exactly one character
```
ls data/sub-00?_ses-01_T1w.nii.gz
```
**What it does:** matches `sub-001` and `sub-002` (and would match `sub-003` if it existed).

---

### Checkpoint (1 minute)
Predict, then run:
```
ls data/*bold*
ls data/sub-00?_ses-01_task-rest_bold.nii.gz
```

---

## 9) Searching and filtering output (8–10 minutes)

### `grep` — search for matching lines in text
Create a subject list:
```
printf 'sub-001\nsub-002\nsub-010\n' > data/subjects.txt
```

- `printf` prints text exactly as you format it. Inside the quotes, `\n` means "start a new line", so this writes three lines.
- `>` overwrites the file if it already exists.

View it:
```
cat data/subjects.txt
```

Search for a pattern:
```
grep "sub-002" data/subjects.txt
```
**What it does:** prints any lines containing `sub-002`.

Useful options:
```
grep -n "sub" data/subjects.txt
```
- `-n` prints line numbers.

```
grep -i "SUB-002" data/subjects.txt
```
- `-i` ignores case.

---

### Pipes: `|`
A pipe takes the output of one command and sends it into another.

```
ls data | grep "T1w"
```

- `ls data` prints filenames in `data/`.
- `|` sends that output into `grep`.
- `grep "T1w"` keeps only lines containing `T1w`.

---

### `head` and `tail` — show the start or end of a file
```
head -n 2 data/subjects.txt
```
- `head` shows the first lines.
- `-n 2` means “show 2 lines.”

```
tail -n 2 data/subjects.txt
```
- `tail` shows the last lines.

---

### Checkpoint (1–2 minutes)
Explain what this does, step by step:
```
ls data | grep "sub-001" | grep "bold"
```

---

## 10) Counting and checking: `wc` and exit status (5–7 minutes)

### `wc` — word/line/byte count
```
wc -l data/subjects.txt
```
- `-l` counts lines.

This is common in neuroimaging to confirm how many subjects/runs you have.

---

### Exit status (success vs failure)
Many commands quietly indicate success/failure. You can check the last command’s exit status:

```
echo $?
```

- `0` typically means success.
- Any non-zero value typically means some kind of error.

Try:
```
grep "sub-999" data/subjects.txt
echo $?
```
`grep` prints nothing (no match) and usually returns a non-zero status.

---

### Checkpoint (1 minute)
Explain why `wc -l` is useful when you have a subject list.

---

## 11) Finding files: `find` (8–10 minutes)

Neuroimaging pipelines often need to locate files in nested folders.

Create a simplified BIDS-like structure:
```
mkdir -p data/bids/sub-001/ses-01/anat
mkdir -p data/bids/sub-001/ses-01/func
mkdir -p data/bids/sub-002/ses-01/anat
mkdir -p data/bids/sub-002/ses-01/func
```

Create placeholder files:
```
touch data/bids/sub-001/ses-01/anat/sub-001_ses-01_T1w.nii.gz
touch data/bids/sub-001/ses-01/func/sub-001_ses-01_task-rest_bold.nii.gz
touch data/bids/sub-002/ses-01/anat/sub-002_ses-01_T1w.nii.gz
touch data/bids/sub-002/ses-01/func/sub-002_ses-01_task-rest_bold.nii.gz
```

---

### `find` — search for files by name and type
```
find data/bids -type f -name "*T1w.nii.gz"
```

- `find data/bids` tells `find` where to start searching.
- `-type f` means “files” (not directories).
- `-name "*T1w.nii.gz"` matches filenames ending in `T1w.nii.gz`.
- The `*` inside quotes is a wildcard in the **name pattern**.

Limit search depth (optional but useful):
```
find data/bids -maxdepth 5 -type f -name "*.nii.gz"
```
- `-maxdepth 5` stops searching deeper than 5 directory levels.

---

### Checkpoint (1 minute)
Write a `find` command that lists only `*bold.nii.gz` files under `data/bids`.

---

## 12) Variables: the “dataset root” habit (6–8 minutes)

Variables reduce mistakes by keeping important paths in one place.

If you are starting a new sitting, first go back to the tutorial folder. Everything from here on assumes you are in it.
```
cd ~/bash_mri_tutorial
pwd
```

Set a variable:
```
BIDS_DIR=~/bash_mri_tutorial/data/bids
echo $BIDS_DIR
```

- `BIDS_DIR=...` assigns a value.
- **No spaces** around `=`.
- `$BIDS_DIR` reads the variable’s value.

Two things to know about variables:

- **They last only for the current terminal session.** If you close the terminal or log out, `BIDS_DIR` is gone and `echo $BIDS_DIR` prints an empty line. Set it again when you come back.
- **`export` passes a variable on to the programs you start.** Writing `export SUBJECTS_DIR=/some/path` sets the variable and also makes it visible to any program you run afterward, such as FreeSurfer. You will see `export` in Module 3.

Use it:
```
ls -lah "$BIDS_DIR"
```

Why the quotes?
- `"$BIDS_DIR"` is safer if the path contains spaces.

Common neuroimaging variables you will see:
- `BIDS_DIR` (raw dataset root)
- `DERIV_DIR` (derivatives output root)
- `SUBJECTS_DIR` (FreeSurfer subjects directory)

---

### Checkpoint (1 minute)
Set:
```
DERIV_DIR=~/bash_mri_tutorial/results/derivatives
```
Then create it:
```
mkdir -p "$DERIV_DIR"
```

---

## 13) A mini “pipeline” pattern: loop + output + log (10–15 minutes)

This section simulates what real pipelines do:
- read a subject list
- make per-subject output folders
- write logs

First confirm you are in the tutorial folder, because the commands below use paths relative to it:
```
cd ~/bash_mri_tutorial
pwd
```

Create output/log directories:
```
mkdir -p results/qc results/logs
```

Run a loop:
```
while read -r SUBJ; do
  echo "Processing $SUBJ"
  mkdir -p "results/qc/$SUBJ"
  echo "QC placeholder for $SUBJ" > "results/qc/$SUBJ/qc.txt"
  echo "$(date): finished $SUBJ" >> results/logs/pipeline.log
done < data/subjects.txt
```

Explain each part:

- `while read -r SUBJ; do ... done < data/subjects.txt`  
  Reads `data/subjects.txt` line-by-line. Each line is stored in the variable `SUBJ`. The `-r` option makes `read` treat backslashes literally (safer for text).

- `echo "Processing $SUBJ"`  
  Prints a progress message.

- `mkdir -p "results/qc/$SUBJ"`  
  Creates an output directory for that subject.

- `echo "QC placeholder for $SUBJ" > "results/qc/$SUBJ/qc.txt"`  
  Writes a per-subject QC file. `>` overwrites if it exists.

- `echo "$(date): finished $SUBJ" >> results/logs/pipeline.log`  
  Appends a timestamped log line. `$(date)` runs `date` and inserts its output. `>>` appends.

Check results:
```
find results -type f -name "*.txt"
tail -n 5 results/logs/pipeline.log
```

- `tail -n 5` shows the last 5 lines of the log.

---

### Checkpoint (2 minutes)
Open one QC file:
```
cat results/qc/sub-001/qc.txt
```
Then explain how the folder name `sub-001` got into the path.

---

## 14) Scripts: saving commands so you can rerun them (8–12 minutes)

In real neuroimaging, you do not want to retype long commands every time. You put them in scripts.

Create a script file:
```
cat > scripts/hello_mri.sh << 'EOF'
#!/usr/bin/env bash
echo "Hello from a Bash script."
echo "Working directory: $(pwd)"
echo "BIDS files:"
find data/bids -type f -name "*.nii.gz"
EOF
```

Explain the pieces:

- `cat > scripts/hello_mri.sh << 'EOF'`  
  Starts writing text into `scripts/hello_mri.sh`. The `<< 'EOF'` part is a **here-document**: everything until the line `EOF` is written into the file. Quoting `'EOF'` prevents variable expansion while writing.

- `#!/usr/bin/env bash`  
  The **shebang**. It tells the system to run the script using Bash.

Make it executable:
```
chmod +x scripts/hello_mri.sh
```
- `chmod` changes permissions.
- `+x` adds “execute” permission.

Run it:
```
./scripts/hello_mri.sh
```
- `./` means “run the file from the current directory.”

---

The script uses the relative path `data/bids`, so run it from `~/bash_mri_tutorial`.

---

### Editing a file with `nano`

To change a script you need a text editor. `nano` is a simple one that runs in the terminal.

```
nano scripts/hello_mri.sh
```

- Move with the arrow keys and type as usual. The mouse does not move the cursor.
- **Save:** press `Ctrl+O`, then `Enter` to confirm the file name.
- **Exit:** press `Ctrl+X`.
- The two bottom lines of the screen list the commands; `^` means the `Ctrl` key.

In Open OnDemand you can instead use **Files**, browse to the file, and choose **Edit** from the menu beside it.

---

### Checkpoint (2 minutes)
Edit the script so it prints your subject count using:
```
wc -l data/subjects.txt
```
Then rerun the script.

---

## 15) Getting help: `man` and `--help` (3–5 minutes)

Most commands have manuals.

```
man ls
```

- Arrow keys scroll.
- `q` quits.

Many commands also provide:
```
ls --help
```

---

## 16) MRI neuroimaging context: what this prepares you for (3–5 minutes)

After this tutorial, you should recognize what commands like these are doing at a high level (examples only):

```
recon-all -subjid sub-001 -i sub-001_T1w.nii.gz -all
```
- Runs a FreeSurfer pipeline for a subject.
- `-subjid` and `-s` mean the same thing; Module 3 uses the short form `-s`.

```
fslmaths input.nii.gz -mas mask.nii.gz output_masked.nii.gz
```
- Uses FSL to apply a mask.

```
python scripts/run_qc.py --bids "$BIDS_DIR" --out "$DERIV_DIR"
```
- Runs a Python QC script using dataset/output variables.

You are not expected to understand those tools yet. You are expected to be comfortable with:
- paths
- file patterns
- loops
- logs
- scripts

---

## 17) Final exercise (5–10 minutes)

Do this without copying from earlier sections.

1) Create a new folder:
```text
~/bash_mri_tutorial_practice
```

2) Inside it, create:
- `data/`
- `results/`
- `scripts/`

3) Make a subject list with **three** subjects in `data/subjects.txt`.

4) Write a loop that creates:
```text
results/<subject>/qc.txt
```
and appends a timestamped line into:
```text
results/pipeline.log
```

5) Use `find` to verify your output files exist.

Two traps to check if your loop misbehaves:

- **A list made on Windows** has an invisible extra character at the end of each line, so your folders get odd names. Run `cat -A data/subjects.txt`: if each line ends in `^M$` (and not just `$`), fix the file with `dos2unix data/subjects.txt`.
- **A list whose last line does not end with Enter** loses its last subject in a `while read` loop. Make sure you pressed Enter after the final subject ID.

**If you can do this, you have enough Bash to start real MRI workflows safely.**

---

## 18) Your first HiPerGator job (15–20 minutes)

This section must be done on HiPerGator (option 1 in Section 0), not in a terminal on your own computer.

### Login node and compute nodes

The terminal you have been using runs on a **login node**: a small shared computer for looking at files and typing short commands. Everything you did above is fine there. Real processing, such as FreeSurfer, must run on a **compute node**. You get one by asking the scheduler, a program called **Slurm**, for some cores, memory and time. The page [Getting a compute session on HiPerGator](Getting-a-compute-session-on-HiPerGator) explains this in full; here you will do the simplest version.

### Write a job script

A job script is an ordinary Bash script whose first lines, starting with `#SBATCH`, tell the scheduler what the job needs.

```
cd ~/bash_mri_tutorial
cat > scripts/hello_job.sh << 'EOF'
#!/bin/bash
#SBATCH --job-name=hello
#SBATCH --account=psb4353c
#SBATCH --qos=psb4353c
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=1
#SBATCH --mem=1gb
#SBATCH --time=00:05:00
#SBATCH --output=hello_%j.log
hostname
date
echo "Hello from $USER on a compute node"
EOF
```

- `--account` and `--qos` say which allocation the job uses. For this class both are `psb4353c`.
- `--cpus-per-task=1`, `--mem=1gb` and `--time=00:05:00` ask for one core, 1 GB of memory and five minutes. Ask for what a job needs: oversized requests make your classmates wait.
- `--output=hello_%j.log` names the file that collects everything the job prints. `%j` becomes the job number.

### Submit it and watch it

```
sbatch scripts/hello_job.sh
squeue -u $USER
```

- `sbatch` hands the script to the scheduler and prints a job number.
- `squeue -u $USER` lists your jobs. In the `ST` column, `PD` means waiting and `R` means running. When the job no longer appears, it has ended.

Read the result (the log is written in the folder you submitted from):

```
ls hello_*.log
cat hello_*.log
```

You should see a computer name that is **not** a login node, the date, and your greeting.

The whole sequence looks like this (run with the instructor's account in a test folder):

![Screenshot of a HiPerGator terminal. The command sbatch scripts/hello_job.sh prints Submitted batch job 56791521. The first squeue -u $USER lists two jobs: the hello job with PD in the ST column, and a second job named ondemand with R. The second squeue lists only the ondemand job. The command ls hello_*.log prints hello_56791521.log, and cat of that file prints a node name, c0709a-s20.ufhpc, the date, and Hello from jjtanner on a compute node.](images/m2-hello-job.jpg)

*What to notice: `sbatch` answers with the job number. In the first `squeue` the `hello` job is waiting (`PD`); in the second, a few seconds later, it is gone because it has already finished. The log is named after the job number, and its first line, `c0709a-s20.ufhpc`, is the compute node that ran the job, not `login11`. The other job in the list, `ondemand`, is a HiPerGator Desktop session the instructor had open at the time; any Open OnDemand app you start appears in `squeue` the same way.*

### Loading software and containers

Two more ideas you will meet in Module 3 and after:

- **Modules.** Most software must be loaded before use, for example `module load freesurfer/7.4.1`. Loading lasts only for the current terminal or job, so job scripts include their own `module load` line.
- **Containers.** Some software comes packaged in a single file ending in `.sif` and is run with the `apptainer` command. You will be given the exact command each time.

### Checkpoint (2 minutes)
Explain the difference between running `./scripts/hello_mri.sh` and running `sbatch scripts/hello_job.sh`. Where does each one run?

---

## What to submit

Follow the list in Canvas. For this module it is:

- your `scripts/hello_job.sh` script
- the log file it produced (`hello_JOBID.log`)
- your certificate or proof of completing the [HiPerGator New User Training](https://docs.rc.ufl.edu/training/new_user_training/)

**Understanding check (part of this assignment).** Also complete the **Module 2 understanding check** in Canvas by the same due date. It has five multiple-choice questions on the main ideas of this page and two short answers about your own results, so do it after your `hello` job has finished. Keep this page open while you answer, along with your `scripts/hello_job.sh` script and its log file. The checkpoint questions on this page are practice for it.

<!-- INSTRUCTOR: this list is drawn from the syllabus line "working Bash/HiPerGator submission script and HiPerGator New User Training". Edit it to match the Canvas assignment. -->

---

## Quick reference (compact)

### Navigation
```
pwd
ls -lah
cd PATH
```

### Files
```
mkdir -p DIR
cp SRC DST
mv SRC DST
rm -i FILE
```

### Search and automation
```
grep -n "pattern" FILE
find ROOT -type f -name "*.nii.gz"
while read -r X; do ...; done < list.txt
```

### HiPerGator jobs
```
sbatch SCRIPT
squeue -u $USER
scancel JOBID
module load NAME
```