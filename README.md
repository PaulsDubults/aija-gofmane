# Aija Gofmane – Grāmatvedība un konsultācijas

Live: https://aijagofmanegramatvediba.lv

Static one-page website (Latvian). No build step — Vercel serves `index.html` directly.

- `index.html` – the whole site (HTML + CSS + JS)
- `logo.webp` – full logo (title section), `wordmark.webp` – footer logo, `logo-header.webp` – favicon
- `hero-bg.webp` – title section background, `aija.webp` – portrait

## Contact form
Sends to figaro9@inbox.lv through FormSubmit (`FORM_ENDPOINT` at the bottom of `index.html`).
The first submission sends an "Activate Form" email to that inbox; the form only delivers after that link is clicked.
