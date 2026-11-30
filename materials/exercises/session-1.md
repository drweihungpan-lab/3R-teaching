# Session 1 guided practice: Create and push your Backend repo

## Goal

In this exercise, you'll create a GitHub repository for your group and use a **cookiecutter template** to generate a Python package structure. You'll commit that code and push it to GitHub. This becomes your **Backend repo** for the rest of the course: it holds the code your team builds.

**Why cookiecutter?** It generates a consistent structure (source, tests, metadata, entry point) so your team starts from the same foundation. No copy-pasting boilerplate; just answer a few questions and you're ready to code.

**Time estimate:** 65 minutes in class (10 + 5 + 5 + 5 + 15 + 15 + 10). Finish at home (about 2 hours).

---

## Before you start

**Prerequisites** (all from Session 0):
- Git installed and configured.
- SSH key set up and added to GitHub (you can verify this below).
- Python 3.12 installed.
- A terminal: Mac Terminal, or the Ubuntu terminal in WSL on Windows.

**Your group needs:**
- A chosen Backend repo name (examples: `3R-group-3-backend`, `group-4-backend`).
- **One person** creates the GitHub repo; the others are added as collaborators.

**Security reminder:** This repo is public. Never paste SSH keys, GitHub tokens, passwords, or personal data in any file. If you do by accident, ask the instructor immediately.

---

## Step 1: Create the GitHub repo — 10 minutes

One person in your group does this; the others can do Step 2 while they wait.

### Create an empty repository on GitHub

