
# How to Deploy to GitHub Pages

Since `git` is not currently installed on your system, you'll need to follow these steps to get your site online.

## Step 1: Install Git
1.  Download Git for Windows: [https://git-scm.com/download/win](https://git-scm.com/download/win)
2.  Run the installer. **Important**: When asked about "Adjusting your PATH environment", make sure to select the option that says **"Git from the command line and also from 3rd-party software"** (this is usually the default).
3.  After installing, **restart your terminal** (or VS Code) for the changes to take effect.

## Step 2: Initialize Your Repository
Once Git is installed, run the following commands in your project folder (you can use the VS Code terminal):

```powershell
# Initialize git
git init

# Add all files
git add .

# Save your changes
git commit -m "Initial commit"
```

## Step 3: Create a Repository on GitHub
1.  Go to [GitHub.com](https://github.com) and sign in.
2.  Click the **+** icon in the top right and select **New repository**.
3.  Name it (e.g., `my-anika-project`).
4.  Make it **Public** (required for free GitHub Pages).
5.  Click **Create repository**.

## Step 4: Upload Your Code
Copy the commands shown on GitHub under "…or push an existing repository from the command line" and run them in your terminal. They will look like this:

```powershell
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git branch -M main
git push -u origin main
```

## Step 5: Activate GitHub Pages
1.  Go to your repository **Settings** tab.
2.  Click **Pages** in the left sidebar.
3.  Under **Build and deployment**, select **Source** -> **GitHub Actions**.
4.  **That's it!** GitHub will automatically see the special file I created (`.github/workflows/deploy.yml`) and start building your site.
5.  Click the **Actions** tab at the top of the page to watch the progress. When it's green, your site is live!
