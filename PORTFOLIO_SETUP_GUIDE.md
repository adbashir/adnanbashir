# 🚀 GitHub Pages Portfolio Setup Guide
## Complete Copy-Paste Instructions for Your Adnan Bashir Research Profile

---

## ⚡ Quick Start (15 Minutes to Live)

### Step 1: Fork Beautiful Jekyll Template
Go to: https://github.com/daattali/beautiful-jekyll  
Click **Fork** → Name it: `YOUR-USERNAME.github.io` (replace YOUR-USERNAME with your actual GitHub username)

### Step 2: Create GitHub Pages Settings File
In your forked repo, create a new file at the root:

**File name:** `_config.yml`

**Copy-paste this content:**

```yaml
# Site configuration
title: Adnan Bashir
author: Adnan Bashir
description: ML Researcher | Unsupervised Learning, LLMs, Streaming Data Systems

# Navigation menu
navbar-links:
  About: "aboutme"
  Projects: "projects"
  Publications: "publications"
  Blog: "blog"

# Social links
social-network-links:
  email: "adnaan.bashir@gmail.com"
  github: "your-github-username"
  linkedin: "your-linkedin-url"
  google-scholar: "your-google-scholar-url"

# Site appearance
footer-text: "ML Researcher & Data Systems Architect"
share-buttons-conf:
  twitter: true
  facebook: false
  linkedin: true
  pinterest: false
  email: true

# Analytics (optional)
google_analytics: "YOUR-ANALYTICS-ID"

# Jekyll settings
markdown: kramdown
kramdown:
  input: GFM
  syntax_highlighter: rouge

# Permalink structure
permalink: /:year/:month/:day/:title/

# Plugins
plugins:
  - jekyll-paginate
  - jekyll-sitemap

# Build settings
future: false
lsi: false
safe: true
incremental: false
highlighter: rouge
gist:
  noscript: false

# Exclude from build
exclude:
  - CHANGELOG.md
  - CNAME
  - Gemfile
  - Gemfile.lock
  - README.md
  - node_modules
  - vendor
```

### Step 3: Add About Me Page
Create file: `aboutme.md`  
**Copy the complete content from the `aboutme.md` file provided earlier**

### Step 4: Add Projects Showcase
Create file: `projects.md`  
**Copy the complete content from the `projects.md` file provided earlier**

### Step 5: Add Publications Page
Create file: `publications.md`  
**Copy the complete content from the `publications.md` file provided earlier**

### Step 6: Create GitHub Actions Workflow Directory
Create folder structure:
```
.github/
└── workflows/
    └── jekyll-deploy.yml
```

**Copy-paste the workflow file from `jekyll-deploy.yml` provided earlier**

### Step 7: Update Gemfile (If Needed)
Create file: `Gemfile`

```ruby
source "https://rubygems.org"

gem "github-pages", group: :jekyll_plugins
gem "jekyll-paginate"
gem "jekyll-sitemap"
gem "jekyll-gist"
gem "jekyll-feed"
gem "jemoji"
gem "jekyll-include-cache"

group :jekyll_plugins do
  gem "jekyll-feed"
  gem "jekyll-sitemap"
  gem "jekyll-paginate"
end
```

### Step 8: Commit & Push
In your repo, run:
```bash
git add .
git commit -m "Initial portfolio setup with about, projects, publications"
git push origin main
```

### Step 9: Enable GitHub Pages
- Go to Settings → Pages
- Source: Deploy from branch
- Branch: `main` → `/ (root)`
- Click Save

✅ **Your site is now live at:** `https://YOUR-USERNAME.github.io`

---

## 🎯 Customization Checklist

- [ ] Replace `your-github-username` with your actual GitHub username
- [ ] Replace `your-linkedin-url` with your LinkedIn profile
- [ ] Replace `your-google-scholar-url` with your Google Scholar profile
- [ ] Update email address (currently: adnaan.bashir@gmail.com)
- [ ] Update phone number in about page
- [ ] Add GitHub repository links for DRUM, DSX projects
- [ ] Add paper links (replace `https://your-paper-link.com` with real URLs)
- [ ] Add dataset links
- [ ] Update GitHub Actions workflow username if needed

---

## 🔗 Complete File Structure

Your portfolio directory should look like:

```
your-username.github.io/
├── _config.yml                  ← Main configuration
├── aboutme.md                   ← About/profile page
├── projects.md                  ← Project showcase
├── publications.md              ← Publications page
├── index.md                     ← Homepage (from Beautiful Jekyll)
├── Gemfile                      ← Ruby dependencies
├── _posts/                      ← Blog posts (optional)
│   └── 2025-02-01-first-post.md
├── assets/
│   └── img/                     ← Your profile photo, logos
│       ├── profile.jpg
│       └── university-logo.png
├── .github/
│   └── workflows/
│       └── jekyll-deploy.yml    ← Auto-deploy workflow
└── README.md
```

