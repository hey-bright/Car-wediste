# Vehicle payments

Customers can choose **Pay in Full** or **Pay in Installments** on a listing, switch between them on `/payments`, or review purchases under **Dashboard → Payments**. The original `/installments` and dashboard links still work. Payment methods can be deep-linked with `method=full` or `method=installments` plus the vehicle ID.

Pay in Full is a single, non-editable charge for the unpaid purchase total. The server credits any prior installments, recalculates the balance under a database lock, and requires the amount to match the review. The shared ledger records a `full` payment, `installment`, or final `payoff`, so changing options cannot open a second balance. After confirmation the payment history remains accessible but charging is disabled at zero balance.

Every payment is customer-initiated. There is no credit decision, automatic debit, interest calculation or title transfer. The loan calculator is separate.

## Inspection fees

`vehicles.price` is the base price and `vehicles.inspection_fee` is a separate, per-vehicle dollar amount ($150–$300). New inventory seeds use the vehicle-type schedule in `src/lib/pricing.ts`. Displayed totals, shopping budgets, sorting, and loan estimates include the fee. The inventory API exposes `price`, `inspectionFee` and `totalPrice` in dollars. Taxes, title and registration are not included.

A new payment agreement saves `target_cents = (price + inspection_fee) × 100` and the fee component in `inspection_fee_cents`. Earlier agreements keep their original totals and have a zero fee. Each payment credits exactly the amount reviewed, with no fee added to individual installments or payoffs. Stripe receives one payment line item; the agreement's fee is disclosed in its description and metadata.

## Payment environments

The server chooses the mode. Mode is part of each plan's unique key. Switching modes never converts a practice payment into money.

- **Local preview** (no Stripe configuration, or `INSTALLMENT_MODE=preview`): the same authenticated balance, history, validation and payoff experience using a separate test ledger in PostgreSQL. No card details are requested, no funds move and stock is not reserved.
- **Stripe sandbox**: set `INSTALLMENT_MODE=test`, `STRIPE_SECRET_KEY` to a test key, `STRIPE_WEBHOOK_SECRET` to the signing secret for the webhook below, and `APP_URL` to the public origin. Use Stripe's test payment methods only. Use an HTTPS origin, or HTTP localhost for local testing. The first request opens a plan automatically, as in preview.
- **Live**: set `INSTALLMENT_MODE=live`, use the corresponding live Stripe secret and webhook signing secret, and set `APP_URL` to the site's HTTPS origin without a path. A live key alone never enables live checkout. The dealer activates the purchase agreement for either payment option, not the customer’s browser.

Use server-side environment variables only. Never supply any secrets in the page, URL, or a `NEXT_PUBLIC_` variable. For email password recovery, configure `RESEND_API_KEY` and `AUTH_EMAIL_FROM` with a verified sender and the same `APP_URL`. Without email delivery the site offers a support fallback, not a public reset token.

## Stripe setup

Register the **snapshot** event destination `POST /api/stripe/webhook` on the same Stripe account as the Checkout sessions. Subscribe to `checkout.session.completed`, `checkout.session.expired`, `checkout.session.async_payment_succeeded`, `checkout.session.async_payment_failed` and `charge.refunded`. Use the signing secret for that exact destination and mode. The integration uses the API version bundled with the installed Stripe SDK. Enable card payments in USD. Stripe handles card details on its hosted payment page.

The server stores a pending payment before returning a checkout link. Only a matching, captured Stripe payment posts credit. Browser returns and signed notifications both retrieve the session from Stripe and are safe to repeat. A checkout must complete or expire before the next payment on that plan. Refunds issued through Stripe are reflected in the net balance when the refund event arrives. Review exceptions, failed refunds and disputes in Stripe and reconcile them before delivery.

## Activating a live purchase (full payment or installments)

Before accepting real payments, replace illustrative inventory, photos, identifiers, customer stories and contact information with verified business data, confirm warranty terms and processor eligibility, and agree on payment, reservation, refund, fee and delivery terms with the buyer. Confirm the customer's identity and ownership of their registered email account. The site does not itself place an inventory hold, transfer ownership, or collect tax/registration fees.

On a trusted server with the live configuration and database available, run `npx tsx scripts/open-installments.ts <buyer-email> <stock-number> <agreed-total-in-dollars>` with the actual values. The agreed total must include the inspection fee exactly once. This checks it against the available listing, takes the target from the database, and opens one live payment record per vehicle without charging the customer. This approval is required for both options and does not commit the buyer to installments. Maintain availability and finalize sale paperwork separately. Do not delete a plan or its ledger entries to correct a charge.

## Checks

Use `npx tsx --test tests/installments.test.ts` for amount and balance checks. On a local disposable PostgreSQL instance with the schema available, `RUN_INSTALLMENT_DB_TESTS=1 npx tsx --test tests/installments.test.ts` also exercises full purchases, balance payoffs, retries, concurrent payments, account isolation and mocked Stripe Checkout and webhook delivery. Those tests use temporary accounts and no external payment calls. Test the full hosted checkout and webhook delivery with a real Stripe sandbox before going live.
