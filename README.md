<div align="center">

<img src="assets/img/og.png" width="100%" alt="ali-maruf.github.io preview">

# 🌐 ali-maruf.github.io

**Ali Maruf's personal site:** products, systems, video, selling.

[**🔗 Visit the site →**](https://ali-maruf.github.io)

![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JS-~4%20KB-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Build](https://img.shields.io/badge/build%20step-none-22c55e?style=flat-square)
![GitHub Pages](https://img.shields.io/badge/hosted%20on-GitHub%20Pages-222222?style=flat-square&logo=githubpages&logoColor=white)

</div>

---

Plain HTML, CSS and about 4 KB of JavaScript. There's no build step: push it and it's live. ⚡

## 🚀 Run it locally

**You need:** Python 3 (on Windows use `python` instead of `python3`).

1. **Clone**
   ```bash
   git clone https://github.com/ali-maruf/ali-maruf.github.io.git
   cd ali-maruf.github.io
   ```
2. **Serve**
   ```bash
   python3 -m http.server 4173
   ```
3. **Open** 👉 <http://localhost:4173>

## 📤 Publish on GitHub Pages

1. Create a public repo named exactly `ali-maruf.github.io`.
2. Push this folder to `main`.
3. Go to **Settings → Pages → Build and deployment**, choose **Deploy from a branch**, then `main` / `root`.
4. 🎉 The site goes live at <https://ali-maruf.github.io> within a minute or two.

## 🖼️ Swap a placeholder for a real screenshot

Every tinted block is a `.shot`. Put an `<img>` inside it:

```html
<div class="shot" data-label="">
  <img src="/assets/img/digibikri.webp" width="1600" height="1000" alt="DigiBikri home page" loading="lazy" decoding="async">
</div>
```

- 📐 Export at **1600×1000** (16:10) for list and grid items, and **1920×1080** for case-page heroes. Use WebP or AVIF, under 150 KB each.
- 🧹 Remove `data-label` once there's a real image.
- 🪄 For the startup list, the image goes inside `.row-shot`. The hover preview copies it automatically.

## ➕ Add a startup

1. Copy a `<li>` in the `#work` list in `index.html`.
2. Copy a folder in `work/` and edit its text.
3. Update the "Next project" link on the case page before it, and add the URL to `sitemap.xml`.

## 🎨 Brand rules

| | Rule |
|---|---|
| 🟣 | One accent color, `#7B5CFF` (tokens on `:root` in `assets/css/site.css`) |
| ⏺️ | The accent period after the name is the brand mark. Headings end with it. |
| 🪟 | Glass is used only for the nav, the hover preview and the contact card |
| ⬜ | One radius: `18px` |
| 🔤 | Mono labels follow the format `YEAR — STATUS` |

## 🗂️ Structure

```
├── index.html          🏠 home + startup list
├── work/               📁 case pages (atlas, auteur, bachao, dhakahype, digibikri)
├── cv/                 📄 CV page
├── contact/            ✉️ contact page
├── 404.html            🚧 not-found page
├── assets/
│   ├── css/            🎨 site styles
│   ├── js/             ⚙️ ~4 KB of JavaScript
│   └── img/            🖼️ images, icons, portrait
├── sitemap.xml
└── robots.txt
```
