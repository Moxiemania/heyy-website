# Heyy website pages

Static HTML/CSS pages for heyy.io. Each page lives in its own folder with its own `index.html`, styles and assets.

```
industries/
  banking/              AI Employees for Banking
    index-photo.html    full-width photo hero (current version)
    index.html          earlier version with the chat card over the photo
  finance-insurance/    AI Employees for Finance & Insurance
  health-wellness/      AI Employees for Health & Wellness
  ecommerce/            AI Employees for E-commerce
  education/            AI Employees for Education
  real-estate/          AI Employees for Real Estate
  government/           AI Employees for Government
compare/
  heyy-vs-chatbase/     Heyy vs Chatbase (Chatbase alternative)
```

## Preview locally

From this folder:

```bash
python3 -m http.server 8780
```

Then open:

- http://localhost:8780/industries/banking/index-photo.html
- http://localhost:8780/industries/finance-insurance/ (also health-wellness, ecommerce, education, real-estate, government)
- http://localhost:8780/compare/heyy-vs-chatbase/

## Adding a page

- Industry pages go in `industries/<industry>/`. The five newer ones share the Banking layout and `styles.css`; only copy, hero photo and UI cards differ
- Comparison pages go in `compare/heyy-vs-<competitor>/`
- Draft images go in an `assets/hero-options/` folder, which git ignores
