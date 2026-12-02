# Evan Vastakis - Personal Website

A hand-coded, multi-page personal site in plain HTML and CSS with an early-2000s layout and a modern muted palette. No JavaScript, no frameworks, no build step.

## Structure

| Path | Purpose |
| --- | --- |
| `index.html`, `about.html`, `experience.html`, `projects.html`, `skills.html`, `contact.html` | Site pages |
| `404.html` | Custom not-found page (uses root-relative paths) |
| `css/style.css` | The only stylesheet |
| `favicon.svg` | Site icon |
| `robots.txt`, `.well-known/security.txt` | Crawler and security contact info |
| `_headers` | Real HTTP security headers for Netlify or Cloudflare Pages (ignored by GitHub Pages) |
| `.nojekyll` | Tells GitHub Pages to serve files as-is (needed for `.well-known`) |

Open `index.html` in a browser to preview locally.

## Before publishing

1. Replace the LinkedIn placeholder in `contact.html` (search for `REPLACE-WITH-YOUR-PROFILE`).
2. Update the "Last updated" text in the footers when you change content.
3. Bump the `Expires` date in `.well-known/security.txt` at least once a year.
4. If you add a resume PDF or photo, strip metadata first (for example with `exiftool -all= file`). Do not upload the original `.docx`.

## Deploying to GitHub Pages

1. Push this folder to a GitHub repository.
2. In **Settings > Pages**, publish from the main branch (root).
3. Enable **Enforce HTTPS** in the same settings page.
4. `404.html` uses root-relative links (`/css/style.css`). That works for a user site (`username.github.io`) or a custom domain. If you publish as a project site (`username.github.io/repo/`), change those paths in `404.html`.

## Security notes

Design choices that keep the attack surface small:

- **Static only.** No JavaScript, forms, cookies, database, or user input, so there is nothing to inject into and no session to hijack.
- **No third-party requests.** No CDNs, analytics, web fonts, or embeds. Fonts are system stacks.
- **Strict CSP on every page** via a meta tag: `default-src 'none'; style-src 'self'; img-src 'self' data:; base-uri 'none'; form-action 'none'`. There are no inline scripts or styles, so `unsafe-inline` is never needed.
- **`referrer: no-referrer`** so outbound links do not leak where visitors came from.
- **External links** use `rel="noopener noreferrer"`.
- **Privacy:** only email and LinkedIn are published. The email is HTML-entity encoded to deter simple scrapers (it is not secure against determined ones). The phone number and home city are intentionally left off.
- **No contact form**, to avoid spam, abuse, and a server-side component.

### Known limits on GitHub Pages

GitHub Pages cannot set custom HTTP headers, so:

- Meta-tag CSP does not support `frame-ancestors`, so the site can still be framed (clickjacking). Risk is low because the site has no actions to hijack.
- `X-Content-Type-Options`, `Permissions-Policy`, and COOP/CORP cannot be set.
- `security.txt` lists your email in plain text by design, so scrapers can read it there.

To fix these, put Cloudflare in front of the site or host on Netlify or Cloudflare Pages. The `_headers` file is already written for that. Pin down with `https://securityheaders.com` after any move.

Also protect the repository itself: enable 2FA on GitHub, require signed commits if you like, and turn on Dependabot or secret scanning if you ever add dependencies.
