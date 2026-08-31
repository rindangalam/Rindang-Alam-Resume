# Rindang Alam - Portfolio & Resume

> **Personal portfolio website and digital resume showcasing projects, skills, and professional experience**

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)

---

## 📋 Overview

**Rindang Alam Portfolio** is a modern, responsive personal portfolio and landing page built with Bootstrap. It showcases professional experience, skills, projects, and services as a UI/UX Designer and Full-Stack Web Developer.

### Key Features
- **Responsive design** - Works seamlessly on desktop, tablet, and mobile
- **Interactive navigation** - Smooth scrolling and dynamic sections
- **Project portfolio** - Detailed case studies with project descriptions
- **Professional resume** - Education, experience, and skills timeline
- **Contact form** - Direct communication channel
- **Social media integration** - Links to professional profiles

---

## ✨ Sections

### 🏠 Hero Section
- Dynamic typed text animation ("Designer, Developer, Freelancer, Traveller")
- Social media links (Twitter, Facebook, Instagram, LinkedIn)
- Eye-catching introduction

### 👤 About
- Personal information and professional summary
- Contact details (phone, email, location)
- Professional tagline and bio

### 📊 Facts
- Client satisfaction metrics
- Project count statistics
- Support hours tracking
- Award achievements

### 💼 Skills
- Technical skill proficiency bars
- Programming languages (HTML, CSS, PHP, JavaScript)
- Frameworks and tools
- Design software expertise

### 📝 Resume
- **Education timeline** - Academic background
- **Professional experience** - Work history with responsibilities
- Chronological layout with detailed descriptions

### 📁 Portfolio
- Project showcase with categories
- **Featured projects:**
  - ERP Retail System
  - GIS Kos Padang (Machine Learning)
  - OtoRent (Car Rental Management)
  - Explore (Travel Platform)
  - SMI (Student Information System)
- Detailed project pages with screenshots and descriptions

### 🎯 Services
- UI/UX Design
- Web Development
- System Analysis
- Freelance Services

### 📧 Contact
- Contact information
- Interactive contact form
- Location details
- Email and phone

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Structure** | HTML5 |
| **Styling** | CSS3, Bootstrap 5, SCSS |
| **Interactivity** | JavaScript, jQuery |
| **Animations** | AOS (Animate On Scroll) |
| **Icons** | Bootstrap Icons, Boxicons |
| **Lightbox** | GLightbox |
| **Forms** | HTML5 validation |
| **Typography** | Google Fonts (Open Sans, Raleway, Poppins) |

---

## 🚀 Getting Started

