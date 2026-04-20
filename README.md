# IDEANET Company Profile Website

Production-ready website untuk PT. Infrastruktur Digital Indonesia.
Built across 4 design iterations + 1 consolidation pass.

## Folder Structure

```
ideanet_site/
├── index.html                    # Main file (225 KB, 4,073 lines)
├── README.md                     # This file
└── assets/
    ├── logo/
    │   └── ideanet-logo.png     # Official logo extracted from PPTX
    ├── solutions/                # 14 visuals for Applicable Solutions section
    └── customers/                # 64 customer logos across 5 sectors
        ├── hotels/               # 14 — Hotels & Villas
        ├── apartments/           # 11 — Apartments, Residences, Offices
        ├── fnb/                  # 8 — Food & Beverages
        ├── govt/                 # 6 — Governments
        └── groups/               # 25 — Groups, Retailers, Manufacturers, Finance
```

## Quick Start

1. **Local preview**: Buka `index.html` di browser. Folder `assets/` harus sejajar.
2. **Deploy**: Upload seluruh folder ke Netlify/Vercel/GitHub Pages/cPanel.

## Sections (Scroll Order)

1. Navigation (sticky, EN/ID switcher, real logo)
2. Hero (animated network topology)
3. Carriers strip
4. Core Products (bento grid, 5 pillars)
5. Applicable Solutions (6 tabs)
6. **🆕 Customer Portfolio** (5 sectors, 64 logos with marquee animation)
7. Storytelling (3 chapters)
8. Partner Ecosystem
9. CTA
10. Footer

## Customer Portfolio (Iteration 5)

Bikebear-inspired infinite-scroll marquee, adapted to IDEANET brand theme.

| Sector | Customer Count | Rows | Animation Speed |
|--------|----------------|------|-----------------|
| Hotels & Villas | 14 | 2 | 28s / 32s |
| Apartments & Offices | 11 | 2 | 28s / 32s |
| Food & Beverages | 8 | 1 | 28s |
| Governments | 6 | 1 | 28s |
| Groups & Enterprises | 25 | 3 | 28s / 32s / 25s |

**Features:**
- Tab-switched per sector (keyboard arrow navigation enabled)
- Alternating row direction (odd rows scroll left, even rows scroll right) for visual rhythm
- Hover pause on entire row
- Individual logo hover: scale up + shadow + grayscale removal
- Full-width bleed with fade gradients left/right
- Responsive: smaller circles on mobile (96px instead of 120px) with faster animation
- Trust statement strip: 500+ customers / 11 cities / 10+ yrs avg relationship + CTA

## Applicable Solutions (Iteration 4)

6-tab explorer berdasarkan PPTX slides 21-38:

| Tab | Sub-solutions | Source |
|-----|---------------|--------|
| Smart Hospital | Digital Signage, AI Digital Human, Wayfinding, AI Visitor Analytics, Device Mgmt, Contactless Attendance, E-Ink Display | Slides 25-32 |
| IDEA SENSE | Smart Doorlock, HVAC, Lighting, AI CCTV, Access Control, Asset Tracking, Parking, Display, Command Center | Slides 33-34 |
| IDEA+ IPTV | Digital TV, OTT Streaming, Hotel Info, In-Room Ordering, Emergency, Hospital Features | Slides 23-24 |
| Smart Ship | VSAT, IoT Monitoring, WiFi Onboard, CCTV, NMS, ICT Integration | Slides 35-36 |
| Smart Education | Classroom, E-Learning, Internet, Cloud, Campus, Attendance, Hybrid, IoT | Slides 37-38 |
| Professional & Managed | Consulting, Implementation, Migration, Re-Eng, Relocation, O&M, SoW/BYOD, Licensing, Capex→Opex | Slides 21-22 |

## ⚠️ Client-Confirmation Items

### ✅ COMPLETED
- **Logo**: Official IDEANET logo terpasang di nav & footer (white filter di footer untuk dark bg)
- **Content**: Semua 6 Applicable Solutions dengan sub-features dari PPTX

### PENDING
1. **Partner list**: Cisco/Juniper/Fortinet/Palo Alto/HPE/Dell/Starlink/Zoom adalah placeholder, konfirmasi dengan IDEANET
2. **Chapter 1 data**: 7.2 vendors, 43%, 3.8x adalah placeholder, ganti dengan data valid
3. **Customer names di dashboard**: Hyatt, Pakubuwono, Kota Kasablanka, RS Hermina — konfirmasi NDA
4. **Solution visuals**: Stock/PPTX images saat ini OK untuk launch, upgrade ke foto deployment real untuk production polish
5. **Certifications**: ISO 27001/APJII/TIER III — konfirmasi yang sesungguhnya dimiliki
6. **Social media**: Links masih `href="#"`, isi URL asli
7. **Contact verification**: (021) 150188, WA +62 811-1995-8899, Sales +62 811-8809-8855 masih aktif?

## Features

- Scroll progress bar
- Word-by-word hero reveal
- IntersectionObserver section reveals
- Counter animations (500+, 1,200+, 11, 98%+)
- Live-updating dashboard numbers
- Animated network topology SVG
- Tab-switched Applicable Solutions (keyboard navigable)
- EN/ID language switcher (~280 translation keys, localStorage persisted)
- Mobile drawer with Escape key support
- Smooth scroll anchors
- Tactile hover states
- Prefers-reduced-motion respected

## Technical

- **File**: 225 KB HTML, 4,073 lines
- **Folder**: 9.9 MB total (79 asset files)
- **Deps**: Google Fonts CDN only
- **Build**: None needed (vanilla JS)
- **Breakpoints**: 1100/1000/900/800/700/640/600px
- **i18n**: 300+ keys × EN/ID
- **CSS**: 483 balanced braces, 7 style blocks
- **Animations**: CSS-only marquee (GPU-accelerated `transform: translateX`)

## Browser Support

Chrome 90+, Firefox 88+, Safari 14+, Edge 90+

## CSS Variables (Customization)

```css
:root {
  --id-blue-deep: #001748;
  --id-blue-primary: #184C9E;
  --id-blue-tint: #CCE2FF;
  --id-blue-tint-2: #EEF4FF;
}
```

## Default Language Change

Untuk set Indonesian sebagai default, edit di `<script>` block:

```javascript
// Tambahkan di awal IIFE:
if (!localStorage.getItem('ideanet-lang')) {
  localStorage.setItem('ideanet-lang', 'id');
}
```

## Known Limitations

- Images tidak WebP (bisa di-convert untuk hemat bandwidth, `loading="lazy"` sudah ada)
- SEO basic (perlu Open Graph, Twitter Card, JSON-LD untuk production)
- No analytics hook (integrate GA4/Plausible)
- Newsletter form visual-only (belum connected)
- No CMS (content hard-coded)
- Real device testing belum (iOS Safari + Android Chrome)
- Full a11y audit pending (Lighthouse + axe + screen reader)

## Iteration Log

- **Iteration 1**: Hero network topology + bento product grid + partner ecosystem
- **Iteration 2**: Storytelling 3-chapter + realistic product dashboards + polished footer
- **Iteration 3**: Scroll animations + floating TOC + tactile hovers + mobile responsive
- **Consolidation**: Single HTML, production-ready, validated
- **Iteration 4**: Applicable Solutions (6 tabs, ~40+ sub-features) + real logo + asset extraction + full i18n
- **Iteration 5**: Customer Portfolio marquee (5 sectors, 64 logos, Bikebear-inspired infinite scroll animation)

---

**Last updated**: Iteration 5 complete
