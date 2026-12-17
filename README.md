# CraveBite — Food Delivery Website

A responsive restaurant listing page built with **pure HTML5 and CSS3**, without any external CSS or JavaScript frameworks.

## Overview

CraveBite displays popular local restaurants in a responsive card grid with promotional offer badges, cuisine tags, star ratings, estimated delivery times, and minimum order values.

## Folder Structure

```text
CraveBite-Food-Delivery/
├── index.html      # Semantic header, promotional banner, 6-card restaurant grid, and footer
├── style.css       # Flexbox grid, keyframes animations, pseudo-selectors, and breakpoints
├── images/         # Cuisine photography (6 images)
├── .gitignore
└── README.md
```

## Features & What I Practiced

- **Pure CSS Flexbox Grid:** Switches smoothly from 3 cards per row on desktop to 2 on tablets (`max-width: 992px`) and 1 on mobile screens (`max-width: 767px`).
- **CSS Selectors & Pseudo-Elements:** Uses `:nth-child(odd)`, `:first-child`, `:hover`, `:active`, `:focus`, `::before`, `::after` (section underline and a `"Featured"` badge on the first card), and `::first-letter` without extra HTML markup.
- **Animations & Transitions:** Smooth card hover lifts and entrance animations using `@keyframes bannerSlideUp` and `@keyframes cardEntrance`.

## Viewing Locally

```bash
git clone https://github.com/you-fr-hitagya/CraveBite-Food-Delivery.git
cd CraveBite-Food-Delivery
python3 -m http.server 8080
```

Open `http://localhost:8080` in your browser (or open `index.html` directly).

## Author

- **Hitagya Jain** ([@you-fr-hitagya](https://github.com/you-fr-hitagya))
- Email: [hitagya0806@gmail.com](mailto:hitagya0806@gmail.com)
