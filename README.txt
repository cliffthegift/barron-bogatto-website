BARRON P. BOGATTO WEBSITE — DEPLOYMENT NOTES

Files:
- index.html: website content and sections
- styles.css: responsive black-and-gold design
- script.js: mobile navigation and current year
- assets/gavel-justice.jpg: supplied gavel/scales image

PUBLIC CONTACT EMAIL
contact@barronbogatto.cfd

IMPORTANT CONTENT NOTES
- Bar number 02556700 was supplied for this draft and should be checked against the current State Bar of Texas record before publication.
- Attorney biography, firm affiliation, education, practice areas, recognition and representative experience are summarized from the public Jackson Walker biography: https://www.jw.com/people/barron-bogatto/
- This is an independently maintained website, not the official website of the State Bar of Texas or Jackson Walker LLP.
- Confirm authorization to use the attorney's name, biography, awards, firm affiliation and representative matter descriptions before publishing.
- The contact email is the custom address requested for this site; it is not represented as the attorney's official Jackson Walker email address.
- No testimonials or additional case victories have been invented.

GITHUB PAGES
1. Create a GitHub repository (for example: barron-bogatto-website).
2. Upload all files and the assets folder, preserving the folder structure.
3. In repository Settings > Pages, select Deploy from a branch, choose main and / (root), then Save.
4. In Pages > Custom domain, enter barronbogatto.cfd and save.
5. Enable Enforce HTTPS after GitHub finishes provisioning the certificate.
6. In Dynadot, configure only the website records requested by GitHub Pages. Keep the existing Zoho MX, SPF and DKIM records unchanged. Do not replace mail records with website records.

Suggested DNS for apex domain (confirm against GitHub's current Pages instructions):
A records for @: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
CNAME for www: <your-github-username>.github.io

The website is a static site. The contact link opens the visitor's email app; it does not store or process form submissions.
