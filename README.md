# Umang Research — Jekyll Blog

A research blog on Quantum Computing, built with Jekyll and deployed via GitHub Pages.

---

## How to Deploy (Step by Step)

### Step 1 — Create a GitHub repository
1. Go to [github.com](https://github.com) and sign in
2. Click **New repository**
3. Name it exactly: `umang-research` (or any name you like)
4. Set it to **Public**
5. Click **Create repository**

### Step 2 — Upload the files
1. On the new repository page, click **uploading an existing file**
2. Drag and drop ALL the files and folders from this zip
3. Click **Commit changes**

### Step 3 — Enable GitHub Pages
1. Go to your repository → **Settings** → **Pages**
2. Under **Source**, select **Deploy from a branch**
3. Choose branch: `main`, folder: `/ (root)`
4. Click **Save**
5. Wait ~2 minutes — your site will be live at:
   `https://YOUR-GITHUB-USERNAME.github.io/umang-research/`

---

## How to Add a New Blog Post

1. Go to the `_posts/` folder in your GitHub repository
2. Click **Add file → Create new file**
3. Name the file exactly like this: `YYYY-MM-DD-your-post-title.md`
   Example: `2025-04-15-quantum-teleportation.md`
4. Paste this template at the top and fill it in:

```
---
layout: post
title: "Your Post Title Here"
date: 2025-04-15
category: "Algorithms"
abstract: "A one-paragraph summary of your post."
---

Your post content goes here. You can use **bold**, *italic*, 
`code`, and standard Markdown formatting.

## Section Heading

Write your paragraphs normally.
```

5. Scroll down and click **Commit new file**
6. GitHub will automatically rebuild your site in ~1 minute

---

## Categories You Can Use
Feel free to use any category. Suggestions:
- Fundamentals
- Algorithms
- Hardware
- Research Notes
- Paper Review
- Opinion

---

## Customising the Site

| What to change | Which file |
|---|---|
| Your name / description | `_config.yml` |
| About page text | `about.html` |
| Contact form | `contact.html` (needs free Formspree account) |
| Colours / fonts | `assets/css/style.css` |

---

## Contact Form Setup (Optional)
1. Go to [formspree.io](https://formspree.io) and create a free account
2. Create a new form — you will get an ID like `xpwzgkla`
3. Open `contact.html` and replace `YOUR_FORM_ID` with your ID
