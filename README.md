# Nova Gaming - Interactive Gaming Website

<div align="center">
  <br />
    <img width="1899" height="928" alt="image" src="https://github.com/user-attachments/assets/9bd3411c-8e86-4d4d-9122-d8461b8ca320" />

  </a>
  <br />

  <div>
    <img src="https://img.shields.io/badge/-React_JS-black?style=for-the-badge&logoColor=white&logo=react&color=61DAFB" alt="React.js" />
    <img src="https://img.shields.io/badge/-GSAP-black?style=for-the-badge&logoColor=white&logo=greensock&color=88CE02" alt="GSAP" />
    <img src="https://img.shields.io/badge/-Tailwind_CSS-black?style=for-the-badge&logoColor=white&logo=tailwindcss&color=06B6D4" alt="Tailwind CSS" />
  </div>

  <h3 align="center">Nova Gaming - Interactive Gaming Website</h3>
</div>

---

## 📋 Table of Contents

1. 🎮 [Introduction](#introduction)
2. ⚙️ [Tech Stack](#tech-stack)
3. 🔥 [Features](#features)
4. 🚀 [Quick Start](#quick-start)
5. 🕸️ [Code Snippets](#code-snippets)
6. 🔗 [Assets](#assets)
7. 📧 [Contact](#contact)

---

## 🎮 Introduction

Nova Gaming is a modern, interactive gaming website built with **React** and **Tailwind CSS**. Featuring immersive video backgrounds, scroll-triggered animations, and interactive components, Nova Gaming is perfect for showcasing games, streams, and gaming content in an engaging, professional style.  

This project is fully **customizable**, and all assets can be replaced with your own content for a completely unique experience.

---

## ⚙️ Tech Stack

- **React.js** – Frontend framework  
- **Tailwind CSS** – Styling and responsive design  
- **GSAP** – Smooth animations and scroll effects  
- **Vite** – Fast development server and build tool  
- **JavaScript, HTML, CSS** – Core web technologies  

---

## 🔥 Features

- Immersive **hero section with video background**  
- Scroll-triggered animations for interactive gameplay presentation  
- **3D hover effects** for game highlights and cards  
- **Responsive design** for desktop, tablet, and mobile  
- Smooth UI/UX with modern transitions  
- Fully modular **React components** for easy updates  
- Easy to replace images, videos, and text  

---

## 🚀 Quick Start

**Prerequisites**

- [Git](https://git-scm.com/)
- [Node.js](https://nodejs.org/en/)
- npm (comes with Node.js)

**Clone the repository**

```bash
git clone https://github.com/Siddscell/NovaGaming.git
cd NovaGaming
````

**Install dependencies**

```bash
npm install
```

**Run the project**

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

---

## 🕸️ Code Snippets

Example of GSAP animations in `Hero.jsx`:

```javascript
import { useEffect, useRef } from "react";
import gsap from "gsap";

const Hero = () => {
  const heroRef = useRef();

  useEffect(() => {
    gsap.from(heroRef.current, { opacity: 0, y: -50, duration: 1 });
  }, []);

  return (
    <section ref={heroRef} className="hero-section">
      <h1>Nova Gaming</h1>
    </section>
  );
};

export default Hero;
```

---

## 🔗 Assets

* Replace all placeholder assets (images, videos, fonts) with your own for a fully unique website.
* Public folder structure:

```
public/
├─ img/      # Screenshots, thumbnails, hero images
├─ videos/   # Backgrounds, trailers, gameplay videos
└─ fonts/    # Custom gaming fonts
```

---

## 📧 Contact

For questions or support:
**Email:** [siddhantpatil560@gmail.com](mailto:siddhantpatil560@gmail.com)

---

Made with ❤️ by **Siddhant Patil**

