# A.T. Microgreens launch checklist

The storefront can be shown as a preview now. This checklist does not authorise taking a real order, unlocking checkout, or enabling Stripe.

## Preview sign-off

- [ ] On desktop and phone, open the [storefront](https://trevieisking.github.io/at-microgreens/). Check navigation, images, search and filters. If products are already available, test quantities, basket totals and removal without changing stock to make the test possible.
- [ ] Visit [Checkout](https://trevieisking.github.io/at-microgreens/checkout.html) directly. It should say that orders and payments are not live. Keep contact and wholesale forms marked as previews until their delivery is approved and tested.
- [ ] In an approved test session only, verify the authorised admin path: test order → delivery schedule → history. Use invented test data, not customer details. Check that Hide and Restore are reversible and that public stock, prices and real records are unchanged.
- [ ] Record the tested commit, deployment and rollback point. Record any unavailable check as unverified, not passed.

## Before taking real orders

- [ ] Alex and Trevor sign off branding, business contact details, final pack sizes/prices, delivery and collection rules, and a working enquiry route.
- [ ] Prepare and review product ingredients and allergen information, food-business obligations, privacy information and terms before selling. Confirm them against the actual products and business rather than copying placeholders.
- [ ] Keep public ordering, checkout and Stripe disabled until Trevor and Alex both approve the separate launch. Only then plan a separately reviewed checkout/payment change, with test-mode verification before real money is accepted.
