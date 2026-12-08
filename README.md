# A.T. Microgreens

A preview storefront and private operations centre. [Open the GitHub Pages storefront](https://trevieisking.github.io/at-microgreens/) or see the [launch checklist](LAUNCH_CHECKLIST.md). This is not an open online shop.

## Public storefront

- Home, Shop, About, How We Grow, Gallery, Wholesale, FAQ, Contact, Basket and a disabled Checkout preview.
- Home and Shop read catalogue prices and stock from Supabase. If that read fails, the bundled catalogue is shown with all products out of stock; customers cannot toggle stock.
- Customers can search, filter and build a basket in their own browser. A basket is not an order, reservation or payment.
- Contact and wholesale enquiry forms are previews and do not send messages.

## Private operations

The operations page is separate from customer navigation. Only authorised, signed-in admins can use its stock and price controls, test orders, deliveries, inventory, history and settings. Test orders are not real orders and do not take payments. History entries can be hidden and restored without permanently deleting them.

**Leave public ordering, checkout and Stripe disabled.** Trevor and Alex must both approve a separate launch before changing those locks.

## Initial retail pricing benchmark
On 28 September 2026, the catalogue was given launch-placeholder retail prices using current UK microgreen sellers as benchmarks. Core 100g products sit mainly around £3.25–£4.95, while slower/specialist micro herbs are higher. These are competitive starting prices for presentation and basket testing, not an assertion of Alex's final approved prices.

Useful benchmarks used included:
- Axholme Produce: pea shoots 100g £3.00; broccoli, red cabbage, radish and microgreen mixes listed around £3.50.
- Vittoria Greens: pea and sunflower 100g about £3.50–£3.99; healthy mix 100g about £3.50–£3.99; immunity mix 100g about £4.75–£5.00; premium smaller packs are higher.
- Shoot Farm: micro salad mix £2.90 for 70g.
- Shedload of Greens: pea/sunflower £2.50 for 70g; salad mix £2.50 for 75g; specialist herbs/radishes command more per gram.
- Fine Food Specialist: specialist micro herbs such as coriander, basil, amaranth, celery and sorrel are typically sold in much smaller premium packs, supporting higher equivalent 100g prices.

## Hosting

This repository is served via GitHub Pages. Any separate Google Sites property is outside this repo and is not edited by its deployment.
