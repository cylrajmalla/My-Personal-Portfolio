🧑‍💼 Sahil Raj Malla | Portfolio & Blog
This is the source code for the professional portfolio of Sahil Raj Malla, Human Resource Manager at CodingMountain. Built with Astro 4.x, Tailwind CSS, and optimized for Cloudflare Pages.

🚀 Quick Start
To get the development environment running locally:

Bash

# 1. Install dependencies
npm install

# 2. Start the dev server
npm run dev
The site will be live at http://localhost:4321.

🏗️ Project Structure
Plaintext

├── src/
│   ├── components/       # Reusable UI (Header, Footer, BlogCards)
│   ├── content/          # Markdown files for your Blog (Accenture, Fujitsu, etc.)
│   │   └── blog/         
│   ├── layouts/          # Base HTML templates (Inter & Playfair fonts)
│   └── pages/            # Site Routes (Home, About, Blog, Contact)
├── public/               # Static assets (Resume PDF, Favicons)
├── astro.config.mjs      # Astro & Cloudflare adapter configuration
└── wrangler.toml         # Cloudflare Pages deployment settings
✍️ Updating Your Blog
Your professional experiences (Accenture, Essilor, Fujitsu) are stored as Markdown files in src/content/blog/. To add a new post:

Create a new .md file in that folder.

Add the "Frontmatter" at the top:

Markdown

---
title: "HR Strategies at Fujitsu"
description: "How we scaled the engineering team by 40%."
pubDate: 2026-01-16
image: "/images/blog-fujitsu.jpg"
---
Your content goes here...
🎨 Visual Identity
Typography: Playfair Display (Headings), Inter (Body).

Colors: * Primary: #007BFF (Professional Blue)

Accent: #28A745 (Growth Green)

Interactivity: Uses Astro View Transitions for seamless page fades.

☁️ Deployment to Cloudflare
This project is pre-configured for Cloudflare Pages.

Connect Git: Push this code to a GitHub/GitLab repository.

Cloudflare Dashboard:

Select Workers & Pages -> Create Application -> Pages.

Connect your Git account and select the repo.

Build Settings:

Framework Preset: Astro

Build Command: npm run build

Output Directory: dist

Environment Variables: Ensure NODE_VERSION is set to 20 or higher.

🛠️ Contact Form Integration
The contact form is set up to work with Cloudflare Workers or Formspree. To receive emails:

Go to Formspree.

Create a form and copy your unique ID.

Update the action attribute in src/pages/contact.astro:

HTML

<form action="https://formspree.io/f/YOUR_ID_HERE" method="POST">
