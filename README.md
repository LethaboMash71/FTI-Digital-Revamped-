# FTI Digital — Agency Website (Revamp)

> ⚠️ **Demo Website** — This is a fictional digital agency site built for portfolio and learning purposes. FTI Digital is not a real company accepting clients.

A full redesign of an agency website I originally built from scratch. This version is a complete revamp — same brand, better everything. Cleaner code, a proper design system, smoother animations, and a more professional look overall. I built the first version to learn, and I built this one to show how much I've grown.

---

## 🔄 Original vs Revamp

The original site was my first attempt at building a multi-page agency website — it worked, but it relied heavily on inline styles, had no consistent design language, and the code was messy. This revamp fixes all of that:

| | Original | Revamp |
|---|---|---|
| Styling | Inline + scattered CSS | Unified design system with CSS variables |
| Theme | Light, generic | Dark tech aesthetic |
| Typography | System fonts | Syne + DM Sans (Google Fonts) |
| Animations | None | Scroll reveals, hover effects, floating elements |
| Navigation | Basic | Glassmorphism sticky header + mobile hamburger menu |
| Code quality | Inconsistent | Clean, organised, reusable |

---

## 🌐 Pages

- **Home** — Hero with animated code window, services strip, feature grid, and process timeline
- **Services** — Filterable service cards, pricing table, and process breakdown
- **About** — Company story, values grid, and industries served
- **Contact** — Two-column layout with form validation, FAQ accordion, and success state

---

## ✨ Features

- Dark tech theme with grid overlay and radial glow background
- Sticky glassmorphism navigation with mobile hamburger menu
- Scroll reveal animations using IntersectionObserver
- Interactive contact form with inline validation and loading states
- FAQ accordion with smooth expand/collapse animation
- Service filter bar (filter cards by category)
- Back-to-top button
- Fully responsive across all screen sizes
- No frameworks or libraries — pure HTML, CSS, and JavaScript

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Page structure and semantics |
| CSS3 | Styling, animations, responsive layout |
| Vanilla JavaScript | Interactivity, scroll effects, form logic |
| Google Fonts | Syne (headings) + DM Sans (body) |
| Font Awesome 6 | Icons throughout the site |

No build tools. No frameworks. No dependencies to install.

---

## 🚀 Running Locally

Since this is a static site, there's no installation required.

**Option 1 — VS Code Live Server (recommended)**
1. Clone the repo
   ```bash
   git clone https://github.com/YOUR_USERNAME/fti-digital.git
   ```
2. Open the folder in VS Code
3. Right-click `index.html` → **Open with Live Server**

**Option 2 — Open directly in browser**
1. Download or clone the repo
2. Double-click `index.html` to open it in your browser

**Option 3 — Deploy to Netlify**
1. Drag and drop the project folder onto [netlify.com/drop](https://app.netlify.com/drop)
2. Your site is live instantly with a public URL

---

## 📁 Project Structure

```
fti-digital/
├── index.html          # Homepage
├── about.html          # About page
├── services.html       # Services + pricing
├── contact.html        # Contact form + FAQ
├── style.css           # Global design system
├── script.js           # Shared JavaScript
├── privacyPolicy.html  # Privacy policy
├── termsofservice.html # Terms of service
├── cookiepolicy.html   # Cookie policy
└── img/                # Images and assets
```

---

## 📌 Notes

- This is a **demo site** — the contact form does not send real emails
- To wire up the form for real submissions, connect it to [Formspree](https://formspree.io) or [EmailJS](https://emailjs.com) (both free)
- All placeholder content (phone numbers, email addresses, social links) is fictional

---

## 👤 Author

Built by **Lethabo Mashinini** as a personal portfolio project to demonstrate frontend development skills.

- GitHub: [@LethaboMash71](https://github.com/LethaboMash71)
