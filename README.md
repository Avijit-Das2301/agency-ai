# 🌟 Modern Agency Website

A fully responsive, animated digital agency website built with **React.js**, **Tailwind CSS**, and **Framer Motion**. Features a beautiful dark/light theme toggle, smooth scroll animations, interactive hover effects, and a functional contact form with email integration.

![React](https://img.shields.io/badge/React-18+-61DAFB?style=for-the-badge&logo=react&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?style=for-the-badge&logo=framer&logoColor=white)

## 🚀 Live Demo

[View Live Demo](https://agency-ai-eosin-psi.vercel.app/) <!-- Replace with your deployment URL -->

## ✨ Features

- **🌓 Dark/Light Theme Toggle** - System preference detection with localStorage persistence
- **📱 Fully Responsive Design** - Optimized for all devices
- **🎭 Smooth Animations** - Framer Motion entrance and scroll animations
- **🖱️ Interactive Effects** - Animated cursor and dynamic hover effects
- **🍔 Mobile Navigation** - Responsive hamburger menu
- **📧 Contact Form** - Functional form with email integration
- **⚡ Fast Performance** - Built with Vite for optimal speed

### 🏗️ Sections

- **Navigation** - Logo, menu links, theme toggle
- **Hero** - Animated welcome message and main image
- **Trusted Companies** - Client logo showcase
- **Services** - Interactive cards with hover effects
- **Portfolio** - Latest work showcase
- **Team** - Member profiles with photos
- **Contact** - Form with validation
- **Footer** - Newsletter and social links

## 🛠️ Tech Stack

| Technology          | Purpose              |
| ------------------- | -------------------- |
| **React.js**        | Frontend Framework   |
| **Vite**            | Build Tool           |
| **Tailwind CSS**    | Styling              |
| **Framer Motion**   | Animations           |
| **JavaScript ES6+** | Programming Language |

## 🚦 Quick Start

### Prerequisites

Ensure you have the following installed on your system:

```bash
Node.js >= 14.0.0
npm >= 6.0.0
```

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/yourusername/modern-agency-website.git
   cd modern-agency-website
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Start development server**

   ```bash
   npm run dev
   ```

4. **Open browser** - Navigate to `http://localhost:5174`

### Build & Deploy

```bash
npm run build    # Build for production
npm run preview  # Preview production build
```

## ⚙️ Customization

### Update Theme Colors

Edit `src/index.css`:

```css
@theme {
  --color-primary: #your-color;
}
```

### Replace Content

- **Services**: Edit `servicesData` array in `src/components/Services.jsx`
- **Team**: Update `teamData` in `src/assets/assets.js`
- **Images**: Replace files in `src/assets/images/` and update `assets.js`

### Email Setup

Configure contact form in `src/components/Contact.jsx` with your preferred email service (EmailJS, Netlify Forms, etc.)

## 📄 License

This project is licensed under the MIT License - see [LICENSE](LICENSE) file for details.
