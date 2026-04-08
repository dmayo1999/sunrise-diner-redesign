# Sunrise Diner — Website Redesign Pipeline

## Quick Reference
- **Owner:** Doug Santana
- **Contact:** info@sunrisedinercb.com / (321) 783-5647
- **Current Site:** https://sunrisedinercb.com
- **Recommended Price:** $950
- **Site Score:** 2/10
- **Tier:** SOLID

---

## Implementation Plan

### Design Direction

**Color Palette**
| Role | Color | Hex |
|---|---|---|
| Primary Background | Off White | `#FAFAF8` |
| Secondary Background | Warm Cream | `#FFF8F0` |
| Accent – Sunrise Orange | Warm Orange (brand) | `#E8500A` |
| Accent – Deep Red | Retro Red (brand) | `#8B1A1A` |
| Text Primary | Near Black | `#1C1C1C` |
| Text Secondary | Medium Gray | `#666666` |
| CTA Button | Sunrise Orange | `#E8500A` |
| CTA Hover | Deep Amber | `#C44008` |
| Border / Divider | Light Warm | `#E5DDD5` |
| Footer Background | Near Black | `#1C1C1C` |
| Footer Text | Cream | `#F5EFE6` |

**Typography**
- **Display / Name:** Oswald (Google Fonts) — bold, retro diner energy; use for "Sunrise Diner" wordmark and section headers
- **Body:** Lato (Google Fonts) — clean, highly readable for menus and paragraphs
- **Menu Item Names:** Lato Bold, 16px
- **Accent / Labels:** Oswald Regular all-caps, e.g., "BREAKFAST · GREEK · AMERICAN"
- **Tagline Treatment:** Lato Italic `"Comfort Food At Its Best"` — note: fix the apostrophe typo from current site ("It's Best" is incorrect; "Its Best" is correct)

**Mood / Vibe:** Warm, welcoming, unpretentious American diner with Greek character. Think old-school diner signage updated for 2025 — not retro pastiche, but grounded and community-rooted. The orange-and-red palette carries the energy without being garish. Feels like you've been coming here for 25 years, because you probably have.

---

### Sitemap

1. **Home** — First impression, brand credibility, hours, review highlights, quick navigation to menu sections.
2. **Menu** — Full HTML menu organized by category (Breakfast, Greek, American, Italian, Desserts, Daily Specials) — fully indexable by Google.
3. **About** — Diner's 25+ year story, Greek-American heritage, Doug's ownership, TripAdvisor Travelers' Choice award.
4. **Gallery** — Photo grid of food, interior, and the diner's character.
5. **Contact** — Address, hours, phone, map embed, inquiry form.

---

### Page-by-Page Breakdown

#### 1. Home

**Section 1 — Full-Width Hero**
- Layout: Bold retro-styled hero — full-width image of diner interior or a signature dish (gyro platter or loaded breakfast plate), with a dark overlay and centered text
- Copy: `Sunrise Diner` in Oswald Bold, sub: *"Cocoa Beach's family diner — breakfast all day, Greek classics, and 25+ years of comfort."*
- CTA: "See Our Menu" (orange button) + "Get Directions" (outlined)
- Mobile: Full-bleed image with text panel below on cream background

**Section 2 — Info Strip**
- 4 trust items in one row: 📍 365 W Cocoa Beach Causeway · ☎ (321) 783-5647 · 🏆 TripAdvisor Travelers' Choice · ⏰ Open Daily 6am
- Orange accent background, white text

**Section 3 — What Makes Us Different**
- Layout: 3-column icon + text blurbs
- Items: "Breakfast All Day" · "Authentic Greek Dishes" · "Homemade Desserts Daily"
- Each: Simple icon, Oswald heading, 2-sentence Lato description
- Background: Warm cream

**Section 4 — Review Pull-Quotes**
- Layout: 3-up testimonial cards, white on off-white background
- Featured quotes: "Great breakfast, welcoming staff, veteran discount" · "Worth the wait: biscuits and gravy like I've never had" · "Phenomenal breakfast and service"
- Each card: ⭐⭐⭐⭐⭐ row, quote, reviewer first name + platform (TripAdvisor/Yelp)
- Note: Link to TripAdvisor Travelers' Choice badge in this section

