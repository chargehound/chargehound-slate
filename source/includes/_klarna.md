# Klarna

Klarna payment disputes (Klarna Disputes API v3) are contested in Chargehound the same way as disputes from other processors. Chargehound connects to your Klarna account, receives Klarna's events, builds the response for each dispute reason and submits it to Klarna.

## How Klarna works

1. A customer questions a Klarna payment. Klarna opens a case in `PRE_ARBITRATION` and sends Chargehound a webhook.
2. Chargehound records a pre-dispute. You have about 21 days to settle with the customer, or you can accept the loss without a fee.
3. If the case is not settled, Klarna asks for evidence (`MERCHANT_EVIDENCE_PENDING`). Chargehound creates the dispute in `needs_response`.
4. You submit evidence. Chargehound uploads the document and sends Klarna a response for the dispute reason.
5. Klarna decides the case. Chargehound closes the dispute as `won` or `lost`.

## Connecting Klarna

Klarna is enabled per organization, so contact Chargehound to have it turned on. Then connect your Klarna account from the [processor settings](/dashboard/settings/processors).

| Setting | Description |
|---------|-------------|
| Merchant ID | Your Klarna merchant ID. A merchant ID can only be connected to one Chargehound account in each of live and test mode. |
| API key | Your Klarna API key. Chargehound stores it encrypted. |
| Region | `eu`, `na` or `oc`. Chargehound calls the Klarna API for that region. |
| Mode | Live connects to Klarna production. Test connects to the Klarna playground. |

Chargehound receives Klarna events at a fixed webhook URL. Each request is signed, and Chargehound verifies the signature with a signing key stored per merchant ID. Requests with a missing or invalid signature are rejected with `401`.

## Klarna dispute lifecycle

A Klarna case moves through two phases. Chargehound only creates a dispute once Klarna asks for evidence.

| Klarna state | What Chargehound does |
|--------------|-----------------------|
| `PRE_ARBITRATION` | Creates a pre-dispute, not a dispute. Klarna gives you about 21 days to settle the case with the customer. You can accept the loss here without a dispute fee, and no evidence can be submitted yet. Pre-dispute accept rules can accept the loss automatically. |
| `MERCHANT_EVIDENCE_PENDING` | Creates the dispute in `needs_response` and links it to the pre-dispute. If no pre-dispute exists, for example for unauthorized purchases, the dispute is created directly. `due_by` is Klarna's evidence deadline, which defaults to 14 days. If Klarna asks for evidence again, the dispute returns to `needs_response` and `due_by` is refreshed. |
| `ARBITRATION_PENDING` | Moves an existing dispute to `under_review`. |
| `CLOSED` | Moves the dispute to `won` or `lost`. A loss applies Klarna's dispute fee and the chargeback amount. A win has no fee. If the case closes before evidence was ever requested, it is resolved on the pre-dispute and no dispute is created. |

Klarna's "updated" events, such as an answered customer evidence request, do not change the dispute state.

## Klarna dispute fields

Klarna disputes have the `klarna` processor and the `chargeback` kind. The amount and currency come from Klarna, and the currency defaults to `EUR` if Klarna does not send one. The fee is `0` until the dispute closes.

Klarna dispute reasons map to Chargehound reasons:

| Klarna reason | Chargehound reason |
|---------------|--------------------|
| `RETURN_NOT_REFUNDED` | `credit_not_processed` |
| `PRODUCTS_NOT_RECEIVED` | `product_not_received` |
| `PRODUCTS_FAULTY` | `product_unacceptable` |
| `CAPTURE_AMOUNT_INCORRECT` | `transaction_amount_differs` |
| `PURCHASE_CANCELED` | `subscription_canceled` |
| `PURCHASE_UNAUTHORIZED` | `fraudulent` |
| `PURCHASE_HIGH_RISK` | `fraudulent` |
| `NON_COMPLIANCE` | `general` |
| `NON_GUARANTEED_PAYMENT_PROGRAM` | `general` |

