# She Can Foundation

A responsive, multi-page website built for the "She Can Foundation," an NGO focused on women's empowerment, education, and community support across India.

## 🌟 Project Overview

This project is a fully custom, front-end web application built using Vanilla HTML, CSS, and JavaScript. It features a modern "earthy minimalism" aesthetic, dynamic animations, and responsive layouts designed to provide a premium, hopeful, and professional user experience.

### Key Features:
*   **Multi-Page Architecture:** 7 custom-designed pages (`Home`, `About`, `Our Work`, `Campaign`, `Gallery`, `Volunteer`, `Donate`).
*   **Modern Aesthetics:** Earthy color palette, elegant typography (DM Serif Display, Inter), and clean layouts.
*   **Dynamic Animations:** Custom scroll-reveals, page transitions, and interactive components powered by Vanilla JS (`IntersectionObserver`).
*   **Responsive Design:** Fully optimized for mobile, tablet, and desktop viewing.
*   **Component-Based CSS:** Modular styling for consistency and easy maintenance.
*   **Centralized Logic:** Navigation and footer are dynamically injected across all pages via `script.js` to keep HTML clean.

## 📂 Project Structure

```text
abhishek majdoori/
├── index.html        # Homepage
├── about.html        # About Us page
├── work.html         # Our Work / Programs page
├── campaign.html     # Active Campaigns (e.g., Period Power)
├── gallery.html      # Photo Gallery (Masonry layout)
├── volunteer.html    # Volunteer Application page
├── donate.html       # Donation / Contribution page
├── style.css         # Master stylesheet (UI, animations, responsiveness)
├── script.js         # Master logic (Nav/Footer injection, animations, lightbox)
└── images/           # .jpg / .png assets (img_community, img_teaching, etc.)
```

## 🚀 Getting Started

Since this is a static frontend project, no complex build tools or servers are required.

1.  **Clone or Download** the repository to your local machine.
2.  **Open `index.html`** directly in any modern web browser (Chrome, Firefox, Safari, Edge).
3.  *(Optional but Recommended)* Use a local development server like VS Code's **Live Server** extension for a better development experience (handles relative paths more smoothly during local testing).

## 🎨 Design System (style.css)

The project utilizes CSS variables for consistent theming:
*   **Colors:** `--cream` (background), `--bark` (dark text/sections), `--clay`, `--sand`, `--sage`.
*   **Typography:** `--serif` (DM Serif Display), `--sans` (Inter).
*   **Spacing & Radii:** Standardized spacing variables and border-radii (`--r-sm`, `--r-md`, `--r-lg`, `--r-pill`).
*   **Shadows & Transitions:** predefined shadow steps and easing functions for smooth interactions.

## ⚙️ JavaScript Features (script.js)

*   **Auto-Injection:** Automatically injects the `<nav>` and `<footer>` elements into every page, setting the active navigation state based on the current filename.
*   **Scroll Animations:** Uses `IntersectionObserver` to trigger `data-anim` attributes (`up`, `left`, `right`, `scale`, `fade`) as elements enter the viewport.
*   **Custom Cursor:** A custom trailing cursor effect (disables automatically on touch devices).
*   **Lightbox:** Built-in image lightbox functionality for the Gallery page.

## 🤝 Contributing
To add a new page:
1. Create a new `.html` file.
2. Add the base wrapper: `<div class="page-wrap"> ... </div>`
3. Include the stylesheet in `<head>` and `script.js` before `</body>`. The navigation and footer will be handled automatically.
