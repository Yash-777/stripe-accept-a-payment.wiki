
Query Decision Flow
```
checkDataExistsForApplyLoan(location, dmsBookingId, bookingCaseId)
│
├─ dmsBookingId == null AND bookingCaseId == null
│   └─ return null  (no DB call, proceed directly to applyNewIdfcLoan)
│
├─ dmsBookingId != null AND bookingCaseId != null
│   └─ findByLocationAndFinancerAndDmsBookingIdAndBookingCaseIdOrderByCreatedDateDesc
│       (location="IN", financer=IDFC, dmsBookingId, bookingCaseId)
│
├─ dmsBookingId != null (bookingCaseId is null/empty)
│   └─ findByLocationAndFinancerAndDmsBookingIdOrderByCreatedDateDesc
│       (location="IN", financer=IDFC, dmsBookingId)
│
└─ bookingCaseId != null (dmsBookingId is null/empty)
    └─ findByLocationAndFinancerAndBookingCaseIdOrderByCreatedDateDesc
        (location="IN", financer=IDFC, bookingCaseId)
```

Once the session is created - Test data deletion (You can delete all the test data in this sandbox.)
 - if you delete the test data - https://dashboard.stripe.com/acct_1TaWtt2N9GjhooNI/test/workbench/overview

and you try to access the same session then it leads to error on loading the Stripe Hosted page.

```
[ Test ] Something went wrong
The specified Checkout Session could not be found.
This error is usually caused by using the wrong API key or visiting an expired Checkout Session.
Please make sure the Session is not expired and that the API keys used to initialize Stripe.js and create the Checkout Session are test mode keys from the same account.
```

Created new Session ID: https://checkout.stripe.com/c/pay/cs_test_a16SiZHJIPVUN*** accessed the host page (As of now their are no events raised on stripe).

After entering the full details
```
charge.updated
A INR 10,000.00 payment for ch_3TiXna2N9GjhooNI0NEZglPu was updated
10:31:26 AM
checkout.session.completed
A Checkout Session was completed
10:31:23 AM
payment_intent.succeeded
The payment pi_3TiXna2N9GjhooNI0Kumm7S2 for INR 10,000.00 has succeeded
10:31:23 AM
charge.succeeded
ch_3TiXna2N9GjhooNI0NEZglPu was charged INR 10,000.00
10:31:23 AM
payment_intent.created
A new payment pi_3TiXna2N9GjhooNI0Kumm7S2 for INR 10,000.00 was created
10:31:22 AM
```

After that if access the same checkout URL then:
```
You’re all done here
You’ve either completed your payment or this checkout session has timed out.
```
