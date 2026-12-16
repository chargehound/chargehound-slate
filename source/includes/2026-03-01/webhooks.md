# Webhooks

Webhooks let you register a URL that Chargehound will notify when an event occurs. You might want to use webhooks to be notified when a dispute is created so that you can automatically submit a response. You can configure your webhook URLs on your [settings page](https://www.chargehound.com/dashboard/settings/api#webhooks), clicking *Add webhook URL* on that page reveals a form to add a new URL for receiving webhooks. You can select what events you would like to receive a notification for. The events are `dispute.created`, `dispute.updated`, `dispute.submitted`, `dispute.closed` and `dispute.response.generated`.

## Static IP addresses

If you need to allowlist individual IP addresses in your firewall you can opt to have webhook calls sent from a fixed range of IP addresses on your [settings page](https://www.chargehound.com/dashboard/settings/api#webhooks). 

> Webhook calls will then be sent from one of the following IP addresses if you opt to use a static IP:

```
3.211.115.112
3.212.160.248
3.212.186.185
34.194.118.97
34.200.90.111
``` 

## Responding to a webhook

To acknowledge successful receipt of a webhook, your endpoint should return a `2xx` HTTP status code. Any other information returned in the request headers or request body is ignored. All response codes outside this range, including `3xx` codes, will be treated as a failure. If a webhook is not successfully received for any reason, Chargehound will continue trying to send the webhook once every half hour for up to 3 days.

## Test webhook

A test webhook can be triggered from your [settings page](https://www.chargehound.com/dashboard/settings/api#webhooks) when adding or editing a webhook. The test webhook is intended to help you verify your webhook URL, test webhooks will only be sent when you trigger them. The test webhook "type" will always be "test", "livemode" will match the mode of the webhook, and the ID will be randomly generated.

> Example request:

```json
{
  "id": "wh_123",
  "type": "test",
  "object": "webhook",
  "livemode": true
}
```

The test webhook object is:

| Field | Type | Description |
|---------------------|---------|-----------|
| id | string | A unique identifier for the webhook request. |
| type | string | The event type. |
| livemode | boolean | Is this a test or live mode webhook. |

## Dispute created

Notification that Chargehound has received a new dispute from your payment processor.

> Example request:

```json
{
  "id": "wh_123",
  "type": "dispute.created",
  "object": "webhook",
  "livemode": true,
  "dispute": "dp_123"
}
```

The webhook object is:

| Field | Type | Description |
|---------------------|---------|-----------|
| id | string | A unique identifier for the webhook request. |
| type | string | The event type. |
| livemode | boolean | Is this a test or live mode dispute. |
| dispute | string | The id of the dispute. |

## Dispute updated

Notification that a dispute has been updated or edited in Chargehound.

> Example request:

```json
{
  "id": "wh_123",
  "type": "dispute.updated",
  "object": "webhook",
  "livemode": true,
  "dispute": "dp_123"
}
```

The webhook object is:

| Field | Type | Description |
|---------------------|---------|-----------|
| id | string | A unique identifier for the webhook request. |
| type | string | The event type. |
| livemode | boolean | Is this a test or live mode dispute. |
| dispute | string | The id of the dispute. |

## Dispute submitted

Notification that a dispute has been submitted by Chargehound.

> Example request:

```json
{
  "id": "wh_123",
  "type": "dispute.submitted",
  "object": "webhook",
  "livemode": true,
  "dispute": "dp_123"
}
```

The webhook object is:

| Field | Type | Description |
|---------------------|---------|-----------|
| id | string | A unique identifier for the webhook request. |
| type | string | The event type. |
| livemode | boolean | Is this a test or live mode dispute. |
| dispute | string | The id of the dispute. |

## Dispute closed

Notification that a dispute was closed.

**Changed in version 2026-03-01:**  
The `status` field is replaced by a `state` field, which is `won` or `lost` only. Disputes closed as `warning_closed` are reported as `won`, and `charge_refunded` as `lost`.

> Example request:

```json
{
  "id": "wh_123",
  "type": "dispute.closed",
  "object": "webhook",
  "livemode": true,
  "dispute": "dp_123",
  "state": "won"
}
```

The webhook object is:

| Field | Type | Description |
|---------------------|---------|-----------|
| id | string | A unique identifier for the webhook request. |
| type | string | The event type. |
| livemode | boolean | Is this a test or live mode dispute. |
| dispute | string | The id of the dispute. |
| state | string | The final state of the dispute. One of `won` or `lost`. |

## Dispute CE3 ineligible

Notification that a dispute could not be contested with Visa Compelling Evidence 3.0. See [Stripe Visa Compelling Evidence 3.0](#stripe-visa-compelling-evidence-3-0) for how eligibility works.

**New in version 2026-02-03:**  
The `dispute.ce3_ineligible` webhook is only sent to webhook URLs that are set to version 2026-02-03 or later.

> Example request:

```json
{
  "id": "wh_123",
  "type": "dispute.ce3_ineligible",
  "object": "webhook",
  "livemode": true,
  "dispute": "dp_123",
  "ce3_ineligibility_reasons": ["dispute_rule_not_matched"]
}
```

The webhook object is:

| Field | Type | Description |
|---------------------|---------|-----------|
| id | string | A unique identifier for the webhook request. |
| type | string | The event type. |
| livemode | boolean | Is this a test or live mode dispute. |
| dispute | string | The id of the dispute. |
| ce3_ineligibility_reasons | array of strings | Why the dispute is not eligible. See the reasons below. |

The possible reasons are:

| Reason | Description |
|--------|-------------|
| reason_code_not_eligible | The dispute reason is not eligible. Visa CE 3.0 applies only to Visa fraud disputes. |
| no_active_ce_rules | No Visa Compelling Evidence rules are set up in your workflow settings. |
| dispute_rule_not_matched | The dispute does not match any of your Visa Compelling Evidence rules. |
| ce_rules_fetch_error | Chargehound could not load your Visa Compelling Evidence rules. |
| insufficient_past_payments | Fewer than 2 prior transactions that meet the requirements were found. |

This webhook is only sent for accounts that have Visa Compelling Evidence 3.0 enabled. It is not sent when Stripe reports that a dispute is not qualified; in that case a standard evidence document is submitted.

## Pre-dispute refunded

Notification that a pre-dispute alert was refunded. Available in version 2026-08-13 and later.

> Example request:

```json
{
  "id": "wh_123",
  "type": "pre_dispute.refunded",
  "object": "webhook",
  "livemode": true,
  "source": "visa",
  "alert": "alert_123",
  "charge": "ch_123",
  "account_id": null,
  "refund_amount": 1000,
  "refund_currency": "usd",
  "refunded_at": "2026-08-14T12:00:00Z",
  "arn": "74123456789012345678901",
  "reason_code": "10.4",
  "merchant": "Merchant Name",
  "merchant_id": "123"
}
```

The webhook object is:

| Field | Type | Description |
|---------------------|---------|-----------|
| id | string | A unique identifier for the webhook request. |
| type | string | The event type. |
| livemode | boolean | Is this a test or live mode webhook. |
| source | string | The source of the alert. |
| alert | string | The id of the alert. |
| charge | string | The id of the charge. |
| account_id | string | The account id. |
| refund_amount | integer | The refunded amount. |
| refund_currency | string | The refund currency. |
| refunded_at | string | When the alert was refunded. |
| arn | string | Visa alerts only. The acquirer reference number. |
| reason_code | string | Visa alerts only. The reason code. |
| merchant | string | Visa alerts only. The merchant name. |
| merchant_id | string | Visa alerts only. The merchant id. |

## Dispute response ready

Notification that Chargehound has generated a response for a dispute. This event is typically used for standalone integrations, where you are responsible for uploading the response evidence document yourself.

> Example request:

```json
{
  "id": "wh_123",
  "type": "dispute.response.generated",
  "object": "webhook",
  "livemode": true,
  "dispute": "dp_123",
  "charge": "ch_123",
  "account_id": null,
  "evidence": {
    "customer_name": "Susie Chargeback"
  },
  "response_url": "https://chargehound.s3.amazonaws.com/XXX.pdf?Signature=XXX&Expires=XXX&AWSAccessKeyId=XXX"
}
```

The webhook object is:

| Field | Type | Description |
|---------------------|---------|-----------|
| id | string | A unique identifier for the webhook request. |
| type | string | The event type. |
| livemode | boolean | Is this a test or live mode dispute. |
| dispute | string | The id of the dispute. |
| charge | string| The id of the disputed charge. |
| response_url | string | The URL of the generated response PDF. This URL is a temporary access URL that expires after 180 seconds (3 minutes). |
| evidence | dictionary | Key value pairs for the dispute response evidence object. |
| account_id | string | The account id for Connected accounts that are charged directly through Stripe (if any). (See [Stripe charging directly](#stripe-charging-directly) for details.) |