# Ask San — Website

**Intuitive Insight. Heartfelt Guidance.**

A complete 5-page static website for Ask San coaching & consulting practice.

---

## Pages

| File | Page |
|------|------|
| `index.html` | Landing / Home |
| `about.html` | About San |
| `services.html` | Services & Pricing |
| `blog.html` | Blog |
| `blog-post.html` | Sample Blog Post (template) |
| `schedule.html` | Book a Session (Calendly embed) |

---

## Setup

### 1. Add Your Calendly Link

Open `schedule.html` and find this line:

```html
data-url="https://calendly.com/YOUR_CALENDLY_USERNAME?..."
```

Replace `YOUR_CALENDLY_USERNAME` with your actual Calendly username.

**Getting your Calendly username:**
1. Go to [calendly.com](https://calendly.com) and sign up (free plan works great)
2. Your link will be `https://calendly.com/your-name`
3. Paste it in as shown above

---

### 2. Add Your Photo (About Page)

Open `about.html` and find the portrait section. Replace:

```html
<div class="portrait-placeholder">...</div>
```

With:

```html
<img src="your-photo.jpg" alt="San" style="width:100%;height:100%;object-fit:cover;">
```

Upload your photo into the root folder of the project.

---

### 3. Add Blog Images (Optional)

In `blog.html`, each card has a placeholder `<div class="blog-card-img-placeholder">`.

Replace with:

```html
<img src="your-image.jpg" alt="Post title" style="width:100%;height:100%;object-fit:cover;">
```

---

### 4. Customize the Newsletter Form

In `blog.html`, find the newsletter `<form>` and replace the action URL:

```html
action="https://formspree.io/f/YOUR_FORM_ID"
```

Sign up at [formspree.io](https://formspree.io) (free) for a form endpoint.
Or swap in a Mailchimp embed, ConvertKit, or any other provider.

---

## Deploying to GitHub Pages

### Step 1: Create a GitHub Repository

1. Go to [github.com](https://github.com) → New Repository
2. Name it `asksanwebsite` (or anything you like)
3. Set it to **Public**
4. Click **Create Repository**

### Step 2: Upload Your Files

**Option A — GitHub Desktop (easiest):**
1. Download [GitHub Desktop](https://desktop.github.com)
2. Clone your new repo
3. Copy all files from this folder into the cloned repo folder
4. Commit and Push

**Option B — Git (command line):**
```bash
cd asksanwebsite
git init
git add .
git commit -m "Initial site"
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git branch -M main
git push -u origin main
```

### Step 3: Enable GitHub Pages

1. Go to your repo on GitHub
2. Click **Settings** → **Pages** (left sidebar)
3. Under **Source**, select `main` branch and `/ (root)`
4. Click **Save**

Your site will be live at:
```
https://YOUR_USERNAME.github.io/YOUR_REPO/
```

*(Allow 1–3 minutes for it to go live the first time)*

---

## Custom Domain (Optional)

If you own a domain (e.g., `asksancoaching.com`):

1. In GitHub Pages settings, enter your custom domain
2. In your domain registrar's DNS settings, add a CNAME record pointing to `YOUR_USERNAME.github.io`
3. GitHub will automatically provision an SSL certificate

---

## Colors & Branding

| Variable | Color | Use |
|----------|-------|-----|
| `--navy` | `#1B2A4A` | Primary, headers, CTA buttons |
| `--gold` | `#A0722A` | Accents, labels, decorative |
| `--cream` | `#F5EFE6` | Section backgrounds |
| `--warm-white` | `#FAF7F3` | Main background |

Fonts loaded from Google Fonts:
- **Cormorant Garamond** — headings, serif
- **Great Vibes** — script/cursive accents
- **Lato** — body text

---

## Questions?

📧 intuitivesan@outlook.com

---

*Built with love. A softer place to land. ♡*