### Prerequisites
- Modern web browser
- Local web server (optional, for development)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/rindangalam/Rindang-Alam-Resume.git
   cd Rindang-Alam-Resume
   ```

2. **Open in browser**
   
   Simply open `index.html` in your browser:
   ```bash
   # Option 1: Direct file open
   # Double-click index.html
   
   # Option 2: Using Python HTTP server
   python -m http.server 8000
   # Then visit: http://localhost:8000
   
   # Option 3: Using PHP built-in server
   php -S localhost:8000
   # Then visit: http://localhost:8000
   
   # Option 4: Using Live Server (VS Code extension)
   # Right-click index.html → Open with Live Server
   ```

3. **View the site**
   ```
   http://localhost:8000
   ```

---

## 📁 Project Structure

```
Rindang-Alam-Resume/
├── assets/
│   ├── css/
│   │   └── style.css           # Main stylesheet
│   ├── scss/                   # SCSS source files
│   ├── js/
│   │   └── main.js             # Main JavaScript
│   ├── img/                    # Images and photos
│   └── vendor/                 # Third-party libraries
│       ├── aos/                # Animate On Scroll
│       ├── bootstrap/          # Bootstrap framework
│       ├── bootstrap-icons/    # Bootstrap Icons
│       ├── boxicons/           # Boxicons
│       ├── glightbox/          # Lightbox library
│       ├── swiper/             # Swiper slider
│       └── typed.js/           # Typed text animation
├── forms/                      # Contact form handlers
├── index.html                  # Main homepage
├── project-details.html        # ERP Retail project page
├── project2-details.html       # GIS Kos project page
├── project3-details.html       # OtoRent project page
├── project4-details.html       # Explore project page
├── SMI-details.html            # SMI project page
└── README.md
```

---

## 🎨 Customization

### Update Personal Information

Edit `index.html` to customize:

1. **Hero Section** (line 59-60)
   ```html
   <h1>Your Name</h1>
   <p>I'm <span class="typed" data-typed-items="Your, Roles, Here"></span></p>
   ```

2. **About Section** (line 95-107)
   - Update birthday, phone, email, location
   - Modify bio and professional summary

3. **Skills Section** (line ~180-220)
   - Adjust skill percentages
   - Add/remove skills

4. **Resume Section** (line ~240-350)
   - Update education and experience
   - Add new timeline entries

5. **Portfolio Section** (line ~380-480)
   - Update project images and links
   - Add new project cards

### Modify Styling

Edit `assets/css/style.css` or work with SCSS files in `assets/scss/`:
- Change color scheme
- Adjust typography
- Modify spacing and layout
- Customize animations

### Update Social Links

Edit social media links in the hero section (line 62-66):
```html
<a href="your-twitter-url" class="twitter"><i class="bx bxl-twitter"></i></a>
<a href="your-facebook-url" class="facebook"><i class="bx bxl-facebook"></i></a>
<a href="your-instagram-url" class="instagram"><i class="bx bxl-instagram"></i></a>
<a href="your-linkedin-url" class="linkedin"><i class="bx bxl-linkedin"></i></a>
```

---

## 📱 Responsive Design

The portfolio is fully responsive with breakpoints for:
- **Mobile**: < 576px
- **Tablet**: 576px - 991px
- **Desktop**: > 992px

Features mobile-optimized navigation with hamburger menu.

---

## 🌐 Browser Compatibility

Tested and compatible with:
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Opera (latest)

---

## 📊 Features in Detail

### Smooth Scrolling
- One-page navigation with smooth scroll
- Active section highlighting in navbar
- Mobile-friendly navigation toggle

### Animations
- AOS (Animate On Scroll) for entrance animations
- Typed.js for dynamic text effects
- Hover effects on portfolio items

### Project Pages
Each project has a dedicated detail page with:
- Project overview
- Technologies used
- Screenshots/demos
- Live links and source code (if applicable)

### Contact Form
Integrated contact form with:
- Name, email, subject, message fields
- HTML5 validation
- Form submission handler in `/forms/` directory

---

## 🚀 Deployment

### GitHub Pages
1. Go to repository settings
2. Navigate to Pages section
3. Select main branch as source
4. Site will be published at: `https://rindangalam.github.io/Rindang-Alam-Resume/`

### Netlify
1. Connect GitHub repository
2. Build command: (none - static site)
3. Publish directory: `/`
4. Deploy

### Vercel
```bash
vercel --prod
```

---

## 📝 License

Template: [MyResume by BootstrapMade](https://bootstrapmade.com/free-html-bootstrap-template-my-resume/)  
License: [BootstrapMade License](https://bootstrapmade.com/license/)

Content and customization: Personal portfolio of Rindang Alam Nur Muhammad

---

## 👤 Author

**Rindang Alam Nur Muhammad**

- **Role**: UI/UX Designer & Full-Stack Web Developer
- **Location**: Padang, Indonesia
- **Email**: ajoalam375@gmail.com
- **Phone**: +62 838 1201 371

### Connect with Me
- **GitHub**: [@rindangalam](https://github.com/rindangalam)
- **Instagram**: [@aj04lam](https://www.instagram.com/aj04lam/)
- **Twitter**: [@aj04lam](https://twitter.com/aj04lam)
- **Facebook**: [Profile](https://www.facebook.com/profile.php?id=100093087051593)

---

## 🎯 Professional Services

Available for:
- Full-stack web development (Laravel, PHP, JavaScript)
- UI/UX design and prototyping
- System analysis and architecture
- Freelance projects
- Technical consultation

---

## 🙏 Credits

- **Template**: MyResume by [BootstrapMade](https://bootstrapmade.com/)
- **Bootstrap**: [getbootstrap.com](https://getbootstrap.com/)
- **Icons**: [Bootstrap Icons](https://icons.getbootstrap.com/), [Boxicons](https://boxicons.com/)
- **Animations**: [AOS](https://michalsnik.github.io/aos/)
- **Fonts**: [Google Fonts](https://fonts.google.com/)

---

## 📧 Contact

For collaboration, project inquiries, or freelance opportunities:
- **Email**: ajoalam375@gmail.com
- **WhatsApp**: +62 838 1201 371
- **Location**: Padang, West Sumatra, Indonesia

---

*"Jangan Menunggu Sempurna Untuk Memulai Sesuatu, Tapi Jalanilah Walaupun itu BURIK" - Om Jon IQ7*
