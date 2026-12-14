# Long Ngo — Vietnamese NLP Research

Independent English-language academic portfolio. Static HTML and CSS, no build required. Visual inspiration: academic editorial design, without institutional branding or affiliation.

## Deploy
1. In Settings → Pages, choose Deploy from a branch, main, /(root), then Save.
2. In Settings → Pages → Custom domain, set www.longngo.cv and save. Verify domain ownership in account Pages settings using the TXT record GitHub supplies.
3. In Ola.cv DNS, replace the existing www CNAME with xulytiengviet.github.io (not the repository URL). Add four A records for @: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153. Keep TTL Auto.
4. After DNS validation and certificate provisioning, enable Enforce HTTPS. Both apex and www should route to the canonical www host.

Official documentation: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site

## Local preview
Run python -m http.server 8000 in the repository root. Visit http://localhost:8000.

## Maintenance
Edit index.html for research content and styles.css for visual presentation. Confirm any credentials, affiliations, publication records, and benchmark results before adding them. Projects retain their own licenses.
