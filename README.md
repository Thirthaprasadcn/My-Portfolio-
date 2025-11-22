# Portfolio Website - Thirthaprasad C N

A modern, responsive portfolio website showcasing my skills, projects, and achievements as an Aspiring AI & ML Engineer.

## 🚀 Features

- **Modern Design**: Clean, professional UI with gradient effects and smooth animations
- **Responsive Layout**: Works seamlessly on desktop, tablet, and mobile devices
- **Interactive Resume Viewer**: View and download resume PDF online
- **Project Showcase**: Highlight your projects with detailed descriptions
- **Skills Display**: Visual representation of technical and soft skills
- **Achievements Timeline**: Showcase your accomplishments
- **Contact Form**: Easy way for visitors to reach out
- **CI/CD Pipeline**: Automated deployment to GitHub Pages

## 📋 Sections

1. **Hero/Home**: First impression with typing animation and profile photo
2. **About Me**: Personal introduction with photo and details
3. **Resume**: Online PDF viewer and download option
4. **Skills**: Technical skills, soft skills, and language proficiency
5. **Projects**: Showcase of your work
6. **Achievements**: Awards and certificates
7. **Education**: Academic timeline
8. **Extracurricular**: Sports and hobbies
9. **Vision**: Future goals and aspirations
10. **Contact**: Get in touch section

## 🛠️ Technologies Used

- HTML5
- CSS3 (with animations and gradients)
- JavaScript (Vanilla JS)
- Font Awesome Icons
- GitHub Pages (Hosting)
- GitHub Actions (CI/CD)

## 📦 Setup & Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/My-Portfolio-.git
   cd My-Portfolio-
   ```

2. **Add your files**
   - Replace `my passport size photo.png` with your photo
   - Replace `resume thirtha.pdf` with your resume PDF
   - Update personal information in `index.html`

3. **Customize**
   - Edit `index.html` to update content
   - Modify `styles.css` to change colors and styling
   - Update `script.js` for custom functionality

## 🚀 Deployment

### GitHub Pages (Automatic via CI/CD)

1. **Enable GitHub Pages**
   - Go to repository Settings → Pages
   - Source: Deploy from a branch
   - Branch: `main` or `master`, folder: `/ (root)`

2. **Push to main branch**
   ```bash
   git add .
   git commit -m "Initial portfolio setup"
   git push origin main
   ```

3. **Automatic Deployment**
   - GitHub Actions will automatically deploy on every push
   - Your site will be available at: `https://yourusername.github.io/My-Portfolio-/`

### Manual Deployment

If you prefer manual deployment:

1. Go to repository Settings → Pages
2. Select source branch (main/master)
3. Save and wait for deployment

## 📝 Customization Guide

### Change Colors

Edit CSS variables in `styles.css`:
```css
:root {
    --primary-color: #6366f1;
    --secondary-color: #8b5cf6;
    --accent-color: #ec4899;
    /* ... */
}
```

### Update Personal Information

Edit the relevant sections in `index.html`:
- Hero section (name, title, description)
- About section (details)
- Contact section (email, phone, social links)

### Add Projects

Add new project cards in the Projects section:
```html
<div class="project-card">
    <div class="project-icon">
        <i class="fas fa-project-icon"></i>
    </div>
    <h3>Project Name</h3>
    <p class="project-description">Description...</p>
    <!-- ... -->
</div>
```

## 🎨 Features Explained

### Resume Viewer
- Click "View Resume Online" to open PDF in modal
- Download button available in modal
- Responsive iframe for PDF viewing

### Typing Animation
- Dynamic text rotation in hero section
- Customizable texts in `script.js`

### Smooth Scrolling
- Smooth scroll to sections
- Active navigation highlighting
- Scroll-triggered animations

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## 🤝 Contributing

This is a personal portfolio, but suggestions are welcome!

## 📄 License

This project is open source and available under the MIT License.

## 👤 Author

**Thirthaprasad C N**
- Email: thirthaprasadcn@gmail.com
- Phone: +91 6362459838
- Location: Periyapatna, Karnataka, India

## 🙏 Acknowledgments

- Font Awesome for icons
- GitHub Pages for hosting
- All the open-source tools and libraries used

---

⭐ If you like this portfolio, feel free to star the repository!

