# Final audit & design unification (23 Nov 2026)

## Found
1. Three visual themes: homepage (brass/serif "Ledger"), inner pages (indigo/Manrope), blogs (blue/teal gradient, separate CSS).
2. sitemap.xml missing privacy-policy.html and terms-of-service.html.
3. 56 local images without width/height (layout shift); 21 below-fold images not lazy-loaded.
4. No visible keyboard focus style, no global reduced-motion rule on inner pages/blogs.
5. Duplicate tracking risk: GA4 hardcoded + GTM (verify in GTM Preview, see HOMEPAGE_UPDATE_REPORT.md).
6. Blog pages still on separate stylesheet (style-v2-new.css) - same tokens now, merge later.
7. 10 unused .webp task images in assets/images/automation/starter (122 KB) - left untouched.

## Fixed
- One brand palette on all 42 pages (ink + brass + teal, warm paper cards); one display typeface (Fraunces) + Inter body.
- Width/height + lazy + async decoding on images; img{height:auto}.
- Sitemap completed; focus-visible ring, selection colour, reduced-motion.
- QA (headless Chromium, 390px + 1366px, 42 pages): 0 JS errors, 0 horizontal overflow, 0 broken local links.

## Not verified
Safari/Firefox, real devices, Lighthouse, Rich Results Test, GTM/GA4 live firing.
