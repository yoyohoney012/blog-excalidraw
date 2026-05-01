# Excalidraw Monetization Blog Implementation Plan

> **For Hermes:** Use subagent-driven-development skill to implement this plan task-by-task.

**Goal:** Create a static blog focused on Excalidraw tutorials and monetization strategies, deploy to GitHub Pages, and start earning via affiliate marketing, digital products, and ads.

**Architecture:** Use Jekyll for blogging, hosted on GitHub Pages with a minimal theme. Content written in Markdown.

**Tech Stack:** GitHub, Jekyll (Ruby), GitHub Pages, optionally Google AdSense, Gumroad.

---

### Task 1: Initialize GitHub repository and local project

**Objective:** Set up a new GitHub repo for the blog and clone it locally.

**Files:**
- Create: `~/blog-excalidraw/README.md`
- Create: `~/blog-excalidraw/_config.yml` (Jekyll config)
- Create: `~/blog-excalidraw/index.md` (homepage)

**Step 1: Write failing test** (Not applicable)

**Step 2: Run test to verify failure** (Not applicable)

**Step 3: Write minimal implementation**
```bash
mkdir -p ~/blog-excalidraw
cd ~/blog-excalidraw
git init
echo "# Excalidraw Blog" > README.md
echo "title: Excalidraw Blog\nemail: your-email@example.com\ndescription: >- # This means to ignore newlines until \"baseurl\":\n  Learn how to make money with Excalidraw through tutorials, templates, and freelance services.\nbaseurl: \"\" # the subpath of your site, e.g. /blog\nurl: \"https://yourusername.github.io\" # the base hostname & protocol for your site\n# Build settings\nmarkdown: kramdown\ntheme: minima\nplugins:\n  - jekyll-feed\n" > _config.yml
echo "---\nlayout: home\n---\n\n# Welcome to Excalidraw Blog\n\nLearn how to monetize your Excalidraw skills.\n" > index.md
git add .
git commit -m "Initialize Jekyll blog structure"
```

**Step 4: Run test to verify pass**
```bash
# Check that files exist and git status is clean
ls -la
git status
```
Expected: README.md, _config.yml, index.md present; working tree clean after commit.

**Step 5: Commit**
Already committed in step 3.

---

### Task 2: Install Jekyll and dependencies

**Objective:** Install Jekyll and Bundler to run the blog locally for testing.

**Files:**
- Create: `~/blog-excalidraw/Gemfile`
- Create: `~/blog-excalidraw/Gemfile.lock` (after bundle install)

**Step 1: Write failing test**
```bash
# Test if jekyll command is available
command -v jekyll
```
Expected: non-zero exit (not installed).

**Step 2: Run test to verify failure**
Run: `command -v jekyll`
Expected: FAIL — " Jekyll not found"

**Step 3: Write minimal implementation**
```bash
echo "source 'https://rubygems.org'\ngem 'jekyll', '~> 4.3'\ngem 'jekyll-feed', '~> 0.15'" > Gemfile
bundle install
```

**Step 4: Run test to verify pass**
Run: `command -v jekyll`
Expected: PASS — path to jekyll executable.

**Step 5: Commit**
```bash
git add Gemfile Gemfile.lock
git commit -m "Add Jekyll dependencies"
```

---

### Task 3: Create first blog post: Introduction to Excalidraw

**Objective:** Publish an introductory post explaining what Excalidraw is and why it's trending.

**Files:**
- Create: `~/blog-excalidraw/_posts/2026-05-01-what-is-excalidraw.md`

**Step 1: Write failing test**
```bash
# Test that the post file does not exist
[ ! -f ~/blog-excalidraw/_posts/2026-05-01-what-is-excalidraw.md ]
```
Expected: PASS (file does not exist) – we want to create it.

**Step 2: Run test to verify failure** (Not needed; we proceed to create)

**Step 3: Write minimal implementation**
```bash
mkdir -p ~/blog-excalidraw/_posts
cat > ~/blog-excalidraw/_posts/2026-05-01-what-is-excalidraw.md <<'EOF'
---
layout: post
title:  "What is Excalidraw and Why It's Trending in 2026"
date:   2026-05-01 10:00:00 +0000
categories: excalidraw introduction
---
Excalidraw is a virtual whiteboard for sketching hand-drawn like diagrams. It's gaining popularity due to its simplicity, real-time collaboration, and open-source nature.

In this post we explore:
- Key features of Excalidraw
- Recent growth trends (data from Exploding Topics)
- How you can leverage this trend to make money online

Stay tuned for upcoming tutorials on monetizing Excalidraw skills.
EOF
```

