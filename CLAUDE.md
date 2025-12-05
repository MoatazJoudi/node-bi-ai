# CLAUDE.md - AI Assistant Guide for node-bi-ai

## Project Overview

**Repository:** MoatazJoudi/node-bi-ai
**Type:** Static Landing Page (Single-Page Website)
**Tech Stack:** HTML, CSS (inline)
**Deployment:** Static hosting (GitHub Pages compatible)

This repository contains a landing page project that has been iteratively updated via AI assistance. The project is minimal by design, consisting of a single HTML file with embedded CSS styling.

## Current Repository Structure

```
node-bi-ai/
├── .git/              # Git version control
└── index.html         # Main landing page (currently contains only CSS)
```

### Critical Issue

⚠️ **IMPORTANT:** As of the last update, `index.html` contains only CSS code wrapped in markdown code fences (```css...```), without proper HTML structure. This needs to be corrected before deployment.

## File Organization

### index.html
**Location:** `/home/user/node-bi-ai/index.html`
**Current Size:** 117 lines
**Current Status:** ⚠️ Incomplete - contains only CSS without HTML structure

**Expected Structure:**
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Page Title</title>
    <style>
        /* CSS styles here */
    </style>
</head>
<body>
    <!-- HTML content here -->
</body>
</html>
```

## Development Workflows

### Git Branch Strategy

- **Development Branch:** `claude/claude-md-mit67ycsgjsrzgme-014fD2KxpJy3jWjhBiRWVcFj`
- **Main Branch:** (to be determined based on remote configuration)

### Standard Git Operations

**CRITICAL GIT REQUIREMENTS:**
1. Always develop on the designated Claude branch
2. Branch names MUST start with `claude/` and end with the session ID
3. Use `git push -u origin <branch-name>` for pushing
4. If push fails due to network errors, retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s)
5. Never push to main/master without explicit permission
6. Never use `--force` flags without explicit user approval

### Commit Message Convention

Based on git history, commits follow this pattern:
- `Updated landing page via AI` - General updates to the landing page

**Recommended Convention Going Forward:**
- Use descriptive, specific commit messages
- Format: `<type>: <description>`
- Types: `feat`, `fix`, `style`, `refactor`, `docs`, `chore`
- Examples:
  - `feat: add hero section with CTA buttons`
  - `style: update color scheme to blue gradient`
  - `fix: correct responsive layout for mobile devices`
  - `docs: update CLAUDE.md with project structure`

## Code Conventions & Style Guidelines

### HTML Conventions
1. **Always include proper DOCTYPE and HTML structure**
2. Use semantic HTML5 elements (`<header>`, `<main>`, `<section>`, `<footer>`)
3. Include meta tags for charset and viewport
4. Keep structure accessible (proper heading hierarchy, alt text, ARIA labels where needed)
5. Use meaningful class names that describe purpose, not appearance

### CSS Conventions

Current CSS follows these patterns (maintain consistency):

**Color Palette:**
- Primary Blue: `#3498db`
- Purple: `#8e44ad`
- Dark Blue: `#2c3e50`
- Orange (CTA): `#e67e22`
- Orange Hover: `#d35400`
- Light Gray: `#ecf0f1`
- Dark Gray: `#34495e`
- Text Gray: `#7f8c8d`

**Layout Patterns:**
- Section padding: `40px 20px` (standard)
- Header padding: `60px 20px` (larger)
- Border radius: `5px` (buttons), `8px` (cards)
- Grid layout: `repeat(auto-fit, minmax(300px, 1fr))`

**Typography:**
- Font family: Arial, sans-serif
- Line height: 1.6
- Headings: #2c3e50
- Body text: #333

### Responsive Design
- Use flexible grid layouts (`auto-fit`, `minmax`)
- Mobile-first approach preferred
- Test layouts at common breakpoints (320px, 768px, 1024px, 1440px)

## AI Assistant Guidelines

