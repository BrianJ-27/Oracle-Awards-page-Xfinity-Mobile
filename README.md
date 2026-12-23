# Xfinity Mobile Awards Landing Page

A responsive showcase page built for Oracle Marketing Agency Services to present award-entry work for the Xfinity Mobile brand. Visitors get a short story about the campaigns, then flip through four Xfinity Mobile email designs in an image slider.

**Live demo:** https://awards-page-xfinity-mobile.netlify.app/

<p>
  <img src="screenshots/hero.png" alt="Desktop view of the Xfinity Mobile awards page with the Oracle logo, layered hero shapes and the Xfinity Mobile Promotions intro" width="640">
  <img src="screenshots/mobile-slider.png" alt="Narrow view showing the slider arrows, dot navigation and one Xfinity Mobile email design" width="300">
</p>

## Overview

Oracle's marketing consulting team builds a page like this for each client campaign it enters for awards. This one covers Xfinity Mobile. The page has four parts:

1. **Hero** with the Oracle logo and layered decorative shapes that move as you scroll.
2. **Intro** naming the brand and the team that made the work, with a short write-up of the campaign goals.
3. **Slider** showing four campaign emails: High Speed Internet, Unlimited Data, a switch offer for T-Mobile customers, and Save, Trade and Upgrade.
4. **Call to action** inviting visitors to learn more about Oracle CX Marketing Consulting.

## Tech stack

| Area | What's used |
| --- | --- |
| Page build | Webflow export (HTML and Webflow's generated stylesheet) |
| Hosting of assets | Oracle Eloqua (stylesheet and images served from Eloqua's image server) |
| Slider | Plain JavaScript, no plugin |
| Scroll effects | Webflow interactions (`data-w-id`), which use jQuery 3.5.1 and `webflow.js` |
| Analytics | Google Analytics (`gtag.js`) |
| Deploy | Netlify |

## How it's built

### Starting from Webflow, finishing by hand

The layout and the scroll animation on the hero shapes were built in Webflow, then exported. Elements that animate carry a `data-w-id`, which `webflow.js` uses to run the interaction. The stylesheet and images were then moved onto Oracle Eloqua so the page fits the agency's existing hosting setup.

### A hand-written slider

The slider is a small piece of plain JavaScript added to the export. Arrows step forward and back, the dots jump straight to a slide, and the index wraps around at either end:

```js
var slideIndex = 1;
showSlides(slideIndex);

function plusSlides(n) { showSlides(slideIndex += n); }
function currentSlide(n) { showSlides(slideIndex = n); }

function showSlides(n) {
  var slides = document.getElementsByClassName("mySlides");
  var dots = document.getElementsByClassName("dot");
  if (n > slides.length) { slideIndex = 1 }
  if (n < 1) { slideIndex = slides.length }
  for (var i = 0; i < slides.length; i++) { slides[i].style.display = "none"; }
  for (var i = 0; i < dots.length; i++) { dots[i].className = dots[i].className.replace(" active", ""); }
  slides[slideIndex - 1].style.display = "block";
  dots[slideIndex - 1].className += " active";
}
```

Each slide is a `.mySlides` block that also carries a `fade` class for its transition.

The arrows and dots are real `<button>` elements with labels such as "Next slide" and "Show slide 2", and the active dot is marked with `aria-current`, so keyboard and screen reader users can work the slider too.

### Responsive layout

The page uses a standard `width=device-width` viewport and Webflow's generated responsive styles, so the hero, intro copy and slider fit narrow screens.

## Accessibility

- The page declares `lang="en"`.
- Each campaign image has descriptive alt text, such as "Xfinity Mobile Unlimited Data Campaign."
- Decorative hero shapes use empty `alt=""` so screen readers skip them.
- The Oracle logo link has `alt="Oracle"`.

## Project structure

```
Oracle-Awards-page-Xfinity-Mobile/
├── index.html   # Webflow export plus the custom slider script
└── images/      # local image assets
```

The live page loads its stylesheet and images from Oracle Eloqua, so `index.html` is the main file to read.

## What this project shows

- Taking a Webflow export and making it production ready inside an agency's hosting setup.
- Writing a lightweight, keyboard-accessible slider in plain JavaScript instead of adding a library.
- Presenting email work in a polished, client-facing format.

---

*Xfinity Mobile, Oracle and related names belong to their owners. This repository is shared as a portfolio sample of work I built.*
