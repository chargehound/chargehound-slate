# Mastercard First Party Trust

Mastercard First Party Trust (FPT) helps prevent friendly-fraud chargebacks (reason code 4837, "no cardholder authorization") before they become formal disputes. When a cardholder questions a Mastercard charge, Mastercard asks for compelling evidence in real time. If the evidence supports the charge, liability shifts to the issuer and the chargeback is prevented.

Chargehound handles everything on the Mastercard side: onboarding, receiving Mastercard's requests, building the response and recording the outcome. **The only thing you build is one synchronous lookup endpoint.** Chargehound sends it a set of transaction identifiers, and your endpoint finds the matching order in your system and returns it along with the evidence fields.

The same endpoint handles both the disputed transaction and any follow-up lookups for the cardholder's prior transactions.

## How it works

1. Mastercard sends Chargehound a request about a disputed transaction.
2. Chargehound works out which of your accounts the transaction belongs to and calls your lookup endpoint.
3. Your endpoint replies `TRANSACTION_FOUND` with the order and evidence, or `TRANSACTION_NOT_FOUND`.
4. Chargehound returns the answer to Mastercard within the Mastercard time limit.
5. Mastercard assesses the evidence. If first-party fraud is confirmed, the chargeback is prevented.

## Setting up the lookup endpoint

Configure the endpoint in the Chargehound dashboard under **Settings → Mastercard FPT**. Test and live are configured separately, each with its own URL and signing secret.

| Setting | Description |
| ------- | ----------- |
| Test endpoint | Set on your test account. Chargehound only sends test events here. |
| Live endpoint | Set on your live account. Receives real Mastercard traffic after go-live. |
| Signing secret | Shown next to each endpoint. Used to verify that requests came from Chargehound. The test and live secrets are different. |

The endpoint URL must:

* use HTTPS and be reachable from the public internet,
* end with `/fpt/lookup`, for example `https://api.example.com/fpt/lookup`,
* not contain secrets or cardholder data in the path or query string.

Use the same path for test and live, but keep the two environments on different hosts, or at least clearly separated data, so testing never touches production records. Store the signing secret in your own secret manager and never commit it to source control. You can rotate a secret from the dashboard, and requests are signed with the current value, so update your endpoint promptly after rotating.

## Lookup request

> Definition:

```http
POST https://api.example.com/fpt/lookup
```

> Example request:

```http
POST /fpt/lookup HTTP/1.1
Host: api.example.com
Content-Type: application/json
X-Chargehound-FPT-Timestamp: 1718730665
X-Chargehound-FPT-Signature: 9f2c...e1

{
  "disputeId": "200002007713",
  "transactionCategory": "DISPUTED",
  "maxPastPayments": 5,
  "query": {
    "transactionIdentifierValue": "T123456",
    "ARN": "98765432109876543210987",
    "issuer_authorization_code": "849670",
    "charged_at": "2020-06-18T17:11:05Z",
    "amount": 25035,
    "currency": "USD",
    "card_first_six": "123456",
    "card_last_four": "1234"
  }
}
```

Chargehound sends this request to your endpoint for every lookup. The request shape is always the same.

