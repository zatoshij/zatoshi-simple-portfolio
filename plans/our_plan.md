# Portfolio Website Development & Deployment Plan

## Objective
Create and deploy a modern, dark-themed portfolio website for "Just Suphawit (Trader)" on GitHub Pages.

## Key Features & Specs
- **Theme:** Modern dark mode, JetBrains Mono font.
- **Hero Section:** "Just Suphawit (Trader)".
- **Projects:** 3 featured projects.
- **Contact:** Clear contact details section.

## Implementation Steps

### Phase 1: Local Development
1.  **Initialize Project:** Create `index.html`, `style.css`, and `script.js` in a new local directory.
2.  **HTML Structure:**
    - Basic boilerplate with meta tags.
    - Semantic structure (`<header>`, `<main>`, `<section>`, `<footer>`).
    - Hero section with name.
    - Projects section with placeholders for 3 projects.
    - Contact section with details.
3.  **Styling (CSS):**
    - Apply JetBrains Mono via Google Fonts.
    - Implement dark theme (background: #121212, text: #e0e0e0, accent: #BB86FC).
    - Responsive layout (CSS Grid/Flexbox).
4.  **Interactivity (Optional JS):** Smooth scrolling or simple toggle effects if needed.

### Phase 2: Deployment Preparation
1.  **Repository Setup:** Create a new GitHub repository named `portfolio`.
2.  **Initialize Git:**
    - `git init`
    - `git add .`
    - `git commit -m "feat: initial commit"`
    - `git branch -M main`
    - `git remote add origin <your-github-repo-url>`
    - `git push -u origin main`

### Phase 3: Activating GitHub Pages
1.  Navigate to the repository on GitHub.
2.  Go to **Settings** > **Pages**.
3.  Select **main** branch and **root** folder.
4.  Save and wait for the deployment URL.

## Verification
1.  Verify the site renders correctly on desktop and mobile.
2.  Confirm JetBrains Mono font loading.
3.  Ensure links and project placeholders are functional.
4.  Check that the URL provided by GitHub Pages is live.
