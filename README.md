# WEB-DEVELOPMENT-CAPESTONE-
# Foodie — Responsive Food Delivery Web Interface

**Theme:** Food Delivery App  
**Course:** Web Dev I — Lab Assignment 5 (Capstone)  
**Author:** Vaishnavi Sharma  

## Overview

Foodie is a responsive, semantic static web interface built with **HTML5** and **CSS3** (using internal CSS within `index.html`). It showcases a modern food delivery landing and discovery experience featuring category browsing, featured restaurant cards, promotional banners, customer reviews, and an inquiry/support form.

## Implemented Sections

- **Header & Navigation (`<header>`, `<nav>`):** Includes the **Foodie** brand mark, internal navigation links, and Login / Sign Up buttons, plus a *"Skip to main content"* link at the top of the page.
- **Hero & Search Bar (`<section>`):** Features a headline, value proposition, primary CTA, visual showcase image, keyframe fade/slide animation, and a location + category search bar.
- **Browse by Category (`<section>`):** Responsive grid of food categories (*Pizza*, *Burgers*, *Sushi*, *Indian*, *Chinese*, *Desserts*) with hover transitions.
- **Featured Restaurants (`<section>`):** Card grid (`<article>`) highlighting local restaurants with images, cuisine tags, and ratings.
- **Promo Offers & Testimonials (`<section>`):** Highlighted deal cards and customer review cards with star ratings and avatars.
- **Support / Inquiry Form (`<section>`):** Accessible form with associated `<label>` elements, `required` attributes, and helpful placeholders.
- **Footer (`<footer>`):** Navigation links, inline SVG social icons, and copyright notice.

## Layout & Responsive Breakpoints

- **CSS Flexbox:** Used for the header bar, navigation list, search bar, form alignment, and footer layout.
- **CSS Grid:** Used for category tiles, restaurant cards, promo offers, customer testimonials, hero split layout, and contact section.
- **Styling & Motion:** Uses `:root` custom properties for colors, typography, radii, and shadows; relative units (`rem`, `vw`, `%`); `transition: all 0.25s ease`; and a `@keyframes` entrance animation.
- **Breakpoints:**
  - **Desktop (`≥ 1024px`):** Multi-column grids and horizontal navigation layout.
  - **Tablet (`~ 768px`):** Stacks header items and transitions multi-column sections into a single-column layout (`max-width: 768px`).
  - **Mobile (`≤ 480px`):** Adjusts root font scale and section vertical spacing for compact screens.

## How to View Locally

1. Clone or download this repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/capstone-Vaishnavi-Sharma-lab5.git
