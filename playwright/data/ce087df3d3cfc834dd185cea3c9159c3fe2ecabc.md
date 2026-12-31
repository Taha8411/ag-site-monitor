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
  - banner [ref=e2]:
    - generic [ref=e4]:
      - link [ref=e6] [cursor=pointer]:
        - /url: /
        - img "Logo of Apple Gadgets" [ref=e7]
      - generic [ref=e8]:
        - generic [ref=e9]: Search
        - textbox "Search" [ref=e10]:
          - /placeholder: Search product, brand, and more...
        - button [ref=e11] [cursor=pointer]
      - generic [ref=e15]:
        - generic [ref=e16]:
          - link "Blog" [ref=e17] [cursor=pointer]:
            - /url: https://www.applegadgetsbd.com/blog/
          - link "Pre-order" [ref=e18] [cursor=pointer]:
            - /url: /pre-order
          - link "Offers" [ref=e19] [cursor=pointer]:
            - /url: /offer
          - generic "button" [ref=e44]:
            - button "Tools" [ref=e45] [cursor=pointer]
        - generic [ref=e48]:
          - button "Wishlist" [ref=e49] [cursor=pointer]
          - button "0" [ref=e52] [cursor=pointer]
          - button [ref=e59] [cursor=pointer]
    - navigation [ref=e63]:
      - generic [ref=e65]:
        - link "Apple Store" [ref=e67] [cursor=pointer]:
          - /url: /brands/apple
        - link "Phones" [ref=e71] [cursor=pointer]:
          - /url: /category/mobile-phone
        - link "Tablets" [ref=e75] [cursor=pointer]:
          - /url: /category/tablet
        - link "Desktop" [ref=e79] [cursor=pointer]:
          - /url: /category/desktop
        - link "Laptops" [ref=e83] [cursor=pointer]:
          - /url: /category/laptops
        - link "PC Components" [ref=e87] [cursor=pointer]:
          - /url: /category/computer-components
        - link "Gadgets" [ref=e91] [cursor=pointer]:
          - /url: /category/gadgets-and-gears
        - link "PC Accessories" [ref=e95] [cursor=pointer]:
          - /url: /category/computer-accessories
        - link "Office Equipment" [ref=e99] [cursor=pointer]:
          - /url: /category/office-equipment
        - link "Appliances" [ref=e103] [cursor=pointer]:
          - /url: /category/home-appliances
        - link "Lifestyle" [ref=e107] [cursor=pointer]:
          - /url: /category/lifestyle-and-travel
        - link "Security" [ref=e111] [cursor=pointer]:
          - /url: /category/security
        - link "Networking" [ref=e115] [cursor=pointer]:
          - /url: /category/networking
  - main [ref=e121]:
    - heading "Latest Offers" [level=1] [ref=e122]
    - generic [ref=e123]:
      - generic [ref=e124]:
        - figure [ref=e125]:
          - img "City-EMI1200-x-1200-7376" [ref=e126]
        - paragraph [ref=e127]: Enjoy up to 12 Months of 0% EMI on iPhone 17 & 18 Pro Series
        - generic [ref=e128]:
          - timer "0 days 13 hours 6 minutes remaining" [ref=e129]:
            - generic [ref=e130]:
              - paragraph [ref=e131]: "00"
              - generic [ref=e132]: DAY
            - generic [ref=e134]:
              - paragraph [ref=e135]: "13"
              - generic [ref=e136]: HRS
            - generic [ref=e138]:
              - paragraph [ref=e139]: "06"
              - generic [ref=e140]: MIN
            - generic [ref=e142]:
              - paragraph [ref=e143]: "17"
              - generic [ref=e144]: SEC
          - link "View Details" [ref=e145] [cursor=pointer]:
            - /url: /offer/zero-percent-emi-on-iphone-17-and-18-series
      - generic [ref=e146]:
        - figure [ref=e147]:
          - img "Happy-Hour----1-1.jpg-6439" [ref=e148]
        - paragraph [ref=e149]: Happy Hour!
        - generic [ref=e150]:
          - timer "0 days 13 hours 7 minutes remaining" [ref=e151]:
            - generic [ref=e152]:
              - paragraph [ref=e153]: "00"
              - generic [ref=e154]: DAY
            - generic [ref=e156]:
              - paragraph [ref=e157]: "13"
              - generic [ref=e158]: HRS
            - generic [ref=e160]:
              - paragraph [ref=e161]: "07"
              - generic [ref=e162]: MIN
            - generic [ref=e164]:
              - paragraph [ref=e165]: "19"
              - generic [ref=e166]: SEC
          - link "View Details" [ref=e167] [cursor=pointer]:
            - /url: /offer/happy-hour
      - generic [ref=e168]:
        - figure [ref=e169]:
          - img "EBL-Brac-City_1x1-2088" [ref=e170]
        - paragraph [ref=e171]: 0% EMI Offer for iPad & MacBook
        - generic [ref=e172]:
          - timer "1 days 0 hours 7 minutes remaining" [ref=e173]:
            - generic [ref=e174]:
              - paragraph [ref=e175]: "01"
              - generic [ref=e176]: DAY
            - generic [ref=e178]:
              - paragraph [ref=e179]: "00"
              - generic [ref=e180]: HRS
            - generic [ref=e182]:
              - paragraph [ref=e183]: "07"
              - generic [ref=e184]: MIN
            - generic [ref=e186]:
              - paragraph [ref=e187]: "20"
              - generic [ref=e188]: SEC
          - link "View Details" [ref=e189] [cursor=pointer]:
            - /url: /offer/zero-percent-emi-offer-ipad-and-macbook
      - generic [ref=e190]:
        - figure [ref=e191]:
          - img "1000133275-1853" [ref=e192]
        - paragraph [ref=e193]: Year End Mega Sale
        - generic [ref=e194]:
          - timer "0 days 13 hours 6 minutes remaining" [ref=e195]:
            - generic [ref=e196]:
              - paragraph [ref=e197]: "00"
              - generic [ref=e198]: DAY
            - generic [ref=e200]:
              - paragraph [ref=e201]: "13"
              - generic [ref=e202]: HRS
            - generic [ref=e204]:
              - paragraph [ref=e205]: "06"
              - generic [ref=e206]: MIN
            - generic [ref=e208]:
              - paragraph [ref=e209]: "20"
              - generic [ref=e210]: SEC
          - link "View Details" [ref=e211] [cursor=pointer]:
            - /url: /offer/year-end-mega-sale
      - generic [ref=e212]:
        - figure [ref=e213]:
          - img "Home-Security-7975" [ref=e214]
        - paragraph [ref=e215]: Enjoy Special Offers on Home Security
        - generic [ref=e216]:
          - timer "6 days 12 hours 8 minutes remaining" [ref=e217]:
            - generic [ref=e218]:
              - paragraph [ref=e219]: "06"
              - generic [ref=e220]: DAY
            - generic [ref=e222]:
              - paragraph [ref=e223]: "12"
              - generic [ref=e224]: HRS
            - generic [ref=e226]:
              - paragraph [ref=e227]: "08"
              - generic [ref=e228]: MIN
            - generic [ref=e230]:
              - paragraph [ref=e231]: "19"
              - generic [ref=e232]: SEC
          - link "View Details" [ref=e233] [cursor=pointer]:
            - /url: /offer/enjoy-special-offers-on-home-security
    - navigation "Pagination" [ref=e235]:
      - listitem [ref=e236]:
        - button "Previous page" [disabled] [ref=e237] [cursor=pointer]:
          - generic "Previous" [ref=e238]
      - listitem [ref=e241]:
        - button "Page 1 is your current page" [ref=e242]: "1"
      - listitem [ref=e243]:
        - button "Next page" [disabled] [ref=e244] [cursor=pointer]:
          - generic "Next" [ref=e245]
  - contentinfo [ref=e248]:
    - generic [ref=e249]:
      - generic [ref=e250]:
        - generic [ref=e251]:
          - generic [ref=e252]:
            - figure [ref=e253]:
              - link [ref=e254] [cursor=pointer]:
                - /url: /
                - img "logo-3717" [ref=e255]
            - generic [ref=e256]:
              - generic [ref=e257]: Phone Number
              - link "09678148148" [ref=e261] [cursor=pointer]:
                - /url: tel:09678148148
              - generic [ref=e262]: Email Address
              - link "contact@applegadgetsbd.com" [ref=e267] [cursor=pointer]:
                - /url: mailto:contact@applegadgetsbd.com
            - generic [ref=e268]:
              - link [ref=e269] [cursor=pointer]:
                - /url: https://apps.apple.com/us/app/apple-gadgets-tech-shopping/id6738599022
              - link [ref=e272] [cursor=pointer]:
                - /url: https://play.google.com/store/apps/details?id=com.agl.agl_app
          - generic [ref=e283]:
            - paragraph [ref=e284]: LOCATION
            - generic [ref=e285]:
              - link [ref=e286] [cursor=pointer]:
                - /url: /outlet/barishal
                - generic [ref=e289]:
                  - paragraph [ref=e290]: Fatema Center - Barishal
                  - paragraph [ref=e291]: Level 4, Shop 305-306
              - link [ref=e292] [cursor=pointer]:
                - /url: /outlet/bashundhara-city-shopping-complex
                - generic [ref=e295]:
                  - paragraph [ref=e296]: Bashundhara City - Basement 2
                  - paragraph [ref=e297]: Basement 2, Shop 26
              - link [ref=e298] [cursor=pointer]:
                - /url: /outlet/apple-gadgets-level-5-block-a-shop-4-5-bashundhara-city-shopping-complex
                - generic [ref=e301]:
                  - paragraph [ref=e302]: Bashundhara City - Level 5
                  - paragraph [ref=e303]: Level- 5, Block- A, Shop- 4-5
              - link "See All Outlet" [ref=e304] [cursor=pointer]:
                - /url: /outlet
        - generic [ref=e305]:
          - generic [ref=e306]:
            - paragraph [ref=e307]: About Us
            - generic [ref=e308]:
              - link "About Us" [ref=e309] [cursor=pointer]:
                - /url: /about-us
              - link "Corporate" [ref=e310] [cursor=pointer]:
                - /url: /corporate
              - link "Order Tracking" [ref=e311] [cursor=pointer]:
                - /url: /tracking
              - link "Blog" [ref=e312] [cursor=pointer]:
                - /url: /blog
              - link "Press Coverage" [ref=e313] [cursor=pointer]:
                - /url: /press-coverage
              - link "Careers" [ref=e314] [cursor=pointer]:
                - /url: /career
              - link "Complaint / Advice" [ref=e315] [cursor=pointer]:
                - /url: /page/feedback
              - link "Contact Us" [ref=e316] [cursor=pointer]:
                - /url: /contact-us
              - link "FAQs" [ref=e317] [cursor=pointer]:
                - /url: /faq?q=15
          - generic [ref=e318]:
            - paragraph [ref=e319]: Policy
            - generic [ref=e320]:
              - link "Privacy Policy" [ref=e321] [cursor=pointer]:
                - /url: /page/privacy-policy
              - link "EMI and Payment Policy" [ref=e322] [cursor=pointer]:
                - /url: /page/emi-policy
              - link "Warranty Policy" [ref=e323] [cursor=pointer]:
                - /url: /page/warranty-policy
              - link "Exchange Policy" [ref=e324] [cursor=pointer]:
                - /url: /page/exchange-policy
              - link "Delivery Policy" [ref=e325] [cursor=pointer]:
                - /url: /page/delivery-terms-and-conditions
              - link "Pre-Order Policy" [ref=e326] [cursor=pointer]:
                - /url: /page/প্রি-অর্ডার-শর্তাবলী
              - link "Refund Policy" [ref=e327] [cursor=pointer]:
                - /url: /page/refund-policy
              - link "Return Policy" [ref=e328] [cursor=pointer]:
                - /url: /page/apple-gadgets-return-policy
      - generic [ref=e329]:
        - generic [ref=e330]:
          - paragraph [ref=e331]: © 2026 Apple Gadgets. All Rights Reserved.
          - link "Developed by Nextlab" [ref=e332] [cursor=pointer]:
            - /url: https://www.wenextlab.com
        - generic [ref=e333]:
          - link "WhatsApp" [ref=e334] [cursor=pointer]:
            - /url: https://wa.me/+8801711105888?text=Hi, is there anyone to assist me?
          - link "Facebook" [ref=e338] [cursor=pointer]:
            - /url: https://www.facebook.com/applegadgetsltd
          - link "Instagram" [ref=e342] [cursor=pointer]:
            - /url: https://www.instagram.com/applegadgetsltd/
          - link "LinkedIn" [ref=e346] [cursor=pointer]:
            - /url: https://www.linkedin.com/company/applegadgets/
          - link "YouTube" [ref=e352] [cursor=pointer]:
            - /url: https://www.youtube.com/@AppleGadgetsLtd
      - figure [ref=e356]:
        - img "footer-bg" [ref=e357]
    - generic [ref=e359] [cursor=pointer]:
      - link [ref=e360]:
        - /url: https://m.me/516107141882265
      - generic [ref=e364]:
        - text: Live chat on Messenger
        - button [ref=e365]
  - alert [ref=e369]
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