**Step 4: Run test to verify pass**
```bash
# Test that the post file exists and contains expected front matter
[ -f ~/blog-excalidraw/_posts/2026-05-01-what-is-excalidraw.md ] && grep -q "What is Excalidraw" ~/blog-excalidraw/_posts/2026-05-01-what-is-excalidraw.md
```
Expected: PASS (file exists and contains title).

**Step 5: Commit**
```bash
git add _posts/2026-05-01-what-is-excalidraw.md
git commit -m "Add introductory post about Excalidraw"
```

---

### Task 4: Serve site locally to verify build

**Objective:** Run Jekyll locally to ensure the site builds without errors.

**Files:**
- Modify: N/A (just run command)

**Step 1: Write failing test**
```bash
# Test that the site does not build successfully (should fail if dependencies missing)
bundle exec jekyll build 2>&1 | grep -q "Execution failed"
```
Expected: Might fail if we haven't run bundle install yet; but we have. We'll instead test that build succeeds.

Better: We'll just run the build and check exit code.

**Step 2: Run test to verify failure** (Skip)

**Step 3: Write minimal implementation**
```bash
bundle exec jekyll build
```

**Step 4: Run test to verify pass**
```bash
# Check that _site directory is generated
[ -d ~/blog-excalidraw/_site ] && echo "Build successful"
```
Expected: PASS — _site directory exists.

**Step 5: Commit**
```bash
# No new files to commit; optionally commit Gemfile.lock if updated
git add Gemfile.lock
git commit -m "Ensure site builds successfully"
```

---

### Task 5: Push to GitHub and enable GitHub Pages

**Objective:** Create a remote repository on GitHub and push the site, then enable GitHub Pages.

**Files:**
- Modify: N/A

**Step 1: Write failing test**
```bash
# Test that remote origin is not set
[ -z "$(git remote)" ]
```
Expected: PASS (no remote yet).

**Step 2: Run test to verify failure** (Not needed)

**Step 3: Write minimal implementation**
```bash
# Replace USERNAME with your GitHub username
git remote add origin https://github.com/USERNAME/blog-excalidraw.git
git branch -M main
git push -u origin main
```

**Step 4: Run test to verify pass**
```bash
# Verify that the remote exists and contains our commits
git remote -v | grep origin
git log --oneline origin/main | head -5
```
Expected: PASS — remote URL shown and commits present.

**Step 5: Commit**
```bash
# No local changes; nothing to commit
```

*Note: After pushing, go to repository Settings → Pages and select the main branch as source.*

---

### Task 6: Create second post: Monetizing Excalidraw as a Freelancer

**Objective:** Publish a post about offering Excalidraw diagram services on freelance platforms.

**Files:**
- Create: `~/blog-excalidraw/_posts/2026-05-02-freelance-excalidraw-services.md`

**Step 1: Write failing test**
```bash
[ ! -f ~/blog-excalidraw/_posts/2026-05-02-freelance-excalidraw-services.md ]
```
Expected: PASS.

**Step 2: Run test to verify failure** (Skip)

**Step 3: Write minimal implementation**
```bash
cat > ~/blog-excalidraw/_posts/2026-05-02-freelance-excalidraw-services.md <<'EOF'
---
layout: post
title:  "Make Money with Excalidraw: Freelance Diagram Services"
date:   2026-05-02 10:00:00 +0000
categories: excalidraw freelance monetization
---
Many businesses need custom diagrams for documentation, presentations, and workflows. Excalidraw's ease of use makes it perfect for delivering quick, professional-looking sketches.

In this post:
- Platforms to find clients (Upwork, Fiverr, LinkedIn)
- How to price your services
- Sample deliverables (flowcharts, wireframes, mind maps)
- Building a portfolio with Excalidraw

Start monetizing your Excalidraw skills today!
EOF
```

**Step 4: Run test to verify pass**
```bash
[ -f ~/blog-excalidraw/_posts/2026-05-02-freelance-excalidraw-services.md ] && grep -q "Freelance Diagram Services" ~/blog-excalidraw/_posts/2026-05-02-freelance-excalidraw-services.md
```
Expected: PASS.

**Step 5: Commit**
```bash
git add _posts/2026-05-02-freelance-excalidraw-services.md
git commit -m "Add freelance monetization post"
```

---

### Task 7: Create third post: Selling Excalidraw Templates

**Objective:** Publish a post about creating and selling Excalidraw template bundles.

