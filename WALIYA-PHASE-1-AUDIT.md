# Waliya Website — Phase 1 Project Audit

**Audit date:** 7 December 2026  
**Scope:** Existing repository and publicly accessible website  
**Mode:** Audit only. No application code, configuration, dependencies, or live-site settings were changed.

## Evidence and limitations

Findings are based on the source tree, dependency lockfile, public assets, live page and sitemap responses, and a live responsive check of the Arabic contact page at 390px and 1366px viewport widths. Tablet behavior was not directly tested. Lighthouse scores, Core Web Vitals, and other measured performance scores were not available and are not claimed here.

The worktree already contained changes at the time of the source audit: `src/pages/client-stories.astro` was modified and `src/components/ClientDrawer.astro` was untracked. These were not made as part of this audit.

## A. Executive Summary

Waliya's current site is a small, technically straightforward Astro website with English and Arabic routes. It is a useful foundation for the planned transformation, but its content and visual direction currently present Waliya primarily as a digital agency and business-support provider—not yet as the forward-looking, diversified business enterprise described in the intended positioning:

> **WALIYA — Building Businesses. Enabling Possibilities.**

The current site has reusable layouts and components, responsive Tailwind styles, a real RTL document layout, basic metadata, a generated sitemap, and a configured Vercel adapter. However, several issues should be resolved before or during a redesign:

- Portfolio statistics and other outcome claims are published without supporting evidence in the repository.
- Analytics, form processing, geolocation lookup, privacy disclosures, and legal statements need confirmation.
- Canonical URLs and sitemap use `waliya.in`, while the live site is served on `www.waliya.in`.
- English and Arabic are not equivalent in content or functionality.
- Some Arabic links lead to English routes even where an Arabic translation exists.
- Direct JPG assets are large and have no responsive image variants.
- Portfolio presentation does not yet distinguish owned ventures from client projects.

The Arabic experience has a sound technical starting point—separate `/ar/` routes, a dedicated RTL layout, Arabic typography, and a visible language switcher—but needs parity, bidi, link, and SEO refinements.

## B. Technology Stack

| Area | Finding |
|---|---|
| Framework | Astro 7.4.12 |
| Languages | Astro, HTML, CSS, TypeScript-style Astro scripts, inline JavaScript |
| Rendering | Static Astro pages with selective client-side scripts |
| Build tooling | Astro and Vite |
| CSS | Tailwind CSS 4.3.5 via `@tailwindcss/vite` |
| Component library | None identified |
| UI framework | No React, Next.js, Vue, Svelte, or similar framework identified |
| Icons | Inline SVG; no icon package identified |
| Animation | CSS transitions/keyframes and native browser APIs such as `IntersectionObserver` |
| Fonts | Inter for general site styling and Tajawal for Arabic; both loaded from Google Fonts |
| Routing | Astro file-based routing |
| Languages | Separate English and Arabic route files; Arabic uses `/ar/` prefix |
| Form processing | Web3Forms |
| Analytics | Google Tag Manager container `GTM-TCTWZ7GX`; live browser also observed a Google Analytics request |
| Location lookup | Cloudflare Trace endpoint, plus browser time-zone detection |
| Other dependency | `country-list` supplies country names |
| CMS/database/auth | None identified |
| Hosting adapter | `@astrojs/vercel` 11.0.22 |
| Sitemap integration | `@astrojs/sitemap` 3.7.6 |
| Node requirement | `>=22.23.4` in `package.json` |

Resolved versions were read from `package-lock.json`; package version ranges are declared in `package.json`.

Images are served directly from `public/`. No use of Astro's image optimization component, responsive `srcset`, or automated WebP/AVIF generation was found.

The Astro configuration sets the site URL to `https://waliya.in`, enables the Vercel adapter, Tailwind's Vite plugin, and sitemap generation. Live requests were observed on `www.waliya.in`; GitHub/Vercel account settings were not inspected.

## C. Project Architecture

### Simplified tree

