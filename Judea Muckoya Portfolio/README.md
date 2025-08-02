# 🌟 Judea's Portfolio Website

A modern, responsive portfolio website built with **pure HTML & CSS**, showcasing my skills, projects, and journey as a web developer.

![Portfolio Screenshot](./Image/portfolio-preview.PNG) 

##  Features
- **Pure CSS Animations**: Floating blobs and gradient highlights.
- **Mobile-First Design**: Fully responsive with a CSS-only hamburger menu.
- **Interactive Elements**: Hover effects on cards, buttons, and navigation.
- **Accessibility**: Semantic HTML and ARIA labels.
- **Modern Styling**: Glassmorphism, CSS variables, and gradient accents.

## 🛠️ Technologies Used
- **HTML5**: Semantic structure.
- **CSS3**: Flexbox, Grid, Variables (`:root`), Animations (`@keyframes`).
- **Font Awesome**: Icons.
- **Google Fonts**: Poppins typeface.

## 📁 Project Structure

portfolio/
├── index.html
├── style.css
├── Image/
│ ├── judea-profile-small.png
  ├── portfolio-preview.png 
└── Asset/
  ├── Judea_Muckoya_CV.pdf

  


## 🔧 Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/muckoyajudea/portfolio.git

   Open index.html in any browser

🌐 Live Demo
View on GitHub Pages (https://github.com/muckoyajudea)

🎨 Design
Colors: Purple-to-cyan gradient

Font: Poppins (300-700 weights)

Spacing: Consistent rem units

Effects: Subtle shadows and blurs

📝 Notes
No JavaScript used - pure CSS solutions

Progress bars use CSS classes (no inline styles)

Form has floating labels with CSS

🤝 Contact
Let's connect!
📧 muckoyajudea@gmail.com
💼 LinkedIn
🐱 GitHub

📜 License: MIT
© 2023 Judea Muckoya

Code Documentation
HTML Comments
<!-- ===== HERO SECTION ===== -->
<section class="hero">
  <!-- Animated background shapes -->
  <div class="background-shapes">
    <div class="shape circle"></div> <!-- Purple gradient circle -->
  </div>
  
  <!-- Main content -->
  <div class="hero-content">
    <img src="assets/profile.jpg" alt="Judea Muckoya"> 
    <h1>Building Tomorrow...</h1> <!-- Gradient text effect -->
  </div>
</section>

CSS Comments
/* ===== VARIABLES ===== */
:root {
  --primary: #8b5cf6;       /* Main purple accent */
  --accent: #06b6d4;        /* Cyan for gradients */
  --transition: all 0.3s ease; /* Global animation speed */
}

/* ===== SKILLS CARDS ===== */
.skill-card {
  background: rgba(139, 92, 246, 0.08); /* Glassmorphism effect */
  backdrop-filter: blur(10px);          /* Frosted glass */
  transition: var(--transition);        /* Smooth hover */
}

/* Progress bar animation */
.progress-bar {
  width: 85%; /* Set via HTML (e.g., style="width: 85%") */
  background: linear-gradient(to right, var(--primary), var(--accent));
  animation: fill 1.5s ease-out; /* Animate on page load */
}

