# 📘 Day 04 – Git Collaboration with Branching & Merging

## 🎯 Objective:
- Practice feature branching workflow
- Track changes using `git status`, `git add`, `git commit`, `git push`
- Merge feature branch to main
- Handle push rejections and sync using `git pull`

---

## 🔨 Step-by-Step Execution

### ✅ Initial Setup and File Creation
```bash
cd batch073/
ls -lrt
```
You checked your working directory contents — confirming files like `LICENSE`, `README.md`, `index.html`, `day01.sh`, `day02`, `day03.txt`, and `day04`.

---

### 🔍 Checking Branches and Status
```bash
git branch
git status
```
You verified you were on the `main` branch and checked for changes in the working directory. Files were listed as modified and untracked.

---

### 📝 Staging and Committing New File
```bash
git add day04
git commit -m "features day04"
git push -u origin main
```
You added `day04` and committed it to the local repo. First push succeeded. Then you updated `day04` again:
```bash
git add day04
git commit -m "some data i have updated"
```

---

### 🔄 Git Log View
```bash
git log
```
You viewed commit history, confirming all prior commits from Day 01 to Day 04 were intact.

---

### ❌ Push Rejection & Conflict Handling
```bash
git push -u origin main
# Rejected due to updates in remote
git pull origin main
# Successfully pulled new remote content
```
You handled a push conflict by pulling changes first — this fetched `uks-person.txt` and resolved deltas.

---

### 🌿 Creating and Using Feature Branch
```bash
git checkout -b feature-day4
vi info.txt
git add info.txt
git commit -m "feature-day4"
git push -u origin feature-day04  # ❌ failed (wrong name)
git push -u origin feature-day4   # ✅ correct
```
You created a `feature-day4` branch, edited and committed `info.txt`, then correctly pushed to remote after fixing the typo in branch name.

---

### 🔀 Merging Feature Branch to Main
```bash
git checkout main
git merge feature-day4
```
Merged feature branch back to main using fast-forward (no conflicts).

---

### 💾 Final Changes, Commit & Push
```bash
git add .
git commit -m "updated from main"
git push -u origin main
```
Committed all changes including `.gitignore`, YAML files, and pushed them to the central repo.

---

## 🔎 Final Branch Push
```bash
git push -u origin feature-day4
```
Pushed `feature-day4` again to create a Pull Request option on GitHub.

---

## 🔗 Repository:
[HINTechnologies_GitRepo](https://github.com/harishgorla5/HINTechnologies_GitRepo.git)