**Section 5 — Menu Preview Cards**
- Layout: 3 cards horizontal — Breakfast · Greek Dishes · American Classics
- Each card: Food photo, category name (Oswald), 2-line description, "View Full Menu" link
- Breakfast: *"Eggs your way, biscuits & gravy, pancakes, omelets — served all day, every day."*
- Greek: *"Gyros, Spanakopita, Moussaka — taste the Mediterranean here in Cocoa Beach."*
- American: *"Burgers, steaks, prime rib, fresh seafood, chicken parmigiana."*

**Section 6 — Awards / TripAdvisor Callout**
- Simple banner: TripAdvisor Travelers' Choice Award badge (large), text: *"Recognized by thousands of travelers — and just as loved by locals."*
- Orange accent background

**Section 7 — Hours + Location Callout**
- Two-column: Left = hours table; Right = Google Maps embed
- Below: "Walk-ins welcome · No reservation required"

**Section 8 — Footer**
- Hours, address, phone, email, small copyright, social links (properly linked — not "#")

---

#### 2. Menu

**Section 1 — Page Hero**
- Simple: "Our Menu" in Oswald Bold, sub: *"Breakfast served all day. Fresh desserts made in-house. Something for everyone."*
- Warm orange underline accent on heading

**Section 2 — Sticky Category Navigation**
- Horizontal tab row: Breakfast · Appetizers & Salads · Greek Dishes · Italian Dishes · American Classics · Desserts · Daily Specials
- Sticky on scroll — anchors to each section
- Mobile: Horizontally scrollable tabs

**Section 3 — Each Menu Section (HTML text — the key fix)**

Format per section:
- `<h2>` Category name (Oswald Bold)
- For each item: `<h3>` item name (Lato Bold) + `<p>` description (Lato Regular, gray) + price
- No images of text. No PDFs. Pure HTML so Google reads every single item.

Sample items to include:
- **Breakfast:** Eggs (any style), Omelets, Pancakes, French Toast, Biscuits & Gravy, Breakfast Platters, Corned Beef Hash
- **Greek:** Gyro (plate or wrap), Spanakopita, Moussaka, Greek Salad, Dolmades, Pastitsio
- **Italian:** Chicken/Eggplant Parmigiana, Lasagna, Spaghetti & Meatballs
- **American:** Burgers, Black Angus Steaks, Prime Rib, Fresh Seafood, Chicken dishes
- **Desserts:** Homemade daily — Baklava, Pie selections, Cake

**Section 4 — Daily Specials Note**
- Callout box (orange-bordered): *"Ask your server about today's specials — we rotate fresh dishes daily. Call ahead at (321) 783-5647."*

---

#### 3. About

**Section 1 — Hero**
- Diner exterior photo or vintage-feeling interior shot
- Headline: *"25 Years in Cocoa Beach"*

**Section 2 — The Story**
- Doug Santana's ownership, the founding since ~1997, Greek-American culinary heritage, family atmosphere
- Quote from a long-time review: "Great breakfast, welcoming staff" — can be pulled in as a sidebar

**Section 3 — Greek Heritage Section**
- Two-column: Left is a photo of a Greek dish; Right is copy about the authentic Greek recipes, where they come from, what makes them different from generic Greek-American diners
- Headline: *"Taste the Mediterranean — in Cocoa Beach"*

**Section 4 — TripAdvisor Travelers' Choice**
- Badge prominently displayed with context: *"Thousands of travelers have made Sunrise Diner a Cocoa Beach destination. We're honored — and we see familiar faces just as often."*

**Section 5 — CTA**
- "Come in for breakfast and stay for the gyro." + "See Our Menu" button

---

#### 4. Gallery

**Section 1 — Intro**
- "The Diner in Photos" — brief headline, no fluff

**Section 2 — Grid**
- Masonry photo grid: Food shots, diner interior, counter seating, outdoor signage
- Hover: slight scale + caption overlay (dish name or "The Sunrise Experience")
- Mobile: 2-column grid

---

#### 5. Contact

**Section 1 — Split Layout**
- Left: 365 W Cocoa Beach Causeway, Cocoa Beach FL 32931 · (321) 783-5647 · info@sunrisedinercb.com · Hours table
- Right: Google Maps embed

**Section 2 — Contact Form**
- Name, Email, Message, Submit
- Keep it simple — the diner doesn't need a complex form

**Section 3 — Social Links (FIXED)**
- Facebook link: correct URL (not "#")
- Google link: correct URL (not "#")
- Note: Fix all social icon links — currently every single one links to "#" on the current site

