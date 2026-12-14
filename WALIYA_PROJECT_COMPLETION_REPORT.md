# WALIYA Website Project Completion Report

**Prepared:** 14 December 2026  
**Release disposition:** **Blocked pending owner review, deployment, and post-deployment verification.** The current local build is complete and passes the checks recorded below, but it has not been deployed and the live site is materially behind it.

This report distinguishes work verified in the repository from production behavior and external approvals. It is an implementation and release record, not legal advice, a compliance certification, or proof of search or conversion performance.

## A. Project overview

### Brand and positioning

- **Public brand:** WALIYA
- **Business identity:** Waliya Enterprizes
- **Tagline:** “Building Businesses. Enabling Possibilities.”
- **Current primary website service:** Web Design & Development
- Waliya welcomes international enquiries. Target markets are not represented as offices, legal entities, or established operations.
- Waliya Catering is an owned venture and is shown separately from client projects.

### Technology and architecture

- **Framework:** Astro, configured with the Vercel adapter and static output.
- **Styling/build:** Tailwind CSS 4 through Vite; Astro components and TypeScript in component frontmatter/scripts.
- **Routing:** Astro file-based routes, with English routes at the root and Arabic routes under `/ar/`.
- **Deployment assumption:** Vercel. The production deployment source and its Git branch must be confirmed by the owner.
- **Integrations:** Astro sitemap, Web3Forms contact submissions, Cloudflare trace country suggestion, Google Tag Manager, Google Fonts, and external project links.
- **CMS:** None found in the application.
- **Application storage:** Theme preference in `localStorage`; a temporary contact-origin path in `sessionStorage`.

Simplified project structure:

```text
astro.config.mjs
public/
  images/
  robots.txt
  favicon-refined.svg
src/
  components/        shared navigation, page sections, project cards/drawers
  layouts/           English and Arabic shared layouts
  pages/             eight English routes
    ar/              eight Arabic routes
  styles/global.css
  utils/url.ts
```

### Final route inventory

| English | Arabic |
|---|---|
| `/` | `/ar/` |
| `/about/` | `/ar/about/` |
| `/services/` | `/ar/services/` |
| `/client-stories/` | `/ar/client-stories/` |
| `/contact/` | `/ar/contact/` |
| `/middle-east/` | `/ar/middle-east/` |
| `/privacy-policy/` | `/ar/privacy-policy/` |
| `/terms-conditions/` | `/ar/terms-conditions/` |

## B. Completed work

The following work is present in the current local implementation. “Complete” here means locally implemented; it does not mean deployed.

- **Audit and strategy:** The initial repository/site audit is recorded in `WALIYA-PHASE-1-AUDIT.md`. Brand, service focus, bilingual requirements, route needs, portfolio classification, and content safeguards were carried through subsequent phases.
- **Design foundation and brand assets:** Shared navy/ivory/gold styling, English and Arabic typography, theme support, navigation/footer, refined logo variants, and favicon were added while preserving the original logo assets.
- **Homepage:** English and Arabic homepages use the current web-design/development positioning, portfolio previews, separate Owned Ventures presentation, business approach, and contact calls to action.
- **About and Services:** English and Arabic versions were aligned around the current business identity, web design/development focus, project process, and optional maintenance/support subject to agreement.
- **Client Stories and Owned Ventures:** Six external client projects are presented: The United Group, The United Trust, Soulax, Aleena Mansur, SVF Polymers, and DataPoint Tech. Waliya Catering is separately presented as an owned venture. Unsupported numeric performance claims were removed or neutralized.
- **DataPoint Tech:** Authentic logo and desktop/mobile site imagery are used. The case study lists the confirmed deliverables: logo design, website design, and website development.
- **SVF Polymers:** Presented as a client project with a project-preview link; detailed project claims were kept conservative where scope was not confirmed.
- **Contact:** Both locales retain the Web3Forms flow, required-field validation, localized feedback, package prefill handling, country/time-zone suggestions, and contextual return links.
- **Middle East:** English and Arabic pages welcome regional enquiries without claiming local offices or established regional operations.
- **Technical and international SEO:** Local layouts provide page-specific metadata, `www` canonicals, reciprocal generic English/Arabic hreflang, page-specific English `x-default`, Open Graph/Twitter metadata, and structured data.
- **Trailing slash normalization:** Astro is configured with `trailingSlash: 'always'`; internal route links are normalized. The Vercel adapter generated 308 rules in the local build output.
- **Images and accessibility:** Portfolio WebP derivatives are used without deleting source assets. Form labels, image alternatives, focus styling, reduced-motion handling, and keyboard behavior were reviewed and refined.
- **Legal content:** English and Arabic privacy/terms pages were updated to describe verified website behavior and avoid unconfirmed service, tax, jurisdiction, retention, or contractual promises. Qualified legal review remains outstanding.
- **Analytics and Search Console:** The existing GTM/Analytics implementation and lead-measurement constraints were audited. No new tracking, consent behavior, or lead event was added.

