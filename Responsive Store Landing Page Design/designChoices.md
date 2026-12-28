# Design Choices - Responsive Store Landing Page

This document outlines the key design choices made during the development of the store's landing page.

## 1. Semantic HTML Structure
- Used semantic HTML5 tags (`<header>`, `<nav>`, `<section>`, `<footer>`) to improve accessibility and Search Engine Optimization (SEO).
- Clear organization into sections: Home (Hero), Products, About (footer), and Contact.

## 2. Layout and Styling (CSS)
- **Flexbox:** Used for the navigation bar and footer content to easily align elements in a flexible manner.
- **CSS Grid:** The product grid utilizes `display: grid` with `repeat(auto-fit, minmax(250px, 1fr))`. This allows for automatic product alignment without needing to manually define the number of columns for each screen size.
- **Typography:** Chose a modern sans-serif font ('Segoe UI') for optimal readability on digital interfaces.

## 3. Responsive Design
- Flexibility-driven approach: use of percentages and relative units (`rem`, `vh`) for spacing and sizing.
- **Media Queries:** Implementation of breakpoints (e.g., 768px) to transform the horizontal navigation menu into a vertical "burger" mobile menu toggleable via JavaScript.

## 4. User Experience and Interactivity
- **Hover Effects:**
    - Zoom on products (`translateY`) and logos (`scale(1.1)`) to provide a sense of depth and interactivity.
    - Smooth transitions (`0.3s ease`) for a pleasant browsing experience.
- **Sticky Header:** The header remains visible at the top of the page while scrolling for quick menu access.

## 5. Color Palette
- Neutral base (#f4f4f4 and #fff) to highlight product images.
- Vibrant accent color (#ff4757 - coral/red) used for Call to Action (CTA) buttons and active links, drawing the user's attention.
