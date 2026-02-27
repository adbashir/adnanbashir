# 🎯 Portfolio Customization Quick Reference

## ⚡ Replace These 5 Things Everywhere

```
FIND THIS                          REPLACE WITH
─────────────────────────────────────────────────────
your-github-username               YOUR ACTUAL GITHUB USERNAME
your-linkedin-url                  YOUR LINKEDIN PROFILE URL
your-google-scholar-url            YOUR GOOGLE SCHOLAR URL
adnaan.bashir@gmail.com            YOUR EMAIL (optional, keep as is)
YOUR-USERNAME                      YOUR GITHUB USERNAME
```

---

## 📋 File-by-File Customization

### 1️⃣ **_config.yml** (Main configuration)
```yaml
# Line 1-3: Update these
title: Adnan Bashir                    ← Keep or change
author: Adnan Bashir                   ← Keep or change
description: ML Researcher | ...       ← Keep or change

# Line 13-16: Update these
social-network-links:
  email: "adnaan.bashir@gmail.com"     ← Your email
  github: "your-github-username"       ← YOUR USERNAME
  linkedin: "your-linkedin-url"        ← YOUR LINKEDIN
  google-scholar: "your-google-scholar-url"  ← YOUR SCHOLAR
```

---

### 2️⃣ **index.md** (Homepage)
Already customized! No changes needed unless you want to:
- Add your photo: Replace `/assets/img/profile-placeholder.jpg`
- Change subtitle: Edit line 4
- Add social links: Update email/GitHub links

---

### 3️⃣ **aboutme.md** (About page)
Already customized! Optional updates:
- Line 6: Change title if desired
- Line 9-11: Contact info (already has yours)
- Line 53-54: Add your actual GitHub/LinkedIn/Scholar URLs
- Add photo: `![Profile](path/to/photo.jpg)`

---

### 4️⃣ **projects.md** (Project showcase)
Already customized! Update these placeholders:

**For DRUM project:**
- Line ~38: `[Read the Paper](https://dawak2023.org)` → Your paper link
- Line ~39: `[View on GitHub](https://github.com/your-username/DRUM)` → Your repo
- Line ~40: `[See Demo](https://your-demo-link.com)` → Your demo link

**For DSX project:**
- Line ~71: `[Preprint/Paper](https://your-paper-link.com)` → Your link
- Line ~72: `[GitHub Repository](https://github.com/your-username/DSX)` → Your repo

**Repeat for other projects (TSX, DRIFT, Bot-D, AV)**

---

### 5️⃣ **publications.md** (Publications)
Already customized! Replace paper links:

**For each publication:**
- `[Read Full Paper](...)` → Link to actual paper
- `[Download PDF](...)` → Link to PDF
- `[Dataset](...)` → Link to dataset
- `[Code Repository](...)` → Link to code

---

### 6️⃣ **jekyll-deploy.yml** (GitHub Actions)
Already configured! No changes needed unless:
- Change branch name (main/master)
- Add custom deployment steps

---

## 🔗 Links You'll Need to Add

| Section | Link Type | Where to Get |
|---------|-----------|-------------|
| GitHub username | Your username | github.com/YOUR-USERNAME |
| LinkedIn | Profile URL | linkedin.com/in/YOUR-PROFILE |
| Google Scholar | Profile URL | scholar.google.com (create account) |
| Paper links | DOI or PDF | Your university repository or arxiv |
| Dataset links | DOI or Zenodo | NSF Repository, Zenodo, Figshare |
| Code repos | GitHub URLs | Your GitHub repositories |

---

## 📸 Adding Your Photo

1. Save your photo: `profile.jpg` (400x400px, square)
2. Create folder: `assets/img/`
3. Upload photo to `assets/img/profile.jpg`
4. Add to any markdown:
```markdown
![Profile Photo](/assets/img/profile.jpg)
```

---

## ✅ Pre-Launch Checklist

**Homepage (index.md)**
- [ ] Title looks good
- [ ] Quick stats are visible
- [ ] Featured work sections display correctly
- [ ] Contact email is clickable

**About Page (aboutme.md)**
- [ ] Education section is complete
- [ ] Work experience is accurate
- [ ] Contact info has your email/phone
- [ ] GitHub/LinkedIn links work

**Projects Page (projects.md)**
- [ ] All 4-5 projects are visible
- [ ] Project descriptions are clear
- [ ] Paper/GitHub/Demo links point to real resources
- [ ] Impact metrics are accurate

**Publications Page (publications.md)**
- [ ] All 6 papers are listed
- [ ] Paper links work (or marked as coming soon)
- [ ] Citation formats are consistent
- [ ] Dataset links work

**GitHub Actions (Auto-Deploy)**
- [ ] Workflow file is in `.github/workflows/jekyll-deploy.yml`
- [ ] Go to repo Settings → Pages → Verify source is `main` branch
- [ ] Push commits to trigger auto-deployment

---

## 🎨 Optional Visual Enhancements

### Add a Profile Banner
In `aboutme.md`, add at top:
```markdown
![Banner](/assets/img/banner.jpg)
```

### Add Badges
In `index.md`, add:
```markdown
![PhD Candidate](https://img.shields.io/badge/PhD-2025-blue?style=flat-square)
![ML Specialist](https://img.shields.io/badge/ML-Expert-green?style=flat-square)
![Papers Published](https://img.shields.io/badge/Publications-6-orange?style=flat-square)
```

### Add GitHub Stats
In `index.md`, add:
```markdown
[![GitHub Stats](https://github-readme-stats.vercel.app/api?username=YOUR-USERNAME)](https://github.com/YOUR-USERNAME)
```

---

## 🚀 Deployment Checklist

- [ ] Fork Beautiful Jekyll template
- [ ] Name repo: `YOUR-USERNAME.github.io`
- [ ] Upload all 6 files (index.md, aboutme.md, projects.md, publications.md, _config.yml, jekyll-deploy.yml)
- [ ] Create `.github/workflows/` folder with jekyll-deploy.yml
- [ ] Push to main branch
- [ ] Check Settings → Pages → Verify deployment
- [ ] Visit `https://YOUR-USERNAME.github.io` after 2 minutes

---

## 🆘 Quick Troubleshooting

**Site not live?**
→ Check Actions tab for build errors

**Links broken?**
→ Did you replace `your-username` with YOUR actual username?

**Images not showing?**
→ Make sure `assets/img/` folder exists and image paths are correct

**Theme looks wrong?**
→ Delete `Gemfile.lock` and run `bundle install` locally

**GitHub Actions failing?**
→ Check `_config.yml` for YAML syntax errors (missing colons common culprit)

---

## 📝 File Locations in Your Repo

```
YOUR-USERNAME.github.io/
├── _config.yml                    ← Main config
├── index.md                       ← Homepage
├── aboutme.md                     ← About page
├── projects.md                    ← Projects page
├── publications.md                ← Publications page
├── .github/
│   └── workflows/
│       └── jekyll-deploy.yml      ← Auto-deploy
├── assets/
│   └── img/
│       └── profile.jpg            ← Your photo
└── Gemfile                        ← Ruby dependencies
```

---

## 🎯 Success Indicators

✅ You know it's working when:
1. Repo is named `YOUR-USERNAME.github.io`
2. Files are at repository root (not in folder)
3. GitHub Actions shows green ✅ checks
4. Site loads at `https://YOUR-USERNAME.github.io`
5. Navigation menu works (About, Projects, Publications)
6. All links point to real resources

---

**Save this file and refer back before launching!**

Last updated: Feb 2025
