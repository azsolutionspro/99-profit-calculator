# 99 Profit Calculator – SEO Plan (Roman Urdu)

Date: 27 Nov 2026. Host: Cloudflare Pages (`*.pages.dev` subdomain). Ye guide research aur site ke code par based hai. Koi bhi SEO "#1 ki guarantee" nahi deta, ye plan sirf sahi raasta hai.

## 1. Competitors kaun hain (search research)

| Competitor | Kya karta hai | Kamzori |
|---|---|---|
| sellercalculator.vercel.app | Daraz, Shopify, Etsy, TikTok Shop ke profit/fee calculators + blog | Fee-based hisaab, 99 ending ya slab profit nahi, English only |
| everycalculators.com (Daraz Profit Calculator) | Daraz fees + net profit, examples ke saath | Sirf Daraz seller ke liye, reseller/COD pricing nahi |
| Markaz (blogs: reseller margin, COD, delivery) | Pricing guides, door-price formula, reselling app | Calculator unki app ke andar, aur unka maqsad apni app becha hai |
| Kaarobar (Shopify app) | COD order ka net profit, RTO, tax | Shopify store chahiye, paid plans |
| Shiprocket, Zendrop, Harvest, TrueProfit, Doba | Generic profit margin / dropshipping calculators | Pakistan, PKR, COD, Roman Urdu nahi |
| WeProms blog | Pakistan ecommerce ke hidden costs par article | Calculator nahi, sirf article |

## 2. Hum kahan jeet sakte hain (gaps)

1. **"99 ending price" + slab profit**: search mein koi bhi aisa tool nahi mila jo price ko khud 99 par round kare aur rounding ke baad asal profit dikhaye. Ye aapki unique cheez hai.
2. **Roman Urdu + English mix**: Pakistan ka seller aksar Roman Urdu mein search karta hai. Bade tools English-only hain.
3. **Reseller / COD angle**: competitors ya to marketplace seller (Daraz) ke liye hain ya foreign dropshipping ke liye.
4. **Zero friction**: no signup, no ads, no app install, open source. Ye cheezen trust deti hain.
5. **PNG download + copy summary**: WhatsApp par customer ya partner ko bhejne ke liye kaam ki feature.

## 3. Keywords jin par focus karein

- Main: `99 profit calculator`, `price calculator Pakistan`, `selling price calculator PKR`
- Reseller/COD: `reseller price calculator Pakistan`, `COD price calculator`, `dropshipping pricing Pakistan`
- Long tail (page mein already hain): `price ending in 99`, `margin vs markup`, `delivery charges price mein shamil`
- Roman Urdu phrases (page mein already hain): `price 99 par kyun khatam karni chahiye`, `final price kaise banti hai`, `profit slab`

## 4. On-page (index.html mein ho chuka)

- Title (60 se kam), meta description (156 chars), canonical, robots meta, hreflang `en-pk`
- Open Graph + Twitter card (`og-image.png` 1200x630 bana di gayi hai)
- JSON-LD: `WebSite`, `Organization`, `WebApplication` (free, PKR), `FAQPage` (visible FAQ se bilkul match)
- Ek `h1`, saaf `h2/h3` structure, skip-link, `noscript` note
- Insani likha hua content: kyun 99, formula, 3 misalein (calculator ke asal hisaab se), margin vs markup, COD tips, FAQ
- Speed: 5 Google font families ki jagah sirf 2 (Montserrat + DM Sans). Ye Core Web Vitals ke liye faida mand hai
- Purana galat `apple-touch-icon type="ico"` tag hata diya

## 5. Technical SEO (Cloudflare Pages)

