# Motorplug — site preview

Click-through preview of the new **motorplug.co.uk** build: the DSC dealer template with the servicing section, in the live site's black and orange.

**Live preview:** https://dealersales.github.io/motorplug-preview/

This is a **static export** of a PHP build. It is not the live site, and nothing here has been deployed to motorplug.co.uk.

## What works here

- Every page: home, stock, vehicle detail, servicing hub, 10 service pages, booking, finance, about, contact, warranty, reviews, sell-your-car, FAQ, buyers guide, privacy, complaints
- All 27 vehicles with galleries, spec boxes and prices
- Full navigation and internal links

## What does not work here

These need the server and only work in the PHP build:

- **Stock filtering and pagination** — the filter form submits, but nothing filters
- **Enquiry and booking forms** — they land on the thank-you page instead of sending mail
- **The finance calculator** — needs the Codeweavers key and a live page
- **Stock updates** — the 27 cars are a frozen snapshot, not a live Carro feed

None of these are bugs in the build; they are the cost of putting it on a static host.

## Notes

- Every page carries `noindex, nofollow`, and `robots.txt` disallows the lot — this is an unfinished design and must not be indexed.
- Dealer facts (FRN, company number, phone) are as they appear on the live site. The FRN has not yet been verified against the FCA register.
- The seven testimonials are carried over unchanged from the live site and have been flagged separately — they should not ship.

Source and full build notes are in the private `motorplug-build` repo.
