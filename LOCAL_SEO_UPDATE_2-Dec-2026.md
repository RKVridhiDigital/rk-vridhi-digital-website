# Local SEO update, 2 Dec 2026
Done: images compressed (14.6 MB -> 9.8 MB, WebP sources added), 19 pages og:image fixed, titles <=60, 5 new pages (Tricity hub + Chandigarh/Mohali/Panchkula/Zirakpur), footer "Areas We Serve" on all pages, homepage city links + geo in areaServed, sitemap (54 URLs) and llms.txt updated.
Pending (needs owner data): real office address + GBP link, real reviews/video testimonials, per-city case studies, backlinks/citations.

## Second pass, 2 Dec 2026 (conversion + schema)
Added: css/conversion.css; quick-pick "pick your situation" block above the Ads and WhatsApp package grids (links to existing cards, one marked Recommended); free Ad Budget Leak Check section on homepage, Ads page and all 5 city pages; seasonal (wedding/festive) strip on homepage and Ads page; Monthly Results Card section on results.html with card #1 (Home Decor, assets/images/results/card-home-decor.*); homepage LocalBusiness now has url, image, telephone, email, sameAs and a Tricity serviceArea GeoCircle; social-media description shortened to <=160; llms.txt lists the free first step.
Owner must keep these promises: reply to Leak Check requests within 24 hours; publish a new Results Card each month only with the client's approval. Edit the wording in the pages if either is not realistic.
Still needs owner data (cannot be done in code): real street address + Google Business Profile link (then add address/geo/hasMap to LocalBusiness), real reviews or video testimonials (then add Review schema), per-city case studies, backlinks and local citations.

## Analytics check, 2 Dec 2026
GA4 G-9LQNZJBNHN, GTM-WZGCHVMJ and the Apps Script endpoint in js/lead.js are on all 54 pages and match the IDs supplied. Added the Consent Mode default (denied until Accept) to the 48 pages that were missing it, so analytics stays off before consent as the banner and privacy policy say.
Open item: GA4 is loaded directly AND through GTM. If the GTM container also has a GA4 configuration tag for G-9LQNZJBNHN, remove one of them or page_view is counted twice.
