# 🌸 Maternity Hospital Website Template

A soft, warm, pastel-themed maternity hospital landing page built with plain HTML, CSS & JavaScript.
Semantic, SEO-friendly, accessible, and ready to deploy on **Vercel**.

---

## 📁 Folder Structure

```
maternity-template/
├── index.html          ← Main HTML (all sections)
├── css/
│   └── style.css       ← All styles — pastel theme, responsive
├── js/
│   └── main.js         ← Minimal JS (nav, form, scroll)
├── images/
│   └── favicon.ico     ← Replace with hospital favicon
└── README.md
```

---

## ✏️ Placeholders to Replace

| Placeholder           | Replace With                             |
|-----------------------|------------------------------------------|
| `{{HOSPITAL_NAME}}`   | e.g. Aai Maternity & Women's Hospital    |
| `{{DOCTOR_NAME}}`     | e.g. Dr. Priya Desai                     |
| `{{DOCTOR_2_NAME}}`   | e.g. Dr. Suresh Nair                     |
| `{{PHONE_NUMBER}}`    | e.g. +91 98765 43210                     |
| `{{WHATSAPP_NUMBER}}` | e.g. 9876543210 (no +91, no spaces)      |
| `{{EMAIL}}`           | e.g. care@aaimaternity.in                |
| `{{ADDRESS}}`         | e.g. Survey No. 45, Near Civil Hospital  |
| `{{CITY}}`            | e.g. Ratnagiri                           |
| `{{YEAR}}`            | e.g. 2008 (year hospital was founded)    |
| `{{YEARS}}`           | e.g. 16 (years of experience)            |

---

## 🎨 Changing Brand Colour

Open `css/style.css` and update at the top:

```css
:root {
  --clr-primary:       #d4607a;   /* Rose pink — change this */
  --clr-primary-dark:  #b84f67;
  --clr-primary-light: #fdeef2;
  --clr-accent:        #f9a825;   /* Golden yellow accent */
  --clr-teal:          #4db6ac;   /* Calm teal secondary */
}
```

---

## 🗺️ Google Maps Embed

1. Go to [maps.google.com](https://maps.google.com)
2. Search the hospital address → Share → Embed a map → Copy HTML
3. Replace the `<iframe src="...">` in the `#contact` section

---

## 📋 Making the Form Work

Replace the JS demo handler in `main.js` with one of:

- **[Formspree](https://formspree.io)** — Add `action="https://formspree.io/f/YOUR_ID"` to `<form>`
- **[Netlify Forms](https://netlify.com)** — Add `netlify` attribute to `<form>`
- **[EmailJS](https://emailjs.com)** — Works well on Vercel, no backend needed

---

## 🚀 Deploy on Vercel

1. Push folder to a GitHub repo
2. Go to [vercel.com](https://vercel.com) → New Project → Import repo
3. No build settings needed — auto-detected as static HTML
4. Click Deploy ✅

---

## ✅ Pre-Client Checklist

- [ ] Replace all `{{PLACEHOLDERS}}`
- [ ] Add real doctor photos
- [ ] Add real clinic/facility photos in gallery
- [ ] Update Google Maps embed
- [ ] Set up real contact form
- [ ] Add favicon
- [ ] Update stats (deliveries, doctors, years)
- [ ] Replace testimonials with real patient reviews
- [ ] Test on mobile
- [ ] Update working hours

---

*This is a sample website template created for demonstration purposes.*
