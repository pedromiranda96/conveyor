# Delivery checklist

`conveyor-build` implements these items and `conveyor-review` checks them. "User" marks what only the user can provide or do; ask for it, and never fill it in with a guess.

## Every build, including a pitch

- **Title and meta description:** from the brief, unique per page.
- **Language:** `lang` matches the copy.
- **Structure:** one `h1`, headings in order, landmarks, useful alt text.
- **Social sharing:** Open Graph title, description, and image (about 1200×630). Link previews need an absolute image URL, so set the address where the site is shared.
- **Favicon:** from the brand symbol, legible at small sizes.
- **Images:** sized for their display, modern format, explicit dimensions so the layout does not shift, lazy-loaded below the fold only.
- **Fonts:** only the weights used, with fallbacks, and text visible while they load.
- **Contact links:** correct `tel:`, `mailto:`, and map links. WhatsApp uses `https://wa.me/` plus the full number with country code, digits only (`5511999999999`). User: the real numbers and addresses.

- **Indexing:** a pitch carries `noindex`, because it is an unapproved site about a real business.

## Delivery only

- **Canonical URL, sitemap, robots:** absolute URLs built from one configured site address. Remove the pitch's `noindex`. User: the final domain.
- **Structured data:** the matching schema.org `LocalBusiness` type, using confirmed facts only.
- **Forms:** connected to a real destination, with success and error states. User: the receiving account, and one real test message.
- **Performance:** run Lighthouse on the production build with mobile settings when available. Fix scores below 90 or record why they stay. Without Lighthouse, check image and script weight, and state that performance was not measured.
- **404 page:** where the stack supports it, with a way back.
- **Leftovers:** no placeholder copy, images, links, or numbers, and no unused demo files from the scaffold.
- **Licences:** source and terms recorded for stock and fonts. User: any paid licence.
- **Privacy:** if the site collects data (including through forms) or uses analytics, it needs a privacy notice and, where the law requires it, consent before tracking starts (LGPD in Brazil, for example). Build the page and the consent mechanism. User: the legal text.

## The user's part at launch

List what applies in the handover message:

- Domain registration and DNS.
- Hosting account and publishing.
- Redirects from the old site's addresses, if there is one. Build can prepare the rules once the user supplies the old addresses.
- Accounts for analytics, forms, and the business's map listing.
