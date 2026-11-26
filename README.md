# Cosmic Academic Portfolio

A responsive, single-page academic + personal portfolio built with plain HTML, CSS and JavaScript.

## Preview locally
1. Unzip this folder.
2. Open `index.html` in a browser.

## Before publishing
Search `index.html` for `CUSTOMIZE` and update:
- Name / display name if needed
- University and graduation year
- Research summary and project status
- Personal interests
- Email, LinkedIn and GitHub links
- CV section and CV PDF filename

Do not publish private phone numbers, home addresses, student IDs, unpublished research data, or documents you do not have permission to share.

## Publish with GitHub Pages
1. Create or sign in to a GitHub account.
2. Create a **public** repository named exactly `YOUR-USERNAME.github.io`.
3. Upload `index.html` (and `cv.pdf` if you have enabled the CV link) to the repository root.
4. In the repository, open **Settings → Pages**.
5. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. Wait for the deployment. Your site will appear at `https://YOUR-USERNAME.github.io`.

## Connect a custom domain
1. Buy a domain from a reputable registrar (for example, a `.com` domain).
2. In the GitHub repository, go to **Settings → Pages → Custom domain** and enter your domain, such as `www.example.com`.
3. At your domain registrar, add the DNS records GitHub Pages currently specifies for your chosen hostname. For a `www` hostname, this is typically a CNAME pointing to `YOUR-USERNAME.github.io`. For an apex/root domain, GitHub documents the required A/AAAA records.
4. Return to GitHub Pages and enable **Enforce HTTPS** once DNS verification is complete.

DNS settings can take time to propagate. Follow GitHub's current Pages documentation rather than copying old IP addresses from an outdated tutorial:
https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site

## Notes
- GitHub Pages hosting is free for public repositories.
- The custom domain itself is usually a paid annual registration.
- This site uses no external libraries, trackers or image-hosting dependencies.
