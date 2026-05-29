
Feature | Description
-- | --
Stripe Checkout | A [_`pre-built payment form`_ _optimized for conversion provided_](https://stripe.com/in/payments/checkout) by Stripe.
Integration Options | <ul><li>You can either embed Checkout into your website <li>or _**redirect customers** to a `Stripe-hosted payment page`_.</ul>
Supported Payments | Supports secure acceptance of one-time payments and subscriptions.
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
        <code>https://checkout.stripe.com/c/pay/cs_test_a1irTAhCz1RnyQ99...</code>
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