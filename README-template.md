# Frontend Mentor - Social links profile solution

This is a solution to the [Social links profile challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)

## Overview

بِسْمِ اللهِ الرَّحْمٰنِ الرَّحِيْمِ

الْحَمْدُ لِلَّهِ رَبِّ الْعَالَمِينَ

اللهم صل وسلم على نبينا محمد ﷺ

It's getting better — alhamdulillah.

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Mobile-first workflow

### What I learned

I learned more accessibility, including how to support users who prefer reduced motion.

Example of an accessible link with ARIA attributes:

```html
<a
  class="profile__social-link"
  aria-label="Jessica's Frontend Mentor profile"
  href="#"
  target="_blank"
  rel="noopener noreferrer"
  >Frontend Mentor</a
>
```

Example of respecting reduced motion preferences in CSS:

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation: none !important;
    transition: none !important;
    scroll-behavior: auto !important;
  }
}
```

### Continued development

Next, I plan to implement dynamic links using JavaScript to make the profile fully customizable. إِنْ شَاءَ ٱللَّٰهُ
