# GitHub Repository Setup Guide

## Quick Setup Instructions

### 1. Create Your GitHub Repository

1. Go to [GitHub](https://github.com) and sign in
2. Click the **+** icon in the top right → **New repository**
3. Fill in repository details:
   - **Repository name:** `macaron-marathon` (or your preferred name)
   - **Description:** "Interactive HTML guide for professional macaron production - 180 macarons, 3 flavors, complete run-of-show"
   - **Visibility:** Public (recommended for establishing presence)
   - **Initialize:** Do NOT check "Add a README" (we already have one)
4. Click **Create repository**

### 2. Upload Your Files

#### Option A: Using GitHub Web Interface (Easiest)
1. On your new repository page, click **uploading an existing file**
2. Drag and drop these files:
   - `macaron-marathon.html`
   - `README.md`
   - `LICENSE`
   - `CONTRIBUTING.md`
   - `.gitignore`
3. Add commit message: "Initial commit - Macaron Marathon v1.0"
4. Click **Commit changes**

#### Option B: Using Git Command Line
```bash
# Navigate to your folder with the files
cd /path/to/your/folder

# Initialize git repository
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit - Macaron Marathon v1.0"

# Add your GitHub repository as remote (replace with your URL)
git remote add origin https://github.com/YOUR-USERNAME/macaron-marathon.git

# Push to GitHub
git branch -M main
git push -u origin main
```

### 3. Enable GitHub Pages (Optional - Host Live Version!)

1. Go to your repository **Settings**
2. Scroll to **Pages** section (left sidebar)
3. Under **Source**, select **main** branch
4. Click **Save**
5. Your site will be live at: `https://YOUR-USERNAME.github.io/macaron-marathon/macaron-marathon.html`

### 4. Add Topics/Tags

1. Click the ⚙️ gear icon next to "About" on your repository homepage
2. Add topics:
   - `macarons`
   - `baking`
   - `pastry`
   - `recipe`
   - `cooking`
   - `french-macarons`
   - `interactive`
   - `html`
   - `javascript`
   - `baker-tools`
3. Add the website URL (if you enabled GitHub Pages)
4. Click **Save changes**

### 5. Create a Nice Repository Banner (Optional)

Add a preview image:
1. Take a screenshot of your HTML page
2. Add it to your repository
3. Reference it in README.md: `![Preview](screenshot.png)`

### 6. Add Badges (Optional but Cool!)

Add to top of README.md:
```markdown
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)
```

## Repository Structure

Your final repository should look like:
```
macaron-marathon/
├── macaron-marathon.html    # The main interactive guide
├── README.md                 # Project documentation
├── LICENSE                   # MIT License
├── CONTRIBUTING.md           # Contribution guidelines
├── .gitignore               # Git ignore rules
└── GITHUB_SETUP.md          # This file (optional to include)
```

## Tips for Establishing GitHub Presence

### 1. Write a Great README
✅ Already done! Your README is comprehensive and professional.

### 2. Use Descriptive Commit Messages
Examples:
- "Initial commit - Macaron Marathon v1.0"
- "Add timer functionality for baking steps"
- "Fix: Pause button now works correctly"
- "Docs: Update shopping list with egg white aging note"

### 3. Keep It Active
- Respond to issues promptly
- Welcome contributions
- Update with improvements
- Add new flavor variations over time

### 4. Share Your Project
- Share on Twitter/X with #baking #macarons #GitHub
- Post in baking communities on Reddit (r/Baking, r/macarons)
- Share in GitHub communities
- Add to your portfolio

### 5. Add a Demo
If you enable GitHub Pages, add a big "**→ [Try the Live Demo!](your-url-here)**" button at the top of your README.

## Suggested README Addition

Add this near the top of your README:
```markdown
## 🚀 [View Live Demo](https://YOUR-USERNAME.github.io/macaron-marathon/macaron-marathon.html)

Try the interactive guide right in your browser!
```

## Star Your Own Repository!

Don't forget to give your own repo a star ⭐ - it helps with visibility!

---

**You're all set!** Your macaron marathon project is now ready to establish your GitHub presence. Good luck! 🎉
