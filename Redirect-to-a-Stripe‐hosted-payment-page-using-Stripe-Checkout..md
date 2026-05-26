


##### [Accept a payment with Stripe Checkout](https://docs.stripe.com/payments/accept-a-payment)- Redirect to a Stripe-hosted payment page using Stripe Checkout.
 * prebuilt-checkout-page [Server.java](https://github.com/Yash-777/stripe-accept-a-payment/blob/main/prebuilt-checkout-page/server/java/src/main/java/com/stripe/sample/Server.java)

>> [Stripe-hosted page](https://docs.stripe.com/checkout/quickstart)

##### [Checkout Sessions](https://docs.stripe.com/api/checkout/sessions) 

A Checkout Session represents your customer’s session as they pay for one-time purchases or subscriptions through [Checkout](https://docs.stripe.com/payments/checkout) or [Payment Links](https://docs.stripe.com/payments/payment-links). We recommend creating a new Session each time your customer attempts to pay.

Creates a Checkout Session object. `POST /v1/checkout/sessions`

```json
//Server Stripe Call: https://docs.stripe.com/api/checkout/sessions/create

{
  "id": "cs_test_a11YYufWQzNY63zpQ6QSNRQhkUpVph4WRmzW0zWJO2znZKdVujZ0N0S22u",
  "object": "checkout.session",
  "amount_subtotal": 2198,
  "amount_total": 2198,
  "cancel_url": null,
  "created": 1679600215,
  "currency": "usd",
  "expires_at": 1679686615,
  "payment_method_types": [
    "card"
  ],
  "payment_status": "unpaid",
  "phone_number_collection": {
    "enabled": false
  },
  "status": "open",
  "success_url": "https://example.com/success",
  "url": "https://checkout.stripe.com/c/pay/cs_test_a11YYufWQzNY63zpQ6QSNRQhkUpVph4WRmzW0zWJO2znZKdVujZ0N0S22u#fidkdWxOYHwnPyd1blpxYHZxWjA0SDdPUW5JbmFMck1wMmx9N2BLZjFEfGRUNWhqTmJ%2FM2F8bUA2SDRySkFdUV81T1BSV0YxcWJcTUJcYW5rSzN3dzBLPUE0TzRKTTxzNFBjPWZEX1NKSkxpNTVjRjN8VHE0YicpJ2N3amhWYHdzYHcnP3F3cGApJ2lkfGpwcVF8dWAnPyd2bGtiaWBabHFgaCcpJ2BrZGdpYFVpZGZgbWppYWB3dic%2FcXdwYHgl"
}
```

**Reference**: [StackOverflow Discussion](https://stackoverflow.com/a/75510773/5081877)

Topic | Summary
-- | --
Issue | Stripe Checkout page opened blank and browser console showed: Checkout URL is malformed
Root Cause | The Stripe Checkout Session URL was being percent-encoded again before sending to browser
Correct URL | `https://checkout.stripe.com/c/pay/cs_test_xxx%2Fxxx#***`
Incorrect URL | `https://checkout.stripe.com/c/pay/cs_test_xxx%252Fxxx#***`
Problem | `%2F` became double-encoded into `%252F`
Fix | Do NOT modify, encode, decode, or reconstruct the Stripe Checkout URL
Recommendation | Treat Stripe Checkout Session URL as a finalized secure URL string and redirect exactly as received from Stripe
Result | Removing extra encoding fixed Checkout immediately
Stripe Guidance | Checkout Session URLs may already contain percent-encoded characters
Best Practice | Backend should return raw Stripe session URL directly to frontend/browser

----

##### Refund Processing — Managed via Stripe Dashboard
Refund and payment cancellation operations are **not exposed as API endpoints** in **Stripe-Payment Service**. **`All refunds and cancellations are performed directly from the Stripe Dashboard`**. This approach avoids building and maintaining a sensitive financial operation endpoint, and ensures an auditable trail in Stripe.
Stripe Refunds Documentation: `https://docs.stripe.com/refunds`
 * Navigate to Stripe `Dashboard → Payments → select the payment → Refund`.
 * Full or partial refunds are supported; Stripe sends a `charge.refunded` webhook event automatically.
 * Cancelled payments (sessions not yet completed) are handled by allowing the Stripe session to expire (24-hour TTL).
 * Refund status updates are delivered to your webhook endpoint via the `charge.refunded` event.



---

##### Webhook Receiver (Stripe Events Only)
 * **Endpoint**: POST  /api/v1/webhook
 * **Authentication**: HMAC-SHA256 via the Stripe-Signature header. No API key required.
 * **Verify Events Are Sent from Stripe**: Without verification, an attacker could send fake webhook events to your endpoint and trigger actions such as fulfilling orders, granting account access, or modifying records. Always verify that webhook events originate from Stripe before acting on them.
Webhook Security — Configure in Stripe Dashboard
 
Method | Description
-- | --
IP Allowlisting | Stripe sends webhook events from a fixed set of IPs. <br/>Configure your server or firewall to accept requests ONLY from these addresses. <br/>Full list: https://docs.stripe.com/ips
Signature Verification | Stripe signs every webhook event via the Stripe-Signature header. <br/>Verify using the official stripe-java library or manually. <br/>Docs: https://docs.stripe.com/webhooks

**Security Note:** The webhook endpoint (**`/api/v1/webhook`**) is excluded from the Spring Security filter chain. Authentication is enforced solely via Stripe's HMAC-SHA256 signature in the Stripe-Signature header. No API key is required for webhook requests.
 
**IP Allowlist Recommendation:** For defence-in-depth, restrict the `/api/v1/webhook` endpoint to Stripe's published IP ranges. This can be implemented at two levels:
 * **Spring Filter (code-level)**: Add a servlet filter that checks the request remote address against Stripe's published IP list before the controller is invoked.
 * **Cloud / Infrastructure (recommended)**: Configure your WAF, API Gateway, or cloud firewall (AWS Security Group, Azure NSG, GCP Cloud Armor) to allow inbound traffic on the `/webhook` path only from Stripe's IP list at `https://docs.stripe.com/ips` — this is the most robust approach as it stops traffic before it reaches the application server.
 
Processed Event Types
```
payment_intent.succeeded
payment_intent.payment_failed
charge.succeeded
charge.failed
charge.refunded
checkout.session.completed
```

----

##### Test Card Numbers

Full list: https://docs.stripe.com/testing

Brand | Number | CVC | Date | Scenario
-- | -- | -- | -- | --
Visa | 4242 4242 4242 4242 | Any 3 digits | Any future date | Successful payment
Visa (debit) | 4000 0566 5566 5556 | Any 3 digits | Any future date | Successful debit card payment
Mastercard | 5555 5555 5555 4444 | Any 3 digits | Any future date | Successful payment
Mastercard (2-series) | 2223 0031 2200 3222 | Any 3 digits | Any future date | Successful payment (new BIN range)
Visa (3DS required) | 4000 0025 0000 3155 | Any 3 digits | Any future date | Triggers SCA / 3D Secure authentication
Visa (declined) | 4000 0000 0000 0002 | Any 3 digits | Any future date | Card declined
Visa (insufficient) | 4000 0000 0000 9995 | Any 3 digits | Any future date | Insufficient funds

---

Resource | URL
-- | --
Main Documentation | https://docs.stripe.com
API Reference | https://stripe.com/docs/api
Checkout (Hosted) | https://docs.stripe.com/payments/checkout
Webhooks Guide | https://docs.stripe.com/webhooks
Java SDK (GitHub) | https://github.com/stripe/stripe-java
Test Card Numbers | https://stripe.com/docs/testing