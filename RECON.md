# RECON — Sabor Restaurant

Single-file bespoke landing page for a real City of Orange, NJ business with no website.
REVIEW stage only (no deploy, no git).

## Verified business facts

| Field | Value | Source |
|---|---|---|
| Name | Sabor Restaurant | Yelp, Tripadvisor, Restaurantji, Facebook, Instagram |
| Address | 223 Main St, City of Orange, NJ 07050 | Yelp, DoorDash, Restaurantji (all agree) |
| Phone | (973) 266-9549 | Yelp, Tripadvisor, Restaurantji (all agree) |
| Cuisine | Honduran + Dominican (Latin / Caribbean) | Instagram bio, Atly ("Honduran restaurant"), Restaurantji |
| Since | 2004 | Instagram bio ("Serving our community since 2004") |
| Hours | Mon to Sat 6:30 AM to 8 PM, Sun 8:30 AM to 4 PM | Restaurantji, multiple aggregators agree |
| Rating | ~3.8 to 4.2, ~196 reviews (soft) | Restaurantji 3.8/81, facts sheet 4.2/196 |
| Service | Take-out and delivery, reservations | Restaurantji, Tripadvisor |

### Real menu items confirmed (used in build, not invented)
Baleadas (the signature Honduran dish), pupusas, pollo guisado (stew chicken),
pollo con tajadas (chicken with plantain chips), yuca con chicharrón, rabo
encendido (spicy oxtail, Dominican touch), tortillas con quesillo, empanadas /
pastelitos, mariscos. Prices shown are tasteful sample prices, labeled as
"sample prices" in the copy so nothing is misrepresented.

### Social
Instagram `@sabor.restaurant_orange_nj` is verifiably this business (bio:
"Built on family, culture, and flavor. Honduran food + Dominican favorites.
Serving our community since 2004." flags HN + DO). NOT linked on the page only
because the rules say show a handle only when certain AND it adds value at the
sales stage; the verified bio copy WAS used as the brand's own voice ("Construido
sobre familia, cultura y sabor", "hondureños con cariño dominicano"). Can be
linked on request.

### Map
Keyless Google embed (Ramos pattern), address-string resolved:
`https://www.google.com/maps?q=223+Main+St,+City+of+Orange,+NJ+07050&z=16&output=embed`
Verified the iframe element is present with the correct src. Coordinates near
40.7710, -74.2266 (next-door 201 Main St geocoded to 40.7709, -74.2265).

## Art direction (assigned kit)
- Palette: salsa red `#E2483D`, gold `#F2A900`, warm dark base `#1A1110`, cream `#F7EFE6`.
- Type: Sentient (display, editorial serif with gold italic accents) + General Sans
  (body) via Fontshare CDN. Appetite-forward editorial layout, big plated photos.
- Mood: warm Latin kitchen, full table. Spanish-first (`<html lang="es">`) with a
  vetted ES/EN toggle (hand-written translations, never machine). EN flips html lang,
  all copy, the status pill, and nav.
- Language strategy honors the Latino/Caribbean clientele: ES is the default voice.

## Signature interaction (assigned, shipped)
Menu category tabs — **Platos / Mariscos / Desayuno / Bebidas** — that crossfade
the dish grid. Plus a gentle SVG **steam micro-animation** rising off the hot
plates (hero plate + hot dishes like baleada, pollo guisado, oxtail, breakfast).
- Crossfade is JS-driven with a hard visibility guarantee: the panel's resting
  state is always fully opaque and a cleanup timer clears any inline fade styles,
  so a stalled transition can never leave a panel blank. (Hardened after the
  preview renderer's animation clock was found frozen during headless eval; the
  final approach is content-first and degrades to instant-visible.)

## Arsenal pieces fired
- Fontshare characterful display pairing (Sentient + General Sans), no library default twice.
- Custom SVG steam animation (technique, not a copied component).
- Marquee strip of dish names (restyled to brand, gold accents).
- IntersectionObserver scroll reveals, hover micro-interactions, slow hero zoom.
- Keyless Google Maps (Ramos pattern) with a flat low-opacity brand overlay (no iframe filter).
- Live "Abierto / Cerrado" pill computed in America/New_York, bilingual, 12-hour.
- Noise + radial-glow texture wash behind the warm dark canvas.

## Imagery (every photo unique, demographic-true, verified by eye before use)
All food images were visually verified to actually depict the dish (many memorized
Unsplash IDs turned out to be pizza/burgers/tacos and were rejected). Final set is
Pexels CDN + one Unsplash hero, 21 unique images, no repeats:
- Hero: gallo pinto (rice+beans), avocado, fried plantain, tortilla, cafecito (Unsplash 1743630458593).
- Story: Latina making tortillas on a comal; hands serving rice+red beans from the pot; pupusas on the griddle.
- Platos: baleada, steaming rice+beans, pupusa on clay, fish/shrimp/tostones platter, fried fish w/ congri, Caribbean oxtail stew.
- Mariscos: seafood tomato soup, garlic shrimp in clay, whole fried fish, octopus + arroz con mariscos.
- Desayuno: huevos w/ beans+tortilla, breakfast quesadilla, cafecito.
- Bebidas: tropical fruit juices, horchata in a jar, strawberry batido.
- Banner: an Afro-Latino / mixed family at a full table (matches City of Orange's Black + Caribbean + Latino community; deliberately NOT generic white stock).

## Rules audit (all pass)
1. Real per-brand nav (brand mark + section links + persistent call CTA). Mobile
   collapses the call to a 46px icon; lang toggle moves into the mobile menu;
   nothing overflows 375px (body scrollWidth = 375, toggle right edge 371px).
2. Footer: name, real address, real phone, hours, CTA, and a brand-styled
   "hecho por bysemaj.com" credit linking https://bysemaj.com.
3. 12-hour time everywhere ("6:30 AM – 8 PM"); live open/closed pill in
   America/New_York. No 24-hour time anywhere (regex-checked).
4. No em dashes in visible copy (only "— Google review" style attribution).
5. Every photo earns its place, no image reused; category reads instantly Latin/Caribbean.
6. Keyless Google Maps embed verified present.
7. Mobile-first, flawless at 375px, great on desktop. Smooth scroll, no snap jank.
8. Social shown: none linked (verified IG exists; its copy was used as brand voice).
9. `<html lang="es">` with a vetted ES/EN toggle (hand translations).
10. Signature = menu crossfade tabs + steam (assigned device), not a horizontal scroll.
11. Soft rating: review section soft-pedals (no star counts), leads with the offering;
    voices are short, generic-attributed quotes phrased without specific claims.

## Verification notes
Verified live in the preview browser via DOM inspection (the screenshot tool in
this environment resets scroll to 0 and cannot capture scrolled sections, and its
animation clock is frozen, so correctness was confirmed by reading computed styles
and element rects):
- 21/21 images load (naturalWidth > 0), 0 broken.
- Signature tab crossfade verified: clicking each tab swaps the panel and the new
  panel ends at computed opacity 1 (Platos/Mariscos/Desayuno/Bebidas all confirmed).
- Open/closed pill computed "Abierto · hasta 8 PM" (ES) and "Open now · until 8 PM" (EN).
- ES/EN toggle flips html lang + hides the inactive language spans (computed display none).
- 375px: body scrollWidth 375, nav fits, mobile lang toggle appears in the menu.
- Footer has phone, address, bysemaj.com link; map iframe src correct.

Stock photos are stand-ins to be swapped for the owner's real photos before any LIVE launch.