1. Go to [github.com](https://github.com) and log in.
2. Click the **+** icon in the top-right corner → **New repository**.
3. Fill in:
   - **Repository name:** your chosen Backend repo name (e.g., `3R-group-3-backend`). **Important:** you will give cookiecutter this exact name as `repo_name`.
   - **Description (optional):** leave blank or write one line.
   - **Visibility:** **Public**.
   - **Initialize this repository with:** leave all unchecked. Do **not** add a README, .gitignore, or license. We're starting empty.
4. Click **Create repository**.
5. In **Settings → Collaborators**, add your teammates' GitHub usernames.

### Copy the SSH clone URL

After creation, you'll see the repository page. Find the green **Code** button:
1. Click **Code** → select **SSH**.
2. Copy the SSH URL (it looks like `git@github.com:your-username/your-repo-name.git`).
3. **Share this URL** with your group.

---

## Step 2: Verify your SSH key — 5 minutes

Everyone in your group checks this now.

```bash
ssh -T git@github.com
```

**Expected output:**
```
Hi <your-github-username>! You've successfully authenticated, but GitHub does not provide shell access.
```

**If it fails:** see the [Session 0 troubleshooting](../../docs/session-0.md#troubleshooting), or ask the instructor now.

---

## Step 3: Clone your GitHub repo — 5 minutes

The person who created the repo does Steps 3–6; teammates watch and clone the repo after Step 6. Use the SSH URL you copied:

```bash
git clone git@github.com:your-github-username/your-repo-name.git
cd your-repo-name
```

You now have an empty repository on your laptop with Git already set up (the hidden `.git` folder). Check:

```bash
ls -la
git remote -v
```

You should see a `.git/` folder, and `git remote -v` shows `origin` pointing to your GitHub repo.

---

## Step 4: Clone the cookiecutter template — 5 minutes

You're inside your repo folder. Clone the course template as a temporary helper:

```bash
git clone https://github.com/drweihungpan-lab/devops-python-package-template.git temp-template
```

The template gives you:
- A `src/` layout for the Python package.
- Unit and integration tests.
- A GitHub Actions workflow (CI).
- A `Makefile`, `requirements.txt`, and a `Dockerfile`.

---

## Step 5: Generate your package with cookiecutter — 15 minutes

Still in your repo folder, run:

```bash
python3.12 -m cookiecutter -f temp-template/package_template/ -o ..
```

Cookiecutter creates a folder named after your `repo_name` inside the output folder `..` (one level up). Because `repo_name` is the same as your repo folder's name, the files land **directly in your repo**. The `-f` flag allows writing into that existing folder.

### Answer the prompts

You'll be asked six questions. Typical answers:

```
[1/6] package_name (example): my_backend
[2/6] module_name (demo_module): my_backend
[3/6] repo_name (): 3R-group-3-backend
[4/6] author (): Group 3
[5/6] author_email (): group-3@example.com
[6/6] Select project_type
    1 - application
    2 - library
    Choose from [1/2] (1): 1
```

**What each means:**
- **package_name:** the Python package name and the command name. Lowercase, underscores only: **no hyphens**, no spaces, and it must not start with a digit.
- **module_name:** use the same value as `package_name`.
- **repo_name:** exactly your GitHub repository and folder name (e.g., `3R-group-3-backend`).
- **author:** your group name (e.g., `Group 3`).
- **author_email:** a contact email (a placeholder like `group@example.com` is fine).
- **project_type:** choose `1` for **application** (the default). This adds the `Dockerfile` you use in Sessions 2 and 4.

### Clean up

Remove the temporary template folder:

```bash
rm -rf temp-template
```

### What you'll get

Your repo folder now has the package structure at the root:

```
3R-group-3-backend/  (your repo folder)
├── .git/
├── .github/
│   └── workflows/
│       └── github_actions.yml
├── src/
│   └── my_backend/
│       ├── __init__.py
│       ├── logger_config.py
│       ├── my_backend.py
│       └── scripts/
│           ├── __init__.py
│           └── my_backend_script.py
├── tests/
│   ├── integration/
│   └── unit/
├── .dockerignore
├── .gitignore
├── Dockerfile
├── Makefile
├── README.md
├── pyproject.toml
├── pytest.ini
├── requirements.txt
└── setup.cfg
```

### Explore the structure

Look at a few key files:

1. **`setup.cfg`**: the package metadata. Find the `[metadata]` section and `[options.entry_points]`, which creates your command.
2. **`src/my_backend/`**: where your Python code lives.
3. **`tests/`**: where tests live (Session 3).
4. **`.github/workflows/`**: the GitHub Actions workflow (CI) that runs checks automatically.

Don't worry if these look complex; you'll use them in later sessions.

---

## Step 6: Commit and push to GitHub — 15 minutes

You're still in your repo folder (where `.git/` lives).

### Stage and commit

```bash
git status
git add .
git commit -m "Initial commit: cookiecutter-generated package"
git log --oneline
```

`git status` should list the generated files and **not** `temp-template`. `git log --oneline` shows one commit with your message.

### Check the branch and push

```bash
git branch
git push
```

`git branch` shows `* main`. Because you cloned the repo, Git already knows where to push: no `-u` flag needed.

**Expected output (end):**
```
To github.com:your-username/your-repo-name.git
 * [new branch]      main -> main
```

Teammates can now clone the repo:

```bash
git clone git@github.com:your-github-username/your-repo-name.git
```

---

## Step 7: Verify on GitHub — 10 minutes

1. Open your repo on GitHub (e.g., `github.com/your-username/your-repo-name`). You should see `src/`, `tests/`, `.github/`, `setup.cfg`, `Makefile`, `README.md`, and your commit message.
2. Click the commit hash to see all the files you committed.
3. Open the **Actions** tab: a workflow run starts on every push. More about this in Session 3.
4. Check the repo shows **Public** next to its name.

---

## Troubleshooting

### SSH key fails
**Error:** `Permission denied (publickey)`.
- See the [Session 0 troubleshooting](../../docs/session-0.md#permission-denied-publickey).
- Verify with `ssh -T git@github.com` before cloning or pushing.

### `No module named cookiecutter`
- Install it: `pip install cookiecutter`, then run the cookiecutter command again.

### Files ended up in a subfolder
**Cause:** `repo_name` did not match your repo folder's name, or you used `-o .` instead of `-o ..`.
- Delete the subfolder and generate again:
  ```bash
  rm -rf WRONG-SUBFOLDER
  python3.12 -m cookiecutter -f temp-template/package_template/ -o ..
  ```

### Pushed to the template instead of your repo
- Run `git remote -v`. It must show **your** repo, not `devops-python-package-template`. If you're inside `temp-template`, `cd ..` back to your repo folder.

### Nothing shows up on GitHub after push
- Refresh the page.
- Check that the push succeeded: `git log origin/main --oneline` should show your commit.
- If not, run `git push` again.

### "fatal: not a git repository"
- You're in the wrong folder. Run `pwd`, then `cd` into your cloned repo folder. `git remote -v` should show your GitHub repo.

---

## Checkpoint

After this exercise, you have:
- ✅ Created a public GitHub repository with your group's chosen name.
- ✅ Cloned it to your laptop.
- ✅ Used cookiecutter to generate the package structure in the repo root.
- ✅ Committed and pushed to GitHub.
- ✅ Verified the files are visible and public on GitHub.

Your Backend repo is now ready for the rest of the course.

---

## Check in

**Go to the [3R-sandbox issues](https://github.com/drweihungpan-lab/3R-sandbox/issues)** and open the **Session 1 check-in** issue. Reply with:
1. Your group name.
2. Your Backend repo name and link (e.g., `3R-group-3-backend: https://github.com/your-username/3R-group-3-backend`).
3. A quick note: "✅ Done" or "❓ Stuck on [step name]".

---

## Next steps

**In Session 2, you will:**
- Set up one virtual environment in your Backend repo and install your package.
- Create a branch, add a function, and open a pull request.
- Review a classmate's pull request and merge your own after approval.

Session 3 adds tests, CI, and a Release: a Docker image that others can pull and run.

See the [glossary](../../GLOSSARY.md) for repository terms.
