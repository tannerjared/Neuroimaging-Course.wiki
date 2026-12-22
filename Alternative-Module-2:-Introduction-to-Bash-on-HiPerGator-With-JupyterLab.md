# Using the `bash101` Tutorial in JupyterLab (Open OnDemand)

This explains exactly how to open and use the `bash101` tutorial Markdown file in **JupyterLab**, and how to create the required symlink so you can access the course share storage.

This page is an alternative route through the Module 2 skills, using a tutorial file that you open inside JupyterLab. The main page is [Module 2: Bash Basics for MRI Neuroimaging](Module-2:-Bash-Basics-for-MRI-Neuroimaging). Do whichever one your instructor assigns; you do not need to do both.

<!-- INSTRUCTOR: say here, and in Canvas, which Module 2 page is the graded one this term. Also confirm the location in Step 5, Option A: this page says the tutorial file is in share/Module2, while the storage page puts shared inputs under share/data/. -->

---

## What you will do

1. Create a **symlink in your Home directory** that points to `/blue/psb4353c/share`.
2. Open the `bash101` tutorial Markdown file in **Markdown Preview**.
3. Open a **Terminal** and run the commands in the tutorial.

**Important:** You are linking to the **shared course location** `/blue/psb4353c/share`. Your own folder is inside it, at `students/` followed by your Gatorlink ID.

---

## Step 1 — Start JupyterLab (Open OnDemand)

1. Log in to Open OnDemand: ood.rc.ufl.edu.
2. Start a **JupyterLab** session. Open OnDemand lists the app as `Jupyter Notebook`; it is pinned to the bottom of the page, and it is also in the `Interactive Apps` menu under `Servers`. Click it once. Use the course/cluster defaults but set `Job Time Limit` to `2` and then click `Launch`.
3. You might need to wait for a while, but the session typically starts quickly. When it's ready click on `Connect to Jupyter`.
4. When JupyterLab opens in a new tab, keep the **File Browser** visible (left side).

---

## Step 2 — Open a Terminal in JupyterLab

1. In JupyterLab, click the **Launcher** tab (or File → New → Launcher if you don't see one).
2. Scroll down to “Other,” click **Terminal**.
3. A terminal window will open. You will paste commands there.

---

## Step 3 — Create a symlink to `/blue/psb4353c/share`

### What this does
JupyterLab usually starts you in your **home directory**. A symlink is a shortcut that makes the course share storage easy to reach from home.

### Commands (copy/paste)

In the Terminal, run:

```bash
cd
ln -s /blue/psb4353c/share blue_psb4353c
```

This creates a link named `blue_psb4353c` in your home directory. You should see blue_psb4353c in the list of folders on the left side of the JupyterLab window.

### Verify the link worked

```bash
ls -l ~/blue_psb4353c
```

You should see output like:

```
blue_psb4353c -> /blue/psb4353c/share
```

### If you see “File exists”
That means you already have something named `blue_psb4353c` in home.

1) Check what it is:

```bash
ls -ld ~/blue_psb4353c
ls -l ~/blue_psb4353c
```

2) If your instructor tells you to replace it, remove the old link and recreate it:

```bash
rm ~/blue_psb4353c
ln -s /blue/psb4353c/share ~/blue_psb4353c
```

**Note:** `rm ~/blue_psb4353c` removes only the shortcut in your home folder, not the real course data in `/blue`.

---

## Step 4 — Navigate to your course folder and the `bash101` folder

### Go to the shared course area
Copy/paste:

```bash
cd ~/blue_psb4353c
pwd
ls
```

### Go to your personal course share folder
Your folder is inside `students` and is named with your Gatorlink ID. In the terminal, `$USER` fills that in for you, so type the commands as shown.

```bash
cd ~/blue_psb4353c/students/$USER
pwd
ls
```

If you do not see your folder or cannot enter it, stop and contact the course instructor.

### Go to the `bash101` folder
If the tutorial has already created it, you can enter it:

```bash
cd ~/blue_psb4353c/students/$USER/bash101
pwd
ls
```

If you have not created it yet, the tutorial’s Setup section will create it.

---

## Step 5 — Open the `bash101` tutorial file in JupyterLab

### Option A: The tutorial file is already in the course share folder
1. In the JupyterLab File Browser, click `blue_psb4353c`.
2. Click the `Module2` folder.
3. Find the tutorial `.md` file. There should only be one file in there. If there are more files or no files, someone did something they should not have done. Please contact your instructor.
4. Right‑click the `.md` file → **Show Markdown Preview**.

### Option B: You need to upload the tutorial `.md` file
1. Download the file from the `Module2` folder or from Canvas under Module 2.
2. In the JupyterLab file browser, open `blue_psb4353c`, then `students`, then the folder named with your Gatorlink ID.
3. Upload the file:
   - Drag-and-drop the `.md` file into the file browser, **or**
   - Use File → **Upload Files**.
4. Right‑click the uploaded `.md` file → **Show Markdown Preview**.

---

## Step 6 — Arrange your screen (this matters)

You should have:
- The **Markdown Preview** (instructions) visible, and
- The **Terminal** visible.

In JupyterLab you can drag tabs to split the workspace. Keep both panes on-screen so you can read and run commands.

---

## Step 7 — Work through the tutorial

### Rules that prevent most errors
- Run the tutorial **top to bottom**. Do not skip the Setup section.
- When the tutorial shows `{gatorlinkID}`, type your own Gatorlink ID in its place, without the braces.
- If something fails, run `pwd` and `ls` to confirm where you are.
- Copilot/ChatGPT/Gemini/etc. can be useful for troubleshooting. Pay attention to errors!

### The two most important “where am I?” commands
Copy/paste anytime you feel lost:

```bash
pwd
ls -la
```

If you need to get back to the tutorial working directory:

```bash
cd ~/blue_psb4353c/students/$USER/bash101/work
pwd
```

---

## Troubleshooting (quick)

### “No such file or directory”
You are probably in the wrong folder. Run:

```bash
pwd
ls
```

Then navigate back using:

```bash
cd ~/blue_psb4353c/students/$USER
```

### “Permission denied” when running a script
You likely need to make it executable:

```bash
chmod +x count_errors.sh
```

### “I can’t find `blue_psb4353c` in the JupyterLab file browser”
- Confirm it exists in home:
  ```bash
  ls -l ~ | grep blue_psb4353c
  ```
- If it exists, refresh the file browser (or reload the JupyterLab page).

---

## What to submit

Submit exactly what your instructor specifies. It should be:
- `~/blue_psb4353c/students/$USER/bash101/work/notes/todo.txt`
- `~/blue_psb4353c/students/$USER/bash101/work/count_errors.sh`
- A short log or screenshot showing the script ran successfully

If submission requirements differ in the current year, follow the course instructions on GitHub or Canvas.