```text
/
├── astro.config.mjs
├── package.json
├── package-lock.json
├── tsconfig.json
├── README.md
├── public/
│   ├── favicon.ico
│   ├── favicon.svg
│   ├── waliya-logo.svg
│   ├── robots.txt
│   └── images/
│       ├── hero.jpg
│       ├── united-group.jpg
│       ├── united-trust.jpg
│       ├── soulax.jpg
│       ├── aleena-mansur.jpg
│       └── Unsplash/
└── src/
    ├── layouts/
    │   ├── BaseLayout.astro
    │   └── BaseLayoutRTL.astro
    ├── components/
    │   ├── Header.astro
    │   ├── Footer.astro
    │   ├── Hero.astro
    │   ├── Marquee.astro
    │   ├── ServicesGrid.astro
    │   ├── ServiceCard.astro
    │   ├── Process.astro
    │   ├── CTA.astro
    │   ├── PricingModal.astro
    │   ├── ClientDrawer.astro
    │   └── WhatsAppButton.astro
    ├── pages/
    │   ├── index.astro
    │   ├── about.astro
    │   ├── services.astro
    │   ├── client-stories.astro
    │   ├── contact.astro
    │   ├── middle-east.astro
    │   ├── privacy-policy.astro
    │   ├── terms-conditions.astro
    │   └── ar/
    │       ├── index.astro
    │       ├── about.astro
    │       ├── services.astro
    │       ├── client-stories.astro
    │       └── contact.astro
    └── styles/
        └── global.css
```

### Application entry points and shared UI

- English pages use `src/layouts/BaseLayout.astro`; Arabic pages use `src/layouts/BaseLayoutRTL.astro`.
- Both layouts import global CSS and render the shared Header, Footer, and WhatsApp button.
- `src/components/Header.astro` implements primary navigation, mobile navigation, language switching, and theme controls.
- `src/components/Footer.astro` implements footer navigation and business identity/location copy.
- Homepage sections are composed from components including Hero, Marquee, ServicesGrid, Process, and CTA.
- `src/components/ClientDrawer.astro` supplies English case-study drawer content.
- There is no CMS or centralized content collection; most page content is hard-coded into Astro files.

### Environment and integrations

No `process.env` or `import.meta.env` references were found. The Web3Forms access key is embedded in both contact pages; verify it is an intentionally public form key and not a privileged credential. GTM is loaded by both layouts.

The README is still the generic Astro starter-kit guide and does not document the actual Waliya project.

## D. Page-by-Page Audit

### English routes

| Route | Purpose and sections | Findings |
|---|---|---|
| `/` | Lead-generation home: hero carousel, service summary, process, CTA | Clear CTAs; generic agency-led story; “Trusted by 20+ businesses” requires evidence. Hero mentions international markets. |
| `/about` | Company introduction and values | Three explanatory paragraphs and Practical/Unified/Scalable values; no dedicated mission, vision, leadership, or company-history content. |
| `/services` | Service catalogue and pricing modal | Eight service categories; detailed descriptions and package modal. “Unlimited Pages” and service promises need scope qualification. |
| `/client-stories` | Portfolio/case studies | Four projects with challenge/action/result narratives, metrics, and external links. Metrics have no evidence or methodology in source. |
| `/contact` | Enquiry form and contact details | Web3Forms, country and time-zone fields, package prefill, custom status feedback, direct contact information. |
| `/middle-east` | Regional sales landing page | UAE/Saudi/Gulf messaging and claims about time-zone overlap and cost efficiency; no Arabic counterpart. |
| `/privacy-policy` | Privacy disclosure | Covers Web3Forms, Cloudflare and Vercel, but says no advertising tracking cookies while GTM/Google Analytics activity is present. |
| `/terms-conditions` | Terms and conditions | Includes service, IP, payment/tax and governing-law clauses that need legal review. |

### Arabic routes

| Route | Purpose and sections | Findings |
|---|---|---|
| `/ar/` | Arabic homepage | Static hero, marquee, service cards and CTA. It omits the English process section; contact CTAs link to English `/contact`. |
| `/ar/about` | Arabic company introduction | One short paragraph; does not include the English About page's explanatory content or values. |
| `/ar/services` | Arabic service catalogue and pricing modal | Eight services, but the list does not match English: it adds technology consulting and omits packaging as a separate service. |
| `/ar/client-stories` | Arabic portfolio | Static project cards and external links; no metrics or interactive drawers. Copy calls projects illustrative, unlike English presentation. |
| `/ar/contact` | Arabic enquiry form | Arabic labels and location/time-zone prefill. It lacks the English form's custom success/error feedback and has fewer contact details. |

