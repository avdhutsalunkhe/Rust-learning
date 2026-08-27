# Basic Git Workflow

Here is the standard step-by-step process for updating, modifying, and pushing your code using Git.

## 1. Pull the latest changes
Before starting your work, it's a good practice to pull the latest changes from the remote repository to ensure your local copy is up to date.
```bash
git pull origin main
```

## 2. Check the status of your files
See which files have been modified, added, or deleted.
```bash
git status
```

## 3. Stage your changes
Add the files you want to include in your next commit. You can add specific files or all changed files.

Add all files:
```bash
git add .
```

Or add a specific file:
```bash
git add filename.ext
```

## 4. Commit your changes
Save your staged changes with a descriptive message explaining what you did.
```bash
git commit -m "Your descriptive commit message here"
```

## 5. Push to the remote repository
Upload your local commits to the remote repository on GitHub.
```bash
git push origin main
```

*(Note: Change `main` to the name of your branch if you are working on a different branch.)*
