# Satchera McDonald - Portfolio Website

A clean, responsive, and professional portfolio website built with HTML, CSS, and JavaScript. Designed to showcase skills, projects, and experience as a Quality Assurance Engineer and Scrum Master.

## 🌟 Features

- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Modern UI/UX**: Clean design with smooth animations and transitions
- **Interactive Navigation**: Fixed header with smooth scrolling to sections
- **Mobile-Friendly**: Hamburger menu for mobile devices
- **Contact Form**: Functional contact form with validation
- **Project Showcase**: Dedicated section for highlighting projects
- **Skills Display**: Organized skill categories with modern tags
- **Resume Download**: Direct link to downloadable PDF resume
- **Professional Sections**: About, Skills, Projects, Resume, and Contact

## 🛠️ Technologies Used

- **HTML5**: Semantic markup and accessibility features
- **CSS3**: Modern styling with Flexbox, CSS Grid, and animations
- **JavaScript**: Interactive features and form validation
- **Font Awesome**: Icons for social links and UI elements
- **Google Fonts**: Inter font family for clean typography

## 📁 Project Structure

```
portfolio-website/
├── index.html          # Main HTML file
├── styles.css          # CSS styling
├── script.js           # JavaScript functionality
├── assets/             # Assets folder
│   └── README.md       # Instructions for adding resume
├── .github/            # GitHub-specific files
│   └── copilot-instructions.md
└── README.md           # Project documentation
```

## 🚀 Getting Started

### Prerequisites

- A modern web browser
- A text editor or IDE (VS Code recommended)
- Git (for version control)

### Local Development

1. Clone this repository:

   ```bash
   git clone https://github.com/yourusername/portfolio-website.git
   ```

2. Navigate to the project directory:

   ```bash
   cd portfolio-website
   ```

3. Open `index.html` in your browser or use a local server:

   ```bash
   # Using Python (if installed)
   python -m http.server 8000

   # Using Node.js (if installed)
   npx serve .
   ```

4. Open your browser and navigate to `http://localhost:8000`

## 🌐 GitHub Pages Deployment

1. Push your code to a GitHub repository
2. Go to your repository settings
3. Navigate to "Pages" in the left sidebar
4. Under "Source", select "Deploy from a branch"
5. Choose "main" branch and "/ (root)" folder
6. Click "Save"
7. Your site will be available at `https://yourusername.github.io/repository-name`

## 📝 Customization

### Adding Your Resume

1. Save your resume as `Satchera_McDonald_Resume.pdf`
2. Place it in the `assets/` folder
3. The download link will automatically work

### Updating Content

- **Personal Information**: Edit the content in `index.html`
- **Styling**: Modify `styles.css` for visual changes
- **Functionality**: Update `script.js` for interactive features

### Adding Projects

Update the projects section in `index.html` with your actual projects:

```html
<div class="project-card">
  <div class="project-header">
    <h3>Your Project Name</h3>
    <span class="project-role">Your Role</span>
  </div>
  <p class="project-description">Project description...</p>
  <div class="project-tech">
    <span class="tech-tag">Technology</span>
  </div>
  <div class="project-links">
    <a href="github-link" class="project-link">
      <i class="fab fa-github"></i>
      View Code
    </a>
  </div>
</div>
```

### Social Links

Update the footer social links with your actual profiles:

```html
<a href="your-linkedin-url" class="social-link" aria-label="LinkedIn">
  <i class="fab fa-linkedin"></i>
</a>
<a href="your-github-url" class="social-link" aria-label="GitHub">
  <i class="fab fa-github"></i>
</a>
```

## 📱 Responsive Breakpoints

- **Desktop**: 1200px and above
- **Tablet**: 768px to 1199px
- **Mobile**: Below 768px

## 🎨 Color Scheme

- **Primary Blue**: #3b82f6
- **Dark Gray**: #1f2937
- **Medium Gray**: #4b5563
- **Light Gray**: #f9fafb
- **White**: #ffffff

## 📧 Contact Form

The contact form includes client-side validation. For a fully functional form, you'll need to:

1. Set up a backend service (like Netlify Forms, Formspree, or EmailJS)
2. Update the form action and method in `index.html`
3. Modify the JavaScript in `script.js` to handle form submission

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit your changes (`git commit -am 'Add some improvement'`)
4. Push to the branch (`git push origin feature/improvement`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

**Satchera McDonald**

- Email: satchmatch@gmail.com
- Location: Houston, TX

---

⭐ If you found this helpful, please give the project a star!