---

### Component Specifications

**Navigation Bar**
- White background, orange-red bottom border (4px)
- Logo: Sunburst SVG icon + "Sunrise Diner" in Oswald Bold, orange
- Nav links: Menu · About · Gallery · Contact
- Right: Phone number prominently displayed (not just a CTA button — diners call!)
- Mobile: Hamburger toggle, cream drawer background, orange links

**Footer**
- Near-black (#1C1C1C) background, cream text
- 3 columns: Logo + tagline / Nav links / Hours + contact
- Bottom bar: "© 2025 Sunrise Diner · 365 W Cocoa Beach Causeway, Cocoa Beach, FL · TripAdvisor Travelers' Choice"
- Social icons (Facebook, Google) — correctly linked

**Contact Form**
- Simple 4-field form: Name, Email, Message, Submit
- Formspree backend
- Orange submit button

**CTA Buttons**
- Primary: `background: #E8500A; color: white; border-radius: 4px; padding: 12px 28px; font-family: Lato; font-weight: 700;`
- Secondary: `border: 2px solid #E8500A; color: #E8500A; background: transparent;`
- Hover: `background: #C44008`

**Testimonial Cards**
- White card, light warm border
- Orange star row at top
- Quote text in Lato Italic
- Attribution: First name + "via TripAdvisor" or "via Yelp"

---

### Technical Notes

**Stack:** Static HTML5 + Tailwind CSS 3.x. Replace the WordPress OceanWP template entirely — no WordPress, no plugins to update, no security vulnerabilities. Host on Netlify (free) or Cloudflare Pages.

**Responsive Breakpoints:**
- 375px mobile: Single column, phone number clickable tel: link, sticky menu nav becomes a scrollable row
- 768px tablet: 2-column grids
- 1280px desktop: 3-column grids, max-width 1200px

**SEO — the Core Fix:**
- Menu MUST be HTML text — current JPEG images of menu are completely invisible to Google
- Each menu item page section targets local food search: "Greek food Cocoa Beach," "gyro Cocoa Beach," "breakfast all day Cocoa Beach"
- Fix all broken social media links (currently all link to "#")
- LocalBusiness + Restaurant JSON-LD schema on homepage
- Page titles: "Greek & American Breakfast All Day Menu — Sunrise Diner | Cocoa Beach, FL"
- `sitemap.xml` submitted to Google Search Console

**Performance Targets:**
- Lighthouse ≥ 88 performance (diner clients don't need perfection, but should be solid)
- Images: WebP format, lazy-load below fold
- No jQuery (current WordPress theme loads ~300KB of jQuery + plugins — cut entirely)

---

## Pricing Analysis

### Recommended Price: $950

**Scope Justification:**
5-page site (no booking system required — walk-in diner). Primary value is the menu HTML conversion from JPEG images, which is labor-intensive (reading the menu photos, transcribing and formatting all items and prices into structured HTML across multiple categories). Also includes fixing all broken social media links, replacing the generic WordPress template entirely, and proper SEO schema. Simpler scope than Belleza or Banana River (no gallery filters, no booking hub, no fine dining page complexity).

**Scope Breakdown:**
| Deliverable | Detail |
|---|---|
| 5-page custom site | Home, Menu, About, Gallery, Contact |
| Menu HTML conversion | JPEG menu photos → fully readable, Google-indexed HTML |
| Social media link fix | All icons currently link to "#" — properly connected |
| SEO schema + meta | LocalBusiness + Restaurant JSON-LD, per-page metas |
| Contact form | Formspree integration |
| Mobile-first responsive | 375/768/1280px |

**Payment Structure:**
- 50% upfront: **$475**
- 50% on delivery: **$475**

**Optional Upsells:**
| Upsell | Price | Pitch |
|---|---|---|
| Monthly maintenance | $75/mo | Menu updates, specials rotation, hours changes |
| GBP optimization | $150 one-time | Photos, menu data, keyword description, weekly GBP posts |
| Domain/hosting setup | $100 one-time | Move off WordPress hosting to Netlify |

---

## Pitch — Email Version

**Subject:** Your menu is photos — Google can't read photos

---

Hi Doug,

I'm a local web designer based in Brevard County. I came across Sunrise Diner while researching Cocoa Beach restaurants — a TripAdvisor Travelers' Choice award and 504+ reviews is a real track record, and that says a lot about what you've built in 25+ years.

I noticed something specific on your site I wanted to flag: your entire menu is posted as photos. Google's search engine cannot read text inside images. So when a tourist in a hotel Googles "Greek food Cocoa Beach" or "gyro near Cocoa Beach" — your diner, with over 500 reviews, doesn't show up in those searches. Your competitors with a simpler menu but actual text on their website will rank above you just because Google can read their pages.

There's also a small but worth-mentioning issue: every social media icon on your site links to "#" — meaning none of the Facebook or Google links actually work. Customers who try to leave a review through those links hit a dead end.

I'd build you a clean 5-page site with a real HTML menu organized by category — Breakfast, Greek, American, Italian, Desserts, Daily Specials — that Google can actually read and rank. Plus a proper About page telling the 25-year story, a gallery, and a contact page with your fixed social links.

The investment is $950 total — $475 upfront, $475 on delivery. I also offer Google Business Profile optimization ($150) and monthly maintenance for menu updates ($75/mo).

Happy to send over a mockup of the homepage concept before anything is decided. Would a quick call or reply work for you?

David Gibson
dgib.me · Brevard County, FL

---

## Pitch — In-Person Script

**Best time to visit:** Wednesday or Thursday, 2–3pm — post-lunch lull, before the dinner hours begin.

**Opening:**
*"Hey — is Doug around? I'm David Gibson, local web designer. I had something specific I wanted to show him about the Sunrise Diner website — takes two minutes."*

**Bridge to Problem:**
[Pull out phone when Doug appears]

*"So I was trying to find Sunrise Diner if I were a tourist — searched 'Greek food Cocoa Beach.' Want to guess if your diner shows up?"* [Let him respond.] *"It doesn't, and here's why."* [Open the website, click the menu link, show the JPEG image.] *"Your entire menu is a photo. Google literally cannot read text inside an image. So 'Spanakopita Cocoa Beach,' 'gyro Cocoa Beach,' 'breakfast all day' — none of those searches can find you because your menu text is invisible to search engines."*

[Layer on the social links issue:]
*"I also noticed every social media icon on your site links to nothing — they all go to a '#' placeholder. So customers trying to find you on Facebook through your site hit a dead end."*

**Offer:**
*"A 5-page site with your full menu written out as real text — Breakfast, Greek, Italian, American, Desserts. Google reads every single item. Tourists searching anything you serve will actually find you."*

**Price:**
*"$950 total. $475 now, $475 when I hand it over. No ongoing platform fees — it's yours."*

**Close:**
*"I can show you a mockup homepage by the end of this week. Best email to send it to — is it the info@ address?"*

---

### Objection Handlers

**"We've been here 25 years and doing fine without it."**
*"Absolutely — and the regulars aren't going anywhere. But every year there are new tourists, new residents, new people moving to Cocoa Beach who don't know you yet. They're searching online first. If your menu is invisible to Google, you're invisible to all of them. Fixing the menu alone — zero other changes — could put you in front of people who would become regulars for the next 25 years."*

**"I'm not a tech person — I wouldn't know how to keep it up."**
*"You wouldn't have to touch it. I build it, hand it over, and offer maintenance for $75 a month — you call or text me when the menu changes, and I update it. Same as how you'd call someone to fix the air conditioning. The website is the same idea."*

**"That seems expensive for something I can't see."**
*"Fair — that's exactly why I'd send a mockup first, free, no commitment. You see the design before you spend a dollar. If you don't love it, you don't owe anything. Most owners I work with are surprised by how much it looks like their place once I incorporate the colors and photos."*

---

## Strategic Notes

**Best time to visit:** 2–3pm on a weekday — post-lunch, before dinner rush. Doug is likely present and not overwhelmed.

**Rapport tips:** 25 years is the centerpiece — Doug is proud of the longevity. Framing the pitch around protecting that legacy ("you've built something real — the website should match it") works better than "your site is bad." Mention the TripAdvisor award; he'll appreciate that you noticed.

**Urgency framing:** "Spring break and summer tourist season are peak search times for Cocoa Beach. Every week the menu stays as an image, you're missing tourists actively searching what you serve. Getting this live before spring means you're in those results when it matters most."

**Upsell timing:** GBP optimization ($150) is strong here — Sunrise Diner has a significant Google review count, and optimizing the profile (adding menu data directly to Google, updating photos, writing keyword-rich business description) builds on what's already working. Pitch it at contract signing, not delivery.
