---
description: How to deploy the portfolio website
---

# How to Deploy Your Portfolio

Since your site is built with static HTML, CSS, and JS, you can host it for free on several platforms. Here are the two easiest methods:

## Option 1: GitHub Pages (Recommended)
This is great if you already use GitHub.

1.  **Create a Repository:**
    - Go to [GitHub.com](https://github.com) and create a new repository (e.g., `my-portfolio`).
    - Make sure it is **Public**.

2.  **Upload Files:**
    - You can upload files via the web interface or use the command line.
    - **Web Interface:** Click "Add file" > "Upload files" and drag `index.html`, `style.css`, `script.js`, and `profile.png` into the box. Commit changes.
    - **Command Line:**
        ```bash
        git init
        git add .
        git commit -m "Initial commit"
        git branch -M main
        git remote add origin https://github.com/<YOUR_USERNAME>/<REPO_NAME>.git
        git push -u origin main
        ```

3.  **Enable GitHub Pages:**
    - Go to your repository **Settings**.
    - Click on **Pages** in the left sidebar.
    - Under **Source**, select `main` branch and `/ (root)` folder.
    - Click **Save**.

4.  **View Site:**
    - After a minute, your site will be live at `https://<YOUR_USERNAME>.github.io/<REPO_NAME>`.

## Option 2: Vercel or Netlify (Easiest Drag & Drop)
These platforms are very user-friendly and fast.

1.  **Go to Vercel or Netlify:**
    - [Vercel.com](https://vercel.com) or [Netlify.com](https://netlify.com).
    - Sign up (you can use your GitHub account).

2.  **Deploy:**
    - **Netlify:** Log in and look for "Sites" > "Add new site" > "Deploy manually". Drag and drop your project folder (`antigravity.test`) into the upload area.
    - **Vercel:** Install the Vercel CLI (`npm i -g vercel`) or import from your GitHub repository if you pushed it there.

3.  **Done!**
    - You will get a live URL immediately (e.g., `adid-portfolio.vercel.app`).
