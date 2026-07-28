````markdown
# Git and GitHub Hands-On Activity

Repository:

```text
https://github.com/DhineshVenu/git-demo
```

## Objective

In this activity, you will contribute to a shared GitHub repository by adding your profile and creating a pull request.

## Workflow

```text
Fork → Clone → Branch → Edit → Add → Commit → Push → Pull Request
```

---

## Step 1: Fork the Repository

1. Open the repository:

   ```text
   https://github.com/DhineshVenu/git-demo
   ```

2. Click **Fork** in the top-right corner.
3. Select your GitHub account.
4. Click **Create fork**.

A copy of the repository will be created in your GitHub account.

---

## Step 2: Clone Your Fork

Open your forked repository.

Click **Code**, select **HTTPS**, and copy the URL.

Run:

```bash
git clone https://github.com/YOUR-USERNAME/git-demo.git
```

Replace `YOUR-USERNAME` with your GitHub username.

Example:

```bash
git clone https://github.com/arun123/git-demo.git
```

Move into the project directory:

```bash
cd git-demo
```

Open the project in VS Code:

```bash
code .
```

If the `code` command does not work, open VS Code manually and select:

```text
File → Open Folder → git-demo
```

---

## Step 3: Check the Repository

Run:

```bash
git status
```

You should see:

```text
On branch main
nothing to commit, working tree clean
```

Check the connected GitHub repository:

```bash
git remote -v
```

---

## Step 4: Create a New Branch

Create a branch using your name:

```bash
git switch -c add-your-name
```

Example:

```bash
git switch -c add-arun
```

Check your current branch:

```bash
git branch
```

The `*` symbol shows your current branch.

Example:

```text
* add-arun
  main
```

---

## Step 5: Create Your Profile

Open the `participants` folder.

Create a Markdown file using your name:

```text
participants/your-name.md
```

Example:

```text
participants/arun.md
```

Add the following information:

```markdown
# Your Name

- Department:
- Favourite programming language:
- GitHub username:
- Project idea:
```

Example:

```markdown
# Arun Kumar

- Department: Computer Science
- Favourite programming language: Python
- GitHub username: arun123
- Project idea: Student attendance system
```

Save the file.

---

## Step 6: Check Your Changes

Run:

```bash
git status
```

Your new file should appear under:

```text
Untracked files:
```

You can also check the contents of the file:

```bash
cat participants/your-name.md
```

---

## Step 7: Stage Your File

Run:

```bash
git add participants/your-name.md
```

Example:

```bash
git add participants/arun.md
```

Check the status again:

```bash
git status
```

Your file should now appear under:

```text
Changes to be committed:
```

---

## Step 8: Commit Your Changes

Run:

```bash
git commit -m "Add Your Name to participants"
```

Example:

```bash
git commit -m "Add Arun to participants"
```

Check the commit history:

```bash
git log --oneline
```

---

## Step 9: Push Your Branch

Push the branch to your fork:

```bash
git push -u origin add-your-name
```

Example:

```bash
git push -u origin add-arun
```

Your new branch will now appear on GitHub.

---

## Step 10: Create a Pull Request

1. Open your forked repository on GitHub.
2. Click **Compare & pull request**.
3. Confirm the base repository is:

   ```text
   DhineshVenu/git-demo
   ```

4. Confirm the base branch is:

   ```text
   main
   ```

5. Add a pull-request title.

Example:

```text
Add Arun to participants
```

6. Add this description:

```markdown
## Changes

Added my profile to the participants folder.

## Checklist

- [x] Created a separate branch
- [x] Added my profile file
- [x] Committed my changes
- [x] Pushed my branch
```

7. Click **Create pull request**.

---

## Important Rules

- Do not edit the `main` branch directly.
- Create a separate branch using your name.
- Do not modify another student's profile.
- Add only one profile file.
- Use lowercase letters in the filename.
- Do not use spaces in branch names or filenames.
- Use a meaningful commit message.
- Run `git status` whenever you are unsure.

---

## Naming Format

### Branch name

```text
add-your-name
```

Example:

```text
add-arun
```

### Filename

```text
participants/your-name.md
```

Example:

```text
participants/arun.md
```

### Commit message

```text
Add Your Name to participants
```

Example:

```text
Add Arun to participants
```

---

## Useful Commands

```bash
# Check repository status
git status

# Display branches
git branch

# Create and switch to a branch
git switch -c branch-name

# Stage a file
git add file-name

# Commit staged changes
git commit -m "Commit message"

# Display commit history
git log --oneline

# Display connected remote repositories
git remote -v

# Push a branch
git push -u origin branch-name
```

---

## Common Problems

### Git does not recognise your identity

Run:

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

Then run the commit command again.

### Not inside a Git repository

Run:

```bash
cd git-demo
git status
```

### File was not added before committing

Run:

```bash
git status
git add participants/your-name.md
git commit -m "Add Your Name to participants"
```

### Unsure about your branch name

Run:

```bash
git branch --show-current
```

### Push command uses the wrong branch

First check your branch:

```bash
git branch --show-current
```

Then push it:

```bash
git push -u origin YOUR-BRANCH-NAME
```

---

## Need Help?

First, run:

```bash
git status
```

