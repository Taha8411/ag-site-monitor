# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: seo.spec.js >> [seo] Offers
- Location: tests/seo.spec.js:7:3

# Error details

```
Error: canonical present

expect(received).not.toBe(expected) // Object.is equality

Expected: not ""
```

# Page snapshot

```yaml
- generic [active] [ref=e1]:
  - region "Notifications alt+T"
  - link [ref=e4] [cursor=pointer]:
    - /url: https://www.applegadgetsbd.com/offer/best-deals-on-power-banks
    - img "Promo Banner" [ref=e5]
  - banner [ref=e6]:
    - generic [ref=e8]:
      - link [ref=e10] [cursor=pointer]:
        - /url: /
        - img "Logo of Apple Gadgets" [ref=e11]
      - generic [ref=e12]:
        - generic [ref=e13]: Search
        - textbox "Search" [ref=e14]:
          - /placeholder: Search product, brand, and more...
        - button [ref=e15] [cursor=pointer]
      - generic [ref=e19]:
        - generic [ref=e20]:
          - link "Blog" [ref=e21] [cursor=pointer]:
            - /url: https://www.applegadgetsbd.com/blog/
          - link "Pre-order" [ref=e22] [cursor=pointer]:
            - /url: /pre-order
          - link "Offers" [ref=e23] [cursor=pointer]:
            - /url: /offer
          - generic "button" [ref=e48]:
            - button "Tools" [ref=e49] [cursor=pointer]
        - generic [ref=e52]:
          - button "Wishlist" [ref=e53] [cursor=pointer]
          - button "0" [ref=e56] [cursor=pointer]
          - button [ref=e63] [cursor=pointer]
    - navigation [ref=e67]:
      - generic [ref=e69]:
        - link "Apple Store" [ref=e71] [cursor=pointer]:
          - /url: /brands/apple
        - link "Phones" [ref=e75] [cursor=pointer]:
          - /url: /category/mobile-phone
        - link "Tablets" [ref=e79] [cursor=pointer]:
          - /url: /category/tablet
        - link "Desktop" [ref=e83] [cursor=pointer]:
          - /url: /category/desktop
        - link "Laptops" [ref=e87] [cursor=pointer]:
          - /url: /category/laptops
        - link "PC Components" [ref=e91] [cursor=pointer]:
          - /url: /category/computer-components
        - link "Gadgets" [ref=e95] [cursor=pointer]:
          - /url: /category/gadgets-and-gears
        - link "PC Accessories" [ref=e99] [cursor=pointer]:
          - /url: /category/computer-accessories
        - link "Office Equipment" [ref=e103] [cursor=pointer]:
          - /url: /category/office-equipment
        - link "Appliances" [ref=e107] [cursor=pointer]:
          - /url: /category/home-appliances
        - link "Lifestyle" [ref=e111] [cursor=pointer]:
          - /url: /category/lifestyle-and-travel
        - link "Security" [ref=e115] [cursor=pointer]:
          - /url: /category/security
        - link "Networking" [ref=e119] [cursor=pointer]:
          - /url: /category/networking
  - main [ref=e125]:
    - heading "Latest Offers" [level=1] [ref=e126]
    - generic [ref=e127]:
      - generic [ref=e128]:
        - figure [ref=e129]:
          - img "City-EMI1200-x-1200-7376" [ref=e130]
        - paragraph [ref=e131]: Enjoy up to 12 Months of 0% EMI on iPhone 17 & 18 Pro Series
        - generic [ref=e132]:
          - timer "10 days 13 hours 27 minutes remaining" [ref=e133]:
            - generic [ref=e134]:
              - paragraph [ref=e135]: "10"
              - generic [ref=e136]: DAY
            - generic [ref=e138]:
              - paragraph [ref=e139]: "13"
              - generic [ref=e140]: HRS
            - generic [ref=e142]:
              - paragraph [ref=e143]: "27"
              - generic [ref=e144]: MIN
            - generic [ref=e146]:
              - paragraph [ref=e147]: "09"
              - generic [ref=e148]: SEC
          - link "View Details" [ref=e149] [cursor=pointer]:
            - /url: /offer/zero-percent-emi-on-iphone-17-and-18-series
      - generic [ref=e150]:
        - figure [ref=e151]:
          - img "Happy-Hour----1-1.jpg-6439" [ref=e152]
        - paragraph [ref=e153]: Happy Hour!
        - generic [ref=e154]:
          - timer "10 days 13 hours 28 minutes remaining" [ref=e155]:
            - generic [ref=e156]:
              - paragraph [ref=e157]: "10"
              - generic [ref=e158]: DAY
            - generic [ref=e160]:
              - paragraph [ref=e161]: "13"
              - generic [ref=e162]: HRS
            - generic [ref=e164]:
              - paragraph [ref=e165]: "28"
              - generic [ref=e166]: MIN
            - generic [ref=e168]:
              - paragraph [ref=e169]: "11"
              - generic [ref=e170]: SEC
          - link "View Details" [ref=e171] [cursor=pointer]:
            - /url: /offer/happy-hour
      - generic [ref=e172]:
        - figure [ref=e173]:
          - img "EBL-Brac-City_1x1-2088" [ref=e174]
        - paragraph [ref=e175]: 0% EMI Offer for iPad & MacBook
        - generic [ref=e176]:
          - timer "1 days 0 hours 28 minutes remaining" [ref=e177]:
            - generic [ref=e178]:
              - paragraph [ref=e179]: "01"
              - generic [ref=e180]: DAY
            - generic [ref=e182]:
              - paragraph [ref=e183]: "00"
              - generic [ref=e184]: HRS
            - generic [ref=e186]:
              - paragraph [ref=e187]: "28"
              - generic [ref=e188]: MIN
            - generic [ref=e190]:
              - paragraph [ref=e191]: "12"
              - generic [ref=e192]: SEC
          - link "View Details" [ref=e193] [cursor=pointer]:
            - /url: /offer/zero-percent-emi-offer-ipad-and-macbook
      - generic [ref=e194]:
        - figure [ref=e195]:
          - img "1000133275-1853" [ref=e196]
        - paragraph [ref=e197]: Year End Mega Sale
        - generic [ref=e198]:
          - timer "10 days 13 hours 27 minutes remaining" [ref=e199]:
            - generic [ref=e200]:
              - paragraph [ref=e201]: "10"
              - generic [ref=e202]: DAY
            - generic [ref=e204]:
              - paragraph [ref=e205]: "13"
              - generic [ref=e206]: HRS
            - generic [ref=e208]:
              - paragraph [ref=e209]: "27"
              - generic [ref=e210]: MIN
            - generic [ref=e212]:
              - paragraph [ref=e213]: "12"
              - generic [ref=e214]: SEC
          - link "View Details" [ref=e215] [cursor=pointer]:
            - /url: /offer/year-end-mega-sale
      - generic [ref=e216]:
        - figure [ref=e217]:
          - img "Powerbank-offer.jpg-3434" [ref=e218]
        - paragraph [ref=e219]: Best Deals on Power Banks
        - generic [ref=e220]:
          - timer "9 days 13 hours 28 minutes remaining" [ref=e221]:
            - generic [ref=e222]:
              - paragraph [ref=e223]: "09"
              - generic [ref=e224]: DAY
            - generic [ref=e226]:
              - paragraph [ref=e227]: "13"
              - generic [ref=e228]: HRS
            - generic [ref=e230]:
              - paragraph [ref=e231]: "28"
              - generic [ref=e232]: MIN
            - generic [ref=e234]:
              - paragraph [ref=e235]: "12"
              - generic [ref=e236]: SEC
          - link "View Details" [ref=e237] [cursor=pointer]:
            - /url: /offer/best-deals-on-power-banks
      - generic [ref=e238]:
        - figure [ref=e239]:
          - img "Regent-Geyser-Offer-AGL-5368" [ref=e240]
        - paragraph [ref=e241]: Flat 30% Off on Regent Geysers
        - generic [ref=e242]:
          - timer "10 days 13 hours 27 minutes remaining" [ref=e243]:
            - generic [ref=e244]:
              - paragraph [ref=e245]: "10"
              - generic [ref=e246]: DAY
            - generic [ref=e248]:
              - paragraph [ref=e249]: "13"
              - generic [ref=e250]: HRS
            - generic [ref=e252]:
              - paragraph [ref=e253]: "27"
              - generic [ref=e254]: MIN
            - generic [ref=e256]:
              - paragraph [ref=e257]: "12"
              - generic [ref=e258]: SEC
          - link "View Details" [ref=e259] [cursor=pointer]:
            - /url: /offer/regent-geysers-offer
      - generic [ref=e260]:
        - figure [ref=e261]:
          - img "Minister---Myone-Offers-1x1-7810" [ref=e262]
        - paragraph [ref=e263]: The Mega HOME EVENT
        - generic [ref=e264]:
          - timer "9 days 13 hours 28 minutes remaining" [ref=e265]:
            - generic [ref=e266]:
              - paragraph [ref=e267]: "09"
              - generic [ref=e268]: DAY
            - generic [ref=e270]:
              - paragraph [ref=e271]: "13"
              - generic [ref=e272]: HRS
            - generic [ref=e274]:
              - paragraph [ref=e275]: "28"
              - generic [ref=e276]: MIN
            - generic [ref=e278]:
              - paragraph [ref=e279]: "12"
              - generic [ref=e280]: SEC
          - link "View Details" [ref=e281] [cursor=pointer]:
            - /url: /offer/the-mega-home-event
      - generic [ref=e282]:
        - figure [ref=e283]:
          - img "Home-Security-7975" [ref=e284]
        - paragraph [ref=e285]: Enjoy Special Offers on Home Security
        - generic [ref=e286]:
          - timer "16 days 12 hours 29 minutes remaining" [ref=e287]:
            - generic [ref=e288]:
              - paragraph [ref=e289]: "16"
              - generic [ref=e290]: DAY
            - generic [ref=e292]:
              - paragraph [ref=e293]: "12"
              - generic [ref=e294]: HRS
            - generic [ref=e296]:
              - paragraph [ref=e297]: "29"
              - generic [ref=e298]: MIN
            - generic [ref=e300]:
              - paragraph [ref=e301]: "11"
              - generic [ref=e302]: SEC
          - link "View Details" [ref=e303] [cursor=pointer]:
            - /url: /offer/enjoy-special-offers-on-home-security
    - navigation "Pagination" [ref=e305]:
      - listitem [ref=e306]:
        - button "Previous page" [disabled] [ref=e307] [cursor=pointer]:
          - generic "Previous" [ref=e308]
      - listitem [ref=e311]:
        - button "Page 1 is your current page" [ref=e312]: "1"
      - listitem [ref=e313]:
        - button "Next page" [disabled] [ref=e314] [cursor=pointer]:
          - generic "Next" [ref=e315]
  - contentinfo [ref=e318]:
    - generic [ref=e319]:
      - generic [ref=e320]:
        - generic [ref=e321]:
          - generic [ref=e322]:
            - figure [ref=e323]:
              - link [ref=e324] [cursor=pointer]:
                - /url: /
                - img "logo-3717" [ref=e325]
            - generic [ref=e326]:
              - generic [ref=e327]: Phone Number
              - link "09678148148" [ref=e331] [cursor=pointer]:
                - /url: tel:09678148148
              - generic [ref=e332]: Email Address
              - link "contact@applegadgetsbd.com" [ref=e337] [cursor=pointer]:
                - /url: mailto:contact@applegadgetsbd.com
            - generic [ref=e338]:
              - link [ref=e339] [cursor=pointer]:
                - /url: https://apps.apple.com/us/app/apple-gadgets-tech-shopping/id6738599022
              - link [ref=e342] [cursor=pointer]:
                - /url: https://play.google.com/store/apps/details?id=com.agl.agl_app
          - generic [ref=e353]:
            - paragraph [ref=e354]: LOCATION
            - generic [ref=e355]:
              - link [ref=e356] [cursor=pointer]:
                - /url: /outlet/barishal
                - generic [ref=e359]:
                  - paragraph [ref=e360]: Apple Gadgets - Level 4, Shop- 305-306, Fatema Center, Sadar Road, Barishal
                  - paragraph [ref=e361]: Level 4, Shop 305-306
              - link [ref=e362] [cursor=pointer]:
                - /url: /outlet/bashundhara-city-shopping-complex
                - generic [ref=e365]:
                  - paragraph [ref=e366]: Apple Gadgets - Basement 2, Shop 26, Bashundhara City Shopping Complex
                  - paragraph [ref=e367]: Basement 2, Shop 26
              - link [ref=e368] [cursor=pointer]:
                - /url: /outlet/apple-gadgets-level-5-block-a-shop-4-5-bashundhara-city-shopping-complex
                - generic [ref=e371]:
                  - paragraph [ref=e372]: Apple Gadgets - Level- 5, Block- A, Shop- 4-5. Bashundhara City Shopping Complex
                  - paragraph [ref=e373]: Level- 5, Block- A, Shop- 4-5
              - link "See All Outlet" [ref=e374] [cursor=pointer]:
                - /url: /outlet
        - generic [ref=e375]:
          - generic [ref=e376]:
            - paragraph [ref=e377]: About Us
            - generic [ref=e378]:
              - link "About Us" [ref=e379] [cursor=pointer]:
                - /url: /about-us
              - link "Corporate" [ref=e380] [cursor=pointer]:
                - /url: /corporate
              - link "Order Tracking" [ref=e381] [cursor=pointer]:
                - /url: /tracking
              - link "Blog" [ref=e382] [cursor=pointer]:
                - /url: /blog
              - link "Press Coverage" [ref=e383] [cursor=pointer]:
                - /url: /press-coverage
              - link "Careers" [ref=e384] [cursor=pointer]:
                - /url: /career
              - link "Complaint / Advice" [ref=e385] [cursor=pointer]:
                - /url: /page/feedback
              - link "Contact Us" [ref=e386] [cursor=pointer]:
                - /url: /contact-us
              - link "FAQs" [ref=e387] [cursor=pointer]:
                - /url: /faq?q=15
          - generic [ref=e388]:
            - paragraph [ref=e389]: Policy
            - generic [ref=e390]:
              - link "Privacy Policy" [ref=e391] [cursor=pointer]:
                - /url: /page/privacy-policy
              - link "EMI and Payment Policy" [ref=e392] [cursor=pointer]:
                - /url: /page/emi-policy
              - link "Warranty Policy" [ref=e393] [cursor=pointer]:
                - /url: /page/warranty-policy
              - link "Exchange Policy" [ref=e394] [cursor=pointer]:
                - /url: /page/exchange-policy
              - link "Delivery Policy" [ref=e395] [cursor=pointer]:
                - /url: /page/delivery-terms-and-conditions
              - link "Pre-Order Policy" [ref=e396] [cursor=pointer]:
                - /url: /page/প্রি-অর্ডার-শর্তাবলী
              - link "Refund Policy" [ref=e397] [cursor=pointer]:
                - /url: /page/refund-policy
              - link "Return Policy" [ref=e398] [cursor=pointer]:
                - /url: /page/apple-gadgets-return-policy
      - generic [ref=e399]:
        - generic [ref=e400]:
          - paragraph [ref=e401]: © 2026 Apple Gadgets. All Rights Reserved.
          - link "Developed by Nextlab" [ref=e402] [cursor=pointer]:
            - /url: https://www.wenextlab.com
        - generic [ref=e403]:
          - link "WhatsApp" [ref=e404] [cursor=pointer]:
            - /url: https://wa.me/+8801711105888?text=Hi, is there anyone to assist me?
          - link "Facebook" [ref=e408] [cursor=pointer]:
            - /url: https://www.facebook.com/applegadgetsltd
          - link "Instagram" [ref=e412] [cursor=pointer]:
            - /url: https://www.instagram.com/applegadgetsltd/
          - link "LinkedIn" [ref=e416] [cursor=pointer]:
            - /url: https://www.linkedin.com/company/applegadgets/
          - link "YouTube" [ref=e422] [cursor=pointer]:
            - /url: https://www.youtube.com/@AppleGadgetsLtd
      - figure [ref=e426]:
        - img "footer-bg" [ref=e427]
    - generic [ref=e429] [cursor=pointer]:
      - link [ref=e430]:
        - /url: https://m.me/516107141882265
      - generic [ref=e434]:
        - text: Live chat on Messenger
        - button [ref=e435]
  - alert [ref=e439]
```