| Field | Type | Description |
| ----- | ---- | ----------- |
| disputeId | string | Identifier of the disputed transaction this lookup relates to. |
| transactionCategory | string | `DISPUTED` for the disputed transaction itself, or `HISTORICAL` for a prior transaction of the same cardholder. |
| maxPastPayments | integer | The most prior transactions you may return inline on a `DISPUTED` call. See [past payments](#fpt-past-payments). |
| query | object | The identifiers to match against your orders. Any of its fields can be `null`. |
| query.transactionIdentifierValue | string | Network transaction identifier. For Mastercard, the Banknet reference number. |
| query.ARN | string | Acquirer reference number. |
| query.issuer_authorization_code | string | Issuer authorization code, 6 characters. |
| query.charged_at | string | When the transaction was authorized, in ISO 8601 format. A date-only value is possible when the time zone is unknown. |
| query.amount | integer | Amount in minor units, for example `25035` for $250.35. |
| query.currency | string | ISO 4217 currency code. |
| query.card_first_six | string | First six digits of the card. |
| query.card_last_four | string | Last four digits of the card. |

The `query` can be partial, so match on whatever is present. See [Matching guidance](#matching-guidance).

## Authenticating requests

Every request is signed with the signing secret for its environment. Verify the signature and reject anything that does not match. This proves the request came from Chargehound and that the body was not changed in transit. The secret itself is never sent.

Each request carries two headers:

| Header | Description |
| ------ | ----------- |
| X-Chargehound-FPT-Timestamp | Unix time in seconds when the request was signed. |
| X-Chargehound-FPT-Signature | Hex-encoded HMAC-SHA256 of `{timestamp}.{raw_request_body}`, keyed with your signing secret. |

To verify a request:

1. Read both headers.
2. Compute `HMAC-SHA256(secret, timestamp + "." + raw_body)` over the raw body bytes, before any JSON parsing or re-serializing.
3. Compare it to the signature header with a constant-time comparison. If they differ, respond with `401` and stop.
4. Optionally reject requests whose timestamp is more than a few minutes old, to protect against replays.

> Example signature verification:

```python
import hashlib
import hmac
import time


def verify(secret, timestamp, raw_body, signature):
    signed = f"{timestamp}.".encode() + raw_body
    expected = hmac.new(secret.encode(), signed, hashlib.sha256).hexdigest()
    if not hmac.compare_digest(expected, signature):
        return False
    # Optional replay guard.
    return abs(time.time() - int(timestamp)) < 300
```

```javascript
const crypto = require('crypto');

function verify(secret, timestamp, rawBody, signature) {
  const expected = crypto
    .createHmac('sha256', secret)
    .update(`${timestamp}.`)
    .update(rawBody)
    .digest('hex');
  const a = Buffer.from(expected);
  const b = Buffer.from(signature);
  if (a.length !== b.length || !crypto.timingSafeEqual(a, b)) {
    return false;
  }
  // Optional replay guard.
  return Math.abs(Date.now() / 1000 - Number(timestamp)) < 300;
}
```

```ruby
require 'openssl'
require 'rack/utils'

def verify(secret, timestamp, raw_body, signature)
  expected = OpenSSL::HMAC.hexdigest('SHA256', secret, "#{timestamp}.#{raw_body}")
  return false unless Rack::Utils.secure_compare(expected, signature)
  # Optional replay guard.
  (Time.now.to_i - timestamp.to_i).abs < 300
end
```

```go
import (
	"crypto/hmac"
	"crypto/sha256"
	"encoding/hex"
	"math"
	"strconv"
	"time"
)

func verify(secret, timestamp string, rawBody []byte, signature string) bool {
	mac := hmac.New(sha256.New, []byte(secret))
	mac.Write([]byte(timestamp + "."))
	mac.Write(rawBody)
	expected := hex.EncodeToString(mac.Sum(nil))
	if !hmac.Equal([]byte(expected), []byte(signature)) {
		return false
	}
	// Optional replay guard.
	ts, err := strconv.ParseInt(timestamp, 10, 64)
	return err == nil && math.Abs(float64(time.Now().Unix()-ts)) < 300
}
```

```java
import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import javax.crypto.Mac;
import javax.crypto.spec.SecretKeySpec;

static boolean verify(String secret, String timestamp, byte[] rawBody, String signature)
    throws Exception {
  Mac mac = Mac.getInstance("HmacSHA256");
  mac.init(new SecretKeySpec(secret.getBytes(StandardCharsets.UTF_8), "HmacSHA256"));
  mac.update((timestamp + ".").getBytes(StandardCharsets.UTF_8));
  byte[] digest = mac.doFinal(rawBody);
  StringBuilder expected = new StringBuilder();
  for (byte b : digest) {
    expected.append(String.format("%02x", b));
  }
  if (!MessageDigest.isEqual(
      expected.toString().getBytes(StandardCharsets.UTF_8),
      signature.getBytes(StandardCharsets.UTF_8))) {
    return false;
  }
  // Optional replay guard.
  return Math.abs(System.currentTimeMillis() / 1000 - Long.parseLong(timestamp)) < 300;
}
```

## Lookup response

> Example response, transaction found:

```json
{
  "status": "TRANSACTION_FOUND",
  "transaction": {
    "id": "ORDER-12345",
    "amount": 25035,
    "currency": "USD",
    "charged_at": "2020-06-18T17:11:05Z",
    "card_last_four": "1234",
    "ARN": "98765432109876543210987",
    "item_description": "Wireless Headphones",
    "order_date": "2020-06-18T17:11:05Z",
    "subtotal": 23000,
    "total": 25035,
    "product_name": "Wireless Headphones",
    "device_id": "DAX9090989",
    "device_fingerprint": "a48d3f9c71b2e5d08c46",
    "device_type": "iOS",
    "ip_address": "203.0.113.10",
    "shipping_address": {
      "line1": "123 Main St",
      "city": "Austin",
      "countrySubdivision": "TX",
      "postalCode": "78701",
      "country": "US"
    },
    "geo_latitude": "46.4992699",
    "geo_longitude": "-81.0005857",
    "email": "customer@example.com",
    "user_id": "testuser123",
    "billing_address": {
      "line1": "123 Main St",
      "city": "Austin",
      "countrySubdivision": "TX",
      "postalCode": "78701",
      "country": "US"
    },
    "phone": "+1-234-567-8901",
    "device_name": "Mark's iPhone",
    "tax": 1500,
    "shipping_amount": 535,
    "unit_price": 23000,
    "quantity": 1
  },
  "past_payments": [
    {
      "id": "ORDER-11200",
      "amount": 8000,
      "currency": "USD",
      "charged_at": "2020-03-15T09:20:00Z",
      "card_last_four": "1234",
      "card_first_six": "123456",
      "issuer_authorization_code": "112233",
      "ARN": "74567890123456789012345",
      "product_name": "Phone Case",
      "order_date": "2020-03-15T09:20:00Z",
      "subtotal": 8000,
      "total": 8000,
      "device_id": "DAX9090989",
      "ip_address": "198.51.100.7",
      "user_id": "testuser123",
      "shipping_address": {
        "line1": "123 Main St",
        "city": "Austin",
        "countrySubdivision": "TX",
        "postalCode": "78701",
        "country": "US"
      },
      "email": "customer@example.com"
    }
  ]
}
```

> Example response, transaction not found:

```json
{
  "status": "TRANSACTION_NOT_FOUND"
}
```

Respond with `200` and a JSON body containing a `status`.

| Field | Type | Description |
| ----- | ---- | ----------- |
| status | string | `TRANSACTION_FOUND` or `TRANSACTION_NOT_FOUND`. |
| transaction | object | Required when the status is `TRANSACTION_FOUND`. The matching order, with the fields described below. |
| past_payments | array | Optional. Prior transactions of the same cardholder. See [past payments](#fpt-past-payments). |

A genuine miss is a normal `200` with `TRANSACTION_NOT_FOUND`, not a `404`. Return it whenever the `query` cannot be matched, and never guess or return a false match.

### Response status codes

| Status | Meaning | How Chargehound treats it |
| ------ | ------- | ------------------------- |
| 200 OK | Lookup completed. | `TRANSACTION_FOUND` forwards your evidence to Mastercard. `TRANSACTION_NOT_FOUND` is treated as no match. |
| 400 Bad Request | The request body was malformed or missing fields. | Logged as an integration error, with no evidence for that call. |
| 401 Unauthorized | The signature is missing or invalid. | Treated as a failed call, with no evidence. |
| 403 Forbidden | The request was refused. | Treated as a failed call, with no evidence. |
| 405 Method Not Allowed | A method other than `POST` was used. | Treated as a failed call, with no evidence. |
| 5xx | An unexpected failure in your endpoint. | Treated as `TRANSACTION_NOT_FOUND`. |

Chargehound treats any non-`2xx` response, connection failure, timeout, or a `200` with an unreadable body as `TRANSACTION_NOT_FOUND`, so that it can still answer Mastercard in time. A slow or failing endpoint therefore loses the liability shift, so keep well inside the [time limit](#time-limit) rather than relying on this fallback.

### Required fields

The fields you return fall into three tiers. The first gets the response accepted, the second is what shifts liability, and the third strengthens the case. Amounts are integers in minor units, such as cents.

**Order fields, required for Mastercard to accept the response:**

| Field | Description |
| ----- | ----------- |
| id | Order or charge ID. |
| order_date | When the order was placed. |
| subtotal | Order subtotal. |
| total | Order total. |
| currency | ISO 4217 currency code. |
| product_name | Product or service name. |

Also echo the identifiers used for matching: `amount`, `charged_at`, `card_last_four`, `ARN` and `item_description`.

**Compelling evidence, required to shift liability.** Return at least one field from each of the three categories. The response is still accepted without them, but liability will not shift.

| Category | Fields (return at least one) |
| -------- | ---------------------------- |
| Device identity | `device_id`, `device_fingerprint`, `device_type`, `ip_address` |
| Delivery or location | `shipping_address`, `geo_latitude` with `geo_longitude` |
| Additional identity | `email`, `user_id`, `billing_address` |

Send only values that are valid. A field that is missing, empty or shorter than its [minimum](#field-formats-and-limits) counts as absent, so keep at least one valid field in each category.

**Optional, strengthens the case:** `phone`, `device_name`, `tax`, `shipping_amount`, `unit_price`, `quantity`, `txn_type` and any other order or customer detail you have.

### Addresses

`shipping_address` and `billing_address` are objects, not strings. Every key is optional, so send what you have.

| Key | Type | Max length | Description |
| --- | ---- | ---------- | ----------- |
| line1 | string | 100 | Street address. |
| line2 | string | 100 | Apartment, suite or unit. |
| line3 | string | 100 | Additional address line. |
| city | string | 100 | City. |
| countrySubdivision | string | 80 | State, province or region. |
| postalCode | string | 10 | Postal or ZIP code. |
| country | string | 80 | Country. |

All address values must be strings. For example, send `postalCode` as `"02134"`, not a number. Unknown keys, blank values and non-string values are ignored. A value longer than its maximum length is cut to it, `postalCode` included, so keep values within the limits. A string in place of an object is ignored.

### Field formats and limits

Mastercard enforces a length limit on each field. Send values within these limits.

A value longer than its maximum is cut to it, and the lookup is still answered `TRANSACTION_FOUND`. This applies to required and optional fields alike. A cut value is no longer your original data (a shortened order ID, email or amount is wrong), so check lengths before you return a match.

A value shorter than its minimum cannot be repaired, so Chargehound omits it. For an optional field, omit it yourself when you have nothing valid to send, and do not send blank strings or `null`. A required field that is missing, blank or too short is omitted, and Mastercard rejects the response for that lookup, so make sure the required fields are always valid.

| Field | Limit | Required |
| ----- | ----- | -------- |
| id | 1 to 50 characters | Yes |
| order_date | ISO 8601 UTC with seconds, 20 characters, for example `2020-06-18T17:11:05Z` | Yes |
| subtotal, total | up to 12 characters, minor units | Yes |
| currency | 3-character string, for example `USD` | Yes |
| product_name | 1 to 100 characters | Yes |
| item_description | up to 1000 characters | No |
| unit_price | up to 12 characters, minor units | No |
| tax | up to 12 characters, minor units | No |
| email | up to 200 characters | No |
| phone | 3 to 30 characters | No |
| user_id | up to 65 characters | No |
| device_id | up to 40 characters | No |
| device_fingerprint | 20 to 200 characters | No |
| device_name | up to 20 characters | No |
| ip_address | up to 45 characters | No |
| geo_latitude, geo_longitude | up to 30 characters each | No |

## Example endpoint

Here is a minimal lookup endpoint in each language. It verifies the signature, looks up the order, and returns `TRANSACTION_FOUND` or `TRANSACTION_NOT_FOUND`. The order lookup (`find_order`, or `findOrder` in some languages) stands in for your own code. The `verify` function is the one from [Authenticating requests](#authenticating-requests).

On the cURL tab, the example signs a test request and sends it to your own endpoint, which is a quick way to check that it accepts valid signatures.

> Example endpoint:

```sh
# Sign and send a test lookup to your own endpoint.
SECRET="your_test_signing_secret"
TS=$(date +%s)
BODY='{"disputeId":"200002007713","transactionCategory":"DISPUTED","maxPastPayments":5,"query":{"transactionIdentifierValue":"T123456","ARN":null,"issuer_authorization_code":"849670","charged_at":"2020-06-18T17:11:05Z","amount":25035,"currency":"USD","card_first_six":"123456","card_last_four":"1234"}}'
SIG=$(printf '%s.%s' "$TS" "$BODY" | openssl dgst -sha256 -hmac "$SECRET" | awk '{print $NF}')

curl https://api.example.com/fpt/lookup \
  -H "Content-Type: application/json" \
  -H "X-Chargehound-FPT-Timestamp: $TS" \
  -H "X-Chargehound-FPT-Signature: $SIG" \
  -d "$BODY"
```

```javascript
const express = require('express');
const app = express();

// Keep the raw body, the signature is computed over the exact bytes.
app.post('/fpt/lookup', express.raw({ type: 'application/json' }), (req, res) => {
  const timestamp = req.get('X-Chargehound-FPT-Timestamp') || '';
  const signature = req.get('X-Chargehound-FPT-Signature') || '';
  if (!verify(process.env.FPT_SIGNING_SECRET, timestamp, req.body, signature)) {
    return res.status(401).end();
  }

  const lookup = JSON.parse(req.body);
  const order = findOrder(lookup.query);
  if (!order) {
    return res.json({ status: 'TRANSACTION_NOT_FOUND' });
  }
  res.json({ status: 'TRANSACTION_FOUND', transaction: order });
});
```

```python
import json
import os

from flask import Flask, request

app = Flask(__name__)


@app.post("/fpt/lookup")
def lookup():
    raw_body = request.get_data()  # the signature covers the exact bytes
    if not verify(
        os.environ["FPT_SIGNING_SECRET"],
        request.headers.get("X-Chargehound-FPT-Timestamp", ""),
        raw_body,
        request.headers.get("X-Chargehound-FPT-Signature", ""),
    ):
        return "", 401

    query = json.loads(raw_body)["query"]
    order = find_order(query)
    if order is None:
        return {"status": "TRANSACTION_NOT_FOUND"}
    return {"status": "TRANSACTION_FOUND", "transaction": order}
```

```ruby
require 'json'
require 'sinatra'

post '/fpt/lookup' do
  raw_body = request.body.read # the signature covers the exact bytes
  unless verify(ENV['FPT_SIGNING_SECRET'],
                request.env['HTTP_X_CHARGEHOUND_FPT_TIMESTAMP'].to_s,
                raw_body,
                request.env['HTTP_X_CHARGEHOUND_FPT_SIGNATURE'].to_s)
    halt 401
  end

  query = JSON.parse(raw_body)['query']
  order = find_order(query)
  content_type :json
  if order.nil?
    { status: 'TRANSACTION_NOT_FOUND' }.to_json
  else
    { status: 'TRANSACTION_FOUND', transaction: order }.to_json
  end
end
```

```go
import (
	"encoding/json"
	"io"
	"net/http"
	"os"
)

func lookupHandler(w http.ResponseWriter, r *http.Request) {
	rawBody, _ := io.ReadAll(r.Body) // the signature covers the exact bytes
	if !verify(
		os.Getenv("FPT_SIGNING_SECRET"),
		r.Header.Get("X-Chargehound-FPT-Timestamp"),
		rawBody,
		r.Header.Get("X-Chargehound-FPT-Signature"),
	) {
		w.WriteHeader(http.StatusUnauthorized)
		return
	}

	var lookup struct {
		Query map[string]interface{} `json:"query"`
	}
	json.Unmarshal(rawBody, &lookup)

	w.Header().Set("Content-Type", "application/json")
	order := findOrder(lookup.Query)
	if order == nil {
		json.NewEncoder(w).Encode(map[string]interface{}{"status": "TRANSACTION_NOT_FOUND"})
		return
	}
	json.NewEncoder(w).Encode(map[string]interface{}{
		"status":      "TRANSACTION_FOUND",
		"transaction": order,
	})
}
```

```java
import java.util.Map;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
public class FptLookupController {

  @PostMapping("/fpt/lookup")
  public ResponseEntity<?> lookup(
      @RequestHeader("X-Chargehound-FPT-Timestamp") String timestamp,
      @RequestHeader("X-Chargehound-FPT-Signature") String signature,
      @RequestBody byte[] rawBody) throws Exception { // the signature covers the exact bytes
    if (!verify(System.getenv("FPT_SIGNING_SECRET"), timestamp, rawBody, signature)) {
      return ResponseEntity.status(401).build();
    }

    Map<String, Object> order = findOrder(parseQuery(rawBody));
    if (order == null) {
      return ResponseEntity.ok(Map.of("status", "TRANSACTION_NOT_FOUND"));
    }
    return ResponseEntity.ok(Map.of("status", "TRANSACTION_FOUND", "transaction", order));
  }
}
```

## FPT past payments

Mastercard also evaluates the cardholder's history with you. You can provide it in either of two ways.

* **Inline (recommended).** Return `past_payments` on the disputed call, up to `maxPastPayments` entries.
* **On demand.** If you return no `past_payments`, or `maxPastPayments` is `0`, Chargehound sends the same request once per prior transaction with `transactionCategory` set to `HISTORICAL`. Respond with `TRANSACTION_FOUND` and the order and evidence, or `TRANSACTION_NOT_FOUND`.

`maxPastPayments` is a best-effort cap, not a target. Return up to that many when they are readily available, and never delay the response to reach the exact number. Returning fewer is fine. On a `HISTORICAL` call, `maxPastPayments` is `0`, so return only the transaction identified by the `query`.

Each prior transaction must include its own matching identifiers (`charged_at`, `amount`, `issuer_authorization_code`, `card_first_six`, and `ARN` and `card_last_four` when available), plus the same order and compelling-evidence fields as the disputed transaction.

## Matching guidance

The `query` carries acquirer-side identifiers, not your internal order ID. Build your lookup to match on whatever is present.

* The strongest combination is the `charged_at` date, `issuer_authorization_code` and `amount`.
* Use `ARN` and `transactionIdentifierValue` as exact keys if you store them.
* `card_first_six` and `card_last_four` narrow the card, and `currency` and `amount` confirm the transaction.

Mastercard checks your match rate before go-live, and the target is above 80%. Make sure your order store can be queried by authorization code and date at a minimum.

## Time limit

FPT is a real-time, pre-dispute check, so your endpoint must respond **within 2 seconds** per call. Chargehound needs your response inside that window to assemble and return its own answer to Mastercard. The endpoint must also be served over HTTPS, and requests must be authenticated with the signature described above.

## Testing

You can validate your endpoint from the Chargehound dashboard before Mastercard sends any real traffic. Testing runs against your test endpoint and test signing secret.

1. In **Settings → Mastercard FPT**, edit the pre-filled request so that its `query` identifiers match a transaction that exists in your test system. Otherwise your endpoint will correctly return `TRANSACTION_NOT_FOUND`.
2. Click **Send test event**. Chargehound signs the body with your test secret and sends it to your test endpoint, exactly as it would in production.
3. The dashboard shows the raw response and a validation report. The report checks that:
    * the endpoint is reachable over HTTPS and answers within 2 seconds,
    * the body is valid JSON with a valid `status`,
    * the required order fields are present,
    * there is at least one compelling-evidence field in each category,
    * amounts look like minor units, and
    * `past_payments`, if returned, has a valid shape.
4. Run the one-click **HMAC negative test** to send a request with a deliberately invalid signature. Your endpoint must reject it, for example with `401`. This confirms that you really verify signatures.

Your integration is ready when, against the test endpoint:

* a valid signed request returns `TRANSACTION_FOUND` for a transaction in your test system,
* all required order fields are present,
* at least one compelling-evidence field is returned in each category,
* responses come back within 2 seconds,
* a request with a bad signature is rejected, and
* a query that matches nothing returns `TRANSACTION_NOT_FOUND`.

## Going live

1. Complete the testing checklist above against your test endpoint.
2. On your live account, set the live endpoint URL and copy the live signing secret. These are different from the test values.
3. Point the live endpoint at your production order data. Orders should be retrievable for 13 months.
4. Contact Chargehound to confirm. We coordinate the Mastercard match-rate validation and enable live traffic.