### Missing, unpaired, or potentially unnecessary routes

- No Arabic routes for `/middle-east`, `/privacy-policy`, or `/terms-conditions`.
- No dedicated mission/vision, leadership, owned-ventures, insights, or industries routes.
- `/middle-east` is included in the sitemap but not in the primary navigation.
- The English and Arabic pages duplicate content and behavior rather than using structured translated content.

## E. UI/UX Assessment

### Strengths

- Existing palette is coherent: green, dark green, copper, warm off-white, border grey, and charcoal.
- Layouts generally use generous max-widths, responsive grids, and spacing.
- Header supports desktop/mobile navigation, current-page state, and dark mode.
- Focus-visible outlines are set globally.
- Several animations honor `prefers-reduced-motion`.
- The English client drawer includes Escape handling, focus restoration, and basic focus containment.
- The live Arabic contact page at 390px had no horizontal overflow; its mobile navigation opened and retained RTL direction. At 1366px its desktop navigation displayed with RTL direction.

### Weaknesses and areas to review

- The current visual narrative reads like a digital agency rather than a diversified enterprise.
- There are mixed component treatments: pill-shaped header controls, sharp cards, rounded pricing cards, heavy drawer shadows, and multiple hover-scale effects.
- The homepage is service-led and lacks the intended master brand proposition.
- The carousel adds complexity and is not necessary to explain the broader enterprise brand.
- Dark mode is not fully integrated into a distinct brand system; initial theme behavior defaults to dark unless storage contains `"light"`.
- Mobile, tablet, and desktop behavior was not exhaustively tested across every route.
- Pricing modal behavior should be checked for keyboard focus containment and consistent focus restoration.
- WhatsApp pulsing animation and decorative movement should be reviewed for accessibility and brand fit.

## F. Brand and Content Assessment

### Current positioning

Current copy presents Waliya as a digital solutions and business-services provider for startups and small businesses, working internationally from Hyderabad. The intended direction is a forward-looking diversified enterprise with digital, creative, and business-services activity and the option to expand into other verticals.

### Content opportunities

- Introduce “WALIYA — Building Businesses. Enabling Possibilities.” as the organizing brand idea.
- Define the distinction between the enterprise, its services, client work, and owned ventures.
- Clarify exactly which business-service verticals are currently active.
- Establish mission, vision, company introduction, and enterprise language before building supporting pages.
- Align English and Arabic content scope and functionality without assuming literal word-for-word translation.
- Make CTAs correspond to the visitor's context: service enquiry, venture, partnership, or regional contact.

### Claims requiring confirmation

The source includes these quantitative or factual claims without supporting evidence in the repository:

- “Trusted by 20+ businesses”.
- United Trust: more than 31 years of service, ISO certification, 2x volunteer inquiries, and 40% organic traffic growth.
- United Group: 3x B2B inquiries and 60% faster page loading.
- Soulax: 45% more qualified demo requests and 2x session duration.
- Aleena Mansur: three sponsorship inquiries and 80% increased global audience reach.
- Middle East page: 1.5-hour UAE time-zone overlap and cost advantage over local agencies.
- Other phrases such as “world-class,” “premium,” and “global standards” need substantiation or should be treated as positioning rather than measured facts.

Claims should be supported by sources, dates, methodology, client approval, and permission to publish—or removed/qualified.

## G. Portfolio Assessment

### Existing projects

The English portfolio presents the following as client projects:

- The United Group.
- The United Trust.
- Soulax.
- Aleena Mansur.

Do not infer any additional ownership or client relationships beyond the information confirmed for this audit.

### Additional projects and classification

| Project | Classification | Recommended presentation |
|---|---|---|
| Waliya Catering — `https://catering.waliya.in/` | Owned business venture | Show under “Owned Ventures” or “Waliya Businesses”, not as a client case study. |
| SVF Polymers — `https://svf-polymers-v1.vercel.app/` | Client project | Include in client work after confirming approved scope, content, and any performance claims. |

