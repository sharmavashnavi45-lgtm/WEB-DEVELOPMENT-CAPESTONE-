# 🍔 Foodie — Food Delivery App Website

**Delicious Food, Delivered Fast — Responsive Web Interface**

📄 **Live Source Code:** [`index.html`](https://github.com/sharmavashnavi45-lgtm/Capstone-VaishnaviSharma-lab-5/blob/main/index.html)

## 📌 Project Overview

**Foodie** is a responsive Food Delivery App Website built with **HTML5** and **CSS3** (internal `<style>` inside [`index.html`](https://github.com/sharmavashnavi45-lgtm/Capstone-VaishnaviSharma-lab-5/blob/main/index.html)) as part of a Web Development Capstone Project. It provides a clean interface for browsing food categories, exploring featured restaurants, checking promo offers, reading customer reviews, and submitting support inquiries.

## 🎯 Objective

Design and develop a responsive food delivery web interface using semantic HTML5 and modern CSS3 while practicing layout architecture, visual hierarchy, keyframe animations, and responsive breakpoints.

## 🛠️ Technologies Used

| Tool / Tech | Role in Project | Direct Link |
| :--- | :--- | :--- |
| **HTML5** | Semantic landmarks (`<header>`, `<main>`, `<section>`, `<footer>`), accessible labels, and skip link | [`index.html`](https://github.com/sharmavashnavi45-lgtm/Capstone-VaishnaviSharma-lab-5/blob/main/index.html) |
| **CSS3** | Internal `<style>` block covering `:root` tokens, Flexbox, Grid, transitions, and media queries | [`index.html`](https://github.com/sharmavashnavi45-lgtm/Capstone-VaishnaviSharma-lab-5/blob/main/index.html) |
| **Google Fonts** | `Poppins` typography (`400`–`800` weights) | [`index.html`](https://github.com/sharmavashnavi45-lgtm/Capstone-VaishnaviSharma-lab-5/blob/main/index.html) |
| **VS Code** | Code editing and local development | — |

## ✨ Key Features & Direct Code Links

1. **Navigation Bar:** Sticky header with `Foodie` brand mark, skip-to-main-content link, section links, and Login/Sign Up buttons — [`index.html`](https://github.com/sharmavashnavi45-lgtm/Capstone-VaishnaviSharma-lab-5/blob/main/index.html)
2. **Hero Section & Search Bar:** Gradient hero banner with `slideFadeIn` keyframe animation, *Order Now* CTA, and location + category search form — [`index.html`](https://github.com/sharmavashnavi45-lgtm/Capstone-VaishnaviSharma-lab-5/blob/main/index.html)
3. **Browse by Category:** 6-column category grid (*Pizza*, *Burgers*, *Sushi*, *Indian*, *Chinese*, *Desserts*) — [`index.html`](https://github.com/sharmavashnavi45-lgtm/Capstone-VaishnaviSharma-lab-5/blob/main/index.html)
4. **Featured Restaurants:** 4-column restaurant cards (*Pizza Palace*, *Burger Hub*, *Sushi World*, *Spice Route*) with cuisines and ratings — [`index.html`](https://github.com/sharmavashnavi45-lgtm/Capstone-VaishnaviSharma-lab-5/blob/main/index.html)
5. **Promo Offers:** 3-column discount and delivery offer cards (including free delivery above `₹299`) — [`index.html`](https://github.com/sharmavashnavi45-lgtm/Capstone-VaishnaviSharma-lab-5/blob/main/index.html)
6. **Customer Reviews:** 3-column testimonial cards with avatars, star ratings, and customer quotes — [`index.html`](https://github.com/sharmavashnavi45-lgtm/Capstone-VaishnaviSharma-lab-5/blob/main/index.html)
7. **Support / Inquiry Form:** Accessible form with labeled fields for full name, email address, and message — [`index.html`](https://github.com/sharmavashnavi45-lgtm/Capstone-VaishnaviSharma-lab-5/blob/main/index.html)
8. **Footer:** Copyright notice, quick navigation links, and inline SVG social icons — [`index.html`](https://github.com/sharmavashnavi45-lgtm/Capstone-VaishnaviSharma-lab-5/blob/main/index.html)

## 📱 Responsive Design

Layouts adapt across viewports in [`index.html`](https://github.com/sharmavashnavi45-lgtm/Capstone-VaishnaviSharma-lab-5/blob/main/index.html) using CSS Media Queries:

| Screen Type | Breakpoint Rule | Layout Adjustment |
| :--- | :--- | :--- |
| **Desktop** | `1024px` and above | 6-column categories, 4-column restaurants, 2-column hero grid |
| **Tablet / Medium** | `max-width: 1023px` | 3-column categories, 2-column restaurants |
| **Mobile / Small** | `max-width: 768px` & `max-width: 480px` | Single-column stacking, centered header/footer, `15px` root font at `≤ 480px` |

## 🎨 CSS Concepts Used

All styles live inside [`index.html`](https://github.com/sharmavashnavi45-lgtm/Capstone-VaishnaviSharma-lab-5/blob/main/index.html):

* **CSS Flexbox** — Header bar, navigation list, action buttons, search bar, and footer
* **CSS Grid** — Hero, category grid, restaurant grid, promo offers, customer reviews, and support layout
* **CSS Variables (`:root`)** — Theme colors, font family, border radii, shadows, and `--transition`
* **Media Queries** — Responsive breakpoints at `1023px`, `768px`, and `480px`
* **Hover & Focus Effects** — Interactive states on links, buttons, and cards
* **CSS Transitions** — Smooth state changes (`all 0.25s ease`)
* **Keyframe Animations** — `@keyframes slideFadeIn` on the hero grid
* **Box Shadows & Border Radius** — Elevated cards, rounded corners, and circular avatars

## 📂 Repository File

* [`index.html`](https://github.com/sharmavashnavi45-lgtm/Capstone-VaishnaviSharma-lab-5/blob/main/index.html) — Complete single-file HTML5 + internal CSS3 implementation
* [`README.md`](https://github.com/sharmavashnavi45-lgtm/Capstone-VaishnaviSharma-lab-5/blob/main/README.md) — Project overview and documentation