# Test source

```ts
  1  | // On-page SEO checks for every key page (desktop only).
  2  | // Hard failures = things that break indexing. Soft issues are logged as warnings.
  3  | import { test, expect } from '@playwright/test';
  4  | import { config, url } from '../config.js';
  5  | 
  6  | for (const pg of config.keyPages) {
  7  |   test(`[seo] ${pg.name}`, async ({ page }, info) => {
  8  |     await page.goto(pg.path, { waitUntil: 'domcontentloaded' });
  9  |     const d = await page.evaluate(() => {
  10 |       const meta = (sel) => document.querySelector(sel)?.getAttribute('content') || '';
  11 |       const ld = [...document.querySelectorAll('script[type="application/ld+json"]')]
  12 |         .map((s) => { try { return JSON.parse(s.textContent); } catch { return null; } }).filter(Boolean);
  13 |       const types = [];
  14 |       const walk = (o) => {
  15 |         if (!o || typeof o !== 'object') return;
  16 |         if (o['@type']) types.push(...[].concat(o['@type']));
  17 |         Object.values(o).forEach(walk);
  18 |       };
  19 |       ld.forEach(walk);
  20 |       const product = JSON.stringify(ld).includes('"Product"');
  21 |       const hasPrice = /"price"\s*:\s*"?\d/.test(JSON.stringify(ld));
  22 |       return {
  23 |         title: document.title.trim(),
  24 |         desc: meta('meta[name="description"]'),
  25 |         robots: meta('meta[name="robots"]'),
  26 |         canonical: document.querySelector('link[rel="canonical"]')?.href || '',
  27 |         h1: [...document.querySelectorAll('h1')].map((h) => h.textContent.trim()).filter(Boolean),
  28 |         ogTitle: meta('meta[property="og:title"]'),
  29 |         ogImage: meta('meta[property="og:image"]'),
  30 |         lang: document.documentElement.lang,
  31 |         imgNoAlt: [...document.querySelectorAll('img')].filter((i) => !i.hasAttribute('alt')).length,
  32 |         schemaTypes: [...new Set(types)],
  33 |         product, hasPrice,
  34 |       };
  35 |     });
  36 | 
  37 |     const warn = (m) => info.annotations.push({ type: 'warn', description: m });
  38 |     info.annotations.push({ type: 'info', description: `Title(${d.title.length}): ${d.title}` });
  39 |     info.annotations.push({ type: 'info', description: `Schema: ${d.schemaTypes.join(', ') || 'none'}` });
  40 | 
  41 |     // Soft (warnings)
  42 |     if (d.title.length < 20 || d.title.length > 65) warn(`Title length ${d.title.length} (aim 20–65)`);
  43 |     if (d.desc && (d.desc.length < 70 || d.desc.length > 165)) warn(`Meta description length ${d.desc.length} (aim 70–165)`);
  44 |     if (d.h1.length > 1) warn(`${d.h1.length} H1 tags`);
  45 |     if (!d.ogTitle || !d.ogImage) warn('Missing og:title / og:image');
  46 |     if (!d.lang) warn('Missing <html lang>');
  47 |     if (d.imgNoAlt > 0) warn(`${d.imgNoAlt} image(s) without alt attribute`);
  48 | 
  49 |     // Hard (failures)
  50 |     expect.soft(d.title, 'title present').not.toBe('');
  51 |     expect.soft(d.desc, 'meta description present').not.toBe('');
  52 |     expect.soft(d.robots.toLowerCase(), 'page is not noindex').not.toContain('noindex');
  53 |     expect.soft(d.h1.length, 'has an H1').toBeGreaterThan(0);
> 54 |     expect.soft(d.canonical, 'canonical present').not.toBe('');
     |                                                       ^ Error: canonical present
  55 |     if (d.canonical) {
  56 |       const canon = new URL(d.canonical);
  57 |       const expected = new URL(url(pg.path));
  58 |       expect.soft(canon.pathname.replace(/\/$/, ''), 'canonical points to itself')
  59 |         .toBe(expected.pathname.replace(/\/$/, ''));
  60 |     }
  61 |     if (pg.type === 'product') {
  62 |       expect.soft(d.product, 'Product schema (JSON-LD)').toBe(true);
  63 |       expect.soft(d.hasPrice, 'Product schema has offers.price').toBe(true);
  64 |     }
  65 |   });
  66 | }
  67 | 
```