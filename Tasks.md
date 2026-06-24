# Task Breakdown – Hotel Durgamata Apti Website
# For use with Antigravity AI

**Project:** Hotel Durgamata Apti – Local Restaurant Website  
**Stack:** HTML + CSS + Vanilla JS (single file or 3-file structure)  
**Total Tasks:** 8

---

## TASK 1 – Project Setup & Base HTML Structure

**Goal:** Create the base HTML file with all sections as empty shells, correct meta tags, and fonts loaded.

**Deliverable:** `index.html` with:
- `<head>` with title, description meta, OG tags, viewport, Google Fonts link
- Sections: `#hero`, `#about`, `#menu`, `#gallery`, `#reviews`, `#contact`
- `<footer>`
- Empty `<style>` and `<script>` blocks (or separate files)

**No styling yet. Just correct semantic structure.**

---

## TASK 2 – Design Tokens & Global CSS

**Goal:** Define the visual identity of the site in CSS variables and global styles.

**Deliverable:** CSS block or `styles.css` with:
- CSS variables: `--red: #C0392B`, `--saffron: #E67E22`, `--cream: #FFF8F0`, `--dark: #1A1A1A`, `--text: #333`
- Font setup (Google Fonts: Poppins for body, or similar)
- Base reset: margin, padding, box-sizing
- Body background, font defaults
- Reusable utility classes: `.section-title`, `.btn-primary`, `.btn-whatsapp`, `.container`

---

## TASK 3 – Navbar

**Goal:** Build sticky top navigation.

**Deliverable:**
- Logo: "🍽 Hotel Durgamata Apti" in text (no image needed)
- Nav links: Home | Menu | About | Contact
- Hamburger menu for mobile (JS toggle)
- Sticky on scroll with slight shadow
- Background: deep red (`#C0392B`), text: white

---

## TASK 4 – Hero Section

**Goal:** First impression. Bold, local, appetizing.

**Deliverable:**
- Headline: "Pune's Favourite Mutton Thali"
- Subheading: "Authentic Maharashtrian Non-Veg Thalis | Balajinagar, Pune"
- 2 CTA buttons: "📋 View Menu" (scrolls to menu) + "💬 Book on WhatsApp" (opens wa.me link)
- Background: deep red gradient OR a food photo overlay with dark overlay
- Rating badge: ⭐ 4.4 / 5 · 183 Reviews (Google)
- Price range: Starting ₹200

---

## TASK 5 – Menu Section

**Goal:** Show full menu clearly with prices. Organized by category with tabs or accordion.

**Deliverable:**
- Category tabs: Mutton Thali | Chicken Thali | Veg | À la Carte | Sides
- Each item as a card: Name (English + Marathi), Price in bold, "Unlimited" badge where applicable
- Menu data hardcoded from PRD menu table (see PRD.md Section 5)
- Mobile: single column cards
- Desktop: 2-column grid

**All menu items must come from PRD.md – do not invent items.**

---

## TASK 6 – About + Timings + Gallery

**Goal:** Brief intro and opening hours.

**Deliverable:**

**About sub-section:**
- 2–3 lines about the restaurant (use: "Homestyle Maharashtrian cooking since [year]. Loved for our kala masala and unlimited thalis.")
- USPs as icons: 🏠 Homestyle Taste | ♾ Unlimited Thalis | ₹ Value for Money | 📍 Balajinagar, Pune

**Timings:**
- Lunch: 12:00 PM – 3:30 PM
- Dinner: 7:00 PM – 11:00 PM (verify with client, placeholder for now)
- Days: Monday – Sunday

**Gallery:**
- 6 placeholder food image cards using a warm gradient + food emoji (🍖, 🍗, 🥘, 🍛, 🍞, 🥣)
- Caption below each: dish name
- Layout: 3x2 grid on desktop, 2x3 on mobile

---

## TASK 7 – Reviews + Contact + Map

**Goal:** Build trust and make it easy to reach the restaurant.

**Deliverable:**

**Reviews sub-section:**
- 3 hardcoded Google review cards (from PRD):
  1. Aparna (Local Guide): "Excellent food & great value for money! Must-visit for authentic Maharashtrian non-veg." ⭐⭐⭐⭐⭐
  2. Yogesh Surwase: "Very Good Taste... Staff also very Polite." ⭐⭐⭐⭐⭐
  3. Avinash Bandal: "This is a franchise hotel. The main branch is in Bhor, Pune." ⭐⭐⭐⭐
- Source label: "Reviews from Google"

**Contact sub-section:**
- Phone: 📞 086575 46372 (clickable `tel:` link)
- WhatsApp: big green button → `https://wa.me/918657546372`
- Address: FV85+W3C, Pune-Bengaluru Hwy, Balajinagar, Dhankawadi, Pune 411043
- Instagram: @hotel_durgamata_apti_pune
- Google Maps embed (iframe)

---

## TASK 8 – Footer + Floating WhatsApp Button + Final Polish

**Goal:** Complete the site and add conversion-boosting elements.

**Deliverable:**

**Floating WhatsApp button:**
- Fixed bottom-right, always visible
- Green circle with WhatsApp icon (SVG or emoji)
- Links to: `https://wa.me/918657546372?text=Hi, I want to book a table at Hotel Durgamata Apti`

**Footer:**
- Restaurant name + tagline
- Quick links: Menu | About | Contact
- Social: Instagram link
- © 2025 Hotel Durgamata Apti. All rights reserved.

**Final Polish:**
- Smooth scroll behavior
- Active nav link highlight on scroll
- All buttons have hover states
- Page tested on mobile viewport (375px)
- Meta description: "Hotel Durgamata Apti – Authentic Maharashtrian Mutton & Chicken Thalis in Balajinagar, Pune. Starting ₹200. Call 8657546372."

---

## File Structure (Final)

```
durgamata-website/
├── index.html
├── styles.css
├── script.js
└── README.md
```

---

## Notes for AI

- Do NOT invent menu items. All menu data is in PRD.md Section 5.
- Do NOT use placeholder lorem ipsum text – use real restaurant copy.
- WhatsApp number: **8657546372** (India +91 prefix in links)
- Instagram: **@hotel_durgamata_apti_pune**
- Location: **Balajinagar branch, Dhankawadi, Pune**
- This is a LOCAL restaurant – keep tone warm, direct, not premium.
- All prices are in Indian Rupees (₹).