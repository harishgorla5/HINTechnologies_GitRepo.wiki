# Day 05 – Real-World Git Workflow

## 🎯 Objective
Understand how real-world Git workflows operate using branches, merges, rebases, and pull requests. You’ll simulate working in a team by creating features in branches and then integrating them back into the main branch.

---

## 🧠 Concepts Covered

- Git Branching Strategy (feature branches)
- Git Merge vs Rebase
- Git Push & Pull
- Git Conflict Resolution
- Pull Request Workflow (simulated)

---

## 🏗️ Setup

We will continue working in the folder `batch073` and use the GitHub repo:
```
https://github.com/harishgorla5/HINTechnologies_GitRepo.git
```

### 1. Check your Current Branch
```bash
git branch
```

> Ensure you're on the `main` branch.

---

### 2. Create a Feature Branch
```bash
git checkout -b feature-day5
```

This creates and switches to a new branch called `feature-day5`.

---

### 3. Make Some Changes
Create or modify a file for example:

```bash
vi git-commands.txt
```

Add basic commands:
```
git init
git add
git commit
git status
git log
```

Stage and commit the file:

```bash
git add git-commands.txt
git commit -m "Added git-commands.txt in feature-day5"
```

---

### 4. Push the Feature Branch to GitHub

```bash
git push -u origin feature-day5
```

GitHub will suggest creating a pull request. This simulates real-world team collaboration.

---

### 5. Switch to Main and Merge
```bash
git checkout main
git pull origin main    # Ensure you're up to date
git merge feature-day5
```

✅ This will integrate your feature branch into the main line.

---

### 6. Push Merged Code to Remote
```bash
git push origin main
```

---

### 7. Clean Up (Optional)
```bash
git branch -d feature-day5       # delete local branch
git push origin --delete feature-day5  # delete remote branch
```

---

## 🧪 Rebase Workflow (Advanced Practice)

If you want to test rebase instead of merge:

```bash
git checkout feature-day5
git rebase main
```

⚠️ If you see this error:
```
error: cannot rebase: You have unstaged changes.
```
Resolve it by either:
```bash
git add .
git stash
git rebase main
git stash pop
```

---

## 📚 Summary of Commands

```bash
git checkout -b <branch-name>
git add <file>
git commit -m "message"
git push -u origin <branch-name>
git checkout main
git merge <branch-name>
git push origin main
```

---

## ✅ Deliverables

- Feature branch created, updated, and merged.
- At least one file (e.g., `git-commands.txt`) created and pushed.
- Merged into `main` and pushed to GitHub.
- Feature branch deleted locally and remotely (optional).

---

If you want to simulate collaboration with multiple people, repeat these steps from different local folders or machines with separate Git configurations.
