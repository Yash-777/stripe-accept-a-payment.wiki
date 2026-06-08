
### Price Validation Before Stripe Session Creation

Before initiating a Stripe Checkout Session, the backend service must validate the price based on the selected country, model, and other applicable criteria.

**Note:** Add this validation requirement to the **Firestore payload re-validation** section.

**Firestore Table Structure**
- `CountryCode`
- `ModelCode`
- `StateCode`

The backend should re-validate these values against the Firestore pricing configuration to ensure that the submitted price has not been modified or tampered with before creating the Stripe session.

#### Domains and IP addresses

Ensure your integration is always communicating with Stripe.

Your integration must be able to reach any Stripe fully qualified [domain names](https://docs.stripe.com/ips#stripe-domains) for it to function properly. Depending on how your integration operates, you might need to add them to an allowlist.

To help your integration operate securely, it must also verify that it’s communicating with api.stripe.com through one of our listed [IP addresses](https://docs.stripe.com/ips#ip-addresses).

If your integration also receives [webhooks](https://docs.stripe.com/webhooks) from us, make sure these events originate from a Stripe [webhook IP address](https://docs.stripe.com/ips#webhook-notifications).

<table>
  <thead>
    <tr>
      <th>Stripe Domains</th>
      <th>API Endpoint IP Addresses</th>
      <th>Webhook Notification<br/>IP Addresses</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        Stripe uses the following fully qualified domain names (FQDNs) to interact with your integration:
        <pre><code>
api.stripe.com
checkout.stripe.com
js.stripe.com
hooks.stripe.com
dashboard.stripe.com
billing.stripe.com
connect.stripe.com
...
(see Stripe documentation for the complete list)
        </code></pre>
      </td>
      <td>
        Allow outbound traffic to the IP addresses used by <code>api.stripe.com</code>.
        Notable contiguous ranges include:
        <ul>
          <li><code>198.137.150.21 – 198.137.150.28</code></li>
          <li><code>198.137.150.101 – 198.137.150.108</code></li>
          <li><code>198.137.150.171 – 198.137.150.178</code></li>
          <li><code>198.137.150.221 – 198.137.150.228</code></li>
          <li><code>198.202.176.21 – 198.202.176.28</code></li>
          <li><code>198.202.176.101 – 198.202.176.108</code></li>
          <li><code>198.202.176.171 – 198.202.176.178</code></li>
          <li><code>198.202.176.221 – 198.202.176.228</code></li>
        </ul>
        Additional AWS-hosted Stripe IP addresses may also be used. Refer to Stripe's official documentation for the current complete list.
      </td>
      <td>
        Allow inbound webhook requests from the following Stripe IP addresses:
        <pre><code>
3.18.12.63
3.130.192.231
3.69.109.8
3.120.168.93
13.235.14.237
13.235.122.149
18.211.135.69
35.154.171.200
35.157.207.129
52.15.183.38
54.88.130.119
54.88.130.237
54.187.174.169
54.187.205.235
54.187.216.72
        </code></pre>
      </td>
    </tr>
  </tbody>
</table>


**Downloading IP address lists**: As a convenience, these IP lists are available in other formats for import into iptables or similar tools:

 * https://stripe.com/files/ips/ips_api.json
 * https://stripe.com/files/ips/ips_webhooks.json

----

Resource | URL
-- | --
Main Documentation | https://docs.stripe.com
API Reference | https://stripe.com/docs/api
Checkout (Hosted) | https://docs.stripe.com/payments/checkout
Webhooks Guide | https://docs.stripe.com/webhooks
Java SDK (GitHub) | https://github.com/stripe/stripe-java
Test Card Numbers | https://stripe.com/docs/testing


#### API <sup>[`docs`](https://docs.stripe.com/api)</sup>


#### API keys <sup>[`docs`](https://docs.stripe.com/keys), [`dashboard`](https://dashboard.stripe.com/acct_1TaWtt2N9GjhooNI/test/apikeys)</sup>

 * ****Restricted keys****: Create a key with specific access limits and permissions for greater security.
    * ****Restricted key**** : `rk_test_51TaWtt2***`
 * ****Standard keys****: Create a key with full API access, enabling extensive interaction with your account. 
    * ****Publishable key**** : `pk_test_51TaWt***`
    * ****Secret key**** : `sk_test_51TaW***`

> If you're new to Stripe
> * Keep your business safe: Read our [best practices](https://docs.stripe.com/keys-best-practices) for managing keys.
> * Build and test: Use your sandbox (test mode) keys. Sandbox keys start with `pk_test_` (publishable), `rk_test_` (restricted), and `sk_test_` (secret). They let you test without affecting live data.
> * When you’re ready to accept real payments: Switch to your live mode keys, which start with `pk_live_`, `rk_live_`, and `sk_live_`. See [Switch to live mode](https://docs.stripe.com/keys#switch-to-live-mode) for instructions.
> * If you need to find a webhook signing secret: Webhook secrets are separate from API keys. Find them in the [Webhooks](https://dashboard.stripe.com/webhooks) section of the Dashboard under each webhook endpoint.

```
https://dashboard.stripe.com/acct_1TaWtt2N9GjhooNI/test/dashboard
```

All Stripe API requests occur in either a [sandbox](https://docs.stripe.com/sandboxes) or live mode. You can use a sandbox to test your integration and access test data, and live mode to access actual account data. Each mode has its own set of API keys, and objects in one mode aren’t accessible to the other. For example, a sandbox [product object](https://docs.stripe.com/api/products/object) can’t be part of a live mode payment.

----

Feature | Description
-- | --
Stripe Checkout | A [_`pre-built payment form`_ _optimized for conversion provided_](https://stripe.com/in/payments/checkout) by Stripe.
Integration Options | <ul><li>You can either embed Checkout into your website <li>or _**redirect customers** to a `Stripe-hosted payment page`_.</ul><br/>_Test the flow of Stripe Hosted Checkout_: https://docs.stripe.com/checkout/quickstart
Supported Payments | Supports secure acceptance of _**`one-time payments`**_ and `subscriptions`.
Benefits | Simplifies payment integration while ensuring security and optimized user experience.

Multiple ways to accept payments online

<table border="1" cellspacing="0" cellpadding="8">
  <thead>
    <tr>
      <th>Feature / Description / Example</th>
      <th>Code Sample</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <b>Pre-built payment form</b><br>
        Stripe-hosted Checkout page for secure online payments.<br><br>
        <b>Example:</b><br>
        <code>https://checkout.stripe.com/c/pay/cs_test_a1irTAhCz1RnyQ99...</code><br/><br/><br/>
<p>— the customer is redirected to a Stripe-served page at <code>checkout.stripe.com</code> to enter their payment details.</p><br/>
<p>Note: The consumer enters their card details directly on the Stripe-hosted page. Our-Service never sees or stores raw card numbers, CVV, or bank credentials.</p><br/><br/>A Checkout Session is the programmatic representation of what your customer sees when they’re redirected to the payment form. You can configure it with options such as:<ul><li><a href="https://docs.stripe.com/api/checkout/sessions/create#create_checkout_session-line_items">Line items</a> to charge<li>Currencies to use</ul>
      </td>
      <td><i>The fastest way to integrate Stripe</i>
<pre lang="java"><code>
Stripe.apiKey = "sk_test_4eC39HqLyjWDarjtT1zdp7dc";
<br/>
// Build line item
SessionCreateParams.LineItem lineItem = SessionCreateParams.LineItem.builder()
        .setQuantity(1L)
        //.setPrice("price_1HKiSf2eZvKYlo2CxjF9qwbr")
        .setPriceData(
            SessionCreateParams.LineItem.PriceData.builder()
                .setCurrency(currency)
                .setUnitAmount(amountInPaise)
                .setProductData(
                    SessionCreateParams.LineItem.PriceData.ProductData.builder()
                        .setName(productName)
                        .setDescription("Booking Reference: " + bookingCaseId)
                        .build())
                .build())
        .build();
// Build session parameters
SessionCreateParams params = SessionCreateParams.builder()
        .addPaymentMethodType(SessionCreateParams.PaymentMethodType) // Supports ALL Type
        //.addPaymentMethodType(SessionCreateParams.PaymentMethodType.CARD)
        .setMode(SessionCreateParams.Mode.PAYMENT) // -> One-time payments
        //.setMode(SessionCreateParams.Mode.SUBSCRIPTION)
        .setSuccessUrl(successUrl + "?session_id={CHECKOUT_SESSION_ID}")
        .setCancelUrl(cancelUrl)
        .addLineItem(lineItem)
        .setCustomerEmail(customerEmail)
        .setClientReferenceId(bookingCaseId)
        .setExpiresAt(System.currentTimeMillis() / 1000 + sessionTimeout)
        .setMetadata("bookingCaseId", bookingCaseId)
        .setMetadata("customerPhone", customerPhone)
        .setMetadata("customerName", customerName)
        .build();
<br/>
Session session = Session.create(params);

// POST /v1/checkout/sessions - https://docs.stripe.com/api/checkout/sessions/create#create_checkout_session-line_items
// StripeClient client = new StripeClient("sk_test_tR3PYbcVNZZ796tH88S4VQ2u");
// Session session = client.v1().checkout().sessions().create(params);
</code></pre>
      </td>
    </tr>
    <tr>
      <td>
        <b>Shareable payment links</b><br>
        Create a payment link and share it anywhere.<br><br>
        <b>Example:</b><br>
        <code>https://buy.stripe.com/aAe93sees...</code>
      </td>
      <td>
<pre lang="java"><code class="language-java">
Stripe.apiKey = "sk_test_4eC39HqLyjWDarjtT1zdp7dc";
<br/>
PaymentLinkCreateParams params =
  PaymentLinkCreateParams.builder()
    .addLineItem(
      PaymentLinkCreateParams.LineItem.builder()
        .setPrice("price_1HKiSf2eZvKYlo2CxjF9qwbr")
        .setQuantity(1L)
        .build())
    .build();
<br/>
PaymentLink paymentLink = PaymentLink.create(params);
</code></pre>
      </td>
    </tr>
  </tbody>
</table>

Payment Status State Machine:

> **Important**: Stripe Checkout [**_`session IDs expire after 24 hours after creation by default`_**](https://docs.stripe.com/payments/accept-a-payment?payment-ui=checkout&ui=stripe-hosted#:~:text=24%20hours%20after%20creation%20by%20default.) and become permanently invalid.
```
[NEW]
  │
  ├──► [OPEN]    	Customer has the Stripe checkout page open
  │  	│
  │  	├──► [SUCCEEDED]  	Payment confirmed by bank
  │  	│    	│
  │  	│    	├──► [REFUNDED]       	  Full refund issued
  │  	│    	└──► [PARTIALLY_REFUNDED] Partial refund issued
  │  	│
  │  	├──► [FAILED]     	Card declined or SCA failed
  │  	└──► [EXPIRED]    	24-hour session timeout
  │
  └──► [CANCELLED]   Customer closed the checkout page
```

----

Incoming Connections (Stripe Webhook ➡️ Your App)

For your inbound webhook tracking listener (My_StripeWebhook), you should protect the endpoint using two specific verification layers:

 * **Cryptographic Signatures (Mandatory)**: _Never trust the payload structure blindly. Ensure your Spring Boot service extracts the incoming Stripe-Signature request header and evaluates it using your local signing key. This guarantees the message came from Stripe, completely bypassing the need for network-level IP whitelisting._

 * **IP Access Control Lists (Optional Hardening)**: If your security team explicitly demands a fixed firewall layer, you can restrict inbound POST requests on your server to Stripe's published webhook IP ranges. Stripe documents these public IP blocks via an official JSON endpoint:
👉 Official Address List: https://stripe.com/files/ips/ips_webhooks.json


----

##### Test Card Numbers <sup>[**`Simulate a payment by card brand`**](https://docs.stripe.com/testing)</sup>

<table border="1" cellspacing="0" cellpadding="8">
  <thead>
    <tr>
      <th>Brand</th>
      <th>Number</th>
      <th>CVC</th>
      <th>Date</th>
      <th>Scenario</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Visa</td>
      <td><code>4242 4242 4242 4242</code></td>
      <td>Any 3 digits</td>
      <td>Any future date</td>
      <td>Successful payment</td>
    </tr>
    <tr>
      <td>Visa (debit)</td>
      <td><code>4000 0566 5566 5556</code></td>
      <td>Any 3 digits</td>
      <td>Any future date</td>
      <td>Successful debit card payment</td>
    </tr>
    <tr>
      <td>Mastercard</td>
      <td><code>5555 5555 5555 4444</code></td>
      <td>Any 3 digits</td>
      <td>Any future date</td>
      <td>Successful payment</td>
    </tr>
    <tr>
      <td>Mastercard (2-series)</td>
      <td><code>2223 0031 2200 3222</code></td>
      <td>Any 3 digits</td>
      <td>Any future date</td>
      <td>Successful payment (new BIN range)</td>
    </tr>
    <tr>
      <td>Visa (3DS required)</td>
      <td><code>4000 0025 0000 3155</code></td>
      <td>Any 3 digits</td>
      <td>Any future date</td>
      <td>Triggers SCA / 3D Secure authentication</td>
    </tr>
    <tr>
      <td>Visa (declined)</td>
      <td><code>4000 0000 0000 0002</code></td>
      <td>Any 3 digits</td>
      <td>Any future date</td>
      <td>Card declined</td>
    </tr>
    <tr>
      <td>Visa (insufficient)</td>
      <td><code>4000 0000 0000 9995</code></td>
      <td>Any 3 digits</td>
      <td>Any future date</td>
      <td>Insufficient funds</td>
    </tr>
  </tbody>
</table>

----

Checkout at a glance:
<table border="1" cellspacing="0" cellpadding="8">
  <thead>
    <tr>
      <th>Supported use cases</th>
      <th>Payment methods</th>
      <th>Built-in features</th>
      <th>Conversion optimisations</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <ul>
          <li>One-time payments</li>
          <li>Saving payment details</li>
          <li>Subscriptions and trials</li>
          <li>Metered and tiered pricing</li>
          <li>Platform and marketplace payments</li>
          <li>Pay-what-you-want payments</li>
          <li>Issuing post-payment invoices</li>
        </ul>
      </td>
      <td>
        <ul>
          <li><b>Card payments</b> – Accept major credit and debit cards.</li>
          <li><b>Alipay</b> – Popular digital wallet in China.</li>
          <li><b>Affirm</b></li>
          <li><b>Afterpay / Clearpay</b> – Pay in 4 instalments.</li>
          <li><b>Apple Pay</b> – Built-in Apple wallet support.</li>
          <li><b>Bacs Direct Debit</b> – UK bank payments.</li>
          <li><b>Bancontact</b> – Popular Belgian payment method.</li>
          <li><b>Boleto</b></li>
          <li><b>EPS</b> – Austrian online transfer method.</li>
          <li><b>FPX</b> – Malaysian online banking payments.</li>
          <li><b>Giropay</b> – German bank transfer method.</li>
          <li><b>Google Pay</b></li>
          <li><b>GrabPay</b> – Southeast Asia wallet.</li>
          <li><b>iDEAL</b> – Netherlands bank transfer method.</li>
          <li><b>Klarna</b></li>
          <li><b>Link</b> – Save payment details for faster checkout.</li>
          <li><b>OXXO</b> – Voucher-based payments in Mexico.</li>
          <li><b>Pre-authorised debits</b> – Canada direct debit method.</li>
          <li><b>Przelewy24</b> – Poland payment method.</li>
          <li><b>SEPA Direct Debit</b> – European bank debit payments.</li>
          <li><b>WeChat Pay</b> – Chinese digital wallet.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Simplified PCI validation</li>
          <li>Email receipts</li>
          <li>Coupons and promo codes</li>
          <li>Address collection</li>
          <li>Automatic tax collection</li>
          <li>Language support</li>
          <li>Fraud logic</li>
          <li>Card testing protection</li>
          <li>Adjustable quantities</li>
          <li>Store policies</li>
          <li>Carbon removal</li>
          <li>Chargeback Protection</li>
          <li>Phone number collection</li>
          <li>Shipping method selection</li>
          <li>Customer portal</li>
          <li>Pricing table</li>
          <li>Custom Fields</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Present local currencies</li>
          <li>Branding customisation</li>
          <li>Payment method optimisation</li>
          <li>Responsive design</li>
          <li>Address auto-complete</li>
          <li>Card validation</li>
          <li>Email validation</li>
          <li>Descriptive error messages</li>
          <li>Third-party autofill</li>
          <li>Card brand identification</li>
          <li>1-click payment using Link</li>
          <li>Subscription upsells</li>
          <li>Product cross-sells</li>
          <li>Recovery emails</li>
          <li>Trials without payment</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

---

#### [Set up the Stripe CLI](https://docs.stripe.com/get-started/development-environment?lang=java#setup-cli)

From the command-line, use an install script or download and extract a versioned archive file for your operating system to install the CLI.

The Stripe CLI is also available as a [Docker image](https://hub.docker.com/r/stripe/stripe-cli). To install the latest version, run:

```cmd
λ docker pull stripe/stripe-cli
Using default tag: latest
latest: Pulling from stripe/stripe-cli
0a54dbfd9626: Pull complete
84f5eff04246: Pull complete
0b01b0afd8bc: Pull complete
Digest: sha256:91f8f262453f9ab3690bd4aaa3ba27e6902b5b8fb62a635bad20246e414fbadc
Status: Downloaded newer image for stripe/stripe-cli:latest
docker.io/stripe/stripe-cli:latest

C:\Users\ymerugu
λ docker run --rm -it stripe/stripe-cli login
Your pairing code is: supple-revere-proven-lovely
This pairing code verifies your authentication with Stripe.
To authenticate with Stripe, please go to: https://dashboard.stripe.com/stripecli/confirm_auth?t=2chrb4JrrAeFL3qz80v7DAO5S3ujzH0T
⣻ Waiting for confirmation...exceeded max attempts

C:\Users\ymerugu
λ docker run --rm -it stripe/stripe-cli login
Your pairing code is: quiet-worth-helped-hardy
This pairing code verifies your authentication with Stripe.
To authenticate with Stripe, please go to: https://dashboard.stripe.com/stripecli/confirm_auth?t=3Wm6DZaatYnspGIA8lBOPQUyJI99EUMx
> Done! The Stripe CLI is configured for Test sandbox with account id acct_1TaWtt2N9GjhooNI
Please note: this key will expire after 90 days, at which point you'll need to re-authenticate.
```
| To authenticate with Stripe, please go to: https://dashboard.stripe.com/stripecli/confirm_auth?t=3Wm6DZaatYnspGIA8lBOPQUyJI99EUMx |
| :-- |
| <img width="1200" height="400" alt="image" src="https://github.com/user-attachments/assets/9de511ea-f8a3-44c4-a981-a0d3285de968" /> |

>> As its not working go with installation.

#### [Install the Stripe CLI](https://docs.stripe.com/stripe-cli/install?install-method=windows#install)

From the command line, use an install script or download and extract a versioned archive file for your operating system to install the CLI.

To install the Stripe CLI on Windows without Scoop:

 1. Download the latest **`windows`** zip file from [GitHub](https://github.com/stripe/stripe-cli/releases/latest).
 2. Unzip the `stripe_X.X.X_windows_x86_64.zip` file.
 3. Add the path to the unzipped `stripe.exe` file to your _Path_ environment variable. To learn how to update environment variables, see the [Microsoft PowerShell documentation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_environment_variables?view=powershell-7.3#saving-changes-to-environment-variables).

---

> [**`Test webhooks locally`**](https://docs.stripe.com/connect/webhooks?accounts-namespace=v1#test-webhooks-locally)
To test event webhooks locally with the Stripe CLI:

 1. If you haven’t already, [install the Stripe CLI](https://docs.stripe.com/stripe-cli/install) on your machine.
 2. Log in to your Stripe account and set up the CLI by running stripe login on the command line.
 3. Allow your local host to receive a simulated event by running [stripe listen](https://docs.stripe.com/cli/listen), depending on the scope of the event:
    * Connected accounts: `stripe listen --forward-connect-to localhost:{{PORT}}/{{CONNECT_WEBHOOK_ENDPOINT}}`
    * Your account: `stripe listen --forward-to localhost:{{PORT}}/{{WEBHOOK_ENDPOINT}}`
 4. In another terminal window, trigger a simulated event by running [stripe trigger](https://docs.stripe.com/cli/trigger), depending on the scope of the event:
    * Connected accounts: `stripe trigger --stripe-account {{CONNECTED_ACCOUNT_ID}} {{EVENT_NAME}}`
    * Your account: `stripe trigger {{EVENT_NAME}}`


**Connect webhooks**: Learn how to use webhooks with Connect to be notified of Stripe activity.
 * [Accounts v2](https://docs.stripe.com/connect/webhooks?accounts-namespace=v2)
 * [Accounts v1](https://docs.stripe.com/connect/webhooks?accounts-namespace=v1)

---

Customer Opens Checkout Page and pays using Stripe test card:

`4242 4242 4242 4242` Any future expiry date and any CVC.

This is the actual order generated by Stripe for a successful card payment.
```
7:23:55  payment_intent.created
7:23:56  charge.succeeded
7:23:56  payment_intent.succeeded
7:23:56  checkout.session.completed
7:23:59  charge.updated
```

_**Recommended Webhook Events for Hosted Checkout**_

<table>
  <thead>
    <tr>
      <th>Category</th>
      <th>Event</th>
      <th>Required?</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="4">Checkout</td>
      <td><code>checkout.session.completed</code></td>
      <td>Yes</td>
    </tr>
    <tr>
      <td><code>checkout.session.async_payment_succeeded</code></td>
      <td>Yes</td>
    </tr>
    <tr>
      <td><code>checkout.session.async_payment_failed</code></td>
      <td>Yes</td>
    </tr>
    <tr>
      <td><code>checkout.session.expired</code></td>
      <td>Yes</td>
    </tr>
    <tr>
      <td rowspan="2">Payment Intent</td>
      <td><code>payment_intent.succeeded</code></td>
      <td>Yes</td>
    </tr>
    <tr>
      <td><code>payment_intent.payment_failed</code></td>
      <td>Yes</td>
    </tr>
    <tr>
      <td rowspan="3">Payment Lifecycle</td>
      <td><code>payment_intent.created</code></td>
      <td>No</td>
    </tr>
    <tr>
      <td><code>charge.updated</code></td>
      <td>No</td>
    </tr>
    <tr>
      <td><code>charge.succeeded</code></td>
      <td>No</td>
    </tr>
  </tbody>
</table>

<p>
  <strong>Note:</strong> The Payment Lifecycle events are generally not required unless
  finance, reconciliation, or audit teams need detailed payment tracking.
</p>

----

Example:
https://github.com/Yash-777/stripe-accept-a-payment/blob/main/prebuilt-checkout-page/server/java/src/main/java/com/stripe/sample/Server.java