### Before Making Changes

1. **ALWAYS read the entire file first** before making modifications
2. Verify the file structure is valid HTML (if not, fix it)
3. Understand the existing design patterns and color scheme
4. Check git status to understand current state
5. Review recent commits to understand context

### When Updating Content

1. **Preserve the existing structure and style** unless explicitly asked to change it
2. Maintain consistent color palette and spacing
3. Keep inline CSS organized with clear section comments
4. Ensure all changes are semantic and accessible
5. Test that the HTML validates (no unclosed tags, proper nesting)

### When Adding Features

1. Follow the existing CSS patterns (gradients, shadows, transitions)
2. Use the established class naming conventions
3. Maintain the single-file architecture (no external CSS/JS unless requested)
4. Consider mobile responsiveness for all additions
5. Keep the design clean and professional

### Common Issues to Watch For

⚠️ **Critical Issues:**
- File containing only CSS without HTML structure
- Markdown code fences (```css) in HTML files
- Missing DOCTYPE declaration
- Unclosed HTML tags
- Non-semantic structure

✅ **Quality Checks:**
- [ ] Valid HTML5 structure
- [ ] Proper meta tags included
- [ ] Responsive design maintained
- [ ] Color scheme consistency
- [ ] Accessible markup (semantic elements, alt text)
- [ ] CSS organized with section comments

### Task Management

For multi-step changes:
1. Use TodoWrite to track progress
2. Mark tasks as in_progress before starting
3. Complete tasks one at a time
4. Update status immediately after completion

Example tasks for this project:
- "Fix index.html structure (add proper HTML wrapper)"
- "Update hero section content"
- "Add new feature section"
- "Test responsive layout"

## Deployment

### Static Hosting
This project is designed for static hosting platforms:
- GitHub Pages
- Netlify
- Vercel
- Any HTTP server

**Deployment Steps:**
1. Ensure `index.html` is valid and complete
2. Test locally (open in browser)
3. Commit changes with descriptive message
4. Push to designated branch
5. Configure hosting platform to serve from root directory

### Testing Checklist
- [ ] HTML validates (use W3C validator)
- [ ] All links work
- [ ] Responsive on mobile, tablet, desktop
- [ ] Colors are consistent
- [ ] Images load (if any)
- [ ] No console errors
- [ ] Cross-browser compatible

## Project Context & History

### Git History Insights
- Initial commit: Created index.html
- Pattern: Multiple "Updated landing page via AI" commits
- Indicates: Iterative AI-assisted development approach

### Project Name Analysis
**"node-bi-ai"** suggests potential future expansion:
- **node**: Node.js backend integration
- **bi**: Business Intelligence features
- **ai**: AI-powered analytics or insights

**Current State:** Static landing page (foundation)
**Potential Evolution:** Full-stack BI application with AI capabilities

## Quick Reference Commands

### Essential Git Commands
```bash
# Check status
git status

# Stage all changes
git add .

# Commit with message
git commit -m "type: description"

# Push to branch
git push -u origin claude/claude-md-mit67ycsgjsrzgme-014fD2KxpJy3jWjhBiRWVcFj

# View recent commits
git log --oneline -10

# View diff
git diff
```

### File Operations
```bash
# View entire file
cat index.html

# Count lines
wc -l index.html

# Validate HTML (if html5validator installed)
html5validator index.html
```

## Resources & Documentation

### HTML/CSS Resources
- [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web)
- [W3C HTML Validator](https://validator.w3.org/)
- [CSS-Tricks](https://css-tricks.com/)

### Accessibility
- [WCAG Guidelines](https://www.w3.org/WAI/WCAG21/quickref/)
- [WebAIM](https://webaim.org/)

## Contact & Support

For issues or questions about this repository, contact the repository owner: **MoatazJoudi**

---

**Last Updated:** 2025-12-05
**Document Version:** 1.0.0
**AI Assistant:** Claude (Anthropic)
