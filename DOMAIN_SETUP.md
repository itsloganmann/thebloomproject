# Domain Setup Guide for thebloomproject.net

## Cloudflare DNS Configuration

To connect your Cloudflare domain to your website, follow these steps based on your hosting choice:

---

## Option 1: GitHub Pages (Recommended - Free)

### Step 1: Push to GitHub
1. Create a new repository on GitHub (e.g., `thebloomproject` or `thebloomproject.github.io`)
2. Push this project to the repository

### Step 2: Enable GitHub Pages
1. Go to your repository → **Settings** → **Pages**
2. Under "Source", select `main` branch
3. Click **Save**

### Step 3: Configure Cloudflare DNS
In your Cloudflare dashboard for `thebloomproject.net`:

| Type  | Name | Content                        | Proxy Status |
|-------|------|--------------------------------|--------------|
| CNAME | @    | `<username>.github.io`         | Proxied (orange) |
| CNAME | www  | `<username>.github.io`         | Proxied (orange) |

Replace `<username>` with your GitHub username.

### Step 4: Add Custom Domain in GitHub
1. Go to repository **Settings** → **Pages**
2. Under "Custom domain", enter: `thebloomproject.net`
3. Check "Enforce HTTPS"

---

## Option 2: Cloudflare Pages (Also Free)

### Step 1: Connect Repository
1. Go to Cloudflare Dashboard → **Pages**
2. Click **Create a project** → **Connect to Git**
3. Select your repository

### Step 2: Configure Build
- **Build command**: (leave empty - static site)
- **Build output directory**: `/` or `.`

### Step 3: Add Custom Domain
1. After deployment, go to **Custom domains**
2. Add `thebloomproject.net`
3. Cloudflare will automatically configure DNS

---

## Option 3: Any Other Host (Netlify, Vercel, etc.)

### Cloudflare DNS Records
Add these records pointing to your host's IP/domain:

| Type  | Name | Content              | Proxy Status |
|-------|------|----------------------|--------------|
| CNAME | @    | `your-host-domain`   | Proxied |
| CNAME | www  | `your-host-domain`   | Proxied |

---

## SSL/HTTPS Configuration

Cloudflare provides free SSL. In your Cloudflare dashboard:

1. Go to **SSL/TLS** → **Overview**
2. Set encryption mode to **Full** or **Full (strict)**
3. Enable **Always Use HTTPS** under **Edge Certificates**

---

## Verification

After setup, your site should be live at:
- https://thebloomproject.net
- https://www.thebloomproject.net

DNS propagation can take up to 24 hours, but usually completes within minutes with Cloudflare.