The existing portfolio implementation is data-driven inside the page, but the content model only represents client stories and assumes client-style profile, challenge, action, result, and metrics. Add explicit project classification so owned ventures and client projects are represented separately. Confirm the permission, evidence, and role for each portfolio item before publication.

## H. SEO, Performance, and Accessibility Assessment

### SEO findings

**Present in source:**

- Page titles and meta descriptions.
- Canonical link tags.
- Open Graph title, description, URL and image.
- Twitter card/title/description/image metadata.
- Sitemap integration and a public `robots.txt`.
- English/Arabic alternate tags for the core translated routes.
- Alt text for the portfolio images; homepage decorative hero images have empty alt text.

**Issues and gaps:**

- `astro.config.mjs` sets `https://waliya.in`; live pages are served on `www.waliya.in`. Canonical, sitemap, robots, and live host should use one preferred host.
- `robots.txt` points to `https://waliya.in/sitemap-index.xml`; the live sitemap is available but uses the non-www host.
- Layout hreflang declares `en-AE`, `en-SA`, `en`, `ar-AE`, `ar-SA`, `ar`, and `x-default`; the sitemap shows generic `en`/`ar`. Confirm regional variants and make output consistent.
- Language alternates are limited to selected translated routes. Arabic legal and regional routes do not exist.
- Arabic homepage CTAs can route users into English content.
- All pages use the same hero image as OG image.
- No JSON-LD structured data was found for Organization, WebSite, BreadcrumbList, or portfolio entries.
- Regional landing-page indexability and long-term purpose should be confirmed.

### Performance findings

No Lighthouse or Web Vitals scores were collected.

Verified asset sizes and dimensions:

| Asset | Dimensions | Size |
|---|---:|---:|
| `public/images/hero.jpg` | 2400×1600 | 439.5 KB |
| `public/images/united-trust.jpg` | 1280×800 | 588.8 KB |
| `public/images/united-group.jpg` | 1280×978 | 353.4 KB |
| `public/images/soulax.jpg` | 1280×880 | 464.2 KB |
| `public/images/aleena-mansur.jpg` | 1280×1095 | 667.9 KB |
| `public/images/Unsplash/img2.jpg` | 2400×1600 | 1.07 MB |
| `public/images/Unsplash/img5.jpg` | 2400×3200 | 1.62 MB |

Other code-level observations:

- Direct JPG loading; no responsive `srcset` or modern-format generation identified.
- The first carousel image is eager/high priority; later slides use lazy loading.
- Portfolio images use lazy loading but do not declare explicit width/height.
- Google Fonts are loaded externally; the global CSS `@import` loads Inter, while the RTL layout separately loads Tajawal.
- GTM and Web3Forms add third-party requests. The live browser observed a Google Analytics collection request, which needs to be reconciled with the privacy statement.
- Several Unsplash assets are present; whether all are used should be verified before reducing deployment asset weight.

### Accessibility findings

- Semantic `header`, `nav`, `main`, `footer`, headings, forms and labels are present in reviewed routes.
- Header menu and theme controls expose ARIA state/labels; Arabic contact form labels are programmatically associated with inputs.
- Reduced-motion handling exists for major animations.
- The pricing modal does not implement a full focus trap.
- Email, telephone, Latin names, time-zone strings and numbers in Arabic content do not consistently declare LTR direction or bidi isolation.
- Color contrast has not been measured; no numeric compliance claim is made.
- Keyboard and screen-reader testing across all pages has not been performed.

## I. Arabic Language and RTL Audit

### Routing and language switcher

Arabic is implemented as separate Astro files under `/ar/`, using a dedicated RTL layout—not through an i18n library. The shared Header maps among equivalent English/Arabic routes for home, services, About, Client Stories, and Contact. The live Arabic contact switcher linked to `/contact`, its English counterpart.

Exceptions and broken parity:

- `/middle-east` has no Arabic equivalent; the switcher falls back to the language homepage.
- Privacy Policy and Terms & Conditions have no Arabic equivalents; Arabic footer links lead to English versions.
- The Arabic homepage's contact CTAs link to English `/contact`, although `/ar/contact` exists.
- Switcher labels are “EN” and “عربي”; the redesign should use an explicit, clearly visible **English / العربية** label.

### RTL behavior and responsive check

