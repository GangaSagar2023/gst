# How to Push This Website to GitHub

## Option 1: If You Don't Have a GitHub Account Yet

### Step 1: Create a GitHub Account
1. Go to https://github.com
2. Click "Sign up"
3. Follow the registration process

### Step 2: Create a New Repository
1. Click the "+" icon in the top right corner
2. Select "New repository"
3. Name it: `gangasagar-website` (or any name you prefer)
4. Description: "GangaSagar TechniServ Official Website"
5. Choose "Public" (so it can be hosted on GitHub Pages)
6. Do NOT initialize with README (we already have one)
7. Click "Create repository"

### Step 3: Install Git on Your Computer
- **Windows**: Download from https://git-scm.com/download/win
- **Mac**: Run `git --version` in Terminal (it will prompt to install if needed)
- **Linux**: Run `sudo apt-get install git` (Ubuntu/Debian)

### Step 4: Configure Git (First Time Only)
Open terminal/command prompt and run:
```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

### Step 5: Push Your Website to GitHub

Navigate to the folder containing your website files, then run:

```bash
# Initialize Git repository
git init

# Add all files
git add .

# Commit files
git commit -m "Initial commit - GangaSagar TechniServ website"

# Add your GitHub repository as remote (replace YOUR-USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR-USERNAME/gangasagar-website.git

# Push to GitHub
git branch -M main
git push -u origin main
```

**Note**: When prompted, enter your GitHub username and password (or personal access token if you have 2FA enabled)

---

## Option 2: If You Already Have a GitHub Repository

If you already have the repository created, just run:

```bash
# Navigate to your website folder
cd path/to/your/website/folder

# Initialize Git (if not already done)
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit - GangaSagar TechniServ website"

# Add your repository (replace with your actual repository URL)
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git

# Push
git branch -M main
git push -u origin main
```

---

## Option 3: Using GitHub Desktop (Easiest for Beginners)

### Step 1: Download GitHub Desktop
- Go to https://desktop.github.com
- Download and install

### Step 2: Sign In
- Open GitHub Desktop
- Sign in with your GitHub account

### Step 3: Create Repository
- File → New Repository
- Name: `gangasagar-website`
- Local Path: Choose where to save
- Click "Create Repository"

### Step 4: Add Your Files
- Copy all your website files to the repository folder
- GitHub Desktop will automatically detect the new files

### Step 5: Commit and Push
- Write a commit message: "Initial website commit"
- Click "Commit to main"
- Click "Publish repository"
- Choose "Public" if you want to use GitHub Pages

---

## Bonus: Enable GitHub Pages (Free Website Hosting!)

After pushing to GitHub:

1. Go to your repository on GitHub
2. Click "Settings"
3. Scroll to "Pages" section (left sidebar)
4. Under "Source", select "main" branch
5. Click "Save"
6. Your website will be live at: `https://YOUR-USERNAME.github.io/gangasagar-website/`

**Important**: Rename your HTML file to `index.html` for GitHub Pages to work automatically!

---

## Updating Your Website Later

After making changes to your website:

```bash
# Add changed files
git add .

# Commit with a message
git commit -m "Updated portfolio/testimonials/etc"

# Push to GitHub
git push
```

---

## Need Help?

If you encounter any issues:
1. Check that Git is installed: `git --version`
2. Make sure you're in the correct folder: `pwd` (Mac/Linux) or `cd` (Windows)
3. Verify your remote URL: `git remote -v`

Common Issues:
- **Permission denied**: You may need to set up SSH keys or use a personal access token
- **Repository not found**: Check the repository URL is correct
- **Conflicts**: If working from multiple computers, always `git pull` before making changes

---

## Files Included in This Package

- `gangasagar-website.html` - Main website file
- `README.md` - Project documentation
- `.gitignore` - Files to exclude from Git
- `GITHUB_SETUP.md` - This file with setup instructions
