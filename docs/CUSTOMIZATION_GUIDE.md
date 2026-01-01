# Portfolio Customization Guide

## 🎯 Quick Start

Your portfolio GitHub profile has been created! Before publishing, you'll need to customize a few placeholder values.

## 📝 Required Updates

### 1. Contact Information (README.md)

Replace the following placeholders in the main README.md:

```markdown
# Lines 5-7
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=for-the-badge&logo=linkedin)](https://linkedin.com/in/yourprofile)
[![Email](https://img.shields.io/badge/Email-Contact-red?style=for-the-badge&logo=gmail)](mailto:your.email@example.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-green?style=for-the-badge&logo=google-chrome)](https://yourportfolio.com)
```

Update to:
- `yourprofile` → your actual LinkedIn username
- `your.email@example.com` → your actual email address
- `yourportfolio.com` → your portfolio website URL (or remove this badge if you don't have one)

Also update lines 188-189 in the contact section with the same information.

### 2. Vietnamese Version (docs/README_VI.md)

Make the same contact information updates in:
- Lines 5-7 (badges)
- Lines 190-191 (contact section)

### 3. Project Links

If you have demo links ready for your projects, update:
- README.md, line 114: Add URL to your Enterprise MCP Server demo
- docs/README_VI.md: Same update for Vietnamese version

## 🎨 Optional Customizations

### Add GitHub Stats

You can add GitHub statistics widgets after the Development Roadmap section:

```markdown
## 📊 GitHub Statistics

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=tom-e666&show_icons=true&theme=tokyonight" alt="GitHub Stats" />
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=tom-e666&theme=tokyonight" alt="GitHub Streak" />
</div>
```

### Add Skills Badges

Add technology badges to visualize your tech stack:

```markdown
## 🔧 Technologies

![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
```

### Add Latest Blog Posts (if you have a blog)

```markdown
## 📝 Latest Blog Posts

<!-- BLOG-POST-LIST:START -->
<!-- BLOG-POST-LIST:END -->
```

Use [gautamkrishnar/blog-post-workflow](https://github.com/gautamkrishnar/blog-post-workflow) to automatically update this.

## 📂 File Structure

```
/
├── README.md                          # Main portfolio (English) - displayed on your profile
└── docs/
    ├── README_VI.md                   # Vietnamese version of portfolio
    ├── CAREER_PHILOSOPHY.md           # Detailed career philosophy (English)
    └── CAREER_PHILOSOPHY_VI.md        # Detailed career philosophy (Vietnamese)
```

## 🚀 Publishing

Once you've updated the placeholders:

1. The README.md will automatically appear on your GitHub profile at `github.com/tom-e666`
2. Share the docs/ files as needed for detailed career philosophy discussions
3. The profile views counter will start tracking visitors automatically

## 💡 Tips

- Keep the README updated as you complete roadmap milestones
- Change stage indicators (Current, In Progress, Future) as you progress
- Add new projects to the Featured Projects section
- Update the Strategic Skill Gaps table as you fill those gaps
- Consider adding a "Recent Updates" or "What I'm Working On" section

## 🎨 Theme Consistency

The profile uses:
- Emojis for visual interest (🚀, 🎯, 🏗️, etc.)
- Color-coded technology badges
- Structured sections with clear hierarchy
- Professional yet approachable tone
- Balance between technical depth and readability

## 🌐 Bilingual Strategy

- Main README is in English for maximum reach
- Vietnamese version in docs/ for native speakers
- Both versions maintain the same structure and content
- Link between versions for easy navigation

---

**Need help?** The career philosophy documents in the `docs/` folder provide extended context and can be shared with recruiters or used in interviews to demonstrate your strategic thinking.