## C. Technical implementation and local verification

### Build, routes, metadata, and links

- Fresh `npm run build`: **passed; 16 pages generated**.
- `git diff --check`: **passed**.
- All 16 expected pages exist in the generated build.
- Static-output checks found:
  - 16 unique titles and 16 unique meta descriptions.
  - Exactly one H1 per route.
  - English pages have `lang="en"` and computed LTR direction; Arabic pages have `lang="ar"` and RTL direction.
  - All canonicals use `https://www.waliya.in/` and the route-specific trailing-slash URL.
  - Reciprocal generic `en`/`ar` alternates are present; each `x-default` points to that page’s English counterpart.
  - No unintended `noindex` directives.
  - JSON-LD parses successfully: Organization and WebSite on all routes, with Service markup on the English and Arabic Services routes.
  - Open Graph URL matches the canonical on all routes. A shared site image is used rather than unique social images per page.
  - The generated sitemap has 16 URLs, all on `www.waliya.in`; local `robots.txt` points to `https://www.waliya.in/sitemap-index.xml`.
  - Internal route links use trailing slashes; the static link/asset scan found no missing local references.
- The generated `.vercel/output/config.json` includes Vercel 308 slash-normalization rules. This verifies build output only, not production behavior.

### Functional and responsive checks

- Browser QA covered all 16 routes at **360, 390, 768, 1024, and 1440 px**: 80 route/viewport combinations. All returned 200 locally, had one H1 and the expected locale/direction, and showed no horizontal overflow.
- English/Arabic switching on Client Stories and browser back/forward navigation were verified. A non-fatal native view-transition cancellation warning was observed; destination content and history navigation completed.
- Mobile navigation opened and closed with Escape. Theme choice persisted across locale navigation and reload.
- All **seven** project drawers (six client projects plus the Waliya Catering owned venture) were tested in English and Arabic. Each exposed a modal dialog; Tab/Shift+Tab wrapped, Escape closed it, and focus returned to its trigger.
- Contact checks used local mocks only: invalid form caused no request; mocked success displayed the success state; mocked failure retained the form and displayed the error. Package prefill and localized return links were checked. **No real enquiry was sent.**
- All seven external project destinations tested returned HTTP 200 at check time: The United Group, The United Trust, Soulax, Aleena Mansur, SVF Polymers preview, DataPoint Tech, and Waliya Catering. External availability can change.
- During browser QA, GTM and Cloudflare requests were intercepted/blocked; those resulting network errors were test-environment effects. The Cloudflare country-prefill service and production analytics behavior were not thereby validated.
- Accessibility checks are targeted, not a full WCAG 2.2 AA audit or certification.

### Image delivery and performance evidence

- Original JPG/PNG assets remain in `public/images/`; derivatives are additional files.
- Prior Phase 7.6 file-size comparisons recorded:
  - Four portfolio JPGs: 2,124,124 bytes combined to 300,500 bytes in WebP derivatives.
  - SVF Polymers: 6,983,327-byte source to 641,506-byte card and 629,980-byte drawer derivatives.
  - Waliya Catering: 2,481,274-byte source to an 831,414-byte preview derivative.
  - DataPoint Tech screenshot variants: 5,795,203 bytes of source images to 2,154,144 bytes of served crops/variants.