- `BaseLayoutRTL.astro` sets `<html lang="ar" dir="rtl">`; the live Arabic contact page confirmed `lang="ar"`, `dir="rtl"`, and computed body direction `rtl`.
- The header, main page and mobile menu computed as RTL.
- At 390px width, the mobile menu opened, the desktop nav was hidden, and the page had no horizontal overflow.
- At 1366px width, the desktop navigation displayed with RTL direction.
- Tablet width was not directly tested. The above results concern the live contact page only, not every route or device.
- Layouts use responsive grids and flex behavior, but RTL-specific ordering and physical left/right styles need review page by page.

### Typography and mixed-direction content

- Tajawal is loaded for Arabic; live browser check confirmed it was available.
- Inter is also imported globally, so Arabic pages may request both families.
- Arabic contact fields display Latin values (for example `India` and `Asia/Kolkata (GMT+5:30)`) in an RTL form. Their computed direction is RTL. Email and phone links likewise have no explicit `dir="ltr"` or bidi isolation.
- No specific rendering failure was confirmed in the live check, but Latin text, punctuation, phone digits, email addresses, and numeric claims should receive explicit bidi treatment and cross-device QA.

### Icons and directional elements

- Inline SVG icons are used rather than a directional icon set.
- Some arrows and transitions are physically directed (`translateX`, `origin-left`) and may feel reversed in RTL.
- External-link arrows such as ↗ are not inherently directional navigation and should be judged by meaning; do not mirror all icons automatically.
- Shared components should use logical CSS properties for inline-start/end placement and test both directions.

### Language-specific SEO

- Arabic pages have Arabic titles/descriptions and a language-specific canonical.
- Live `/ar/contact/` emitted Arabic metadata and alternate links to the English and Arabic contact routes.
- The site/sitemap host mismatch also affects Arabic canonical and hreflang output.
- Layout hreflang declares regional variants absent from sitemap alternates; regional language targeting needs confirmation.
- Arabic legal pages are missing, and some Arabic homepage links leave the Arabic route.

**Conclusion:** Arabic support is a valid technical starting point, but content, feature, route, and metadata parity are incomplete. Both languages should be treated as equal design and implementation targets.

## J. Logo and Brand Asset Assessment

- `public/waliya-logo.svg`: SVG wordmark with 85×18 viewBox and dark-green fill `#2A4D24`.
- `public/favicon.svg`: 100×100 rounded warm off-white square with a dark-green “W”.
- `public/favicon.ico` also exists.
- The logo is suitable as a compact header wordmark but has no identified reverse, monochrome, icon-only, or dark-mode variants.
- Header dark mode inverts the logo with CSS rather than using a purpose-built variant.
- The favicon “W” and wordmark do not form a complete documented identity system.
- No brand guide, clear-space rules, or logo-use guidance was found.

## K. Priority Recommendations

### P0 — Critical

1. Standardize the canonical domain across Vercel/live routing, sitemap, robots, canonical links and hreflang.
2. Verify, substantiate, qualify, or remove portfolio metrics and other quantitative claims.
3. Confirm permissions and factual claims for all client portfolio items.
4. Review privacy disclosures against GTM/Google Analytics behavior, Web3Forms, Cloudflare, Vercel and consent obligations.
5. Confirm the Web3Forms key is intended for public client-side use and add appropriate spam protection.
6. Have legal/tax statements and the contracting entity reviewed by qualified professionals.

### P1 — Important improvements

1. Establish the enterprise positioning, mission, vision, current verticals and distinction between owned ventures and client services.
2. Bring Arabic and English to equivalent content and functional coverage; correct Arabic CTAs that point to English routes.
3. Define translated-page relationships and ensure the switcher preserves equivalent routes wherever translations exist.
4. Add Waliya Catering as an owned venture and SVF Polymers as a client project, with role and content approved.
5. Add structured data and page-appropriate OG images.
6. Optimize large images and provide responsive modern formats.
7. Resolve entity name spelling and legal identity consistently.
8. Reconcile regional hreflang declarations and sitemap output.

### P2 — Design and experience enhancements

