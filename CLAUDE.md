# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is the Signal-Noise Group repository. Signal-Noise Group (brand shorthand: `s/n`) is a consulting organization focused on Applied AI & Intelligent Systems, Product Strategy & Delivery Transformation, and Modern Data, Analytics & Science Enablement.

**Domain:** https://signal-noise.ai

## Current State

This repository contains a static website for Signal-Noise Group consulting services.

**Tech Stack:**
- Pure HTML/CSS/JavaScript (no build tools required)
- Responsive design with mobile-first approach
- Smooth scroll animations and interactions

## Project Structure

```
/
├── index.html              # Main website structure
├── styles.css              # Styling (OpenAI/McKinsey hybrid design)
├── script.js               # Interactive features and animations
├── .htaccess               # Apache security headers (optional)
├── SECURITY.md             # Security documentation
├── signal-noise-group.md   # Original content source
└── CLAUDE.md               # This file
```

## Development

**Running locally:**
```bash
# Option 1: Python 3
python3 -m http.server 8000

# Option 2: Python 2
python -m SimpleHTTPServer 8000

# Option 3: PHP
php -S localhost:8000

# Option 4: Node.js (requires installation of http-server)
npx http-server -p 8000
```

Then open http://localhost:8000 in your browser.

**No build step required** - the site is pure HTML/CSS/JS and can be opened directly in a browser or served via any static file server.

## Design System

**Color Palette:**
- Navy (primary): `#0a1628` to `#2d5278` - Professional, trustworthy (McKinsey-inspired)
- Blue (accent): `#3b82f6` - Modern, tech-forward (OpenAI-inspired)
- Grays: Extensive range for typography and backgrounds
- Semantic colors defined as CSS variables in `:root`

**Typography:**
- Font stack: System fonts (SF Pro, Segoe UI, Roboto)
- Monospace for technical labels (brand shorthand `s/n`, service labels)
- Clean hierarchy with responsive sizing

**Layout Principles:**
- Generous whitespace (OpenAI influence)
- Structured sections with clear hierarchy (McKinsey influence)
- Card-based content organization
- Smooth hover effects and transitions

## Key Features

- **Sticky Navigation:** Fixed header with blur backdrop
- **Smooth Scrolling:** Anchor links with offset for fixed header
- **Responsive Mobile Menu:** Hamburger menu for mobile devices
- **Scroll Animations:** Fade-in effects for cards using Intersection Observer
- **Active Section Highlighting:** Nav links highlight based on scroll position

## Security

This site implements multiple security best practices:

- **Content Security Policy (CSP):** Strict policy to prevent XSS attacks
- **Secure External Links:** `rel="noopener noreferrer"` on all external links
- **Security Headers:** X-Content-Type-Options, X-Frame-Options, Referrer-Policy
- **No User Input:** Static site with no forms or data processing
- **No Dependencies:** Zero third-party libraries reduces attack surface

See `SECURITY.md` for complete security documentation and deployment recommendations.

## Deployment

This site can be deployed to any static hosting service:
- GitHub Pages
- Netlify
- Vercel
- Cloudflare Pages
- AWS S3 + CloudFront
- Any traditional web host

**Important:** When deploying to production, enable HTTPS and configure HSTS headers.
