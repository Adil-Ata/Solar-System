# 🪐 Solar Explorer

**An entire interactive solar system, built with nothing but HTML & CSS, with no JavaScript.**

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

- 🌍 **All 9 worlds:** Mercury through Neptune, plus Pluto, each with its own texture, color theme, and orbit
- 🌙 **Moons in orbit:** Earth's Moon, Mars' Deimos and Phobos, Jupiter's Galilean moons, Saturn's Titan, and more, all animating around their parent planet
- 🎛️ **Pure CSS navigation:** Planet switching, the 3D camera fly-through, and info panels are all powered by `:checked` radio inputs and sibling selectors, with zero JavaScript
- 📖 **Fact panels:** Click "Read More" on any planet for a deep dive into distance, discovery history, and fun facts
- 📱 **Mobile responsive:** The scene, side menu, and reading panel adapt down to phone-sized screens

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| HTML5 | Structure and content |
| CSS3 | 3D transforms, animations, and layout |
| Sass (SCSS) | Source styles that compile down to `style.css` |
| Font Awesome | Icons |

## 🚀 Running Locally

No build step is required to view the site. `style.css` is already compiled and checked in.

```bash
git clone https://github.com/Adil-Ata/Solar-System.git
cd Solar-System
```

Then open `template.html` in your browser, or serve it locally:

```bash
# Using Python
python -m http.server 5500

# Or use VS Code's Live Server extension
```

To edit `style.scss` instead of manually editing the compiled CSS, compile it with Dart Sass:

```bash
npm install -g sass
sass style.scss style.css --watch
```

## 📁 Project Structure

```text
Solar-System/
├── template.html    # Main page, markup for every planet, moon, and info panel
├── style.scss       # Source styles written in Sass
├── style.css        # Compiled styles loaded by template.html
├── template.haml    # Alternate Haml version of the markup for reference
├── LICENSE
└── README.md
```

## 🗺️ Roadmap

- [ ] Self-host planet textures instead of linking third-party image URLs
- [ ] Add a light and dark theme toggle
- [ ] Add keyboard navigation using arrow keys between planets

## 🙌 Credits

Made with ❤️ by **Adil Ata**

Planet fact-sheet content was adapted from public astronomy references such as NASA and IAU. Planet and moon textures are courtesy of [Solar System Scope](https://www.solarsystemscope.com/textures/) and NASA imagery.

## 📄 License

This project is licensed under the [MIT License](LICENSE).
