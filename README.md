# Kim Cleeve Bermillo - Premium Virtual Assistant Portfolio

## Overview

A modern, premium, fully responsive Virtual Assistant portfolio website built with HTML5, CSS3, Bootstrap 5, and JavaScript. Designed to showcase professional experience, services, skills, testimonials, and contact information with high-end animations and interactive user experience.

## Features

### Premium UI/UX

* Fully responsive design
* Mobile-first architecture
* Glassmorphism effects
* Modern typography
* Interactive hover animations
* Smooth scrolling experience
* Professional color palette

### Interactive Components

* Animated preloader
* Custom cursor effects
* Particle background system
* Typing animation
* Animated skill progress bars
* Counter statistics
* Magnetic button effects
* Testimonial slider
* Scroll-triggered animations

### Sections Included

* Hero Section
* About Me
* Services
* Skills
* Work Experience
* Why Hire Me
* Testimonials
* Contact Form
* Footer

## Technologies Used

### Frontend

* HTML5
* CSS3
* JavaScript (ES6)

### Frameworks & Libraries

* Bootstrap 5
* GSAP
* ScrollTrigger
* AOS (Animate On Scroll)
* SwiperJS
* Typed.js
* Particles.js
* Lenis Smooth Scroll
* Font Awesome

## Project Structure

```text
project/
│
├── index.html
├── style.css
├── script.js
│
├── assets/
│   ├── images/
│   ├── icons/
│   └── resume/
│
└── README.md
```

## Installation

### 1. Clone Repository

```bash
git clone https://github.com/yourusername/portfolio.git
```

### 2. Open Project

```bash
cd portfolio
```

### 3. Run Local Server

Using VS Code:

1. Install Live Server Extension
2. Right-click `index.html`
3. Select **Open with Live Server**

Website will run at:

```text
http://127.0.0.1:5500
```

## Required CDN Libraries

Add these before the closing `</body>` tag:

```html
<script src="https://cdn.jsdelivr.net/npm/lenis@1.1.16/dist/lenis.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/gsap@3/dist/gsap.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/gsap@3/dist/ScrollTrigger.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/aos@2.3.4/dist/aos.js"></script>
<script src="https://cdn.jsdelivr.net/npm/swiper@11/swiper-bundle.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/typed.js@2.1.0/dist/typed.umd.js"></script>
<script src="https://cdn.jsdelivr.net/particles.js/2.0.0/particles.min.js"></script>
<script src="script.js"></script>
```

## Customization

### Personal Information

Update the following:

* Name
* Profile Image
* Contact Details
* Resume Download Link
* Services
* Experience
* Testimonials
* Social Media Links

### Color Variables

Located inside:

```css
:root {
}
```

Example:

```css
--primary-color: #2563EB;
--secondary-color: #0F172A;
--accent-color: #06B6D4;
```

## Performance Optimizations

* Lightweight assets
* Responsive images
* Optimized animations
* Lazy loading ready
* Modern CSS architecture
* Modular JavaScript structure

## Browser Support

* Chrome
* Edge
* Firefox
* Safari
* Opera

## Common Issues

### Lenis is not defined

Ensure Lenis CDN loads before `script.js`.

### module is not defined

Remove:

```js
module.exports
```

or

```js
require(...)
```

from browser JavaScript files.

### Animations Not Working

Verify:

* GSAP is loaded
* AOS is loaded
* SwiperJS is loaded
* Script order is correct

### Local File Errors

Do not run using:

```text
file:///C:/...
```

Use Live Server:

```text
http://127.0.0.1:5500
```

## Author

### Kim Cleeve Bermillo

Professional Virtual Assistant

Specializations:

* Administrative Support
* Customer Service
* Data Entry
* Calendar Management
* Email Management
* Team Coordination
* Operations Support
* Google Workspace Administration

## License

This project is available for personal and commercial portfolio use.

---

Designed and developed with professionalism, precision, and modern web standards.
