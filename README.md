# A&V Drywall and Stucco Services — Website

Marketing website for A&V Drywall and Stucco Services, serving Southwest Florida
(Naples, Fort Myers, Cape Coral, Bonita Springs).

## Pages
- `index.html` — Home (services, about, gallery, reviews, service area, FAQ)
- `services.html` — Services detail, finish levels, FAQ
- `quote.html` — Request a Free Quote (guided estimate form)
- `contact.html` — Contact info + message form

## Structure
```
/
├── index.html
├── services.html
├── quote.html
├── contact.html
├── images/          # all project photos
├── netlify.toml     # Netlify build/deploy config
├── .gitignore
└── README.md
```

## Tech
Plain static HTML + CSS (styles are inlined in each page). No build step required —
the site is ready to serve as-is.

## Deploy
Hosted via Netlify, connected to this GitHub repo. Every push to the `main`
branch auto-publishes. Domain managed through GoDaddy.

## Contact
- Phone: (239) 307-8044
- Email: avstucco@yahoo.com

## To update
Edit the HTML files or swap photos in `/images`, commit, and push. Netlify
redeploys automatically.
