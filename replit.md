# Ajay Chandran S - Personal Portfolio Website

## Overview
A modern, responsive personal portfolio website for Ajay Chandran S, an AI & Full Stack Developer from Trichy, Tamil Nadu. Built with pure HTML, CSS, and JavaScript (no frameworks) featuring dark/light mode, glassmorphism design, and smooth animations.

## Features
- ✨ **Dark/Light Mode Toggle** - Smooth theme switching with persistent storage
- 🎨 **Modern Design** - Glassmorphism cards, neon glow effects, and gradient animations
- 📱 **Fully Responsive** - Mobile-first design that works on all devices
- ⌨️ **Animated Typing Text** - Dynamic role cycling in hero section
- 📊 **Scroll Progress Bar** - Visual indicator of page scroll position
- 💬 **WhatsApp Floating Button** - Easy contact via WhatsApp with pulse animation
- 🎯 **Smooth Scroll Navigation** - Seamless section transitions
- 📧 **Contact Form** - Integrated with Formspree for email submissions
- 🎓 **Education Timeline** - Visual representation of academic achievements
- 💼 **Project Showcase** - Featured projects with tech stack tags
- 🔧 **Skills Grid** - Interactive skill cards with hover effects

## Technology Stack
- **HTML5** - Semantic markup
- **CSS3** - Custom properties, animations, glassmorphism effects
- **JavaScript (ES6+)** - Vanilla JS with modern features
- **Google Fonts** - Poppins font family
- **Font Awesome** - Icon library
- **Formspree** - Contact form backend

## File Structure
```
/
├── index.html              # Main HTML file
├── css/
│   └── style.css          # All styles including dark/light mode
├── js/
│   └── script.js          # Interactive features and animations
├── assets/
│   └── images/
│       └── profile.jpg    # Profile image (replace with actual photo)
├── .gitignore             # Git ignore rules
└── replit.md              # This file
```

## Sections
1. **Hero Section** - Introduction with animated typing text and CTA buttons
2. **About Section** - Personal introduction with stats and profile image
3. **Skills Section** - Technical skills displayed as interactive cards
4. **Projects Section** - Featured projects with descriptions and tech stacks
5. **Education & Research** - Timeline of academic achievements and research paper
6. **Contact Section** - Contact form and social media links
7. **Footer** - Copyright with auto-updating year

## Customization Guide

### Update Profile Information
Edit `index.html` to change:
- Name and titles
- About section text
- Skills
- Project details
- Education timeline
- Contact information

### Modify Colors/Theme
Edit CSS variables in `css/style.css`:
```css
:root {
    --primary-color: #6366f1;
    --secondary-color: #8b5cf6;
    --accent-color: #ec4899;
    /* ... more variables */
}
```

### WhatsApp Button
The WhatsApp button is located at the bottom-left corner. To customize:
1. Find the WhatsApp button section in `index.html` (line ~387)
2. Update the phone number in the link: `https://wa.me/918903500558`
3. Modify styles in `css/style.css` under `.whatsapp-float`

### Contact Form Setup
1. Create a free account at [Formspree.io](https://formspree.io/)
2. Get your form endpoint
3. Update the form action in `index.html`:
   ```html
   <form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
   ```

### Add Profile Image
Replace the placeholder at `assets/images/profile.jpg` with your actual profile photo (recommended size: 500x500px or similar square ratio).

### Update Social Links
Edit the social media links in `index.html`:
- GitHub: Update `https://github.com/ajaychandran`
- LinkedIn: Update `https://linkedin.com/in/ajaychandran`
- Email: Update `ajay@example.com`

## Running Locally
The website is a static site and can be run with any web server. In Replit, it uses Python's simple HTTP server on port 5000.

To run locally:
```bash
python3 -m http.server 5000
```

Then visit `http://localhost:5000`

## Performance Optimizations
- Lazy loading for images
- Efficient CSS animations using GPU acceleration
- Minimal external dependencies
- Optimized font loading
- Smooth scroll with CSS `scroll-behavior`

## Browser Support
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Accessibility
- Semantic HTML5 elements
- ARIA labels for interactive elements
- Keyboard navigation support
- Skip to main content link
- Proper color contrast ratios
- Responsive text sizing

## Recent Changes
- **Oct 26, 2025**: Initial portfolio creation with all core features
  - Implemented dark/light mode toggle
  - Added glassmorphism design and neon effects
  - Created WhatsApp floating button with animations
  - Built responsive layout for all devices
  - Added typing animation and scroll effects
  - Integrated Formspree for contact form

## Future Enhancements
- Add project detail modal popups
- Implement blog section
- Add testimonials/recommendations
- Create admin panel for content updates
- Integrate analytics

## Credits
- **Design & Development**: Ajay Chandran S
- **Icons**: Font Awesome
- **Fonts**: Google Fonts (Poppins)
- **Form Backend**: Formspree

## License
Personal portfolio website. All rights reserved.

---

**Made with ❤️ by Ajay Chandran**
