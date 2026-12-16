# Versioning

The Chargehound API uses versioning to roll out backwards-incompatible changes over time.

## About Versioning

The API version will control the API and webhook behaviors, such as parameters accepted in requests, and response properties. New accounts are set to the latest version available at the time they sign up. Existing accounts stay on their current version until you upgrade.

A new version of the API is released when backwards-incompatible changes are made to the API. To avoid breaking your code, we will never force you to upgrade until you’re ready.

We will be releasing backwards-compatible changes without introducing new versions. Your code will be able to handle these changes no matter what version it's on.

Examples of backwards-incompatible changes:

- Removing response attributes from an existing resource
- Removing request parameters from an existing resource

Examples of backwards-compatible changes:

- Adding new API endpoints
- Adding new optional response attributes to an existing resource
- Adding new optional request attributes

## Upgrading API Version

We recommend staying up-to-date with the current API version to take advantage of latest improvements to the Chargehound API.

To see your current version and upgrade to the latest, visit the API Version section of the API tab on the Chargehound dashboard [here](/dashboard/settings/api).

All requests to the API will use your organization API settings, unless you override the API version. Versioning of the Chargehound API will be released as dates, displayed as: `YYYY-MM-DD`

The API version used by your webhooks can be configured individually for each webhook URL you have configured in the Webhook URLs section of the API tab on the Chargehound dashboard [here](/dashboard/settings/api).

## Testing API Version

To set the API version on a specific request, send a `Chargehound-Version` header. The API version will be set to the version that you specify for that individual request.

```sh
curl -X POST https://api.chargehound.com/v1/disputes \
  -u test_123: \
  -H "Chargehound-Version: YYYY-MM-DD"
```

```javascript
var chargehound = require('chargehound')('test_123', {
  version: 'YYYY-MM-DD'
});
```

```python
import chargehound
chargehound.api_key = 'test_123'
chargehound.version = 'YYYY-MM-DD'
```

```ruby
require 'chargehound'
Chargehound.api_key = 'test_123'
Chargehound.version = 'YYYY-MM-DD'
```

```go
import (
  "github.com/chargehound/chargehound-go"
)

ch := chargehound.New("test_123",
  &chargehound.ClientParams{APIVersion: "YYYY-MM-DD"})
```

```java
import com.chargehound.Chargehound;
Chargehound chargehound = new Chargehound("test_123");
chargehound.setApiVersion("YYYY-MM-DD");
```

## Changelog

### Version 2026-08-13

In this version of the API, Chargehound sends the `pre_dispute.refunded` webhook event when a pre-dispute alert is refunded.

In older versions, the `pre_dispute.refunded` event is not sent.

### Version 2026-03-01

In this version of the API, the `dispute.closed` webhook payload includes a `state` field (`won` or `lost`) instead of `status`. `warning_closed` is reported as `won` and `charge_refunded` as `lost`.

In older versions (2025-05-15 and 2026-02-03), the payload includes `status` with the raw closed state: `won`, `lost`, `charge_refunded`, or `warning_closed`.

### Version 2026-02-03

In this version of the API, the `dispute.ce3_ineligible` webhook was introduced for Visa Compelling Evidence 3.0.

Webhook URLs set to an older version do not receive this event. Beginning with this release, a webhook URL that has the event enabled is notified when a dispute cannot be contested with Visa Compelling Evidence 3.0. The payload includes a `ce3_ineligibility_reasons` list that explains why. See the Stripe Visa Compelling Evidence 3.0 section of the disputes documentation and the `dispute.ce3_ineligible` webhook.

### Version 2025-05-15

In this version of the API, the status field has been introduced to the webhook payload for the `dispute.closed` event.

In previous versions, the JSON payload for a `dispute.closed` webhook included the following fields: {id, livemode, object, type, dispute}.
Beginning with this release, the payload now also includes the `status` field, which indicates the final state of the dispute (one of the four raw states: `won`, `lost`, `charge_refunded`, or `warning_closed`). As a result, the updated JSON structure is: {id, livemode, object, type, dispute, status}.

### Version 2021-09-15

In this API version, we changed the behavior of the webhook `dispute.closed` event.

In older versions, a `dispute.closed` notification would only be sent if Chargehound submitted the dispute. Starting with this version, the `dispute.closed` notification will be sent for all closed disputes, whether Chargehound submitted evidence or not, to every webhook endpoint that is subscribed to the `dispute.closed` event and set to version 2021-09-15 or later.

### Version 2020-02-28

In this API version, we changed the behavior of the accept filters and the `accepted` state.

In older versions, workflow rules for accepting disputes were only applied to new disputes, and disputes 
 in the `accepted` state could be submitted normally by API requests. Accepted disputes were 
 intended to help with dashboard organization and did not affect API integrations.

Starting with this version, workflow rules for accepting disputes are also applied when disputes are
 updated or submitted via API, and disputes in the `accepted` state cannot be submitted by API requests
 without the `force` parameter. Accepted disputes are intended to complement manual review filters.

### Version 2017-10-30

In this API version, we’ve cleaned up some attribute names in order to make them more consistent and intuitive.

- [Dispute response webhook](#dispute-response-ready): The `dispute_id` attribute was removed in favor of `dispute`. The `external_charge` attribute was removed in favor of `charge`. The `user_id` attribute was removed in favor of `account_id`.

- [Dispute response endpoint](#retrieving-a-dispute-response): The `dispute_id` attribute was removed in favor of `dispute`. The `external_charge` attribute was removed in favor of `charge`. The `user_id` attribute was removed in favor of `account_id`.

- [Dispute create endpoint](#creating-a-dispute): The `external_identifier` attribute was removed in favor of `id`. The `external_charge` attribute was removed in favor of `charge`. The `external_customer` attribute was removed in favor of `customer`. The `user_id` parameter was removed in favor of `account_id`.

- [Dispute submit endpoint](#submitting-a-dispute) and [dispute update endpoint](#updating-a-dispute): The `customer_name` parameter was removed, set the `customer_name` in the fields object instead. The `customer_email` parameter was removed, set the `customer_email` in the fields object instead. The `user_id` parameter was removed in favor of `account_id`.

## Version-gated behavior

| Behavior | Versions |
|----------|----------|
| 2016-only request parameters and `external_*` attribute aliases | Up to and including 2016-03-05 |
| Accept filters applied on update/submit, and `202` returned for `accepted` disputes | 2020-02-28 and later |
| `dispute.closed` webhook includes `status` (raw state) | 2025-05-15 to 2026-02-03 |
| `dispute.ce3_ineligible` webhook event | 2026-02-03 and later |
| `dispute.closed` webhook includes `state` (`won`/`lost`) instead of `status` | 2026-03-01 and later |
| `pre_dispute.refunded` webhook event | 2026-08-13 and later |

### Behavior that is not version-gated

While Chargehound is enhancing the evidence for a dispute, the dispute `state` is reported as `submitted` in every API version, for single-dispute and list requests. Lifecycle and response webhooks are not sent while the dispute is in this state.

## Documentation

Documentation is available for all releases:

* [2026-08-13 (Latest)](../2026-08-13/)
* [2026-03-01](../2026-03-01/)
* [2026-02-03](../2026-02-03/)
* [2025-05-15](../2025-05-15/)
* [2021-09-15](../2021-09-15/)
* [2020-02-28](../2020-02-28/)
* [2017-10-30](../2017-10-30/)
* [2016-03-05](../2016-03-05/)
