# Adarsh Kumar — Portfolio Website

Personal portfolio website for **Adarsh Kumar**, an aspiring developer and college
student at ADGIPS (Dr Akhilesh Das Gupta Institute of Professional Studies),
Greater Delhi Area, building with Python & JavaScript and open to internships.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

## About the site

A fast, dependency-free static site — no build step, no frameworks, no CDNs.
Everything is hand-written HTML, CSS, and vanilla JavaScript.

**Sections:**

- **Hero** — name, tagline, and links to GitHub / LinkedIn, with an
  “Open to internships” status
- **About** — background and quick facts
- **Skills** — Python, JavaScript, HTML5, CSS3, Git, GitHub, REST APIs
- **Projects** — cards for each project with tech tags and links:
  - 🎯 [Study Focus Timer](https://github.com/adarshkummarfr/study-focus-timer)
    ([live demo](https://adarshkummarfr.github.io/study-focus-timer/))
  - 💸 [Expense Tracker CLI](https://github.com/adarshkummarfr/expense-tracker-cli)
  - 🔍 [GitHub Profile Analyzer](https://github.com/adarshkummarfr/github-profile-analyzer)
- **Open to Internships** — call-to-action with LinkedIn / GitHub links
- **Footer** — GitHub, LinkedIn, and Instagram links

**Design & features:**

- Dark theme matching my other profiles — deep navy (`#0f1226`) with a teal
  accent (`#38e1c6`)
- Fully responsive, with a mobile navigation menu
- Accessible: semantic HTML, skip-to-content link, visible focus states,
  ARIA labels where needed, and `prefers-reduced-motion` support
- Smooth scrolling and subtle reveal-on-scroll animations
  (IntersectionObserver; content is never hidden if JavaScript is off)

## Project structure

```
portfolio-website/
├── index.html   # Page structure and content
├── styles.css   # Dark theme, layout, responsive design
├── script.js    # Mobile nav, reveal-on-scroll, footer year
└── README.md    # This file
```

## Running locally

Just open `index.html` in a browser, or serve it:

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

## Deployment (GitHub Pages)

This site is designed to be deployed with **GitHub Pages** from a public
repository (e.g. `portfolio-website`):

1. Push these files to the repository's `main` branch.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **`main`** and folder **`/ (root)`**, then **Save**.
5. The site will be published at
   `https://adarshkummarfr.github.io/portfolio-website/`
   (it can take a minute or two to go live the first time).
6. Optionally, set that URL as the repository's website in the **About**
   section, and add it to my GitHub profile, LinkedIn, and Instagram bio.

Because there is no build step, every push to `main` redeploys the site
automatically.

## Connect

- GitHub: https://github.com/adarshkummarfr
- LinkedIn: https://www.linkedin.com/in/adarsh-kumar-1b7a11342/
- Instagram: https://www.instagram.com/aint.adarsh
