# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: seo.spec.js >> [seo] Blog
- Location: tests/seo.spec.js:7:3

# Error details

```
Error: has an H1

expect(received).toBeGreaterThan(expected)

Expected: > 0
Received:   0
```

# Page snapshot

```yaml
- generic [ref=e2]:
  - link "Skip to content" [ref=e3] [cursor=pointer]:
    - /url: "#main"
  - banner [ref=e4]:
    - generic [ref=e12]:
      - link [ref=e16] [cursor=pointer]:
        - /url: https://www.applegadgetsbd.com/blog/
        - img "AppleGadgets Blog" [ref=e17]
      - generic [ref=e18]:
        - navigation "Primary" [ref=e20]:
          - list [ref=e22]:
            - listitem [ref=e23]:
              - link "Techtrends" [ref=e24] [cursor=pointer]:
                - /url: https://www.applegadgetsbd.com/blog/category/techtrends/
            - listitem [ref=e25]:
              - link "Tech Tutorials" [ref=e26] [cursor=pointer]:
                - /url: https://www.applegadgetsbd.com/blog/category/tech-tutorials/
            - listitem [ref=e27]:
              - link "Product Review" [ref=e28] [cursor=pointer]:
                - /url: https://www.applegadgetsbd.com/blog/category/product-review/
            - listitem [ref=e29]:
              - link "Comparisons" [ref=e30] [cursor=pointer]:
                - /url: https://www.applegadgetsbd.com/blog/category/comparisons/
            - listitem [ref=e31]:
              - link "Buying Guides" [ref=e32] [cursor=pointer]:
                - /url: https://www.applegadgetsbd.com/blog/category/buying-guides/
            - listitem [ref=e33]:
              - link "Newsroom" [ref=e34] [cursor=pointer]:
                - /url: https://www.applegadgetsbd.com/blog/category/newsroom/
            - listitem [ref=e35]:
              - link "বাংলা ব্লগ" [ref=e36] [cursor=pointer]:
                - /url: https://www.applegadgetsbd.com/blog/category/%e0%a6%ac%e0%a6%be%e0%a6%82%e0%a6%b2%e0%a6%be/
        - link "🛒 Shop" [ref=e40] [cursor=pointer]:
          - /url: https://www.applegadgetsbd.com/
  - main [ref=e41]:
    - generic [ref=e43]:
      - generic [ref=e44]:
        - list [ref=e45]:
          - listitem [ref=e46]:
            - article [ref=e47]:
              - link [aria-hidden] [ref=e48] [cursor=pointer]:
                - /url: https://www.applegadgetsbd.com/blog/others/10-car-accessories-every-driver-should-own/
              - generic [ref=e51]:
                - generic [ref=e52]:
                  - link "Others" [ref=e55] [cursor=pointer]:
                    - /url: https://www.applegadgetsbd.com/blog/category/others/
                  - heading [level=2] [ref=e56]:
                    - link "10 Car Accessories Every Driver in Bangladesh Should Own" [ref=e57] [cursor=pointer]:
                      - /url: https://www.applegadgetsbd.com/blog/others/10-car-accessories-every-driver-should-own/
                  - time [ref=e60]: December 31, 2026
                - paragraph [ref=e62]: Driving in our country comes with its own set of challenges. Long traffic jams, dusty roads, sudden rain and unexpected vehicle problems can make even a short journey difficult. Having…
                - paragraph [ref=e65]:
                  - link "Read More 10 Car Accessories Every Driver in Bangladesh Should Own" [ref=e66] [cursor=pointer]:
                    - /url: https://www.applegadgetsbd.com/blog/others/10-car-accessories-every-driver-should-own/
                    - text: Read More
                    - generic [ref=e67]: 10 Car Accessories Every Driver in Bangladesh Should Own
          - listitem [ref=e71]:
            - article [ref=e72]:
              - link [aria-hidden] [ref=e73] [cursor=pointer]:
                - /url: https://www.applegadgetsbd.com/blog/buying-guides/best-budget-refrigerator/
              - generic [ref=e76]:
                - generic [ref=e77]:
                  - link "Buying Guides" [ref=e80] [cursor=pointer]:
                    - /url: https://www.applegadgetsbd.com/blog/category/buying-guides/
                  - heading [level=2] [ref=e81]:
                    - link "5 Best Budget Refrigerators Under 45k in Bangladesh" [ref=e82] [cursor=pointer]:
                      - /url: https://www.applegadgetsbd.com/blog/buying-guides/best-budget-refrigerator/
                  - time [ref=e85]: December 31, 2026
                - paragraph [ref=e87]: Finding a reliable refrigerator on a budget is easier than you might think. However, choosing the right one depends on more than just price. Storage capacity, energy efficiency, freezer space…
                - paragraph [ref=e90]:
                  - link "Read More 5 Best Budget Refrigerators Under 45k in Bangladesh" [ref=e91] [cursor=pointer]:
                    - /url: https://www.applegadgetsbd.com/blog/buying-guides/best-budget-refrigerator/
                    - text: Read More
                    - generic [ref=e92]: 5 Best Budget Refrigerators Under 45k in Bangladesh
          - listitem [ref=e96]:
            - article [ref=e97]:
              - link [aria-hidden] [ref=e98] [cursor=pointer]:
                - /url: https://www.applegadgetsbd.com/blog/tips-tricks/essential-geyser-safety-tips/
              - generic [ref=e101]:
                - generic [ref=e102]:
                  - link "Tips & Tricks" [ref=e105] [cursor=pointer]:
                    - /url: https://www.applegadgetsbd.com/blog/category/tips-tricks/
                  - heading [level=2] [ref=e106]:
                    - link "Essential Geyser Safety Tips for Bangladeshi Homes" [ref=e107] [cursor=pointer]:
                      - /url: https://www.applegadgetsbd.com/blog/tips-tricks/essential-geyser-safety-tips/
                  - time [ref=e110]: December 26, 2026
                - paragraph [ref=e112]: Geysers are the most useful home appliances during winter. It provides hot water for bathing, washing, and other daily household needs. However, improper installation, careless use, and a lack of…
                - paragraph [ref=e115]:
                  - link "Read More Essential Geyser Safety Tips for Bangladeshi Homes" [ref=e116] [cursor=pointer]:
                    - /url: https://www.applegadgetsbd.com/blog/tips-tricks/essential-geyser-safety-tips/
                    - text: Read More
                    - generic [ref=e117]: Essential Geyser Safety Tips for Bangladeshi Homes
          - listitem [ref=e121]:
            - article [ref=e122]:
              - link [aria-hidden] [ref=e123] [cursor=pointer]:
                - /url: https://www.applegadgetsbd.com/blog/comparisons/iphone-18-pro-vs-iphone-17-pro/
              - generic [ref=e126]:
                - generic [ref=e127]:
                  - link "Comparisons" [ref=e130] [cursor=pointer]:
                    - /url: https://www.applegadgetsbd.com/blog/category/comparisons/
                  - heading [level=2] [ref=e131]:
                    - 'link "iPhone 18 Pro vs iPhone 17 Pro: Is the Upgrade Worth It?" [ref=e132] [cursor=pointer]':
                      - /url: https://www.applegadgetsbd.com/blog/comparisons/iphone-18-pro-vs-iphone-17-pro/
                  - time [ref=e135]: December 24, 2026
                - paragraph [ref=e137]: Already using an iPhone 17 Pro and wondering if it’s worth switching to the 18 Pro? Apple has made some interesting changes this year, particularly in camera, performance and battery…
                - paragraph [ref=e140]:
                  - 'link "Read More iPhone 18 Pro vs iPhone 17 Pro: Is the Upgrade Worth It?" [ref=e141] [cursor=pointer]':
                    - /url: https://www.applegadgetsbd.com/blog/comparisons/iphone-18-pro-vs-iphone-17-pro/
                    - text: Read More
                    - generic [ref=e142]: "iPhone 18 Pro vs iPhone 17 Pro: Is the Upgrade Worth It?"
          - listitem [ref=e146]:
            - article [ref=e147]:
              - link [aria-hidden] [ref=e148] [cursor=pointer]:
                - /url: https://www.applegadgetsbd.com/blog/techtrends/samsung-galaxy-s27-ultra-specs-release-date-and-price/
              - generic [ref=e151]:
                - generic [ref=e152]:
                  - link "Techtrends" [ref=e155] [cursor=pointer]:
                    - /url: https://www.applegadgetsbd.com/blog/category/techtrends/
                  - heading [level=2] [ref=e156]:
                    - 'link "Samsung Galaxy S27 Ultra: Expected Specs, Release Date and Price in Bangladesh" [ref=e157] [cursor=pointer]':
                      - /url: https://www.applegadgetsbd.com/blog/techtrends/samsung-galaxy-s27-ultra-specs-release-date-and-price/
                  - time [ref=e160]: December 24, 2026
                - paragraph [ref=e162]: Samsung is expected to launch its next Galaxy S series in early 2027. Among the upcoming Samsung smartphones, the Galaxy S27 Ultra is already drawing attention for its rumored battery,…
                - paragraph [ref=e165]:
                  - 'link "Read More Samsung Galaxy S27 Ultra: Expected Specs, Release Date and Price in Bangladesh" [ref=e166] [cursor=pointer]':
                    - /url: https://www.applegadgetsbd.com/blog/techtrends/samsung-galaxy-s27-ultra-specs-release-date-and-price/
                    - text: Read More
                    - generic [ref=e167]: "Samsung Galaxy S27 Ultra: Expected Specs, Release Date and Price in Bangladesh"
          - listitem [ref=e171]:
            - article [ref=e172]:
              - link [aria-hidden] [ref=e173] [cursor=pointer]:
                - /url: https://www.applegadgetsbd.com/blog/techtrends/intel-nova-lake-vs-arrow-lake/
              - generic [ref=e176]:
                - generic [ref=e177]:
                  - link "Techtrends" [ref=e180] [cursor=pointer]:
                    - /url: https://www.applegadgetsbd.com/blog/category/techtrends/
                  - heading [level=2] [ref=e181]:
                    - 'link "Intel Nova Lake Vs Arrow Lake: What’s New?" [ref=e182] [cursor=pointer]':
                      - /url: https://www.applegadgetsbd.com/blog/techtrends/intel-nova-lake-vs-arrow-lake/
                  - time [ref=e185]: December 24, 2026
                - paragraph [ref=e187]: Intel is preparing to bring some major changes to its desktop processors with the upcoming Nova Lake series. While Arrow Lake already offers good performance for gaming, office work, and…
                - paragraph [ref=e190]:
                  - 'link "Read More Intel Nova Lake Vs Arrow Lake: What’s New?" [ref=e191] [cursor=pointer]':
                    - /url: https://www.applegadgetsbd.com/blog/techtrends/intel-nova-lake-vs-arrow-lake/
                    - text: Read More
                    - generic [ref=e192]: "Intel Nova Lake Vs Arrow Lake: What’s New?"
          - listitem [ref=e196]:
            - article [ref=e197]:
              - link [aria-hidden] [ref=e198] [cursor=pointer]:
                - /url: https://www.applegadgetsbd.com/blog/tech-tutorials/intel-nova-lake-vs-amd-ryzen-x3d/
              - generic [ref=e201]:
                - generic [ref=e202]:
                  - link "Tech Tutorials" [ref=e205] [cursor=pointer]:
                    - /url: https://www.applegadgetsbd.com/blog/category/tech-tutorials/
                  - heading [level=2] [ref=e206]:
                    - link "Intel Nova Lake vs AMD Ryzen X3D" [ref=e207] [cursor=pointer]:
                      - /url: https://www.applegadgetsbd.com/blog/tech-tutorials/intel-nova-lake-vs-amd-ryzen-x3d/
                  - time [ref=e210]: December 22, 2026
                - paragraph [ref=e212]: Chip giant AMD has been leading the gaming CPU market for quite a while now with their Ryzen X3D processors. Notable chips like the Ryzen 7 9800X3D, Ryzen 7 9850X3D…
                - paragraph [ref=e215]:
                  - link "Read More Intel Nova Lake vs AMD Ryzen X3D" [ref=e216] [cursor=pointer]:
                    - /url: https://www.applegadgetsbd.com/blog/tech-tutorials/intel-nova-lake-vs-amd-ryzen-x3d/
                    - text: Read More
                    - generic [ref=e217]: Intel Nova Lake vs AMD Ryzen X3D
          - listitem [ref=e221]:
            - article [ref=e222]:
              - link [aria-hidden] [ref=e223] [cursor=pointer]:
                - /url: https://www.applegadgetsbd.com/blog/tips-tricks/how-to-stop-laptop-fan-noise/
              - generic [ref=e226]:
                - generic [ref=e227]:
                  - link "Tips & Tricks" [ref=e230] [cursor=pointer]:
                    - /url: https://www.applegadgetsbd.com/blog/category/tips-tricks/
                  - heading [level=2] [ref=e231]:
                    - link "How to Stop Laptop Fan Noise" [ref=e232] [cursor=pointer]:
                      - /url: https://www.applegadgetsbd.com/blog/tips-tricks/how-to-stop-laptop-fan-noise/
                  - time [ref=e235]: December 21, 2026
                - paragraph [ref=e237]: Have you ever wondered why your laptop fan gets so loud, even when you are doing something as simple as browsing the internet? A noisy laptop fan can be frustrating,…
                - paragraph [ref=e240]:
                  - link "Read More How to Stop Laptop Fan Noise" [ref=e241] [cursor=pointer]:
                    - /url: https://www.applegadgetsbd.com/blog/tips-tricks/how-to-stop-laptop-fan-noise/
                    - text: Read More
                    - generic [ref=e242]: How to Stop Laptop Fan Noise
          - listitem [ref=e246]:
            - article [ref=e247]:
              - link [aria-hidden] [ref=e248] [cursor=pointer]:
                - /url: https://www.applegadgetsbd.com/blog/buying-guides/mixer-grinder-vs-blender-which-one-is-right-for-you/
              - generic [ref=e251]:
                - generic [ref=e252]:
                  - link "Buying Guides" [ref=e255] [cursor=pointer]:
                    - /url: https://www.applegadgetsbd.com/blog/category/buying-guides/
                  - heading [level=2] [ref=e256]:
                    - 'link "Mixer Grinder Vs Blender: Which One is Right for You" [ref=e257] [cursor=pointer]':
                      - /url: https://www.applegadgetsbd.com/blog/buying-guides/mixer-grinder-vs-blender-which-one-is-right-for-you/
                  - time [ref=e260]: December 20, 2026
                - paragraph [ref=e262]: Grinding spices for curry and making a glass of mango smoothie are two very different kitchen tasks. But when shopping for a mixer grinder or blender, you might find it…
                - paragraph [ref=e265]:
                  - 'link "Read More Mixer Grinder Vs Blender: Which One is Right for You" [ref=e266] [cursor=pointer]':
                    - /url: https://www.applegadgetsbd.com/blog/buying-guides/mixer-grinder-vs-blender-which-one-is-right-for-you/
                    - text: Read More
                    - generic [ref=e267]: "Mixer Grinder Vs Blender: Which One is Right for You"
          - listitem [ref=e271]:
            - article [ref=e272]:
              - link [aria-hidden] [ref=e273] [cursor=pointer]:
                - /url: https://www.applegadgetsbd.com/blog/buying-guides/ultimate-room-heater-buying-guide-how-to-choose-the-right-heater-and-stay-safe/
              - generic [ref=e276]:
                - generic [ref=e277]:
                  - link "Buying Guides" [ref=e280] [cursor=pointer]:
                    - /url: https://www.applegadgetsbd.com/blog/category/buying-guides/
                  - heading [level=2] [ref=e281]:
                    - 'link "Ultimate Room Heater Buying Guide: How to Choose the Right Heater and Stay Safe" [ref=e282] [cursor=pointer]':
                      - /url: https://www.applegadgetsbd.com/blog/buying-guides/ultimate-room-heater-buying-guide-how-to-choose-the-right-heater-and-stay-safe/
                  - time [ref=e285]: December 20, 2026
                - paragraph [ref=e287]: Cold winter mornings and chilly nights can make everyday activities uncomfortable. A room heater helps keep indoor temperatures comfortable, but choosing one takes more than comparing prices and wattage. Heating…
                - paragraph [ref=e290]:
                  - 'link "Read More Ultimate Room Heater Buying Guide: How to Choose the Right Heater and Stay Safe" [ref=e291] [cursor=pointer]':
                    - /url: https://www.applegadgetsbd.com/blog/buying-guides/ultimate-room-heater-buying-guide-how-to-choose-the-right-heater-and-stay-safe/
                    - text: Read More
                    - generic [ref=e292]: "Ultimate Room Heater Buying Guide: How to Choose the Right Heater and Stay Safe"
        - navigation "Page navigation" [ref=e296]:
          - heading "Page navigation" [level=2] [ref=e297]
          - generic [ref=e298]:
            - generic [ref=e299]: "1"
            - link "2" [ref=e300] [cursor=pointer]:
              - /url: https://www.applegadgetsbd.com/blog/page/2/
            - link "3" [ref=e301] [cursor=pointer]:
              - /url: https://www.applegadgetsbd.com/blog/page/3/
            - generic [ref=e302]: …
            - link "70" [ref=e303] [cursor=pointer]:
              - /url: https://www.applegadgetsbd.com/blog/page/70/
            - link "Next Page" [ref=e304] [cursor=pointer]:
              - /url: https://www.applegadgetsbd.com/blog/page/2/
      - complementary [ref=e309]:
        - generic [ref=e310]:
          - figure [ref=e312]:
            - link [ref=e313] [cursor=pointer]:
              - /url: https://www.applegadgetsbd.com/offer/happy-hour
          - search [ref=e315]:
            - generic [ref=e316]:
              - searchbox "Search" [ref=e317]
              - button "Search" [ref=e318] [cursor=pointer]
          - heading "Trending Products" [level=2] [ref=e320]
          - generic [ref=e322]:
            - figure [ref=e323]
            - paragraph [ref=e325]:
              - link "iPhone 18 Pro Max" [ref=e326] [cursor=pointer]:
                - /url: https://www.applegadgetsbd.com/product/iphone-18-pro-max
          - generic [ref=e328]:
            - figure [ref=e329]
            - paragraph [ref=e331]:
              - link "Apple AirPods 5" [ref=e332] [cursor=pointer]:
                - /url: https://www.applegadgetsbd.com/product/apple-airpods-5
          - generic [ref=e334]:
            - figure [ref=e335]
            - paragraph [ref=e337]:
              - link "AMD Ryzen 5 8400F with RTX 3050 Gaming PC" [ref=e338] [cursor=pointer]:
                - /url: https://www.applegadgetsbd.com/product/amd-ryzen-5-8400f-with-rtx-3050-gaming-pc
          - generic [ref=e341]:
            - heading "Recent Posts" [level=2] [ref=e342]
            - list [ref=e343]:
              - listitem [ref=e344]:
                - img "Car Accessories Every Driver in Bangladesh Should Own" [ref=e346]
                - link "10 Car Accessories Every Driver in Bangladesh Should Own" [ref=e347] [cursor=pointer]:
                  - /url: https://www.applegadgetsbd.com/blog/others/10-car-accessories-every-driver-should-own/
              - listitem [ref=e348]:
                - img "best_budget_refrigerators" [ref=e350]
                - link "5 Best Budget Refrigerators Under 45k in Bangladesh" [ref=e351] [cursor=pointer]:
                  - /url: https://www.applegadgetsbd.com/blog/buying-guides/best-budget-refrigerator/
              - listitem [ref=e352]:
                - link "Essential Geyser Safety Tips for Bangladeshi Homes" [ref=e354] [cursor=pointer]:
                  - /url: https://www.applegadgetsbd.com/blog/tips-tricks/essential-geyser-safety-tips/
              - listitem [ref=e355]:
                - 'link "iPhone 18 Pro vs iPhone 17 Pro: Is the Upgrade Worth It?" [ref=e357] [cursor=pointer]':
                  - /url: https://www.applegadgetsbd.com/blog/comparisons/iphone-18-pro-vs-iphone-17-pro/
              - listitem [ref=e358]:
                - 'img "Samsung Galaxy S27 Ultra: Expected Specs, Release Date and Price" [ref=e360]'
                - 'link "Samsung Galaxy S27 Ultra: Expected Specs, Release Date and Price in Bangladesh" [ref=e361] [cursor=pointer]':
                  - /url: https://www.applegadgetsbd.com/blog/techtrends/samsung-galaxy-s27-ultra-specs-release-date-and-price/
  - contentinfo [ref=e362]:
    - generic [ref=e367]:
      - navigation "Footer" [ref=e371]:
        - list [ref=e373]:
          - listitem [ref=e374]:
            - link "About Blog" [ref=e375] [cursor=pointer]:
              - /url: https://www.applegadgetsbd.com/blog/about-blog/
          - listitem [ref=e376]:
            - link "Contact Blog Team" [ref=e377] [cursor=pointer]:
              - /url: https://www.applegadgetsbd.com/blog/contact-blog-team/
      - paragraph [ref=e383]: © 2027 AppleGadgets Blog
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
> 53 |     expect.soft(d.h1.length, 'has an H1').toBeGreaterThan(0);
     |                                           ^ Error: has an H1
  54 |     expect.soft(d.canonical, 'canonical present').not.toBe('');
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