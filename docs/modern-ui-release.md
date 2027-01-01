# 2027 DGIT experience refresh

This change modernizes the existing burgundy, gold and cream visual identity rather than rebranding the company, and introduces four clearly scoped service pathways (AI, full-stack software, GovTech and workforce training). It uses native links, CSS-only finite motion, hover/press/focus reactions, responsive layouts and explicit reduced-motion support. Existing pricing, project claims, forms, routes and other page sections in the GitHub branch are not removed.

## Deployment gate: reconcile the actual published source

A read-only check of the public Netlify site on January 1, 2027 confirmed that the production source is **not identical** to the current GitHub main branch. In particular:

- `index.html`, `css/style.css`, and `js/main.js` differ.
- The published site contains newer Partner Network, creator-media, media-booking, business-AI, FAQ, privacy and program-coordination pages and additional assets.
- The production website serves newer contact and subcontractor intake forms; do not replace them with older GitHub files.
- The new service cards intentionally use verified common routes, `/services`, `/services#software-development`, `/nationwide`, and `/training`.

Before publishing or merging into a deploy-triggering branch, export or identify the exact current authorized Netlify source, reconcile it with this repo, and carry over only the incremental UI changes in this PR. Preserve all production recipient settings, form names/fields/actions, privacy content, images, documents, redirects, and security headers. Do not infer live deployment from a GitHub commit.

## Validation checklist

- Compare before/after anchor sets and ensure existing links still exist.
- Verify the four pathway links and one primary heading/main landmark.
- Verify responsive navigation and keyboard focus on desktop and mobile.
- Check that finite visual entrance motion and hover/press transitions are disabled with reduced-motion preferences.
- Verify no unexpected price/contract/partnership changes.
- Test a staging deploy and inspect contact, Partner Network, and creator booking form structure without submitting test requests to production. Confirm the deployed homepage's title and CSS version after promotion.

Static structure, links, and reduced-motion guards were checked for the original GitHub and public production homepage variants. Full browser-viewport testing remains outstanding because the local Chromium executable was not available in the testing environment.

## Creative services increment (January 1, 2027)

- Homepage, Services and Training & Media now link to a new commercial creative production menu under `/creator#production-services`.
- Media & Events includes photography, videography, event production, video editing, UGC/technology content and project-based production collaboration, with a custom quote and no claim of confirmed staff, event credits, partnerships or bookings.
- The new CTA uses the existing `/contact?service=content-collaboration` route and service option. No form, Netlify recipient, security header, route, pricing or existing link is changed.
- When the production deploy export becomes available, apply these four inserted sections to the corresponding current live-source files and validate the resulting IDs, contact options, navigation and existing forms. If a live creator booking page is newer, retain it and integrate the same service blocks without replacing the more recent source. Current authorized source remains unavailable; do not merge or publish this draft until reconciliation and staging checks succeed.

Read-only January 1 follow-up: the public homepage, `/services`, `/training-media`, `/creator-media`, `/media-booking` and `/contact` each returned HTTP 200. Public `/creator` instead returned HTTP 404. The live `/media-booking` service selector includes `content-production`; the live general contact selector does not include `content-collaboration`. Once authorized production source is retrieved, place the detailed new section in the existing creator-media page (no duplicate IDs), map the three new navigation CTAs to `/creator-media#production-services`, and map the new quote CTAs to `/media-booking?service=content-production#booking`. Preserve the existing booking form's action and fields. The current draft uses its own branch-correct routes only; its routes must not be assumed to work on production. The project dashboard is currently inaccessible, so no production change is attempted.
