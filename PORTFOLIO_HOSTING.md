# Personal portfolio hosting

Public address: https://portfolio.amaanity.com/
Repository: https://github.com/Amaan-tacc/portfolio
Publishing source: main branch, /docs folder, GitHub Pages.

Hostinger manages DNS for amaanity.com. The portfolio CNAME points to amaan-tacc.github.io (TTL 300). The studio site on amaanity.com is separate and remains on Hostinger.

Edit the static source files under docs/. Rebuild prerendered pages with `node tools/portfolio/build.mjs` and run `node tools/portfolio/check.mjs`, then commit and push the docs folder. Keep docs/CNAME with portfolio.amaanity.com. GitHub Pages deploys the changes automatically.

Do not restore /portfolio/ prefixes: this custom domain serves the site at its root. Canonicals and the sitemap must use https://portfolio.amaanity.com/.

## Direct contact form

The portfolio remains static on GitHub Pages. Contact submissions POST JSON to https://amaanity.com/api/portfolio-contact.php, hosted on the existing Hostinger account. The PHP source is versioned in server/portfolio-contact.php; upload it to /domains/amaanity.com/public_html/api/portfolio-contact.php when changing the endpoint. Do not upload this PHP source to the Pages docs folder.

The recipient is fixed to amaan@amaanity.com, with the visitor email as Reply-To. The endpoint validates payloads, limits submissions, and only allows the portfolio origin. No SMTP passwords or mail API keys are exposed to the browser. A successful response indicates the hosting mail server accepted the message; mailbox delivery is separate.

Resume source for this update: user-supplied Amaan Resume.pdf. The published file is docs/assets/resumes/Amaans-Resume.pdf.
