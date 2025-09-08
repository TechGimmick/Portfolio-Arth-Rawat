# Professional Portfolio Website

A modern, responsive portfolio website built with HTML, CSS, Bootstrap, and JavaScript. This portfolio features a beautiful design with smooth animations and interactive elements.

## Features

- **Responsive Design**: Works perfectly on all devices (desktop, tablet, mobile)
- **Modern UI/UX**: Clean and professional design with smooth animations
- **Three Main Sections**:
  - Hero section with name and designation
  - About & Projects section
  - Contact section with form
- **Interactive Elements**: Smooth scrolling, hover effects, form validation
- **Bootstrap 5**: Latest Bootstrap framework for responsive layout
- **Font Awesome Icons**: Beautiful icons throughout the website
- **Custom Animations**: CSS and JavaScript animations for enhanced user experience

## File Structure

```
portfolio/
├── index.html          # Main HTML file
├── styles.css          # Custom CSS styles
├── script.js           # JavaScript functionality
└── README.md           # This file
```

## How to Customize

### 1. Personal Information

Edit the following in `index.html`:

#### Hero Section (Lines 40-45)
```html
<h1 class="display-4 fw-bold text-white mb-3">Your Name</h1>
<h2 class="h3 text-light mb-4">Your Designation</h2>
<p class="lead text-light mb-4">Your brief description</p>
```

#### Contact Information (Lines 150-170)
```html
<p class="text-light">your.email@example.com</p>
<p class="text-light">+1 (555) 123-4567</p>
<p class="text-light">Your Location</p>
```

### 2. About Section

Update the about section (Lines 70-85) with your personal information:
- Your background and experience
- Skills and technologies you work with
- Professional summary

### 3. Projects

Replace the sample projects (Lines 90-140) with your own:
- Project images (replace placeholder URLs)
- Project descriptions
- Technologies used
- Links to live demos and GitHub repositories

### 4. Social Media Links

Update social media links (Lines 175-180) with your actual profiles:
```html
<a href="your-github-url" class="social-link"><i class="fab fa-github"></i></a>
<a href="your-linkedin-url" class="social-link"><i class="fab fa-linkedin"></i></a>
<a href="your-twitter-url" class="social-link"><i class="fab fa-twitter"></i></a>
<a href="your-instagram-url" class="social-link"><i class="fab fa-instagram"></i></a>
```

### 5. Colors and Styling

Customize colors in `styles.css`:

#### Primary Colors (Lines 25-30)
```css
.hero-section {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}
```

#### Contact Section (Lines 200-205)
```css
.contact-section {
    background: linear-gradient(135deg, #2c3e50 0%, #34495e 100%);
}
```

### 6. Images

Replace placeholder images with your own:
- Profile picture in hero section
- About section image
- Project screenshots

## How to Run

1. **Local Development**:
   - Simply open `index.html` in your web browser
   - Or use a local server for better development experience

2. **Using Live Server** (VS Code):
   - Install Live Server extension
   - Right-click on `index.html`
   - Select "Open with Live Server"

3. **Using Python**:
   ```bash
   python -m http.server 8000
   ```
   Then open `http://localhost:8000` in your browser

## Deployment

### GitHub Pages
1. Create a new repository on GitHub
2. Upload all files to the repository
3. Go to Settings > Pages
4. Select source branch (usually `main`)
5. Your site will be available at `https://yourusername.github.io/repository-name`

### Netlify
1. Drag and drop your project folder to Netlify
2. Your site will be deployed instantly
3. You'll get a unique URL

### Vercel
1. Connect your GitHub repository to Vercel
2. Vercel will automatically deploy your site
3. You'll get a unique URL

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Internet Explorer 11+

## Dependencies

- **Bootstrap 5.3.0**: CSS framework
- **Font Awesome 6.4.0**: Icons
- **Modern JavaScript**: ES6+ features

## Customization Tips

1. **Keep it Simple**: Don't overcrowd with too much information
2. **Use High-Quality Images**: Ensure all images are optimized and professional
3. **Test Responsiveness**: Always test on different screen sizes
4. **Optimize Performance**: Compress images and minify CSS/JS for production
5. **SEO Optimization**: Add meta tags and proper alt attributes for images

## Contact Form

The contact form is currently set up for demonstration purposes. To make it functional:

1. **EmailJS**: Use EmailJS service for client-side email sending
2. **Formspree**: Use Formspree for form handling
3. **Backend Integration**: Integrate with your own backend API

## License

This project is open source and available under the [MIT License](LICENSE).

## Support

If you need help customizing this portfolio or have any questions, feel free to reach out!

---

**Note**: Remember to replace all placeholder content with your actual information before deploying your portfolio.
