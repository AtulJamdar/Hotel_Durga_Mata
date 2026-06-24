# Product Requirements Document
# Hotel Durgamata Apti – Website

**Version:** 1.0  
**Date:** June 2026  
**Prepared by:** Atul Jamdar  
**Contact:** Ganesh Sheth Parte – 8657546372  
**Instagram:** @hotel_durgamata_apti_pune  

---

## 1. Project Overview

Hotel Durgamata Apti is a local Maharashtrian non-veg restaurant located in the Balajinagar branch, Dhankawadi, Pune. The restaurant specializes in authentic Mutton, Chicken, and Veg thalis. It has a 4.4 Google rating (183 reviews) and is known for value-for-money homestyle food.

**Goal:** Build a simple, fast, mobile-first website that:
1. Showcases the full menu with prices
2. Drives WhatsApp inquiries and table bookings
3. Builds credibility with reviews and photos
4. Ranks on Google for "mutton thali Pune", "chicken thali Dhankawadi" etc.

---

## 2. Target Users

- Working professionals & families in Dhankawadi / Balajinagar / Katraj area, Pune
- People searching for non-veg thali restaurants near them on Google Maps / Google Search
- Local office groups looking for lunch/dinner options

---

## 3. Business Goals

- Increase walk-in customers through online discovery
- Enable table reservation via WhatsApp (no complex booking system needed)
- Establish a credible web presence to support future Google Ads
- Showcase menu clearly so customers arrive knowing what to order

---

## 4. Pages & Sections

### Single-page website (SPA) with smooth scroll sections:

| # | Section | Purpose |
|---|---------|---------|
| 1 | Hero | Name, tagline, CTA buttons (WhatsApp / View Menu) |
| 2 | About | Brief story, location, timings, vibe |
| 3 | Menu | Full menu with categories (Mutton / Chicken / Veg / À la carte) |
| 4 | Gallery | 4–6 food photos (placeholder if real photos not available) |
| 5 | Reviews | 3 highlighted Google reviews |
| 6 | Contact & Booking | WhatsApp CTA, address, Google Maps embed, phone number |
| 7 | Footer | Social links, quick links, copyright |

---

## 5. Full Menu Data (Source: Restaurant Menu Photos)

### 🐑 Mutton Thalis

| Item | Price | Type |
|------|-------|------|
| दुर्गामाता स्पेशल मटण थाळी (Durgamata Special Mutton Thali) | ₹600 | Thali |
| स्पेशल मटण झणझणीत थाळी (Special Mutton Spicy Thali) | ₹500 | Thali – Unlimited |
| मटण काळ/मसाला थाळी (Mutton Kala Masala Thali) | ₹450 | Thali |
| मटण थाळी (Mutton Thali) | ₹400 | Thali – Unlimited |

### 🐑 Mutton À la Carte

| Item | Price |
|------|-------|
| स्पेशल मटण ड्राय (Special Mutton Dry) | ₹300 |
| काळ्या मसाल्यातील मटण (Mutton in Black Masala) | ₹250 |
| मटण फ्राय (Mutton Fry) | ₹250 |

### 🍗 Chicken Thalis

| Item | Price | Type |
|------|-------|------|
| स्पेशल चिकन थाळी (Special Chicken Thali) | ₹300 | Thali – Unlimited |
| चिकन काळा मसाला थाळी (Chicken Kala Masala Thali) | ₹280 | Thali |
| चिकन थाळी (Chicken Thali) | ₹250 | Thali – Unlimited |

### 🥦 Veg Thali

| Item | Price | Type |
|------|-------|------|
| स्पेशल व्हेज थाळी (Special Veg Thali) | ₹200 | Thali – Unlimited |

### 🍗 Chicken À la Carte

| Item | Price |
|------|-------|
| चिकन फ्राय (Chicken Fry) | ₹180 |
| चिकन काळ (Chicken Kala) | ₹180 |

### 🥣 Sides / Add-ons

| Item | Price |
|------|-------|
| सोलकढी (Solkadhi) | ₹40 |
| तुपवाटी (Tup Wati / Ghee bowl) | ₹50 |
| भाकरी (Bhakri) | ₹30 |
| रोटी (Roti) | ₹30 |

---

## 6. Design Requirements

- **Tone:** Authentic, local, warm – NOT premium/fine-dining. This is a beloved neighborhood joint.
- **Language:** English primary, Marathi/Hindi menu names in romanized or Devanagari script alongside
- **Color inspiration:** Deep red (restaurant brand color), saffron/orange accents, warm off-white background
- **Typography:** Bold, readable, friendly – not serif/fancy
- **Mobile-first:** Most users will visit from phones
- **No complex animations** – fast load time is more important than fancy effects
- **WhatsApp CTA** must be prominent and sticky (floating button)

---

## 7. Key CTAs

1. **"Book a Table on WhatsApp"** → `https://wa.me/918657546372?text=Hi, I'd like to book a table at Hotel Durgamata Apti`
2. **"Call Now"** → `tel:+918657546372`
3. **"View Menu"** → smooth scroll to menu section
4. **"Get Directions"** → Google Maps link

---

## 8. SEO Keywords to Target

- mutton thali Pune
- chicken thali Dhankawadi
- Maharashtrian restaurant Balajinagar Pune
- best mutton thali near me Pune
- Hotel Durgamata Apti Pune

---

## 9. Technical Requirements

- Pure HTML + CSS + JS (no framework needed – keep it simple for hosting)
- OR Next.js if client wants easy future updates
- Google Maps embed for location
- WhatsApp floating button
- Mobile responsive
- Fast load (no heavy libraries)
- Meta tags for SEO (title, description, OG tags)

---

## 10. What's Out of Scope (v1)

- Online ordering / payment
- User accounts or loyalty program
- CMS / admin panel
- Blog

---

## 11. Success Metrics

- Website loads in under 3 seconds on mobile
- WhatsApp button visible without scrolling on mobile
- All menu items visible and readable on mobile
- Google Maps embed working
- Contact number clickable on mobile