# Day 01 Task: Git Basics and Setup

## 🎯 Objective:
- Set up Git with your username and email.
- Create a folder for your project, initialize a Git repository, and push it to GitHub.

---

## 🔧 Steps:

### 1. Set up Git with your username and email:
Open your terminal (Command Prompt or Git Bash) and run:

```bash
git config --global user.name "Harish Gorla"
git config --global user.email "harishgorla5@gmail.com"
```

---

### 2. Create a folder for your project:
Create a new folder in the `C:` or `D:` drive:

- Example:
  - `C:\batch072` or  
  - `D:\batch072`

---

### 3. Create a Notepad file:
Inside the `batch072` folder, create a file named `info.txt` with the following content:

```
Name : Harish  
EMAIL ID : HARISH.GORLA5@GMAIL.COM
```

---

### 4. Initialize a Git repository:
Navigate to the `batch072` folder in terminal and run:

```bash
git init
```

---

### 5. Stage and commit the file:

```bash
git add info.txt
git commit -m "day01-commit"
```

---

### 6. Rename the default branch to `main`:

```bash
git branch -M main
```

---

### 7. Add your GitHub remote repository:
Make sure you’ve already created a repository named `batch072` on your GitHub account. Then run:

```bash
git remote add origin https://github.com/harishgorla5/batch072.git
```

---

### 8. Push the changes to GitHub:

```bash
git push -u origin main
```

---

## 📌 Summary of Commands:

```bash
git config --global user.name "Harish Gorla"
git config --global user.email "harishgorla5@gmail.com"
git init
git add info.txt
git commit -m "day01-commit"
git branch -M main
git remote add origin https://github.com/harishgorla5/batch072.git
git push -u origin main
```

---

## ⚠️ Important Notes:
- Replace the name and email with your own if you're doing the task for yourself.
- Ensure the GitHub repository `batch072` exists before adding the remote.
- If you encounter a push error (e.g., `fetch first`), run:
  
```bash
git pull --rebase origin main
```

Then push again:

```bash
git push -u origin main
```

---

## ✅ Deliverables:
- A Git repository created in the `batch072` folder.
- A commit named `"day01-commit"` with the `info.txt` file.
- Pushed to GitHub at: `https://github.com/harishgorla5/batch072.git`