# Homepage Update Report (index.html)

Scope: only `index.html` changed. Shared CSS/JS untouched. New styles are in one `<style>` block at the end of `<head>`, using existing Ledger variables (--ink, --brass, --teal, --paper). All original personal photos kept (hero-founder-card, who-i-am, consultation-tricity) with the original markup and styling.

## Sections (13)
1 Hero, 2 Stats (counters: 200+, 50+, 20+, 10+, 100%), 3 Who I Am, 4 Three Capabilities, 5 Connected Growth System (existing image + 6-step list + animated SVG), 6 Automation Showcase (existing adv-cat-a..d images, Starter/Advanced/Premium cards), [Business-needs quiz kept], 7 Solutions (8 cards), 8 Industries, 9 RK Vridhi Digital (logo), 10 My Analysis, 11 Results (existing content kept), 12 How I Work, 13 Final CTA.

## Known issues / decisions
- `service-automation-premium.html` does NOT exist in the ZIP. Homepage Premium card links to `service-ai-automation.html#solutions`; Premium footer link omitted. Create the page, then re-point. The overview page delivered earlier also links to it.
- Removed the "Taking on 10 new clients this month" badge (could read as fake urgency); replaced with "Limited Clients Per Month - Focused Personalised Engagement".
- Old "Problem -> Solution" section replaced by the Connected Growth System section.
- No Cookie Policy page exists; banner links to privacy-policy.html. Create a Cookie Policy page and link it.

## Tracking (GTM-WZGCHVMJ, GA4 G-9LQNZJBNHN)
AUDIT FINDING: GA4 is installed directly (gtag config) AND GTM is installed. If the GTM container also has a GA4 Configuration/Google tag for G-9LQNZJBNHN, page_view will fire twice. Check GTM Preview; if so, delete the direct gtag snippet (marked with an HTML comment in head). Not changed blindly.
- Consent Mode v2: defaults set to denied BEFORE gtag/GTM; stored choice (localStorage `rkv_consent`) restored; banner has Accept analytics / Reject. Needs legal review. Preference management beyond accept/reject is not built.
- dataLayer events pushed (no PII): cta_click, select_service, contact_intent, click_whatsapp, click_phone, click_email. Params: cta_name, cta_location, service_name, service_category, contact_method, page_type, page_location.
- NOT on homepage (no form): form_start, form_submit, generate_lead. Implement on start-your-journey.html; fire generate_lead only after confirmed successful submit.
- page_view: relies on existing GA4/GTM config (see audit finding).

## SEO
Title/description/OG/Twitter updated per brief; canonical unchanged. JSON-LD: Person (jobTitle, description, knowsAbout) and Organization (description, founder) linked by @id; WebSite, ProfessionalService, BreadcrumbList kept. JSON parses OK. sitemap.xml/robots.txt not modified.

## Testing done (headless Chromium)
Desktop 1366 and mobile 390: no horizontal overflow, no console errors, no duplicate IDs, balanced tags, all assets resolve, all local .html links resolve except Premium (above).
NOT done: GTM Preview, Tag Assistant, GA4 DebugView/Realtime, PageSpeed/LCP/INP/CLS measurement, Rich Results Test, keyboard/contrast audit.

## Google account actions still required
1. GTM Preview: confirm GA4 tag setup and duplicate page_view.
2. Create GTM triggers/tags for the custom events; map to GA4 events.
3. In GA4 register custom dimensions (cta_name, cta_location, service_name, contact_method), mark only generate_lead as a key event.
4. Enable Consent Mode in GTM consent settings; verify with Tag Assistant.
5. Validate in Rich Results Test and PageSpeed Insights; submit sitemap in Search Console.
