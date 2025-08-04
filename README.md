# Portfolio Website

A modern, responsive portfolio website built with HTML, CSS, and JavaScript. Features smooth animations, mobile-responsive design, and interactive elements.

## 🚀 Features

- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Modern UI/UX**: Clean, professional design with smooth animations
- **Interactive Elements**: Hover effects, scroll animations, and dynamic content
- **Contact Form**: Functional contact form with validation
- **Dark/Light Theme**: Built-in theme toggle (bonus feature)
- **Performance Optimized**: Fast loading with optimized assets
- **SEO Friendly**: Semantic HTML structure
- **Cross-browser Compatible**: Works on all modern browsers

## 📁 Project Structure

```
portfolio/
├── index.html          # Main HTML file
├── styles.css          # CSS styles
├── script.js           # JavaScript functionality
├── package.json        # NPM configuration
├── README.md          # Documentation
└── project xo3.pdf    # Your existing project file
```

## 🛠️ Quick Start

1. **Clone or download** this repository
2. **Open index.html** in your browser to view the portfolio
3. **Customize** the content with your own information

### Development Server (Optional)

If you want to use a development server with live reload:

```bash
# Install dependencies
npm install

# Start development server
npm run dev
```

This will open your portfolio at `http://localhost:3000` with live reload.

## 🎨 Customization Guide

### 1. Personal Information

Edit the following sections in `index.html`:

**Hero Section** (lines ~35-50):
```html
<h1 class="hero-title">
    Hi, I'm <span class="highlight">Your Name</span>
</h1>
<p class="hero-subtitle">Full Stack Developer & Creative Problem Solver</p>
<p class="hero-description">
    I create beautiful, functional, and user-centered digital experiences.
    Passionate about clean code and innovative solutions.
</p>
```

**About Section** (lines ~65-85):
- Update the description paragraphs
- Modify the skills tags to match your expertise
- Update the statistics (projects completed, years experience, etc.)

**Contact Information** (lines ~180-195):
```html
<div class="contact-item">
    <i class="fas fa-envelope"></i>
    <span>your.email@example.com</span>
</div>
<div class="contact-item">
    <i class="fas fa-phone"></i>
    <span>+1 (555) 123-4567</span>
</div>
```

### 2. Projects Section

Replace the example projects with your own:

```html
<div class="project-card">
    <div class="project-image">
        <!-- Add your project image or keep the icon -->
    </div>
    <div class="project-content">
        <h3>Your Project Name</h3>
        <p>Description of your project...</p>
        <div class="project-tech">
            <span class="tech-tag">Technology 1</span>
            <span class="tech-tag">Technology 2</span>
        </div>
    </div>
</div>
```

### 3. Color Scheme

To change colors, edit the CSS variables in `styles.css`:

```css
:root {
    --primary-color: #2563eb;    /* Main blue color */
    --secondary-color: #7c3aed;  /* Purple accent */
    --accent-color: #fbbf24;     /* Yellow highlight */
    --text-dark: #1f2937;        /* Dark text */
    --text-light: #6b7280;       /* Light text */
}
```

### 4. Adding Your Photo

Replace the placeholder icon in the hero section:

```html
<div class="hero-image">
    <img src="your-photo.jpg" alt="Your Name" class="profile-image">
</div>
```

Add this CSS for the image:

```css
.profile-image {
    width: 300px;
    height: 300px;
    border-radius: 50%;
    object-fit: cover;
    border: 4px solid rgba(255, 255, 255, 0.2);
}
```

### 5. Social Media Links

Update the social links in the contact section:

```html
<div class="social-links">
    <a href="https://github.com/yourusername" class="social-link">
        <i class="fab fa-github"></i>
    </a>
    <a href="https://linkedin.com/in/yourusername" class="social-link">
        <i class="fab fa-linkedin"></i>
    </a>
    <!-- Add more social links as needed -->
</div>
```

## 📱 Mobile Responsiveness

The portfolio is fully responsive and includes:
- Mobile-first design approach
- Hamburger menu for mobile navigation
- Flexible grid layouts
- Touch-friendly interactive elements
- Optimized typography for all screen sizes

## 🎯 Performance Features

- **Lazy Loading**: Images load only when needed
- **Smooth Scrolling**: Native CSS smooth scrolling
- **Optimized Animations**: Hardware-accelerated CSS animations
- **Minimal Dependencies**: No heavy frameworks
- **Fast Loading**: Optimized assets and minimal HTTP requests

## 🚀 Deployment Options

### Option 1: GitHub Pages (Free)

1. Push your code to a GitHub repository
2. Run: `npm run deploy` (if you have the dependencies installed)
3. Enable GitHub Pages in your repository settings

### Option 2: Netlify (Free)

1. Drag and drop your project folder to [Netlify](https://netlify.com)
2. Your site will be live instantly with a custom URL

### Option 3: Vercel (Free)

1. Connect your GitHub repository to [Vercel](https://vercel.com)
2. Auto-deploy on every push to main branch

### Option 4: Traditional Web Hosting

Upload the files to any web hosting service that supports static websites.

## 🛠️ Available Scripts

```bash
npm run start    # Start simple HTTP server
npm run dev      # Start development server with live reload
npm run build    # Build minified version for production
npm run deploy   # Deploy to GitHub Pages
npm run lint     # Check code quality
npm run format   # Format code with Prettier
npm run validate # Validate HTML structure
```

## 🎨 Included Features

### Animations
- Fade-in animations on scroll
- Typing effect for the hero title
- Hover effects on cards and buttons
- Smooth parallax scrolling
- Animated counters for statistics

### Interactive Elements
- Mobile hamburger menu
- Smooth scrolling navigation
- Contact form with validation
- Project card hover effects
- Theme toggle (dark/light mode)
- Scroll-triggered animations

### Modern Design Elements
- Glass morphism effects
- Gradient backgrounds
- Card-based layouts
- Modern typography (Inter font)
- Icon integration (Font Awesome)
- Responsive grid systems

## 🌐 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📝 Customization Tips

1. **Keep it Simple**: Don't overcrowd with too much information
2. **Use High-Quality Images**: If adding project screenshots, ensure they're high resolution
3. **Update Regularly**: Keep your projects and skills current
4. **Test on Mobile**: Always check how changes look on mobile devices
5. **Optimize Images**: Compress images to maintain fast loading times
6. **Personal Branding**: Use consistent colors and fonts that represent your brand

## 🤝 Contributing

Feel free to submit issues and enhancement requests!

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **Font Awesome** for the icons
- **Google Fonts** for the Inter typeface
- **Inspiration** from modern portfolio designs

---

**Ready to showcase your work?** Customize this portfolio and make it your own! 🚀