- These are asset-file comparisons, not measured page-load or Core Web Vitals improvements. No Lighthouse, PageSpeed Insights, CrUX, or field Core Web Vitals scores are claimed.
- English fonts are requested from Google Fonts (Instrument Sans and Inter); Arabic uses Noto Kufi Arabic and Noto Sans Arabic. Font CSS uses `display=swap` and preconnects. GTM is loaded asynchronously.

### Forms, privacy, and analytics

- Contact form fields include name, email, country, message, and optional business name/time zone. Submissions go to Web3Forms. The code does not establish account routing or provider retention.
- Country suggestion requests Cloudflare trace, which necessarily sends connection information such as IP address. Time zone is read from browser settings and is submitted only if present in the form.
- GTM is present in both shared layouts. There is no repository-verified GA4 measurement ID, `generate_lead` event, or verified GA4 key-event configuration. Local browser observation in the analytics audit found Analytics collection requests and cookies; the GTM container’s published tags and consent behavior are external.
- No on-site analytics consent or opt-out control was found. ClientRouter page-view behavior was not verified as reliable and duplicate-free at GTM/GA4 level.
- **`generate_lead` is not operational.** It must not be represented as measured until consent is approved, GTM is verified, and the event is tested after confirmed successful form response without transmitting personal information.

## D. Production versus local

Production was queried at `https://www.waliya.in` on 14 December 2026. These findings are live observations, not inferences from the local build.

| Check | Local build | Live production |
|---|---|---|
| Expected routes | 16 generated | 13 sampled routes return 200; `/ar/middle-east/`, `/ar/privacy-policy/`, `/ar/terms-conditions/` return 404 |
| Canonical host | `www.waliya.in` | Sampled pages canonicalize to non-www `waliya.in` |
| Sitemap | 16 `www` URLs | 13 URLs, all non-www; the three missing Arabic routes are absent |
| `robots.txt` sitemap | Points to `https://www.waliya.in/sitemap-index.xml` | Points to non-www sitemap |
| Hreflang | Reciprocal generic `en`/`ar` | Sampled live pages include `en-AE`, `en-SA`, `ar-AE`, and `ar-SA` |
| `x-default` | English counterpart for each route | Non-home pages point to the homepage |
| Slash behavior | Vercel output contains 308 rule | Sampled no-slash route such as `/about` returns 200 without redirect |
| Home H1 | One | Four H1 elements, including carousel messages |
| Page content | Current approved positioning and project copy | Older homepage, Services, portfolio, and Middle East content remains live, including broader legacy service language |
| Legal pages | Revised locally; last-updated date 14 December 2026 | Older 20 November 2026 text remains live. The live privacy page includes older GDPR-related wording; live terms still mention broader services and unconfirmed tax/jurisdiction/international-client wording. |

**Production release has not occurred.** None of the local SEO, content, image, or route improvements should be described as fixed on the live site until a deployment is made and these checks are repeated.

## E. Outstanding tasks register

