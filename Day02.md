## 📅 Day 2: Git Workflow – Add, Commit, Log, and Ignore

### 📘 Topics Covered:
- Working Directory, Staging Area, Repository
- Tracking changes with `add` and `commit`
- View project history
- Exclude files using `.gitignore`

### 🔧 Commands:
```bash
git add .
git commit -m "Initial commit"
git log --oneline --graph
echo node_modules/ > .gitignore
```

### ✅ Real-World Use Case:
In a Node.js project, you prevent `node_modules` from being pushed using `.gitignore`.