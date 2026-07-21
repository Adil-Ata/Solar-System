# 🪐 Solar Explorer

**An entire interactive solar system, built with nothing but HTML & CSS — no JavaScript.**

Click through all 8 planets and Pluto to watch the camera glide between them in 3D, complete with animated orbits, rotating textures, moons, and real facts about each world.

<p align="left">
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white">
  <img alt="CSS3" src="https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white">
  <img alt="Sass" src="https://img.shields.io/badge/Sass-CC6699?style=flat&logo=sass&logoColor=white">
  <img alt="No JavaScript" src="https://img.shields.io/badge/JavaScript-0%25-brightgreen?style=flat">
</p>

### 🔗 Live Demo

> **[View it live on Netlify](https://cosmic-orbitarium.netlify.app/)**

---

## ✨ Features

- 🌍 **All 9 worlds** — Mercury through Neptune, plus Pluto — each with its own texture, color theme, and orbit
- 🌙 **Moons in orbit** — Earth's Moon, Mars' Deimos & Phobos, Jupiter's Galilean moons, Saturn's Titan, and more, all animating around their parent planet
- 🎛️ **Pure CSS navigation** — planet switching, the 3D camera fly-through, and info panels are all powered by `:checked` radio inputs and sibling selectors — zero JavaScript
- 📖 **Fact panels** — click "Read More" on any planet for a deep-dive: distance, discovery history, and fun facts
- 📱 **Mobile responsive** — the scene, side menu, and reading panel adapt down to phone-sized screens

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| HTML5 | Structure & content |
| CSS3 | 3D transforms, animations, layout |
| Sass (SCSS) | Source styles — compiles down to `style.css` |
| Font Awesome | Icons |

## 🚀 Running Locally

No build step is required to view the site — `style.css` is already compiled and checked in.

```bash
git clone https://github.com/Adil-Ata/Solar-System.git
cd Solar-System
```

Then just open `template.html` in your browser, or serve it locally:

```bash
# using Python
python -m http.server 5500

# or using VS Code's Live Server extension
```

If you want to edit `style.scss` instead of hand-editing the compiled CSS, compile it with Dart Sass:

```bash
npm install -g sass
sass style.scss style.css --watch
```

## 📁 Project Structure

```
Solar-System/
├── template.html    # Main page — markup for every planet, moon & info panel
├── style.scss       # Source styles (Sass)
├── style.css        # Compiled styles actually loaded by template.html
├── template.haml    # Alternate Haml version of the markup (reference only)
└── README.md
```

## 🗺️ Roadmap

- [ ] Self-host planet textures instead of linking third-party image URLs
- [ ] Add a light/dark theme toggle
- [ ] Keyboard navigation (arrow keys between planets)

## 🙌 Credits

Made with ❤️ by **Adil Ata**

Planet fact-sheet content adapted from public astronomy references (NASA, IAU). Planet/moon textures courtesy of [Solar System Scope](https://www.solarsystemscope.com/textures/) and NASA imagery.

## 📄 License

This project is licensed under the [MIT License](LICENSE).
