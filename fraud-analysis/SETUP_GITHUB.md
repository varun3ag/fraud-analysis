# GitHub Setup Guide for Fraud Analysis Project

This guide will help you push your project to GitHub.

## Step 1: Create a GitHub Repository

1. Go to [github.com](https://github.com) and log in to your account
2. Click the **"+"** icon in the top right and select **"New repository"**
3. Fill in the repository details:
   - **Repository name**: `fraud-analysis` (or your preferred name)
   - **Description**: "ML-based fraud detection and classification using Decision Trees, Random Forest, and Naive Bayes"
   - **Visibility**: Choose "Public" or "Private" based on your preference
   - **Initialize repository**: Leave unchecked (we'll push existing code)
4. Click **"Create repository"**

## Step 2: Initialize Git Locally

Open your terminal in the project directory and run:

```bash
cd fraud-analysis

# Initialize git
git init

# Configure git (if not already configured)
git config user.name "Your Name"
git config user.email "your.email@example.com"

# Add all files
git add .

# Create initial commit
git commit -m "Initial commit: Fraud detection ML project with preprocessing and model training"

# Add remote repository (replace with your GitHub URL)
git remote add origin https://github.com/yourusername/fraud-analysis.git

# Rename branch to main if needed
git branch -M main

# Push to GitHub
git push -u origin main
```

## Step 3: Setup Git LFS (Optional but Recommended)

If you want to include model files (`.pkl`), use Git LFS:

```bash
# Install Git LFS (https://git-lfs.github.com/)
git lfs install

# Now commit model files normally - Git LFS will handle them
git add *.pkl
git commit -m "Add pre-trained models"
git push
```

## Step 4: Important Files Explained

### .gitignore
Prevents these files from being tracked:
- `*-checkpoint.ipynb` - Jupyter backup files
- `*.pyc` - Compiled Python files
- `*.pkl` - Model files (unless using Git LFS)
- `.DS_Store` - macOS system files
- `venv/` - Virtual environment folder

### .gitattributes
Configures how Git handles large files:
- Routes `.pkl` files through Git LFS
- Keeps repository size manageable

### requirements.txt
Lists all Python dependencies. Users can install them with:
```bash
pip install -r requirements.txt
```

### README.md
Your project's front page on GitHub. It should explain:
- What the project does
- How to install it
- How to use it
- Project structure

## Step 5: After Initial Push

Now you can:

1. **Add more notebooks**: Place them in `notebooks/` folder
2. **Share with collaborators**: Add them as collaborators on GitHub
3. **Create releases**: Tag important versions for distribution
4. **Enable discussions**: Allow issues and discussions for feedback

## Step 6: Making Updates

```bash
# Make changes to your files

# Stage changes
git add .

# Commit with a descriptive message
git commit -m "Fixed preprocessing bug in notebook"

# Push to GitHub
git push
```

## Common Commands

```bash
# Check status
git status

# View commit history
git log

# Create a new branch for features
git checkout -b feature/new-feature

# Merge back to main
git checkout main
git merge feature/new-feature
```

## Troubleshooting

**Problem**: "fatal: 'origin' does not appear to be a 'git' repository"
- **Solution**: Make sure you ran `git remote add origin <URL>`

**Problem**: "Permission denied (publickey)"
- **Solution**: Set up SSH keys or use HTTPS with a personal access token

**Problem**: Large files being rejected
- **Solution**: Use Git LFS for model files, or keep them locally and document in README

## Privacy Considerations

⚠️ **Important**: Before pushing to GitHub, ensure:
- No sensitive data in CSV files (especially `y_train.csv`, `y_test.csv`)
- No API keys or passwords anywhere
- No personally identifiable information (PII)

If you have sensitive data:
1. Create `.gitignore` entries for those files
2. Document sample data format in README instead
3. Use private repositories

## Resources

- [GitHub Docs](https://docs.github.com)
- [Git Tutorial](https://git-scm.com/doc)
- [Git LFS Guide](https://github.com/git-lfs/git-lfs/wiki/Tutorial)

Good luck! 🚀
