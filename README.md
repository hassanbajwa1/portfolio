# Hassan Bajwa - Portfolio Website

A modern, responsive portfolio website showcasing Hassan Bajwa's professional experience, skills, and achievements.

## 🌟 Features

- **Modern Design**: Clean, professional design with smooth animations and transitions
- **Fully Responsive**: Works perfectly on desktop, tablet, and mobile devices
- **Smooth Scrolling**: Seamless navigation between sections
- **Interactive Elements**: 
  - Animated skill bars
  - Custom cursor effect
  - Hover animations on cards and buttons
  - Scroll-to-top button
  - Mobile hamburger menu
- **Contact Form**: Functional contact form with validation
- **Timeline Design**: Professional experience displayed in an elegant timeline layout
- **Performance Optimized**: Fast loading with optimized animations

## 📁 Files Structure

```
hassancv/
│
├── index.html          # Main HTML file
├── style.css           # All CSS styles
├── script.js           # JavaScript functionality
└── README.md          # This file
```

## 🚀 How to Use

1. **Open the Website**: 
   - Simply double-click on `index.html` to open it in your default browser
   - Or right-click and choose "Open with" your preferred browser

2. **Customize Content**:
   - Edit `index.html` to update personal information, experience, skills, etc.
   - Modify `style.css` to change colors, fonts, or layout
   - Update contact information in the Contact section

3. **Deploy Online**:
   - Upload all files to any web hosting service (GitHub Pages, Netlify, Vercel, etc.)
   - The website is fully static and doesn't require a server

## 🎨 Color Scheme

The website uses a modern dark theme with gradient accents:
- Primary: Purple/Blue gradient (#6366f1, #8b5cf6)
- Dark Background: #0f172a, #1e293b
- Accent: #ec4899

To change colors, edit the CSS variables in `style.css`:

```css
:root {
    --primary-color: #6366f1;
    --secondary-color: #8b5cf6;
    --accent-color: #ec4899;
    /* ... more variables */
}
```

## 📱 Responsive Design

The website automatically adjusts to different screen sizes:
- **Desktop**: Full layout with all features
- **Tablet**: Optimized grid layouts
- **Mobile**: Hamburger menu, stacked layouts

## 🔧 Customization Tips

### Update Email
Find this line in `index.html` and update the email:
```html
<a href="mailto:itshassanbajwa@gmail.com">itshassanbajwa@gmail.com</a>
```

### Add Social Media Links
In the footer section of `index.html`, update the social links:
```html
<div class="social-links">
    <a href="YOUR_LINKEDIN_URL" aria-label="LinkedIn"><i class="fab fa-linkedin"></i></a>
    <a href="YOUR_TWITTER_URL" aria-label="Twitter"><i class="fab fa-twitter"></i></a>
    <a href="YOUR_GITHUB_URL" aria-label="GitHub"><i class="fab fa-github"></i></a>
</div>
```

### Modify Skill Percentages
In `index.html`, find the skill bars and adjust the width values:
```html
<div class="skill-progress" style="width: 95%"></div>
```

## 🌐 Deployment Options

### GitHub Pages (Free)
1. Create a GitHub account
2. Create a new repository
3. Upload all files
4. Go to Settings > Pages
5. Select main branch and save

### Netlify (Free)
1. Drag and drop your folder on netlify.com
2. Your site will be live instantly

### Vercel (Free)
1. Sign up at vercel.com
2. Import your project
3. Deploy with one click

## 📧 Contact Form

The contact form currently shows a success message but doesn't send emails. To make it functional:

1. Use a service like **Formspree** or **EmailJS**
2. Or connect to your own backend server
3. Update the form handling code in `script.js`

## 🎯 Browser Support

- Chrome (recommended)
- Firefox
- Safari
- Edge
- Opera

## 📝 License

Free to use and modify for personal purposes.

## 🤝 Support

For questions or issues, contact: itshassanbajwa@gmail.com

---

**Built with ❤️ using HTML, CSS, and JavaScript**