1. GitHub repo banayein, in files ko root mein rakhein: `index.html`, `robots.txt`, `sitemap.xml`, `_headers`, `site.webmanifest`, `og-image.png`, aur favicon files.
2. Cloudflare dashboard, Workers & Pages, Create, Pages, Connect to Git, repo chunein. Build command khali, output directory `/`.
3. Project ka naam wohi rakhein jo URL mein hai. **Pages URL `https://<project>.pages.dev` hoga.** Agar naam `99-profit-calculator` nahi hai to `index.html`, `robots.txt`, `sitemap.xml` mein purana URL replace karein (Find & Replace).
4. Favicon files (`favicon.ico`, `favicon-16x16.png`, `favicon-32x32.png`, `apple-touch-icon.png`) aur `android-chrome-192x192.png`, `android-chrome-512x512.png` apne paas se rakhein. Inke bina console mein 404 aayenge. Free generator: realfavicongenerator.net.
5. `_headers` mein CSP laga di gayi hai. Agar baad mein analytics ya koi script add karein to CSP mein uska domain add karna hoga.
6. Test: PageSpeed Insights, Rich Results Test (FAQ + WebApplication), Mobile-Friendly check.

## 6. Search engines ko batana

- **Google Search Console**: "URL prefix" property chunein (pages.dev par DNS verification nahi hoti), HTML tag method se verify karein, phir sitemap submit karein aur "URL Inspection" se indexing request karein.
- **Bing Webmaster Tools**: wahi process, ya GSC se import.
- Verification ka meta tag `<head>` mein daalna hoga, wo tab milega jab aap property add karein.

## 7. Off-page (asli mehnat yahan hai)

Naya domain-less site ko backlinks aur mention chahiye. Free tareeqe:

1. **GitHub README** mein live link, description aur topics (`ecommerce`, `pakistan`, `profit-calculator`) lagayein. GitHub repo ka "About" box mein website URL zaroor daalein.
2. **Facebook groups** (Daraz sellers, dropshipping Pakistan, reselling groups): sirf madad ke andaz mein, spam nahi. Screenshot ya PNG summary ke saath post karein.
3. **YouTube short/Reels**: "30 second mein 99 price nikalein" demo, description mein link.
4. **Reddit** (r/pakistan_business jaisi communities, rules parh kar), **Quora** par relevant sawalon ke jawab.
5. **Dev communities**: Product Hunt, Hacker News (Show HN), dev.to par "open source" angle se.
6. Azsolutionspro site se footer/portfolio link: aap pehle hi link kar rahe hain, wahan se is calculator par bhi link dein.
7. Doosre Pakistani ecommerce blogs/channels ko email karein: "free tool, aapke readers ke kaam ka".

## 8. Content jo traffic layega (agle mahine)

Single page se zyada nahi chalega. Agle step mein alag pages (aur sitemap mein add karein):

- `/margin-vs-markup` (calculator + explanation)
- `/cod-price-calculator` (return risk ke saath)
- `/daraz-price-kaise-set-karein` (Roman Urdu guide, sirf wo fees likhein jo Seller Center par verified hon)

Har page ka apna title, description, canonical aur 500+ words ka asli content ho.

## 9. Kya nahi karna

- Fake reviews ya fake rating schema (Google penalty dega)
- Keywords ki bharmar ya doosri site ka content copy karna
- Bohat saari directory/spam backlinks
- Competitor ke fee numbers bina verify kiye copy karna. Daraz ki fees category ke hisaab se badalti hain.

## 10. Free subdomain ki hudood (sach)

`*.pages.dev` shared domain hai. Rank ho sakta hai, lekin brand search aur trust banana aksar mushkil hota hai. Jab budget ho to custom domain (`.com` ya `.pk`) lein aur Cloudflare Pages mein connect karein, purane URL se 301 redirect lag jayega. Tab tak upar wala plan follow karein.

## 11. Replace karne wali cheezein (checklist)

- [ ] `https://99-profit-calculator.pages.dev` ko apne real URL se replace karein (index.html, robots.txt, sitemap.xml)
- [ ] Footer mein `https://github.com/YOUR-USERNAME/99-profit-calculator` ko asli GitHub link se
- [ ] Favicon aur android-chrome icons upload karein
- [ ] Search Console verification tag add karein
- [ ] Rich Results Test se schema check karein
