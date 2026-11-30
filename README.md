# Pantane Hub — Contact Page

[![Portfolio](https://img.shields.io/badge/Portfolio-pantane.is--a.dev-667eea?style=flat-square)](https://www.pantane.is-a.dev/)
[![EmailJS](https://img.shields.io/badge/Powered%20By-EmailJS-764ba2?style=flat-square)](https://www.emailjs.com/)

A lightweight, single-file contact page for **Pantane Hub** built with semantic HTML, internal CSS, and vanilla JavaScript. Designed for zero-build static hosting on Vercel or GitHub Pages.

## Features
- **Zero-Build Single File:** All layout, responsive breakpoints, and animations are self-contained inside `index.html`.
- **Direct Email Delivery:** Integrated with EmailJS (`@emailjs/browser`) for client-side message dispatch with loading, success, and error banners.
- **Spam & Rate-Limit Protection:** Includes an autofill-safe hidden honeypot field and a 60-second `localStorage` cooldown to prevent automated form spam without external CAPTCHA latency.
- **Direct Channels:** One-click `mailto:`, `tel:`, WhatsApp, Telegram, X, Instagram, Facebook, and [Pantane Hub](https://www.pantane.is-a.dev/) links.
- **Accessible & Responsive:** ARIA live regions for form feedback, real-time field validation, and mobile-first breakpoints (`992px` and `576px`).

## Project Structure
```text
contact-us/
├── index.html          # Complete page (markup, internal CSS, and EmailJS script)
├── public/
│   ├── 51665.jpg       # Profile avatar
│   ├── nf-fav.jpg      # Site favicon
│   └── ph.png          # Pantane Hub badge icon
└── README.md
