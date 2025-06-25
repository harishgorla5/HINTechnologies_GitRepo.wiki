# 📘 Day 04 - Git Collaboration: Branching, Merging & Conflict Handling

## ✅ Objective:
- Practice Git operations for collaboration.
- Work with branches (`feature-day4`).
- Push & pull from central repo.
- Handle conflicts and sync across branches.

---

## 🔨 Activities Performed:

### 🔹 Repository Location:
`D:\HINTechnologies\batch073`

### 🔹 Files Involved:
- `info.txt`
- `day04`
- Others: `.gitignore`, `datadog-log-patch.yaml`, `day01.yaml`, `day02`

---

## 🧾 Commands Executed:

```bash
# Navigated to the project
cd batch073/

# Git branch and status
git branch
git status

# Added new file
git add day04
git commit -m "features day04"
git push -u origin main

# Created new feature branch
git checkout -b feature-day4
vi info.txt
git add info.txt
git commit -m "feature-day4"
git push -u origin feature-day04  # (mistyped - failed)
git push -u origin feature-day4   # (corrected)

# Pulled updates from remote
git pull origin main

# Merged feature-day4 into main
git checkout main
git merge feature-day4

# Final sync and push
git add .
git commit -m "updated from main"
git push -u origin main
```

---

## 🧠 Learnings & Key Points:
- Mistyped branch name (`feature-day04` vs `feature-day4`) can cause push errors.
- Git warns when LF→CRLF changes occur.
- Push errors due to diverging histories are resolved with `git pull`.
- Merge completed without conflict due to fast-forward.

---

## 🔗 Remote Repository:
[GitHub - HINTechnologies_GitRepo](https://github.com/harishgorla5/HINTechnologies_GitRepo.git)