**Files:**
- Create: `~/blog-excalidraw/_posts/2026-05-03-selling-excalidraw-templates.md`

**Step 1: Write failing test**
```bash
[ ! -f ~/blog-excalidraw/_posts/2026-05-03-selling-excalidraw-templates.md ]
```
Expected: PASS.

**Step 2: Run test to verify failure** (Skip)

**Step 3: Write minimal implementation**
```bash
cat > ~/blog-excalidraw/_posts/2026-05-03-selling-excalidraw-templates.md <<'EOF'
---
layout: post
title:  "Create and Sell Excalidraw Templates for Passive Income"
date:   2026-05-03 10:00:00 +0000
categories: excalidraw templates passive-income
---
Excalidraw allows you to save drawings as JSON templates. You can bundle useful templates (e.g., meeting agendas, project timelines, UI wireframes) and sell them on platforms like Gumroad or Etsy.

Steps:
1. Design high-quality template packs
2. Export as .excalidraw files
3. Create a landing page showcasing the templates
4. Set up payments via Gumroad
5. Promote through your blog and social media

Turn your creativity into a steady income stream.
EOF
```

**Step 4: Run test to verify pass**
```bash
[ -f ~/blog-excalidraw/_posts/2026-05-03-selling-excalidraw-templates.md ] && grep -q "Sell Excalidraw Templates" ~/blog-excalidraw/_posts/2026-05-03-selling-excalidraw-templates.md
```
Expected: PASS.

**Step 5: Commit**
```bash
git add _posts/2026-05-03-selling-excalidraw-templates.md
git commit -m "Add template selling post"
```

---

### Task 8: Add affiliate links and ads (optional)

**Objective:** Update the layout to include affiliate links and ad placeholders for monetization.

**Files:**
- Modify: `~/blog-excalidraw/_includes/footer.html` (if using minima theme) or create custom includes.
- Create: `~/blog-excalidraw/_includes/affiliate-disclaimer.html`

**Step 1: Write failing test**
```bash
# Test that the affiliate disclaimer include does not exist
[ ! -f ~/blog-excalidraw/_includes/affiliate-disclaimer.html ]
```
Expected: PASS.

**Step 2: Run test to verify failure** (Skip)

**Step 3: Write minimal implementation**
```bash
mkdir -p ~/blog-excalidraw/_includes
cat > ~/blog-excalidraw/_includes/affiliate-disclaimer.html <<'EOF'
<!-- Affiliate Disclaimer -->
<p><small>Some links on this site are affiliate links. We may earn a commission at no extra cost to you.</small></p>
EOF
```

**Step 4: Run test to verify pass**
```bash
[ -f ~/blog-excalidraw/_includes/affiliate-disclaimer.html ] && grep -q "Affiliate Disclaimer" ~/blog-excalidraw/_includes/affiliate-disclaimer.html
```
Expected: PASS.

**Step 5: Commit**
```bash
git add _includes/affiliate-disclaimer.html
git commit -m "Add affiliate disclaimer include"
```

*(Optional: Modify default layouts to include this disclaimer.)*

---

### Task 9: Deploy latest changes to GitHub Pages

**Objective:** Push all local commits to GitHub to trigger a site rebuild.

**Files:**
- Modify: N/A

**Step 1: Write failing test**
```bash
# Test that there are unpushed commits
git log origin/main..main --oneline | grep -q .
```
Expected: Might fail if no unpushed commits; we will push regardless.

**Step 2: Run test to verify failure** (Skip)

**Step 3: Write minimal implementation**
```bash
git push origin main
```

**Step 4: Run test to verify pass**
```bash
# Verify that the push succeeded by checking the remote log
git log origin/main --oneline | head -5
```
Expected: PASS — latest commits visible on remote.

**Step 5: Commit**
```bash
# No local changes after push
```

---

## Verification Checklist

- [ ] Blog builds locally with `bundle exec jekyll build`
- [ ] Site deployed to GitHub Pages (https://USERNAME.github.io/blog-excalidraw/)
- [ ] At least three blog posts published
- [ ] Affiliate disclaimer in place
- [ ] Repository initialized with regular commits

## Next Steps After Plan Completion

- Track traffic with Google Analytics (optional)
- Explore adding Google AdSense or other ad networks
- Create a Gumroad store for template bundles
- Engage with Excalidraw community on Reddit/Twitter to promote blog

**Plan complete and saved. Ready to execute using subagent-driven-development — I'll dispatch a fresh subagent per task with two-stage review (spec compliance then code quality). Shall I proceed?**