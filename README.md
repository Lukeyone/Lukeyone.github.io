# Lachlan McDonald — Portfolio

Source for [lukeyone.github.io](https://lukeyone.github.io), a static portfolio focused on applied AI, machine learning, scientific data, data engineering and software engineering.

## What's on the site

- **Featured:** Assess Swift AI (secure lending assessment, private with case study) and LeadPulse (AI-visibility lead research, public).
- **Projects grid** (filterable by AI, Data & ML, Software, Research, Commercial): Event Organiser, Credit Assessment AI, Crowdfunding Success Predictor, Australian Supermarket Duopoly Analysis, CubeCoder VR, Peak Phosphorus research, four ML research studies and six confidential commercial systems.
- **Experience, skills, principles, education and contact.**

## Evidence rules

Portfolio claims follow these rules:

1. Repository descriptions are based on the latest visible GitHub version, not planned or unpushed local work.
2. Private commercial work is described without exposing source, credentials, infrastructure identifiers or customer data.
3. Academic metrics identify the documented experiment and retain material limitations.
4. Synthetic data is labelled as synthetic.
5. AI-assisted systems are presented as decision support with human review, not autonomous consequential decision-making.

## Structure

```text
.
├── index.html                   # homepage (all content is static HTML)
├── home.css / home.js           # homepage design system, theme toggle, project filters
├── assess-swift-case-study.html # case studies and research archive
├── ml-research.html
├── phosphorus-research.html
├── research.html
├── styles-*.css, case-study.css, script.js  # styles and script for the case-study pages
├── 404.html, sitemap.xml, robots.txt, favicon.svg
```

## Updating content

All homepage content lives directly in `index.html`, so it shows without JavaScript and search engines see it. To add a project, copy one `<article class="card">` in the `#projects` grid and set its `data-tags` to any of `ai`, `ml`, `software`, `research`, `commercial` so the filters pick it up.

## Hosting

The site is served free by GitHub Pages from the `main` branch. To use a custom domain, add a `CNAME` file with the domain and point the domain's DNS at GitHub Pages (Settings → Pages).

## Local preview

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Contact

- [LinkedIn](https://www.linkedin.com/in/lachlanmcdonaldtech)
- [GitHub](https://github.com/Lukeyone)
- [lachlanmcdonald2000@gmail.com](mailto:lachlanmcdonald2000@gmail.com)
