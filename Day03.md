# Day 03 Task: Branching, Merging, and Pushing to Central Repository

## 🎯 Objective:
- Work with branches in Git
- Merge branches back into `main`
- Push changes to central GitHub repository

---

## 🧠 Concepts:
- Git branches help in developing features independently.
- The `main` branch is typically the production-ready code.
- Merging brings changes from one branch into another.
- Conflicts occur if the same lines of a file are changed in both branches.

---

## 🔧 Steps:

### ✅ 1. Navigate to your project folder:
```bash
cd D:\HINTechnologies\batch073
```

---

### ✅ 2. Check if remote is added:
```bash
git remote -v
```

If not added, use:
```bash
git remote add origin https://github.com/harishgorla5/HINTechnologies_GitRepo.git
```

---

### ✅ 3. Push the `main` branch:
```bash
git push -u origin main
```

---

### ✅ 4. Create and switch to a new branch:
```bash
git checkout -b feature-day3
```

Make your changes and save them.

---

### ✅ 5. Stage and commit the changes:
```bash
git add .
git commit -m "feature-day3: added updates"
```

---

### ✅ 6. Push the `feature-day3` branch:
```bash
git push -u origin feature-day3
```

---

### ✅ 7. Merge `feature-day3` into `main` locally:
```bash
git checkout main
git merge feature-day3
```

---

### ✅ 8. Push the updated `main` branch:
```bash
git push origin main
```

---

## 🧹 (Optional) Delete feature branch after merging:
```bash
git branch -d feature-day3
```

---

## 📌 Summary of Commands:

```bash
git checkout -b feature-day3
git add .
git commit -m "feature-day3: added updates"
git push -u origin feature-day3
git checkout main
git merge feature-day3
git push origin main
git branch -d feature-day3
```

---

## 🔗 Central Repository:
[https://github.com/harishgorla5/HINTechnologies_GitRepo.git](https://github.com/harishgorla5/HINTechnologies_GitRepo.git)