The due date is Klarna's evidence response deadline. If Klarna does not provide one, it is 21 days after the dispute was created. Unauthorized purchases without a deadline have no due date.

Chargehound adds these fields to each Klarna dispute: `klarna_dispute_id`, `klarna_dispute_reason`, `klarna_transaction_id`, `klarna_capture_reference` and `purchase_reference`. When Chargehound can read the Klarna order, it also fills in `customer_name`, `customer_email` and the shipping address fields.

## Submitting Klarna evidence

When you [submit](#submitting-a-dispute) a Klarna dispute, Chargehound uploads the evidence document to Klarna, then sends a response built for the dispute reason. The document must be 7 MB or smaller. Transient Klarna errors are retried, and other errors fail the submission. After a successful submit, the dispute is `under_review`.

Pass `additional_information` in the dispute fields to set the free-text explanation Klarna sees. If it is not set, Chargehound generates one. The other fields depend on the reason. Fields you do not provide use the defaults below, or are inferred from your other fields.

| Klarna reason | Fields |
|---------------|--------|
| `PRODUCTS_NOT_RECEIVED` | `delivery_method` is inferred from your fields. `have_you_resolved_the_dispute_with_the_customer` defaults to `NO_DISPUTE_NOT_ACCEPTED`, and `not_accepted_reason` then defaults to `CUSTOMER_RELATED_VALID_PROOF_REQUIRED`. Delivery details such as `shipping_tracking_number`, `shipping_carrier`, `delivery_date` and `delivery_time` are included when present. |
| `RETURN_NOT_REFUNDED` | `did_you_receive_the_return` defaults to `RETURN_NOT_RECEIVED`. For `RETURN_REJECTED_NO_REFUND`, `return_rejected_reason` is also sent. |
| `PRODUCTS_FAULTY` | `have_you_resolved_the_dispute_with_the_customer` defaults to `NO_DISPUTE_NOT_ACCEPTED`, with `not_accepted_reason` defaulting to `ITEM_NOT_FAULTY_AS_DESCRIBED`. For `YES_OTHER_RESOLUTION`, `resolution_type` defaults to `REPLACEMENT`. |
| `PURCHASE_CANCELED` | `cancelation_validity` defaults to `NO_NOT_VALID`. |
| `CAPTURE_AMOUNT_INCORRECT` | `have_you_resolved_the_dispute_with_the_customer` defaults to `NO_DISPUTE_NOT_ACCEPTED`, with `not_accepted_reason` defaulting to `FEE_IS_VALID_VALID_PROOF_REQUIRED`. |
| `PURCHASE_UNAUTHORIZED` | `product_type` is inferred from your fields. `customer_contacted` defaults to `YES_WE_HAVE_BEEN_IN_CONTACT`. Shipped products also send the delivery address, shipping carrier, tracking number and whether proof of delivery exists. |
| `PURCHASE_HIGH_RISK` | `shipping` is inferred from `shipped_at`, `delivered_at` and `shipping_tracking_number`. Shipped orders send the shipment with the tracking number, carrier and `klarna_capture_reference`. |
| `NON_COMPLIANCE`, `NON_GUARANTEED_PAYMENT_PROGRAM` | Only `additional_information` and the evidence document are sent. |

## Accepting a Klarna dispute

[Accepting](#accepting-a-dispute) a Klarna dispute accepts the loss with Klarna. If the dispute is already closed on Klarna, nothing is sent. A pre-dispute can also be accepted from the dashboard while it is still in `PRE_ARBITRATION`, and this does not incur a dispute fee.
## Testing Klarna

Connect a Klarna playground account in test mode to try the integration. Test mode disputes are created from the playground, and evidence is submitted to the playground API, so nothing reaches production. Create the dispute in the Klarna playground, then check that it appears in Chargehound in `needs_response` once Klarna asks for evidence.

Test and live connections are separate, so connect your live Klarna account only when you are ready to receive real disputes.
