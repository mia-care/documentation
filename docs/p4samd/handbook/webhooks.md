---
id: webhooks
title: Outbound Webhooks
sidebar_label: Webhooks
---

# Outbound Webhooks

A webhook lets P4SaMD tell another system that something changed. When a requirement, a risk, a test case or another work item is created, updated or deleted, P4SaMD sends a short, signed HTTP request to an address you choose. The receiving system can then fetch what it needs, update its own records or start a job.

A notification carries **identifiers only**: which product, which kind of work item, which item and what happened to it. It never carries a title, a description, an acceptance criterion, a hazard, file content, a name or an e-mail address. A receiver that needs the content reads it from P4SaMD after the notification arrives.

Webhooks are managed by organization administrators in **Settings, Integrations**. This page has two parts: [setting a webhook up](#set-up-a-webhook), for the administrator, and [receiving and checking events](#receive-events), for the person who builds the receiver.

## Set up a webhook

Only an administrator of the organization can see or change webhooks.

1. Open **Settings** and choose the **Integrations** tab.
2. Choose **Create webhook**.
3. Enter a **Name** (unique in the organization, up to 100 characters) and, if you want, a **Description**.
4. Enter the **Receiver URL**. It must start with `https`, must not contain a user name or password, and must point to a public address. See [Network rules](#network-rules).
5. Choose the **Products** the webhook covers: all products, including products created later, or a selection.
6. Choose the **Event types**. Each work item has its own card. Selecting a card selects every event of that work item (created, updated, deleted); the buttons inside the card narrow it down. **All events** selects everything.
7. Choose **Create**.

P4SaMD then shows the **signing secret**. It is shown once and cannot be read again. Copy it, store it where the receiver can read it, tick **I have saved the secret** and choose **Done**. If you lose it, rotate it (see [Rotate the secret](#rotate-the-secret)).

The list of webhooks follows the same layout as the Members page. The cards at the top (Webhooks, Active, Degraded, Disabled) also filter the table, and you can search by name, description or receiver host. The receiver is shown as a host only, because the path of a URL can carry a token. The full address appears only when you edit the webhook.

### Status of a webhook

| Status | Meaning |
|---|---|
| Active | Events are being delivered. |
| Degraded | A delivery failed in the last 24 hours. Test events do not count. |
| Disabled | An administrator turned it off. Nothing is sent. |
| Disabled: gone | The receiver answered `410 Gone`, so P4SaMD stopped sending. |
| Disabled: failing | Every delivery failed for three days, so P4SaMD stopped sending. |

Open a webhook to see its page: the configuration, the delivery log, and the actions **Edit**, **Send test event**, **Rotate secret**, **Disable** or **Re-enable**, and **Delete**. A system disable shows a banner with the reason. Fix the receiver, send a test event, then re-enable the webhook.

### Send a test event

**Send test event** sends one signed request right away and shows what the receiver answered: the status code, the time it took and the start of the answer. It is a single attempt and is never retried. It is a good first check that the address, the secret and the signature check work. A test event is recorded in the delivery log like any other. A disabled webhook can be tested.

## Receive events

### The request

Every delivery is an HTTP `POST` to the receiver URL.

| Header | Value |
|---|---|
| `Content-Type` | `application/cloudevents+json` |
| `webhook-id` | The id of the event, for example `evt_8f3c2a1d4b6e4f0a9c7d5e2b1a3f6c80`. It is the same on every retry and every redelivery of that event. |
| `webhook-timestamp` | The time of this attempt, in seconds since the Unix epoch. It is new on every attempt. |
| `webhook-signature` | One or more signatures, separated by a space, each written `v1,<base64>`. See [Check the signature](#check-the-signature). |
| `User-Agent` | `P4SaMD-Webhooks/<version>` |

The signature scheme is [Standard Webhooks](https://www.standardwebhooks.com/), so the libraries published for it can verify P4SaMD requests.

The body is a [CloudEvents 1.0](https://cloudevents.io/) event in JSON structured mode:

```json
{
  "specversion": "1.0",
  "id": "evt_8f3c2a1d4b6e4f0a9c7d5e2b1a3f6c80",
  "source": "https://p4samd.example.com/tenants/1f0c6b0e-52c9-4f5a-9c0e-2d9a7b3e4a11",
  "type": "io.mia-care.p4samd.requirement.updated",
  "subject": "projects/7b2d9c14-3a60-4e8f-b1d5-0c4e6f8a2b97/requirements/c5a1e7f3-90d2-4b68-8e14-a6f2d3b7c0e9",
  "time": "2026-12-18T10:42:07Z",
  "datacontenttype": "application/json",
  "dataschema": "https://p4samd.example.com/schemas/webhooks/v1/change.json",
  "data": {
    "tenantId": "1f0c6b0e-52c9-4f5a-9c0e-2d9a7b3e4a11",
    "projectId": "7b2d9c14-3a60-4e8f-b1d5-0c4e6f8a2b97",
    "versionId": "e0a4b2c6-1d7f-4a93-85b0-9f3c5d1e7a24",
    "versionType": "workspace",
    "entityType": "requirement",
    "entityId": "c5a1e7f3-90d2-4b68-8e14-a6f2d3b7c0e9",
    "displayId": "REQ-0003",
    "operation": "updated",
    "actorId": "4a9e1d7c-6b30-4f82-a5c1-8e2d0b7f3a56",
    "link": null,
    "scope": null
  }
}
```

| Field | Meaning |
|---|---|
| `id` | The event id, `evt_` followed by 32 hexadecimal digits. Unique per event. |
| `source` | The deployment and the organization: `<address of P4SaMD>/tenants/<organization id>`. |
| `type` | `io.mia-care.p4samd.<entityType>.<operation>`. |
| `subject` | `projects/<product id>` for a product event, otherwise `projects/<product id>/<entityType>s/<entity id>`. |
| `time` | When the change happened, in UTC, to the second. |
| `dataschema` | The address of the JSON Schema of the `data` object, version 1. |
| `data` | What happened, described below. |

The `data` object always has the same eleven keys.

| Key | Meaning |
|---|---|
| `tenantId` | The organization. |
| `projectId` | The product. |
| `versionId`, `versionType` | The version the item belongs to, and whether it is a `workspace` or a `release`. Both are `null` for a product event and for a traceability link. |
| `entityType` | The kind of work item (see the catalog below). |
| `entityId` | The item. |
| `displayId` | The human identifier, for example `REQ-0003`, or `null` when the item has none. |
| `operation` | `created`, `updated`, `deleted`, `linked`, `unlinked` or `bulk_changed`. |
| `actorId` | The user who made the change, or the all-zero id for a change made by the system. Never a name or an e-mail address. |
| `link` | For `linked` and `unlinked`: `linkId`, `linkType`, `sourceType`, `sourceId`, `targetType` and `targetId`. Otherwise `null`. |
| `scope` | For `bulk_changed`: what changed in bulk. Otherwise `null`. |

The set of keys is closed: a new key is only added in a new schema version. A new value for an existing key, for example a new bulk `reason`, can still appear in version 1, so ignore a value you do not know rather than failing on it.

### Event catalog

There are 34 events. A webhook chooses among them with filters written `<entityType>.<operation>`, `<entityType>.*` or `*`.

| Work item (`entityType`) | Events |
|---|---|
| Product (`project`) | `created`, `updated`, `deleted`, `bulk_changed` |
| Version (`version`) | `created`, `updated` |
| Requirement (`requirement`) | `created`, `updated`, `deleted` |
| Risk (`risk`) | `created`, `updated`, `deleted` |
| Control measure (`control_measure`) | `created`, `updated`, `deleted` |
| Test (`test`) | `created`, `updated`, `deleted` |
| Software item (`software_item`) | `created`, `updated`, `deleted` |
| Change request (`change_request`) | `created`, `updated`, `deleted` |
| Vulnerability (`vulnerability_finding`) | `created`, `updated`, `deleted` |
| SBOM (`sbom`) | `created` |
| Document (`document`) | `created` |
| Design file (`design_file`) | `created`, `updated`, `deleted` |
| Traceability link (`traceability_link`) | `linked`, `unlinked` |

### Bulk changes

An action that changes many items at once does not send one event per item. It sends a single `project.bulk_changed` event whose `scope` says what changed:

```json
"scope": {
  "entityTypes": ["test"],
  "count": 842,
  "reason": "test_report_ingested"
}
```

| `reason` | When |
|---|---|
| `test_report_ingested` | A test report was ingested. |
| `sbom_scanned` | An SBOM scan changed more than 50 software items. |
| `vulnerability_check` | A vulnerability check created, reopened or resolved findings. |
| `import` | Requirements or risks were imported. |
| `batch` | More than 50 traceability links were created in one request, or a risk scale change moved more than 50 risks. |

Deletions are always sent one by one. A receiver that wants the details of a bulk change reads the product again.

### The test event

A test event has the type `io.mia-care.p4samd.webhook.ping`, the subject `webhooks/<webhook id>` and no `dataschema`. Its `data` holds only `tenantId` and `subscriptionId`. It is not a change event, so it cannot be used as a filter. Answer it like any other event.

## Check the signature

A receiver must check the signature before it trusts a request. Anyone who knows the address can send a request to it; only P4SaMD knows the secret.

The signature is an HMAC with SHA-256 over this exact text:

```text
<webhook-id>.<webhook-timestamp>.<raw body>
```

1. **Use the raw body.** Sign the bytes you received, before any JSON parser touches them. Parsing and writing the body again changes spaces and key order, and the signature no longer matches.
2. **Take the key from the secret.** The secret looks like `whsec_` followed by base64. Remove `whsec_`, then base64-decode the rest. The decoded bytes are the key. Do not use the text of the secret itself as the key.
3. **Compute and compare.** Base64-encode the HMAC and compare it with each `v1,...` signature in the `webhook-signature` header, in constant time. The header can hold more than one signature, separated by a space. Accept the request if any one matches. During a [secret rotation](#rotate-the-secret) it carries one signature per valid secret.
4. **Check the age.** Reject a request whose `webhook-timestamp` is more than a few minutes away from your own clock (five minutes is a common choice). This stops an old request from being replayed. Each attempt has a fresh timestamp, so a retry that comes hours later is still accepted.

### Node.js

```js
const crypto = require('node:crypto')

function verify (secret, headers, rawBody, toleranceSeconds = 300) {
  const id = headers['webhook-id']
  const timestamp = headers['webhook-timestamp']
  const signatures = headers['webhook-signature']
  if (!id || !timestamp || !signatures) throw new Error('missing signature headers')
  if (Math.abs(Date.now() / 1000 - Number(timestamp)) > toleranceSeconds) {
    throw new Error('timestamp outside the tolerance')
  }

  const key = Buffer.from(secret.slice('whsec_'.length), 'base64')
  const expected = crypto
    .createHmac('sha256', key)
    .update(`${id}.${timestamp}.`)
    .update(rawBody)
    .digest()

  for (const part of signatures.split(' ')) {
    const [version, value] = part.split(',')
    if (version !== 'v1') continue
    const given = Buffer.from(value, 'base64')
    if (given.length === expected.length && crypto.timingSafeEqual(given, expected)) return
  }
  throw new Error('no valid signature')
}
```

`rawBody` is a `Buffer` or a string holding the bytes of the request. With Express, read it with `express.raw({ type: '*/*' })` rather than `express.json()`.

### Python

```python
import base64
import hashlib
import hmac
import time


def verify(secret, headers, raw_body, tolerance_seconds=300):
    msg_id = headers["webhook-id"]
    timestamp = headers["webhook-timestamp"]
    signatures = headers["webhook-signature"]
    if abs(time.time() - int(timestamp)) > tolerance_seconds:
        raise ValueError("timestamp outside the tolerance")

    key = base64.b64decode(secret.removeprefix("whsec_"))
    signed = msg_id.encode() + b"." + timestamp.encode() + b"." + raw_body
    expected = hmac.new(key, signed, hashlib.sha256).digest()

    for part in signatures.split(" "):
        version, _, value = part.partition(",")
        if version == "v1" and hmac.compare_digest(base64.b64decode(value), expected):
            return
    raise ValueError("no valid signature")
```

`raw_body` is the `bytes` of the request body.

### A test vector

Use this vector from the Standard Webhooks specification to check your code. It is not a P4SaMD secret.

| Input | Value |
|---|---|
| Secret | `whsec_MfKQ9r8GKYqrTwjUPD8ILPZIo2LaLaSw` |
| `webhook-id` | `msg_p5jXN8AQM9LWM0D4loKWxJek` |
| `webhook-timestamp` | `1614265330` |
| Body | `{"test": 2432232314}` |
| Signature | `v1,g0hM9SsE+OTPJTGt/tmIKtSyZlE3uFJELVlNIOLJ1OE=` |

The timestamp of the vector is old, so run the check with a tolerance large enough to accept it, or skip the age check in that test.

## Answer the request

Answer quickly, with a `2xx` status, and do the real work afterwards. P4SaMD waits 5 seconds to connect and 10 seconds in total. A slow receiver is treated as a failed attempt.

| Your answer | What P4SaMD does |
|---|---|
| Any `2xx` | The delivery is **delivered**. |
| `410 Gone` | The delivery **fails** and the webhook is disabled as **gone**. Use it to say that the address must not be called again. |
| Any other `4xx` except `408` and `429`, or any `3xx` | The delivery **fails** and is not retried. P4SaMD never follows a redirect, so a redirect cannot succeed. |
| `408`, `429`, any `5xx`, a timeout or a connection error | The delivery is **retried**. |

When you answer `429` or `503` you can add a `Retry-After` header with a number of seconds. P4SaMD waits that long if it is longer than its own delay, up to 24 hours. A date in `Retry-After` is not read.

P4SaMD keeps the first kilobyte of your answer in the delivery log, and administrators can read it. Do not put anything confidential in it.

## Delivery guarantees

**At least once.** An event can arrive more than once, for example when your answer was lost on its way back, or when an administrator redelivers it. Every copy carries the same `id` and the same `webhook-id`. Keep the ids you have processed and ignore a repeat.

**No guaranteed order.** Up to four deliveries of one webhook can be in flight at the same time, and a retried event arrives after later ones. Use `time` to tell which change is newer, and read the current state of the item rather than applying the events one by one.

**Identifiers only.** The event tells you what to look at, not what it now says. Read the item from P4SaMD when you need its content.

**Retries.** A delivery that fails in a way that can be retried is tried again after a growing delay. Each delay varies by up to 20 percent.

| Attempt | When |
|---|---|
| 1 | As soon as the event is processed, normally within a few seconds |
| 2 | 30 seconds after the first |
| 3 | 2 minutes later |
| 4 | 10 minutes later |
| 5 | 30 minutes later |
| 6 | 1 hour later |
| 7 | 3 hours later |
| 8 | 6 hours later |
| 9 | 12 hours later |
| 10 | 24 hours later |

The ten attempts cover about 47 hours. If the tenth fails, the delivery is **dead** and is not tried again by itself. An administrator can redeliver it.

If a webhook has only dead deliveries for three days, P4SaMD disables it as **failing**. A delivered event or a successful test event ends that countdown.

## Delivery log and redelivery

The webhook page lists the deliveries of the last 30 days, newest first. Filter them by status and event type. A delivery is **pending** (waiting for an attempt or a retry), **delivered**, **failed** (refused, not retried) or **dead** (out of attempts).

Open a delivery to see the event that was sent and every attempt with its time, status code, duration and the start of your answer.

**Redeliver** sends the same event again, with the same `id`, as a new delivery. Use it after you fixed a receiver. It works for a delivery in any status, and not while the webhook is disabled. The new request has a fresh timestamp and a fresh signature.

## Rotate the secret

Choose **Rotate secret** on the webhook page and confirm. P4SaMD creates a new secret and shows it once.

For the next 24 hours both secrets are valid, and every request carries two signatures, one for each. This gives the receiver time to switch: deploy the new secret, and the check keeps working because it accepts any matching signature. After 24 hours the old secret stops signing. Only two secrets exist at a time, so rotating again drops the older one.

## Network rules

P4SaMD sends webhooks from its servers, so the receiver must be reachable from there.

- The address must use `https`. It cannot contain a user name or a password.
- The address must not be, or resolve to, a loopback, link-local, private, shared or otherwise non-public address, including the cloud metadata address. P4SaMD checks this when you save the webhook and again before every attempt, and it connects only to the addresses it checked.
- P4SaMD does not follow redirects and does not use a proxy.
- An organization can have up to 20 webhooks by default.

An on-premise installation can allow receivers on a private network, and plain `http`, through backend settings (`WEBHOOKS_ALLOWED_PRIVATE_CIDRS` and `WEBHOOKS_ALLOW_HTTP`). Ask the person who runs the installation.

## Troubleshooting

| Symptom | Check |
|---|---|
| Saving fails with "This URL cannot be used" | Read the reason shown. Typical causes are `http`, a name that does not resolve, or an address on a private network. |
| The signature never matches | Use the raw body, not a parsed one. Base64-decode the part of the secret after `whsec_` and use the bytes as the key. Compare against every `v1` signature in the header. Test your code with the vector above. |
| The test event works but events never arrive | Check the filters: the product selection and the event types. A webhook only receives the events of the work items and products it was set up for. |
| The delivery log shows `timeout` | Answer with `2xx` first and process the event afterwards. The limit is 10 seconds. |
| The log shows `blocked_destination` | The receiver now resolves to a non-public address. See [Network rules](#network-rules). |
| The webhook is **Disabled: gone** | The receiver answered `410`. Fix or replace it, send a test event, then re-enable the webhook. |
| The webhook is **Disabled: failing** | Every delivery failed for three days. Fix the receiver, send a test event, then re-enable the webhook. Dead deliveries from before the re-enable do not count against it. |
| The same event arrives twice | Expected. Ignore a repeat of an `id` you have already processed. |
