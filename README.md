# TwinFab Website

AI-powered operational digital twins for semiconductor cleanrooms and advanced manufacturing.

## 📁 File Structure

```
twinfab-website/
├── index.html              # Home page
├── css/
│   └── style.css          # Main stylesheet
├── js/
│   └── main.js            # JavaScript functionality
├── images/
│   └── logo.png           # TwinFab logo
├── pages/
│   ├── solution.html      # Solution page
│   ├── technology.html    # Technology page
│   ├── about.html         # About page
│   └── contact.html       # Contact page
└── README.md              # This file
```

## 🚀 Getting Started

### Option 1: Open Locally
1. Extract the ZIP file
2. Open `index.html` in your web browser
3. Navigate through the site using the menu

### Option 2: Deploy to Web Server
1. Upload all files to your web server
2. Ensure the folder structure is maintained
3. Access via your domain (e.g., https://twinfab.ai)

## 🎨 Features

- **Responsive Design**: Works on desktop, tablet, and mobile devices
- **Modern Aesthetics**: Custom fonts, gradients, and animations
- **Multi-page Structure**: Separate pages for different content areas
- **Interactive Elements**: Smooth scrolling, hover effects, and animations
- **Contact Form**: Ready for integration with backend services

## 📄 Pages

1. **Home** (`index.html`)
   - Hero section with value proposition
   - Benefits overview
   - Platform preview
   - Call-to-action

2. **Solution** (`pages/solution.html`)
   - Problem/solution comparison
   - Key benefits details
   - Industries served

3. **Technology** (`pages/technology.html`)
   - Platform architecture
   - Core capabilities
   - Technical specifications
   - Integration options

4. **About** (`pages/about.html`)
   - Mission and vision
   - What TwinFab delivers
   - Trust-building approach
   - Industries served

5. **Contact** (`pages/contact.html`)
   - Contact form
   - Email and social links
   - Response time information

## 🎨 Customization

### Colors
Edit CSS variables in `css/style.css`:
```css
:root {
    --color-primary: #0A4FFF;
    --color-secondary: #00D9FF;
    --color-accent: #00FFB8;
    /* ... */
}
```

### Fonts
The site uses Google Fonts (Clash Display and Satoshi). Change in HTML `<head>`:
```html
<link href="https://fonts.googleapis.com/..." rel="stylesheet">
```

### Content
- Edit HTML files directly to update text
- Replace images in the `images/` folder
- Update links in navigation and footer

## 📧 Contact Form Integration

The contact form currently shows a browser alert. To connect to a backend:

1. **Update `js/main.js`** - Replace the form handler
2. **Common options**:
   - FormSpree
   - Netlify Forms
   - Custom PHP/Node.js backend
   - EmailJS

Example with FormSpree:
```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
```

## 🌐 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## 📱 Responsive Breakpoints

- Desktop: 1024px and above
- Tablet: 768px - 1023px
- Mobile: Below 768px

## ⚡ Performance Tips

- Images are optimized PNG format
- CSS animations use GPU acceleration
- Minimal external dependencies
- Lazy loading can be added for images

## 🔧 Technical Stack

- HTML5
- CSS3 (with custom properties)
- Vanilla JavaScript
- Google Fonts (Clash Display, Satoshi)

## 📝 Notes

- The site uses a dark theme throughout
- Animations trigger on scroll for fade-in effects
- Mobile menu collapses into hamburger on small screens
- All pages share consistent header and footer

## 🤝 Support

For questions or issues:
- Email: contact@twinfab.ai
- LinkedIn: https://www.linkedin.com/company/twinfab-inc/

## 📄 License

© 2026 TwinFab, Inc. All rights reserved.