1. Create a premium corporate design system aligned to the intended Waliya positioning.
2. Refine the logo family and favicon.
3. Standardize cards, CTA buttons, drawers, and modal interactions.
4. Improve dark-mode design consistency and review the initial theme choice.
5. Audit mobile/tablet layouts and reduce unnecessary animation.
6. Use logical CSS properties and review directional details in RTL.
7. Add explicit bidi handling for mixed Arabic/English data.
8. Update the generic starter README.

### P3 — Future opportunities

1. Create dedicated owned-venture and case-study detail pages.
2. Add leadership, industries, insights, or governance content when the organization has approved material.
3. Add region-specific content only when operational claims are confirmed.
4. Introduce CMS editing only if the expected publishing workflow justifies it.
5. Add portfolio filters by type, industry, or business vertical.
6. Establish naming and identity guidance for future ventures.

## L. Recommended Implementation Architecture

Preserve Astro, Tailwind, static rendering where practical, and the existing Vercel adapter. Keep Astro file-based routes and build on existing shared layouts rather than replacing the stack without a technical reason.

Recommended structure and behaviors:

- One shared design system and reusable layouts, with first-class `lang` and `dir` settings per locale.
- Centralized typed content for services, client projects, owned ventures, and translated page metadata.
- Explicit portfolio type such as `client` or `owned-venture`; separate presentation templates where their purposes differ.
- Paired locale routes/content records so the language switcher can navigate to a translated equivalent and can use a deliberate fallback when none exists.
- Matching English/Arabic page sections and functional behaviors, while allowing culturally and linguistically appropriate content layout.
- Use CSS logical properties and dedicated RTL QA for navigation, cards, drawers, modal alignment, arrows, icons and focus flow.
- Apply `dir="ltr"` or bidi isolation to email addresses, telephone numbers, URLs, Latin names and other mixed-direction fragments where appropriate.
- Load an approved Arabic font intentionally; avoid unnecessary font requests.
- Centralize canonical, hreflang, Open Graph, sitemap and JSON-LD generation on one approved domain.
- Use Astro image optimization or a suitable build-time pipeline for responsive formats.
- Ensure all dialogs support Escape, focus containment, focus return and scroll management.
- Treat consent, analytics, form processing and privacy documentation as part of the production design.

Do not add a CMS or a client-side UI framework unless content-editing or interaction requirements justify the additional dependency.

## M. Questions and Dependencies

### Brand and business

1. Is `waliya.in` or `www.waliya.in` the preferred canonical domain?
2. What is Waliya's exact legal/registered entity name? Is “Waliya Enterprizes” correct?
3. What are the approved mission and vision statements?
4. Which business verticals are active today, and which are only future possibilities?
5. Which services are in the current core offer?
6. How should the enterprise, services and owned ventures relate in the brand architecture?

### Arabic and localization

7. Should all primary pages, including legal and Middle East pages, have Arabic equivalents?
8. Are English and Arabic intended to have full content and functionality parity across all pages?
9. Should the language switch preserve the current route when a translation is missing, or use a defined language landing page?
10. Is the Arabic switcher label approved as “العربية”?
11. Are regional variants (UAE/Saudi Arabic or English) genuinely distinct experiences, or should generic `ar` and `en` be used?
12. Which Arabic font and number/phone formatting conventions are approved?

### Portfolio and claims

13. Which existing projects are approved for public portfolio use, and what is Waliya's role in each?
14. What evidence, measurement period and methodology support each published metric?
15. Does Waliya have permission to publish client names, screenshots, results and testimonials?
16. Is Waliya Catering confirmed as an owned venture for public brand presentation?
17. Is SVF Polymers confirmed as a client project, and what project scope may be described?
18. What is Aleena Mansur's confirmed relationship to Waliya?

### Operations, privacy and technical

19. Is the Web3Forms access key restricted appropriately, and what spam protection is required?
20. What tags and cookies are configured in Google Tag Manager? What consent process is required?
21. Are Cloudflare IP-based country lookup and browser time-zone detection still required?
22. What business address, contact details, service response times and operating hours may be published?
23. Have legal, tax, payment, privacy and jurisdiction statements been reviewed by qualified advisers?
24. Which browser/device combinations and accessibility standards should be used for acceptance testing?
25. Is `/middle-east` an active campaign, a long-term regional landing page, or a route to retire?
26. Is a CMS or other content-publishing workflow required after launch?

