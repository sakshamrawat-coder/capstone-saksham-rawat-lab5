# Learnify – Online Learning Platform (Capstone Project)

A fully responsive, static web interface built using semantic HTML5 and modern CSS3 for **Web Dev I Lab Assignment 5**.

## Theme
**Online Learning Platform ("Learnify")** – Designed to showcase an educational marketplace with course discovery, category browsing, student testimonials, subscription tiers, and an advisor inquiry form.

## Sections Implemented
1. **Header & Navigation:** Sticky header with brand logo, search bar, internal section links, login/sign-up CTA buttons, and an accessible "Skip to main content" link.
2. **Hero Banner:** Full-width gradient banner with entrance keyframe animation (`heroFadeSlide`), value proposition tagline, and course search input.
3. **Popular Categories:** Responsive grid of 8 subject cards with hover elevation effects.
4. **Featured Courses & Filter Bar:** Visual filter controls (Level, Price, Certificate) paired with a CSS Grid of course cards containing badges, ratings, pricing, and enrollment CTAs.
5. **Student Testimonials:** Three-column feedback section featuring learner quotes, avatars, and roles.
6. **Pricing Plans:** Three-tier subscription comparison (Starter, Pro Learner, Team) highlighting the most popular tier.
7. **Inquiry / Contact Form:** Accessible contact form with associated `<label>` tags, placeholders, required validation attributes, and contact details.
8. **Footer:** Multi-column footer with quick links, inline SVG social icons, and copyright notice.

## Layout Techniques & Breakpoints
- **CSS Variables (`:root`):** Centralized color palette, typography, shadows, border radii, and transitions.
- **Flexbox & CSS Grid:** Flexbox handles header alignment, filter controls, and card footers; CSS Grid powers multi-column card sections.
- **Responsive Breakpoints:**
  - **Desktop (`>= 1024px`):** Multi-column grids (6-column categories, 3-column courses/testimonials/pricing) and horizontal navigation bar.
  - **Tablet (`<= 768px`):** Stacked header elements and single-column layouts for courses, testimonials, pricing, contact, and footer sections.
  - **Mobile (`<= 480px`):** Single-column category cards, stacked hero search bar, and scaled typography/padding.

## How to View Locally
1. Clone or download this repository.
2. Open `index.html` directly in any modern web browser (Chrome, Edge, Firefox, Safari) or run with VS Code Live Server.