| Item | Category | Status | Why it remains outstanding | Required next action | Responsible party | Priority |
|---|---|---|---|---|---|---|
| Review and approve the current working tree | Release management | Requires owner action | Before this report, branch `v2` tracked `origin/main` and the worktree contained 27 modified tracked paths, 52 untracked paths, no deletions, and no staged changes. This work was preserved; the current local changes are not a reviewed release artifact. | Review the full diff and untracked assets, including this report; confirm the intended release branch and Vercel production source. | Owner / engineering | P0 |
| Deploy the approved local implementation | Deployment | Requires deployment | The fresh 16-route build is local only; production still serves older code. | Promote the approved revision through the normal Git/Vercel release process; record deployment URL and deployment status. | Owner / Vercel administrator | P0 |
| Restore all three missing Arabic routes and current page content in production | Routing/content | Requires deployment | Three Arabic routes return 404 and the live marketing/legal pages are stale. | Deploy, then verify every route and the English/Arabic content on the live host. | Owner / engineering | P0 |
| Align live host, canonical, sitemap, robots, hreflang, and `x-default` | Technical SEO | Requires post-deployment verification | Local output is correct, but live pages still canonicalize to non-www, use regional alternates, and send non-home `x-default` to the homepage. | Check all 16 live head sections; verify reciprocal generic alternates, page-specific English fallback, www canonicals, sitemap URLs, and robots sitemap reference. | Engineering / SEO owner | P0 |
| Verify live 308 trailing-slash redirects | Routing | Requires post-deployment verification | Generated Vercel output contains 308 rules, but production `/about` currently returns 200 without redirecting. | Request slash and no-slash route pairs in production; confirm one permanent redirect to the slash URL and no loops. | Vercel administrator / QA | P0 |
| Verify Google Search Console ownership and submit sitemap | Search Console | Requires external account access | No repository verification token was found; account ownership cannot be checked here. | Verify Domain property `waliya.in` through DNS TXT in the owner’s Search Console/DNS accounts; submit `https://www.waliya.in/sitemap-index.xml` after deployment. | Owner / SEO administrator | P1 |
| Review GTM/GA4 tags, consent settings, and SPA page views | Analytics | Requires external account access | The published GTM container is not visible in source; page-view behavior is not verified as reliable or duplicate-free. | Use GTM Preview and GA4 DebugView to inspect active tags, consent behavior, initial/page-transition views, and duplication without sharing credentials. | Analytics administrator | P1 |
| Decide analytics consent and opt-out requirements | Privacy | Requires legal review | Analytics cookies/collection were observed locally; no site consent or opt-out UI exists. Requirements have not been approved. | Obtain qualified privacy/legal guidance and an explicit business decision before changing collection behavior. | Owner / qualified legal professional | P0 |
| Decide whether to implement successful-enquiry measurement | Analytics | Deferred by decision | No `generate_lead` event is implemented or operational; consent and GTM configuration are unresolved. | Only after approval, fire once after confirmed Web3Forms success, deduplicate, exclude all personal/form values, and verify the GA4 key event. | Owner / analytics administrator / engineering | P2 |
| Confirm Web3Forms recipient routing and data handling | Privacy / forms | Requires external account access | Frontend code confirms the endpoint and fields, not where submissions are delivered or retained. | Review Web3Forms account settings and current provider terms/privacy information; update disclosures only from verified facts. | Owner / Web3Forms administrator | P1 |
| Confirm Vercel logs and processing details | Privacy / hosting | Requires external account access | The source establishes Vercel hosting but not exact log fields, retention, or processing locations. | Review the relevant Vercel account settings and current provider documentation; retain only verified disclosure details. | Owner / Vercel administrator | P2 |
| Obtain legal review of Privacy Policy and Terms | Legal | Requires legal review | Local text is more accurate to observed functionality and confirmed business facts, but has not been approved by counsel. | Have a qualified professional review both languages, applicable privacy duties, IP, liability, governing law, and commercial terms. Do not claim legal compliance before approval. | Owner / qualified legal professional | P0 |
| Confirm project-specific commercial policies | Business/legal | Requires owner action | The website terms avoid choosing unconfirmed fees, currencies, tax treatment, refunds, warranties, timelines, or jurisdiction. These still need agreement outside the general website notice. | Confirm approved proposal/contract language and operational policies before publishing any more specific commitments. | Owner / qualified legal professional | P1 |
| Measure performance after release | Performance | Requires post-deployment verification | Image files were optimized, but no Lighthouse/PageSpeed/CrUX/Core Web Vitals results were produced. | Run repeatable lab and field checks after deployment; record device, URL, date, and test conditions. | QA / performance owner | P2 |
| Complete any desired formal WCAG conformance audit | Accessibility | Deferred by decision | Targeted keyboard, contrast, semantic, and responsive checks passed, but this is not a full WCAG 2.2 AA assessment. | Commission a broader manual and automated audit if formal conformance is required. | Owner / accessibility QA | P2 |
| Review unused legacy components before reuse | Maintenance | Deferred by decision | `Hero.astro` and `PricingModal.astro` are not referenced by current routes. The older hero contains legacy promotional content; the modal has no verified current route and should not be reintroduced without reviewing its content and keyboard behavior. | Leave inactive, or separately approve a cleanup/update before any future reuse. | Engineering / owner | P3 |
| Consider route-specific social preview images | SEO / content | Deferred by decision | Current routes share one Open Graph image. This is consistent but not tailored per page. | Decide whether page-specific share images justify the additional design/asset work. | Owner / design | P3 |

