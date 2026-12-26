# Studio Nine Salon — Demo Website

A complete, professional demo website for a hair and beauty salon, built for Muhammad Ali's website-client sprint. Sample salon name, prices, stylists and contact details are sample content, labelled "Demo website — sample content" on the site. Sample phone and WhatsApp: 0300-1234567. Prices are in Rs.

Live URL pattern: https://muhammadaliprofser.github.io/salon-demo/

> This demo is a static preview. The client's final website will be built on WordPress with hosting, an admin panel and a database.

## Colour design — Navy + Sand + Orange

| Role | Hex |
| --- | --- |
| Navy (primary) | #12263A |
| Deep navy (footer) | #0C1C2C |
| Sand | #E8DCC8 |
| Light sand background | #F6F0E4 / #FBF8F2 |
| Orange (buttons, WCAG AA with white text) | #B84A08 |
| Bright orange (accents, large elements) | #E86A17 |
| Ink text | #17242F |

Bold but natural grading: solid professional buttons with a 3D base shadow, no neon or garish gradients, matching colours throughout, WCAG AA contrast for text.

## Features

- Hash-page navigation: Home, Services, Stylists, Packages, Gallery, Book — with breadcrumbs and a mega menu (closes on link click, Escape, outside click and toggle).
- Layered 3D hero: real salon photo, floating glass price/rating cards, pointer parallax, tilt cards, 3D buttons, magnetic main call to action (desktop pointer only). Headline, photo and both calls to action fit the first screen, including short viewports.
- Services with prices in Rs, real photos (Unsplash, compressed, lazy loaded, alt text, gradient fallback), category filter tabs with a gliding pill, expanding search, empty state.
- Favourites with a liquid heart, saved on the device.
- Stylists with photo avatars, specialities, experience and ratings; book directly with a stylist.
- Appointment booking: service, stylist, date, time slots with booked and past times disabled, validation, spam honeypot, button-to-progress confirmation, saved bookings list, press-and-hold-to-confirm cancellation, WhatsApp booking message that updates with the selection.
- Packages with savings, gallery lightbox with swipe and keyboard support.
- Bento grid, fan-out photos, drag-scroll favourite rail with scroll snap, number counters, accordion FAQ, legends, custom checkbox, toast stack, radial quick-action menu (Call / Chat / Book) replacing floating buttons.
- Dark and light mode toggle with squash animation, saved on the device; skeleton loading with smooth handoff; fluid typography with clamp(); focus rings; spacing and gutter tokens; scroll progress and reveal animations; reduced-motion support; fully responsive on mobile, tablet and laptop.
- Slim full-width cookie strip, delayed so it never covers the headline or call to action.
- SEO and sharing: meta title and description, canonical, Open Graph and Twitter cards with absolute URLs, HairSalon JSON-LD, sitemap.xml, robots.txt, favicon and a 1200x630 og-image.svg. Content Security Policy meta allows Google Fonts and Unsplash only. Analytics is a placeholder comment only — no fake measurement ID. No secrets anywhere.

## Skill-pack ideas used (ideas only, no repo code copied or run)

- mengto-3d-web-skills: layered hero depth, parallax, glass cards, scroll-driven reveal.
- agami-design-skills: designed-not-generated layout, authored motion, one clear visual direction.
- oil-ui: single design north star, restraint, hierarchy before decoration.
- ui-ux-pro-max: design tokens, WCAG AA contrast, 44px touch targets, responsive breakpoints.
- walk-in: barbershop/salon pattern — arrive at the place, end on a booking action with a price list.
- marketing-skills: clear offer and pricing, schema markup, conversion-focused calls to action, honest sample-content labelling.

## Checklist status

- [x] index.html, privacy.html, terms.html, 404.html
- [x] sitemap.xml, robots.txt, favicon.svg, og-image.svg (1200x630), README.md
- [x] English only, no dead links, no placeholder hrefs
- [x] Privacy, terms and 404 match the colour design, with favicon and dark mode
- [x] Footer credit: "Demo website by Muhammad Ali — Web Developer"

## Publishing notes

- Host the folder on GitHub Pages (or any static host) so the live URL matches the canonical, sitemap and Open Graph URLs above.
- In GitHub Pages settings, enable **Enforce HTTPS** (Force HTTPS) so every visit uses the secure address.
- Replace the sample name, photos, prices, stylists and phone number with the client's real details before launch, and add the client's real analytics ID where the placeholder comment sits.
