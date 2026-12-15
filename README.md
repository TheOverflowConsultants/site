# theofconsultants.com
Static site for Overflow Consultant Group. No build step.

/index.html (one-pager) · /contact/index.html · /book/index.html · /styles.css · /images/hero.jpg

## Deploy (Cloudflare Pages)
1. Push this repo to GitHub.
2. Cloudflare dashboard > Workers & Pages > Create > Pages > Connect to Git.
3. Select the repo. Framework preset: None. Build command: (blank). Output directory: `/`.
4. Custom domains > add `theofconsultants.com`.

## Hero photo
Add a high-resolution photo (2400px wide or more) as `images/hero.jpg`. Free sources: unsplash.com or pexels.com. Without it, the hero shows a black and red design.