## F. Production release checklist

Repository checks below are completed locally. Items marked **Owner/access required** must be performed by an authorized person; no external settings were changed in this phase.

1. [ ] **Owner/access required:** Confirm the intended Git branch and Vercel production branch/project source.
2. [ ] **Owner review:** Review all existing tracked modifications and untracked files, plus this report; approve the exact release contents.
3. [ ] **Repository/owner:** Re-run `npm run build` and `git diff --check` on the approved revision, then release through the normal authorized workflow.
4. [ ] **Owner/Vercel:** Confirm the deployment URL, commit/revision, build result, and production-ready status.
5. [ ] **Post-deployment:** Check all 16 listed routes return the expected page; specifically verify the three currently missing Arabic routes.
6. [ ] **Post-deployment:** Confirm all HTML canonicals use the approved `https://www.waliya.in/<path>/` form; inspect Open Graph URLs as well.
7. [ ] **Post-deployment:** Check no-slash route requests return a permanent 308 to the slash version, with no redirect loop; test apex/www host behavior separately.
8. [ ] **Post-deployment:** Confirm the sitemap index and child sitemap are accessible, list 16 www URLs, and agree with `robots.txt`.
9. [ ] **Post-deployment:** Verify reciprocal generic `en`/`ar` hreflang and each route’s English `x-default`; check titles, descriptions, H1, indexability, and JSON-LD.
10. [ ] **Post-deployment:** Verify privacy and terms pages in both languages show the approved current wording; obtain legal approval before calling them legally adequate.
11. [ ] **QA:** Check desktop/mobile navigation, language switching, theme persistence, primary CTAs, all seven drawers, Escape/focus behavior, external project links, image loading, and the contact form. Use mocked form requests for ordinary QA; any live delivery test requires owner approval.
12. [ ] **Owner/access required:** Verify GTM/GA4 and consent configuration, Web3Forms routing/retention, and Vercel processing/log details. Do not represent `generate_lead` as operational unless approved and end-to-end verified.
13. [ ] **Owner/SEO access:** Verify the Search Console Domain property for `waliya.in`, submit `https://www.waliya.in/sitemap-index.xml`, and monitor indexing, 404s, canonical selection, and technical errors.
14. [ ] **Post-deployment:** Run and record performance measurements (including test conditions) and continue monitoring route health and search indexing. Do not infer ranking, traffic, or conversion improvement without data.

## G. Final assessment

- **Completed locally:** 16 bilingual routes; design/content implementation; project and owned-venture separation; updated legal disclosures; image derivatives; SEO metadata/schema; slash-normalized internal URLs; and the local Vercel 308 rules.
- **Verified locally:** Fresh build and diff check passed; all 16 routes, metadata, canonical/hreflang/x-default, sitemap, JSON-LD, local links/assets, responsive route matrix, navigation/theme, seven drawers, mocked forms, and external project links were checked as described above.
- **Verified in production:** The site is reachable, but it is an older deployment: only 13 of the expected routes were found; three Arabic routes return 404; sitemap, canonical host, hreflang, x-default, slash redirects, marketing copy, and legal text do not match the current local implementation.
- **Awaiting owner decisions/access:** Review and approve the dirty worktree and release branch; confirm Vercel source/deployment; establish Search Console ownership; inspect GTM/GA4, Web3Forms, and Vercel account settings; decide analytics consent and any lead-event measurement.
- **Awaiting professional review:** Privacy and commercial Terms require qualified legal review. This report does not establish legal compliance.
- **Release status:** **Blocked.** Do not describe the redesign as launched, fully compliant, or fully SEO/performance optimized. Reassess only after an approved deployment and successful live verification.

### Change/deployment record for this phase

- This report is the only file created for Phase 7.9.
- Existing modified, untracked, and user-owned work was preserved; no source files were changed for this report.
- No deployment, staging, commit, push, DNS change, Vercel setting change, or external-account change occurred.