---

## 📸 Adding Your Profile Photo

1. Create folder: `assets/img/`
2. Add your photo: `assets/img/profile.jpg` (high quality, square 300x300px recommended)
3. Update `_config.yml`:
```yaml
avatar: "/assets/img/profile.jpg"
```

---

## 🚀 Deploy Workflow (Automated)

Your GitHub Actions workflow handles deployment automatically:

1. **Push to main/master** → Triggers build
2. **Jekyll compiles** → Validates all markdown
3. **Site deploys** → Available within 2 minutes
4. **Live immediately** → No manual steps needed

**Check deployment status:**
- Go to repo → Actions tab
- See green ✅ for successful builds
- See red ❌ for issues (check logs)

---

## 🎨 Visual Enhancements (Optional)

### Add GitHub Stats Card
Add to top of `aboutme.md`:
```markdown
[![GitHub Stats](https://github-readme-stats.vercel.app/api?username=YOUR-USERNAME&show_icons=true&theme=radical)](https://github.com/YOUR-USERNAME)
```

### Add Repository Cards
Add to `projects.md`:
```markdown
<!-- DRUM Project -->
<div class="github-card" data-github="YOUR-USERNAME/DRUM"></div>
<script src="https://cdn.jsdelivr.net/npm/github-cards@latest/dist/github-cards.js"></script>
```

### Add Publication Badges
```markdown
![DAWAK 2023](https://img.shields.io/badge/DAWAK-2023-blue?style=flat-square)
![Peer Reviewed](https://img.shields.io/badge/Peer%20Reviewed-6-green?style=flat-square)
```

---

## 🐛 Troubleshooting

### Issue: Site not deploying
**Solution:**
1. Check Actions tab for error logs
2. Verify `_config.yml` syntax (common: missing colons)
3. Ensure branch is `main` not `master`
4. Re-enable GitHub Pages in Settings

### Issue: Links broken
**Solution:**
1. Replace `your-username` placeholder in all files
2. Ensure markdown file names match links
3. Use relative links: `[Link](aboutme.md)` not `[Link](/aboutme.md)`

### Issue: Images not showing
**Solution:**
1. Put images in `assets/img/` folder
2. Reference as: `![Alt text](/assets/img/filename.jpg)`
3. Use absolute URLs for external images

### Issue: Theme not applying
**Solution:**
1. Delete `Gemfile.lock` locally
2. Run `bundle install` and `bundle exec jekyll serve`
3. Check that Beautiful Jekyll theme is installed in `_config.yml`:
```yaml
theme: jekyll-theme-primer
remote_theme: daattali/beautiful-jekyll
```

---

## 📱 Testing Locally (Before Deploying)

Want to preview changes before pushing?

```bash
# Clone your repo
git clone https://github.com/YOUR-USERNAME/YOUR-USERNAME.github.io.git
cd YOUR-USERNAME.github.io

# Install dependencies
bundle install

# Run local server
bundle exec jekyll serve

# Visit: http://localhost:4000
```

---

## 🔒 SEO & Discoverability

Add to `_config.yml` for better search visibility:

```yaml
# SEO
keywords: "machine learning, unsupervised learning, LLM, streaming data, data science"
og_image: "/assets/img/profile.jpg"
twitter_username: "your-twitter"

# Sitemap (automatic with jekyll-sitemap plugin)
# Robots.txt (optional)
```

---

## 🌍 Custom Domain (Optional)

Want `your-domain.com` instead of `.github.io`?

1. Buy domain (GoDaddy, Namecheap, etc.)
2. Create `CNAME` file in repo root with one line:
```
your-domain.com
```
3. Update DNS records (instructions from your domain provider)
4. Wait 24 hours for propagation

---

## 💯 Final Checklist Before Launch

- [ ] Portfolio is live and accessible
- [ ] All navigation links work
- [ ] About page displays correctly
- [ ] Projects showcase shows all 4-5 flagship systems
- [ ] Publications page loads with all 6 papers
- [ ] Contact information is visible
- [ ] GitHub links work and point to real repos
- [ ] Profile photo appears
- [ ] Mobile responsive (test on phone)
- [ ] No broken links or images

---

## 🎉 You're Done!

Your research profile is now live and will auto-update whenever you push to GitHub.

**Next steps:**
1. Share your portfolio: `https://YOUR-USERNAME.github.io`
2. Add link to LinkedIn profile
3. Update GitHub profile bio to point to portfolio
4. Consider adding blog posts for recent research

---

## 📧 Support

Issues with setup?
- Check Beautiful Jekyll docs: https://beautifuljekyll.com
- Jekyll docs: https://jekyllrb.com/docs/
- GitHub Pages help: https://docs.github.com/en/pages

---

**Portfolio by:** You  
**Built with:** Beautiful Jekyll + GitHub Pages  
**Last updated:** Feb 2025
