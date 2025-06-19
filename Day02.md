## 📅 Day 2: Git Workflow – status ,Add, Commit, Log,Ignore and diff

# 🧠 Understanding Basic Git Workflow

Git is a **Version Control System** used to track changes in your codebase over time. Here's how the Git workflow generally looks:

1. **Workspace (Working Directory)**: Where you create/edit files.
2. **Staging Area (Index)**: Where you stage files you want to commit.
3. **Local Repository**: Where your commits are saved.
4. **Remote Repository**: (e.g., GitHub) Where your code is shared.

---

## 🔍 1. `git status`

**Purpose**:  
To see the current state of your working directory and staging area. It shows:
- Untracked files
- Modified files
- Files staged for commit

**Example**:
```bash
git status
```

**Output**:
```
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        newfile.txt
```

---

## 📥 2. `git add`

**Purpose**:  
Moves or **caches your file** from the working directory to the **staging area** (preparing it for commit).

**Examples**:
```bash
git add newfile.txt       # Add a single file
git add .                 # Add all files in current folder
```

**Output after `git status`**:
```
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   newfile.txt
```

---

## 🌿 3. `git branch -M main`

**Purpose**:  
Changes your default branch name from `master` to `main` (which is now a standard practice).

**Example**:
```bash
git branch -M main
```

---

## 💾 4. `git commit -m "message"`

**Purpose**:  
Saves/stores your changes in the local Git repository **with a message** describing what was changed.

**Example**:
```bash
git commit -m "Added homepage UI on 19June2025"
```

---

## 📜 5. `git log --oneline`

**Purpose**:  
Shows a **clean, one-line summary** of all previous commits — good for quick browsing.

**Example**:
```bash
git log --oneline
```

**Output**:
```
c6b8f29 (HEAD -> main) Added homepage UI on 19June2025
a24cdef Initial commit
```

---

## 🙈 6. `.gitignore` File

**Purpose**:  
Tells Git **which files or folders to ignore** (not track). Great for logs, temp files, environment files, etc.

**Example**:

Create a `.gitignore` file and add:
```
*.log
node_modules/
.env
```

Then run:
```bash
git status
```
Ignored files won’t appear anymore.

---

## 🚀 7. `git push`

**Purpose**:  
Sends your **local commits to the remote repository** (e.g., GitHub).

**Example**:
```bash
git push origin main
```

---

## 🔍 8. `git diff`

**Purpose**:  
Shows you **what changes** have been made to files **before staging or committing**.

**Example**:
```bash
git diff index.html
```

**Output**:
```diff
- <h1>Welcome</h1>
+ <h1>Welcome to my site</h1>
```

---

## 🧭 Summary Table

| Command                  | Purpose                                        | Example                           |
|--------------------------|------------------------------------------------|------------------------------------|
| `git status`             | Show file status                              | `git status`                       |
| `git add`                | Stage files                                    | `git add .`                        |
| `git commit -m`          | Save changes with message                      | `git commit -m "message"`          |
| `git branch -M main`     | Rename branch to `main`                        | `git branch -M main`               |
| `git log --oneline`      | View commit history in short form              | `git log --oneline`                |
| `.gitignore`             | Ignore unwanted files                          | Add file patterns in `.gitignore` |
| `git push origin main`   | Push to remote GitHub                          | `git push origin main`             |
| `git diff`               | Show unstaged changes                          | `git diff file.txt`                |

---