# 🎨 Modern Art Gallery

An interactive, responsive, and visually engaging **digital art gallery** built with HTML, CSS, and JavaScript.  
It features category-based filtering, a dynamic masonry-style grid, and a lightbox with navigation and thumbnail previews.

---

## 📑 Table of Contents
- [Introduction](#-introduction)  
- [Features](#-features)  
- [Installation](#-installation)  
- [Usage](#-usage)  
- [Project Structure](#-project-structure)  
- [Configuration](#-configuration)  
- [Dependencies](#-dependencies)  
- [Examples](#-examples)  
- [Troubleshooting](#-troubleshooting)  
- [Contributors](#-contributors)  
- [License](#-license)  

---

## 🌟 Introduction
**Modern Art Gallery** is a web-based gallery designed to showcase **digital art, photography, and creative works**.  
It allows users to filter artworks by category, view them in a stylish masonry grid, and explore them using an immersive lightbox viewer.

---

## ✨ Features
- 🎨 **Masonry Grid Layout** with dynamic row spans for a natural artistic feel.  
- 🔎 **Filter System** to view works by category (Digital, Photography, Abstract, Nature, City).  
- 🖼️ **Lightbox Viewer** with image zoom animations, captions, and smooth transitions.  
- ⬅️➡️ **Navigation Controls** (prev/next, keyboard arrow keys).  
- 🖱️ **Thumbnail Strip** for quick navigation between artworks.  
- 📱 **Responsive Design** optimized for desktop, tablet, and mobile.  
- 🎬 **Animations & Effects** for gallery items, hover states, and transitions.  

---

## ⚙️ Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/modern-art-gallery.git
   ```
2. Navigate into the project folder:
   ```bash
   cd modern-art-gallery
   ```
3. Place your **images** inside the `images/` directory.  
   - Example: `images/digitalart1.jpg`, `images/nature1.jpg`, etc.  

4. Open `index.html` in your browser. 🚀  

---

## 🖥️ Usage
- Use the **filter buttons** to display artworks by category.  
- Click on any image to open it in the **lightbox viewer**.  
- Navigate using:
  - Arrow buttons (Prev/Next)  
  - Keyboard (`←`, `→`, `Esc`)  
  - Thumbnail strip  

---

## 📂 Project Structure
```
modern-art-gallery/
│── index.html       # Main entry point
│── images/          # Image assets (digital, photography, nature, city, abstract)
│── README.md        # Documentation
```

*(Optional: You can split CSS and JS into separate files for better organization.)*

---

## 🔧 Configuration
You can update the **gallery data** in the `index.html` script section:  
```js
const galleryData = [
  { id: 1, src: "images/digitalart1.jpg", alt: "Neon Dreams", category: "digital" },
  { id: 2, src: "images/photography1.jpg", alt: "Urban Reflections", category: "photography" },
  // Add more works...
];
```

- **`src`** → Image path  
- **`alt`** → Title / Caption of the artwork  
- **`category`** → Used for filtering  

---

## 📦 Dependencies
- [Font Awesome](https://cdnjs.com/libraries/font-awesome) (for navigation icons).  
  ```html
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
  ```
- No other external dependencies.  

---

## 🎬 Examples
- 🖼️ Masonry grid auto-fills with artworks.  
- 🔎 Clicking an image opens a full lightbox view.  
- 🎛️ Filter buttons instantly reload the gallery by category.  
- 📱 Works seamlessly across devices.  

---

## 🛠️ Troubleshooting
- **Images not loading?**  
  - Ensure the `images/` directory exists and paths in `galleryData` are correct.  
- **Lightbox not working?**  
  - Check JavaScript console for errors.  
  - Verify that `DOMContentLoaded` properly initializes the gallery.  

---

## 👨‍💻 Contributors
- **Shariq Farooq** – Developer & Curator  

---

## 📜 License
This project is licensed under the **MIT License** – feel free to use, modify, and distribute.  
