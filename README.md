# RoomScanner — Squad API Contract

**Document Version:** 1.0 (draft)  
**Prepared Date:** 20 November 2026  
**Last Updated:** 30 December 2026  
**Status:** Draft — becomes final when both PP and CP approve it. Until then v0.5 applies  
**GitHub Organization:** `ISYS3461-ROOMSCANNER-SQUAD-UNICORN`  
**Repository:** `api-contract`  
**Integration Level:** Medium  
**Backend Architecture:** Modular Monolith  
**Primary Communication:** Authorized REST APIs  
**Event Notification Communication:** Real-time Socket

---

## CP: Please Confirm These

PP chose these values so that both teams can keep building. If one doesn't work for you, comment on its number in the pull request.

| # | What we assumed | Section |
|---|---|---|
| 1 | Scope names: `search:read`, `booking:read`, `booking:write`, `event:recommend`, `booking:webhook`, `rating:read` | §3.3 |
| 2 | The planned hourly close uses code `4000` and reason `PLANNED_ROTATION` | §5.13 |
| 3 | Country of residence is a two-letter code, such as `US` | §5.4 |
| 4 | CP waits 30 s for an answer, then retries: BOOK-01 at the times in §5.4, EVENT-01 with the same `requestId` | §5.4, §5.12 |
| 5 | CP checks everything and asks for a PayPal login before it takes the money. If PP still refuses the payment and starts no payout, the hotel returns the money by hand | §5.4 |

Both teams also need to fill in the set-up table (§3.8).

---

## What Changed Since v0.5

| Change | What CP does | What PP does |
|---|---|---|
| The pass has a `scope` for each group of calls (§3.3) | Send and check the scopes in the table | Send and check the scopes in the table |
| The pass has `kid`, `iat` and `jti`, and lasts 5 minutes at most (§3.3) | Send them, and accept two of PP's public keys | Send them, and accept two of CP's public keys |
| 401 and 403 have separate meanings (§3.5) | Use `UNAUTHORIZED` and `FORBIDDEN` | Use `UNAUTHORIZED` and `FORBIDDEN` |
| The planned hourly close looks different from a refused pass (§5.13) | Reconnect at once, or slow down and alert | Close with code `4000`, or send an `ERROR` frame first |
| City names come from one list (§3.6) | Offer only these cities | Keep the list up to date |
| Country of residence is a two-letter code (§5.4) | Send the code, not the name | Accept the code |
| Phone format and length limits (§5.4) | Check them before the customer pays | Refuse wrong values with 400 |
| The customer needs a PayPal account (§5.4) | Ask the customer to log in to PayPal | Refuse payments without one |
| What to do after each BOOK-01 answer (§5.4) | Follow the table | Give the answers in the table |
| Past check-in dates refused; optional `quoteId` check (§5.3a) | Handle the 400 | Check the date |
| Unknown room, or a hotel without PayPal: 409 (§5.3a) | Show "not available" | Return the 409 |
| BOOK-05 `limit` is 1–50; BOOK-02 and BOOK-05 can return 503 | Try again later after a 503 | Enforce the limit |
| `reason` is at most 500 characters; keep it on retries (§5.6) | Save the request and resend it unchanged | Refuse longer text with 400 |
| Which change sends which notice (§5.7) | Answer 200 even for an unknown booking | Send notices as in the table |
| Payout results (§6.5) | Nothing | Ask PayPal on every run of the payout job |

---

## 1. Introduction

### 1.1 Purpose

This document defines the API Contract between the Customer Portal (CP) and Provider Portal (PP) subsystems of the RoomScanner accommodation booking platform.

The purpose of this contract is to establish a shared agreement on:

- APIs exposed by each subsystem.
- Request and response data structures.
- Data types and field definitions.
- Communication protocols.
- Authentication and authorization.
- Error handling.
- Data ownership.
- Integration responsibilities.

Both teams must follow the agreed interfaces to ensure successful integration.

### 1.2 Scope

This contract covers communication between:

1. Customer Portal (CP)
2. Provider Portal (PP)

It does not document every internal API within either subsystem.

For example, Customer Login, Provider Login, Account Registration and internal Profile Management are implemented independently by their respective teams unless a cross-subsystem interface is explicitly required.

### 1.3 Source Documents

This API Contract is based on:

- `CustomerPortalSRS_v1.0.pdf`
- `ProviderPortalSRS_v1.0.pdf`
- `CommonRequirements_v1.0.pdf`
- `Project Milestone 1.pdf`

Relevant common requirements:

- TW-S02 — Shared GitHub Organization
- TW-S06 — API Contract Documentation
- TW-M01 — JSON Request/Response Types
- BE-M01 — Modular Monolith Architecture
- INT-M01 — Consume Partner REST APIs
- INT-M02 — Provide Partner REST APIs
- INT-M03 — Authenticate and Authorize Partner Access

### 1.4 Selected Achievement Level

The squad has selected **Medium** with a **Modular Monolith backend architecture**.

Both teams support the applicable Medium-level functional and integration requirements, including the underlying Simplex behaviors that Medium does not replace.

The frontend architecture level is not specified in this contract and must be confirmed separately.

---

## 2. System Architecture

### 2.1 Architecture Overview

Customer Portal and Provider Portal are independent backend applications.

Each backend follows Modular Monolith architecture, where business functionality is organized into modules with clearly defined responsibilities and boundaries.

For example:

**Customer Portal modules (proposed):**

- Customer Authentication
- Customer Profile
- Room Search
- Booking and Payment
- Reviews and Ratings
- Premium Membership
- Regional Events

**Provider Portal modules (proposed):**

- Provider Authentication
- Provider Profile
- Room Management
- Room Search
- Reservation Management
- Reviews and Rating Statistics
- Discount Management
- PMS Subscription

These are suggested module boundaries. The final module breakdown belongs to each team's architecture design.

### 2.2 Inter-Subsystem Communication

Customer Portal and Provider Portal communicate through REST APIs over HTTPS.

All partner-integration REST APIs require authentication and authorization.

**Communication model:**

```text
Customer Portal Backend
          |
          | Authorized REST API
          |
Provider Portal Backend
```

The architecture also supports a feature-specific Socket interaction for regional event recommendations.

```text
Customer Portal
     |
     | Socket: Send event/city information (EVENT-01)
     v
Provider Portal
     |
     | Socket, same connection: Return top-two providers (EVENT-02)
     v
Customer Portal
     |
     | Real-time notification
     v
Customer Frontend
```

### 2.3 Responsibility Boundaries

| Resource | Owner | Responsibility |
|---|---|---|
| Customer Accounts | CP | Customer identity and membership |
| Provider Accounts | PP | Provider identity and profiles |
| Rooms and Availability | PP | Room inventory and search |
| Reservations | PP | Booking records and approval |
| Customer Payments | CP | Sandbox payment initiation and confirmation |
| Return Payouts | PP | Provider-to-customer payment on cancellation |
| Customer Reviews | CP | Review storage and management |
| Rating Statistics | CP | Calculate authoritative statistics |
| Premium Membership | CP | Customer Premium entitlement |
| Discount Packages | PP | Room discount policy configuration |
| Regional Events | CP | Event administration and favorites |
| Provider Recommendations | PP | Top-rated provider retrieval |
| Provider PMS Subscription | PP | Annual subscription and entitlement |
| Shared PMS | Cross-squad | Agreed authorized cross-platform operations |

Each subsystem remains responsible for the resources it owns.

---

## 3. API Design Conventions

The following conventions apply to both teams.

### 3.1 Base URLs

**Provider Portal Integration API:**

```text
https://{provider-backend-host}/partner/v1
```

**Customer Portal Integration API:**

```text
https://{customer-backend-host}/partner/v1
```

Both hostnames will be configured through environment variables.

### 3.2 Data Format

REST request and response bodies use JSON.

```http
Content-Type: application/json
Accept: application/json
```

Naming conventions:

- JSON fields: `camelCase`
- Identifiers: `string`
- Dates: `YYYY-MM-DD`
- Timestamps: ISO 8601 UTC
- Monetary values: `Money` object
- Boolean values: `true` or `false`

Example monetary value:

```json
{
  "amount": 120.00,
  "currency": "USD"
}
```

All amounts are in USD. PP owns quote calculation and rounding. See §3.7 for the Money and date rules.

**Fields in responses and messages:** every field listed in §5 is always present. It can be `null` only when its type says `or null`. Fields marked as optional in §3.5 and §3.7 are the only ones that may be missing. The receiver ignores fields it does not know, except in a BOOK-01 request, where every extra field must match the quote (§5.4).

**IDs** are plain text. The receiver must not rely on their format.

### 3.3 Authentication and Authorization

Medium integration requires authenticated and authorized communication between the actual CP and PP backends.

Each system proves its identity using a **signed, short-lived pass** (JWT) sent in the `Authorization` header:

```http
Authorization: Bearer <service-token>
```

- **Signing:** Each system signs its pass with its own RSA private key (`RS256`); the receiving system verifies it with the sender's matching public key. No shared secret is exchanged.
- **Header:** `alg` is `RS256`. `kid` (string) names the key that signed the pass, for example `cp-prod-1`.
- **Claims:** Every pass states:
  - `iss` (string): who sent it (`CP_SERVICE` or `PP_SERVICE`)
  - `aud` (string): who it is for (`PP_SERVICE` or `CP_SERVICE`)
  - `scope` (string): what the pass allows, from the table below. Several scopes are separated by a space
  - `iat` (integer): when it was signed
  - `exp` (integer): when it expires, normally 1 minute after `iat` and never more than 5 minutes
  - `jti` (string): a unique ID, only for finding a call in the logs. The receiver does not check for repeats
- **New pass per request:** The sender signs a new pass for every request, including retries.
- **Clock difference:** The receiver allows 30 seconds of difference between the two servers' clocks.
- **Live connection:** The real-time WebSocket/STOMP connection (`EVENT-01`, `EVENT-02`) uses the same signed pass (§5.13).

**Scopes:**

| Scope | Sent by | Calls |
|---|---|---|
| `search:read` | CP | SEARCH-01, SEARCH-02, SEARCH-03 |
| `booking:read` | CP | BOOK-02, BOOK-05 |
| `booking:write` | CP | BOOK-00, BOOK-01, BOOK-03 |
| `event:recommend` | CP | The live connection: EVENT-01 and EVENT-02 |
| `booking:webhook` | PP | BOOK-04 |
| `rating:read` | PP | RATING-01, RATING-02 |

**When a pass is refused:**

| Answer | When |
|---|---|
| `401 UNAUTHORIZED` | The pass is missing, unreadable or expired, lasts more than 5 minutes, has a wrong signature, an unknown `kid`, or a wrong `iss` or `aud` |
| `403 FORBIDDEN` | The pass is good, but does not have the scope for this call |

**Changing a key:**

1. Each environment (local/dev and production) has its own key pair. Never use one key in both.
2. Each side can hold two public keys from the other: the current one and the previous one. `kid` says which to use.
3. The owner sends the new public key and its `kid`. The other side adds it and confirms the fingerprint.
4. The owner starts signing with the new key. Both keys work for 15 to 30 minutes, then the old one is removed.

A customer ID in the request body is not sufficient proof of authentication or authorization.

### 3.4 Standard Success Responses

Successful REST requests return the specified JSON resource or result.

Typical HTTP statuses:

| Status | Meaning |
|---|---|
| 200 | Successful request |
| 201 | Resource created |
| 202 | Request accepted for asynchronous processing |
| 204 | Successful request without a response body |

### 3.5 Standard Error Responses

Standard error schema:

| Field | Type | Description |
|---|---|---|
| code | string | Machine-readable error code from the fixed list below |
| message | string | Human-readable description |
| correlationId | string | Created by the system that answers, and written to its log. Quote it when you report a problem. BOOK-01 may return the `requestId` here; EVENT-01 errors always do |
| details | array of ValidationError (optional) | Field-level validation errors. Sent only when `code` is `VALIDATION_FAILED`; BOOK endpoints may leave it out |

`ValidationError` item fields:

| Field | Type | Description |
|---|---|---|
| field | string | Name of the invalid field |
| message | string | Reason the field failed validation |

Example:

```json
{
  "code": "VALIDATION_FAILED",
  "message": "Request validation failed",
  "correlationId": "req-1001",
  "details": [
    {
      "field": "checkIn",
      "message": "must be today or later"
    }
  ]
}
```

Agreed error codes:

| Error Code | HTTP Status | Meaning |
|---|---|---|
| `VALIDATION_FAILED` | 400 | Something in the request is missing or invalid (see `details[]`) |
| `ROOM_NOT_AVAILABLE` | 409 | Not enough free rooms for those dates |
| `QUANTITY_EXCEEDS_GUESTS` | 422 | More rooms requested than adults + children |
| `QUOTE_EXPIRED` | 422 | The price quote is older than 15 minutes |
| `QUOTE_MISMATCH` | 422 | The quote does not exist, or the details sent do not match it |
| `PAYMENT_NOT_VERIFIED` | 422 | PP cannot confirm the payment with PayPal, or the payment was made for another quote |
| `PAYMENT_AMOUNT_MISMATCH` | 422 | Amount paid does not match the quote |
| `PAYMENT_ALREADY_USED` | 409 | That payment is already attached to a booking |
| `BOOKING_NOT_CANCELLABLE` | 422 | Too late to cancel, or already cancelled |
| `DUPLICATE_REQUEST_CONFLICT` | 409 | Same `requestId` sent with different details |
| `BOOKING_NOT_FOUND` | 404 | No such booking for this customer |
| `NOT_FOUND` | 404 | No such branch (SEARCH-02) or room (SEARCH-03) |
| `UNAUTHORIZED` | 401 | Missing or invalid pass or access token |
| `FORBIDDEN` | 403 | The pass is valid but does not allow this request |
| `PAYMENT_SERVICE_UNAVAILABLE` | 503 | PP could not check the payment with PayPal right now. Nothing was saved; send the same request again (BOOK-01) |
| `SERVICE_UNAVAILABLE` | 503 | The service cannot answer right now. Try again later |

Standard HTTP error statuses:

| HTTP Status | Meaning |
|---|---|
| 400 | Invalid request data |
| 401 | Missing or invalid authentication |
| 403 | Insufficient permissions |
| 404 | Resource not found |
| 409 | Booking or inventory conflict |
| 422 | Business-rule violation |
| 500 | Internal server error |
| 503 | Partner or external service unavailable |

### 3.6 Allowed Classification Values

> **CP proposal — PP agreed.** The two SRS files list different services, so both lists are merged so that neither team misses a requirement.

| Field | Allowed values | Source |
|---|---|---|
| Provider type (`providerTypes`, `accommodationType`) | `RESORT`, `HOTEL`, `MOTEL_HOSTEL`, `HOMESTAY` | PP §2.3, PP-SEARCH-S01 |
| Bed type (`roomBedTypes`, `bedType`) | `BUNK_BED`, `SINGLE_TWIN_BED`, `DOUBLE_BED` | CP-SEARCH-S01 |
| Services (`services`, `amenities`) | `FREE_WIFI`, `PRIVATE_BATHROOM`, `AIR_CONDITIONING`, `DISABLED_FACILITIES`, `KITCHEN`, `WASHING_MACHINE`, `PETS_ALLOWED` | CP-SEARCH-S02 + PP-ROOM-S06 |

Values are case-sensitive exact strings in requests and responses.

**Cities** (`city` in SEARCH-01 and EVENT-01) must be one of these names. Upper and lower case do not matter. CP and PP match cities by `country` and name, never by an ID. Each side keeps its own copy of this list, with exactly this spelling. Any other name gives an empty result, not an error.

| Country | Cities |
|---|---|
| `US` | Anaheim, Beverly Hills, Eugene, Irvine, Las Vegas, Long Beach, Los Angeles, Oakland, Pasadena, Portland, Reno, Sacramento, San Diego, San Francisco, San Jose, Santa Ana, Santa Monica, Seattle, Spokane, Tacoma |
| `CA` | Barrie, Brampton, Guelph, Hamilton, Kingston, Kitchener, London, Markham, Mississauga, Montreal, Niagara Falls, Oshawa, Ottawa, Peterborough, Quebec City, St. Catharines, Toronto, Vaughan, Waterloo, Windsor |

---

### 3.7 Shared Booking Types

The BOOK endpoints use the following types.

**Money** has `amount` (JSON number, USD dollars with two decimal places in examples) and `currency` (string, constant `USD`). PP calculates using integer cents, then serializes dollars. For quotes, `subtotal = nightlyPrice × nights × roomQuantity`; the percentage discount is rounded once to the nearest cent, half up, and `total = subtotal - discount`. CP pays the returned total without recalculating or rounding it. Percentage discounts and their monetary amounts are fixed when the quote is created; later policy or membership changes do not change that quote.

Check-in/check-out use `YYYY-MM-DD` in the property's local calendar; these date values have no UTC offset and must not be converted using the viewer's time zone. `propertyTimeZone` identifies that calendar and supports review eligibility. All timestamps, including `expiresAt`, `createdAt`, `updatedAt` and `occurredAt`, are ISO 8601 UTC.

**BookingDetail** is the complete booking representation shared by BOOK-01 (response), BOOK-02 (response), BOOK-05 (each list item) and BOOK-04 (`booking` payload). It combines saved booking details with the location information described below. Every field below is required; nullable fields are explicitly `null` when absent. CP must restrict contact and payout details to the authorized customer and partner processing; they are not public search data. Ordering uses `version`, not `updatedAt` (BOOK-04).

| Field | Type | Meaning |
|---|---|---|
| bookingId | string | Country-prefixed booking ID, e.g. US- followed by UUID. |
| quoteId | string | Quote consumed by this booking. |
| customerId | string | CP customer owning the booking. |
| providerId | string | Provider identity. |
| providerName | string | Provider name at booking time. |
| branchId | string | Property branch identity. |
| branchName | string | Branch name at booking time. |
| branchAddress | string | Branch address at booking time. |
| city | string | Property city looked up through Property using branchId, e.g. San Francisco. |
| countryCode | string (enum: `US`, `CA`) | Property country derived from the bookingId prefix (`US-` or `CA-`); both countries use USD. |
| propertyTimeZone | string | Property IANA time zone looked up through Property using branchId, e.g. America/Los_Angeles. |
| roomId | string | Room listing identity; maps to database room_id. |
| roomName | string | Room name at booking time. |
| checkIn | string (date) | Property-local arrival date. |
| checkOut | string (date) | Property-local departure date; excluded from occupied nights. |
| roomQuantity | integer | Reserved room count. |
| adults | integer | Adult guest count. |
| children | integer | Child guest count. |
| membershipTier | string (enum: `STANDARD`, `PREMIUM`) | Membership snapshot from the quote. |
| totalPaid | Money | Verified amount paid, copied from quote total. |
| discount | Money | Discount amount locked at quote creation. |
| discountPolicyId | string or null | Applied discount package, if any. |
| customerEmail | string | Guest contact email. |
| customerPhone | string | Guest contact phone: `+`, then the country code and number, e.g. `+12125550123`. |
| customerCountryOfResidence | string | Customer's country of residence: two-letter ISO 3166-1 code, e.g. `US`. |
| paymentReference | string | Verified PayPal capture reference. |
| payerOrderId | string | CP payment order reference. |
| bookingStatus | string (enum: `PENDING_RECEPTIONIST`, `CONFIRMED`, `CANCELLED`) | Reservation state; separate from payout state. |
| paymentStatus | string (constant: `CAPTURED`) | Derived from verified payment, not a separate booking database column. |
| cancelledBy | string (enum: `CUSTOMER`, `RECEPTIONIST`) or null | Null unless cancelled. |
| returnPayoutStatus | string (enum: `PENDING`, `SUCCEEDED`, `FAILED`) or null | Status of the latest payout attempt; null when no payout is required. |
| returnPayoutReference | string or null | Each payout attempt has its own reference; the booking shows the latest attempt. Preserve the original paymentReference. Null when no payout is required. |
| failureCause | string or null | Failure cause of the latest payout attempt, when available. |
| createdAt | string (timestamp) | UTC booking creation timestamp. |
| updatedAt | string (timestamp) | UTC timestamp of this booking snapshot. Not used for ordering. |
| version | integer | Starts at 1 and rises by one with each change to the booking or its payout status. CP keeps the highest and ignores older ones. |

Provider, branch and room names and the branch address stay as they were at booking time.

**BookingError** uses the standard `code`, `message`, `correlationId` strings (§3.5). An inventory failure (`409 ROOM_NOT_AVAILABLE`) or a wrong amount or currency (`422 PAYMENT_AMOUNT_MISMATCH`) after verified payment additionally returns two optional fields: `returnPayoutReference` (string) and `returnPayoutStatus` (string enum `PENDING`, `SUCCEEDED`, `FAILED`). A payout reference identifies one payout attempt, not proof that money has arrived. Failed payouts also include the optional `failureCause` (string). The same request retry must return the recorded outcome and must not initiate another payout.

A return payout always goes to the PayPal account that paid. PP reads that account from PayPal when it checks the payment (BOOK-01), so CP does not send a payout email.

### 3.8 Set-up Between the Teams

To fill in before v1.0 is approved:

| Item | CP | PP |
|---|---|---|
| Contact and approver | to fill in | to fill in |
| Test address, up to and including `/partner/v1` | to fill in | to fill in |
| Public key (RSA 2048, PEM, `BEGIN PUBLIC KEY`) and its `kid`, for dev and for production | to exchange | to exchange |
| Test data | 1 Standard and 1 Premium customer | 1 US room and 1 Canada room, at a hotel with PayPal set up |

- Exchange public keys and addresses in a private message. Read the key fingerprints to each other to check them.
- Private keys never leave the team's own server. Keep the same key after a restart, or the other side refuses your passes.
- Plain `http` is allowed only on your own computer.
- **Changing this contract:** open a pull request in `api-contract`. One person from each team approves it.

---

## 4. API Overview

These are all the calls and messages between CP and PP.

**Locked** means the path, field names, types, required or optional, allowed values and error codes in §3 and §5 no longer change. Any change needs a new contract version that both teams approve. The lock takes effect when both teams approve v1.0.

| ID | Method | Endpoint | Called by | Answered by | Fields |
|---|---|---|---|---|---|
| SEARCH-01 | POST | `/providers/search` | CP | PP | Locked in v1.0 |
| SEARCH-02 | GET | `/branches/{branchId}/rooms` | CP | PP | Locked in v1.0 |
| SEARCH-03 | GET | `/rooms/{roomId}` | CP | PP | Locked in v1.0 |
| BOOK-00 | POST | `/bookings/quote` | CP | PP | Locked in v1.0 |
| BOOK-01 | POST | `/bookings` | CP | PP | Locked in v1.0 |
| BOOK-02 | GET | `/bookings/{bookingId}` | CP | PP | Locked in v1.0 |
| BOOK-03 | POST | `/bookings/{bookingId}/cancellation-requests` | CP | PP | Locked in v1.0 |
| BOOK-04 | POST | `/booking-outcomes` | PP | CP | Locked in v1.0 |
| BOOK-05 | GET | `/customers/{customerId}/bookings` | CP | PP | Locked in v1.0 |
| RATING-01 | GET | `/providers/{providerId}/ratings` | PP | CP | Locked in v1.0 |
| RATING-02 | POST | `/rating-summaries/batch` | PP | CP | Locked in v1.0 |
| EVENT-01 | STOMP SEND | `/app/events.recommendation-requests` | CP | PP | Locked in v1.0 |
| EVENT-02 | STOMP reply | `/user/queue/event.recommendations` | PP (sends) | CP (receives) | Locked in v1.0 |

The REST paths above are relative to the corresponding backend's `/partner/v1` base URL. EVENT-01 and EVENT-02 are STOMP destinations on PP's live connection `wss://{provider-backend-host}/partner/v1/live` (§5.13).

An additional cross-squad PMS agreement is required for cross-ecosystem services.

**Review eligibility (D15)** has no endpoint of its own. CP works it out from the customer's bookings (BOOK-05, §5.5a).

---

## 5. API Specifications

### 5.1 SEARCH-01 — Search Accommodation Providers

**Called by:** CP  
**Answered by:** PP  
**Method:** POST  
**Endpoint:** `/partner/v1/providers/search`  
**Protocol:** HTTPS REST  
**Authentication:** CP_SERVICE, scope `search:read`  
**Fields:** Locked in v1.0

**Purpose:**

Allow customers to search accommodation providers by destination, keyword, room type, provider category and services.

A provider can have several branches (properties), so **each result is one branch** (D08). The result describes the branch as a whole and does not list individual rooms. After the customer picks a result, CP calls SEARCH-02 with its `branchId` to get the rooms.

Provider Portal performs authoritative multi-field Full-Text Search (FTS).

#### Request Fields

| Field | Type | Required | Description |
|---|---|---|---|
| city | string | Yes | Destination city |
| country | string | Yes | Destination country code: `US` or `CA` |
| keyword | string | No | Search keyword |
| providerTypes | string[] | No | Provider type codes (§3.6) |
| roomBedTypes | string[] | No | Bed type codes (§3.6) |
| services | string[] | No | Service codes (§3.6) |
| checkIn | string (date) | No | Check-in date. Send it together with `checkOut` |
| checkOut | string (date) | No | Check-out date, after `checkIn` |
| cursor | string or null | No | `nextCursor` from the previous page; `null` or left out for the first page |
| limit | integer | No | Results per page, 1–50. Default 20 |

#### Example Request

```json
{
  "city": "San Francisco",
  "country": "US",
  "keyword": "wifi",
  "providerTypes": ["HOTEL"],
  "roomBedTypes": ["DOUBLE_BED"],
  "services": ["FREE_WIFI"],
  "checkIn": "2027-02-10",
  "checkOut": "2027-02-12",
  "cursor": null,
  "limit": 20
}
```

#### Response Fields

| Field | Type | Description |
|---|---|---|
| providers | ProviderSummary[] | Matching results, one per branch |
| nextCursor | string or null | Send it back as `cursor` to get the next page; `null` on the last page |

**ProviderSummary:**

| Field | Type | Description |
|---|---|---|
| providerId | string | Provider that owns the branch |
| providerName | string | Provider name |
| branchId | string | The branch this result is about |
| branchName | string | Branch name |
| branchAddress | string | Branch street address |
| accommodationType | string | Provider type code (§3.6) |
| city | string | City of the branch |
| country | string | Country code of the branch: `US` or `CA` |
| logoUrl | string or null | Provider logo |
| startingPricePerNight | Money | Cheapest matching room at the branch, before any discount |
| amenities | string[] | Service codes offered by the branch's matching rooms |
| availableRoomQuantity | integer | Total across the branch's matching rooms: rooms free for the whole stay, or all rooms when no dates are sent |
| roomBedTypesOffered | string[] | Bed type codes offered by the branch's matching rooms |

`amenities`, `availableRoomQuantity` and `roomBedTypesOffered` are totals for the branch, not details of individual rooms. PP-SEARCH-S02 requires quantity, services and offered room types in the summary.

**Ratings and review comments are not included (D14).** The lecturer confirmed on 30 Nov that search results need no ratings or comments from PP. CP already owns every review, so it adds its own rating and comments to the results it displays, using `providerId`. EVENT-02 uses `EventProviderSummary` (§5.13), which adds the rating.

#### Example Response

```json
{
  "providers": [
    {
      "providerId": "00000000-0000-4000-8000-000000000012",
      "providerName": "Example Hotel",
      "branchId": "00000000-0000-4000-8000-000000000003",
      "branchName": "Downtown",
      "branchAddress": "100 Example Street",
      "accommodationType": "HOTEL",
      "city": "San Francisco",
      "country": "US",
      "logoUrl": "https://example.com/logo.png",
      "startingPricePerNight": {
        "amount": 120.00,
        "currency": "USD"
      },
      "amenities": ["FREE_WIFI"],
      "availableRoomQuantity": 3,
      "roomBedTypesOffered": ["DOUBLE_BED"]
    }
  ],
  "nextCursor": null
}
```

#### Example Error

`400 Bad Request`: the check-out date is before the check-in date.

```json
{
  "code": "VALIDATION_FAILED",
  "message": "Request validation failed",
  "correlationId": "req-2001",
  "details": [
    {
      "field": "checkOut",
      "message": "must be after checkIn"
    }
  ]
}
```

#### Business Rules

- Provider Portal owns search and availability data.
- Keyword search ignores upper and lower case.
- **FTS fields:** provider name, provider type, room name, bed type names and service names.
- **Filter combination (D10):** values inside one filter (e.g. two `services`) are combined with OR; different filters and the keyword are combined with AND. This matches the SRS example in PP-SEARCH-M01 ("Single Bed Free WiFi Homestay" returns Homestay providers offering Single Bed **and** Free WiFi).
- **Branches:** a provider with two matching branches in the city appears twice, once per `branchId`.
- **Availability (D11):** a room is taken by a pending or confirmed booking, or by a quote hold that has not expired. The check-out day is free. When dates are sent, only branches with at least one matching free room are returned.
- **Paging (D12):** 20 results per page by default, at most 50. CP sends `nextCursor` back unchanged with the same filters and dates. `nextCursor` is `null` on the last page. An invalid `cursor` or `limit` returns `400 VALIDATION_FAILED`.
- **No ratings:** results have no `overallRating` or `reviewCount`, so search never waits on CP. CP adds its own.
- Customer Portal displays provider classifications.
- Private provider account data must not be exposed.

**Related Requirements:** CP-SEARCH-S01/S02, CP-SEARCH-M01/M02/M03, PP-SEARCH-S01/S02, PP-SEARCH-M01/M02.

---

### 5.2 SEARCH-02 — Retrieve Branch Rooms

**Called by:** CP  
**Answered by:** PP  
**Method:** GET  
**Endpoint:** `/partner/v1/branches/{branchId}/rooms`  
**Authentication:** CP_SERVICE, scope `search:read`  
**Fields:** Locked in v1.0

**Purpose:** Retrieve the room listings of the branch the customer picked from the SEARCH-01 results (D08).

#### Request Fields

Path and query parameters:

| Field | Type | Required | Description |
|---|---|---|---|
| branchId | string | Yes | Path value: `branchId` from SEARCH-01 or EVENT-02 |
| checkIn | string (date) | No | Check-in date. Send it together with `checkOut` |
| checkOut | string (date) | No | Check-out date, after `checkIn` |
| cursor | string | No | `nextCursor` from the previous page; left out for the first page |
| limit | integer | No | Rooms per page, 1–50. Default 20 |

#### Example Request

```http
GET /partner/v1/branches/00000000-0000-4000-8000-000000000003/rooms?checkIn=2027-02-10&checkOut=2027-02-12&limit=20
Authorization: Bearer <CP-service-token>
Accept: application/json
```

The same path and query values as JSON (a GET request has no body):

```json
{
  "branchId": "00000000-0000-4000-8000-000000000003",
  "checkIn": "2027-02-10",
  "checkOut": "2027-02-12",
  "limit": 20
}
```

#### Response Fields

| Field | Type | Description |
|---|---|---|
| rooms | RoomSummary[] | Room listings of this branch |
| nextCursor | string or null | Send it back as `cursor` to get the next page; `null` on the last page |

**RoomSummary:**

| Field | Type | Description |
|---|---|---|
| roomId | string | Room listing |
| roomName | string | Room listing name |
| bedType | string | Bed type code (§3.6) |
| availableQuantity | integer | Rooms free for the whole stay, or all rooms of this listing when no dates are sent |
| pricePerNight | Money | Price per night, before any discount |
| imageUrls | string[] | Room images |
| amenities | string[] | Service codes (§3.6) |

#### Example Response

```json
{
  "rooms": [
    {
      "roomId": "00000000-0000-4000-8000-000000000001",
      "roomName": "Deluxe Double",
      "bedType": "DOUBLE_BED",
      "availableQuantity": 3,
      "pricePerNight": {
        "amount": 120.00,
        "currency": "USD"
      },
      "imageUrls": [
        "https://example.com/room.jpg"
      ],
      "amenities": [
        "FREE_WIFI",
        "AIR_CONDITIONING"
      ]
    }
  ],
  "nextCursor": null
}
```

#### Example Error

`400 Bad Request`: the page size is above the maximum.

```json
{
  "code": "VALIDATION_FAILED",
  "message": "Request validation failed",
  "correlationId": "req-2002",
  "details": [
    {
      "field": "limit",
      "message": "must be between 1 and 50"
    }
  ]
}
```

#### Business Rules

- Only rooms of the requested branch are returned, never rooms of the provider's other branches.
- When dates are sent, only rooms that are free for the whole stay are returned (D11, same rule as SEARCH-01).
- Quantity must reflect authoritative provider-side inventory.
- Images and room classifications must match provider records.
- Paging follows the same rules as SEARCH-01 (D12).
- An unknown `branchId` returns `404 NOT_FOUND`.

**Related Requirements:** CP-SEARCH-S03, PP-SEARCH-S03.

---

### 5.3 SEARCH-03 — Retrieve Room Details

**Called by:** CP  
**Answered by:** PP  
**Method:** GET  
**Endpoint:** `/partner/v1/rooms/{roomId}`  
**Authentication:** CP_SERVICE, scope `search:read`  
**Fields:** Locked in v1.0

**Purpose:** Retrieve detailed information about a selected room.

#### Request Fields

Path and query parameters:

| Field | Type | Required | Description |
|---|---|---|---|
| roomId | string | Yes | Path value: `roomId` from SEARCH-02 |
| checkIn | string (date) | No | Check-in date. Send it together with `checkOut` |
| checkOut | string (date) | No | Check-out date, after `checkIn` |

#### Example Request

```http
GET /partner/v1/rooms/00000000-0000-4000-8000-000000000001?checkIn=2027-02-10&checkOut=2027-02-12
Authorization: Bearer <CP-service-token>
Accept: application/json
```

The same path and query values as JSON (a GET request has no body):

```json
{
  "roomId": "00000000-0000-4000-8000-000000000001",
  "checkIn": "2027-02-10",
  "checkOut": "2027-02-12"
}
```

#### Response Fields

| Field | Type | Description |
|---|---|---|
| roomId | string | Room listing |
| providerId | string | Provider that owns the room |
| roomName | string | Room listing name |
| bedType | string | Bed type code (§3.6) |
| availableQuantity | integer | Rooms free for the whole stay, or all rooms of this listing when no dates are sent |
| pricePerNight | Money | Price per night, before any discount |
| imageUrls | string[] | Room images; `[]` when there are none |
| amenities | string[] | Service codes (§3.6) |
| discountPolicyId | string or null | Premium discount on this room; `null` when there is none. For information only: BOOK-00 gives the price |
| description | string or null | Room description; `null` when the provider wrote none |
| branchAddress | string | Branch street address |
| city | string | City of the branch |

#### Example Response

```json
{
  "roomId": "00000000-0000-4000-8000-000000000001",
  "providerId": "00000000-0000-4000-8000-000000000012",
  "city": "San Francisco",
  "branchAddress": "100 Example Street",
  "description": "Get your trip off to a great start with a stay here, which has free Wi-Fi in all rooms",
  "roomName": "Deluxe Double",
  "bedType": "DOUBLE_BED",
  "availableQuantity": 3,
  "pricePerNight": {
    "amount": 120.00,
    "currency": "USD"
  },
  "imageUrls": [
    "https://example.com/room.jpg"
  ],
  "amenities": [
    "FREE_WIFI"
  ],
  "discountPolicyId": "00000000-0000-4000-8000-000000000007"
}
```

#### Example Error

`404 Not Found`: there is no such room.

```json
{
  "code": "NOT_FOUND",
  "message": "Room not found",
  "correlationId": "req-2007"
}
```

#### Business Rules

- An unknown or no longer offered `roomId` returns `404 NOT_FOUND`.
- Wrong dates return `400 VALIDATION_FAILED`, as in SEARCH-01.
- When dates are sent, `availableQuantity` counts the rooms free for the whole stay (D11, same rule as SEARCH-01). It is `0` when the room is full; the room is still returned.

**Related Requirements:** CP-SEARCH-S03, PP-SEARCH-S03.

---

### 5.3a BOOK-00 — Price Quote and Room Hold

**Called by:** CP<br>
**Answered by:** PP<br>
**Method:** POST<br>
**Endpoint:** `/partner/v1/bookings/quote`<br>
**Authentication:** CP_SERVICE, scope `booking:write`<br>
**Fields:** Locked in v1.0

**Purpose:** PP calculates and locks the price and percentage discount, and holds the requested rooms for 15 minutes before payment. CP pays the returned total; it does not calculate prices using DISCOUNT-01.

#### Request Fields

| Field | Type | Required | Description |
|---|---|---|---|
| customerId | string | Yes | CP customer asking for the price, at most 255 characters |
| membershipTier | string (enum: `STANDARD`, `PREMIUM`) | Yes | Customer's membership now |
| roomId | string | Yes | `roomId` from SEARCH-02 |
| checkIn | string (date) | Yes | Check-in date, not in the past at the property |
| checkOut | string (date) | Yes | Check-out date, after `checkIn` |
| roomQuantity | integer | Yes | Rooms to book, at least 1 |
| adults | integer | Yes | At least 1 |
| children | integer | Yes | 0 or more |
| quoteId | string or null | No | Only to check an earlier quote again before paying (see the rules below). Left out or `null` for a new quote |

CP supplies membership in the authenticated request. PP trusts the authorized CP service as the membership owner and does not call MEMBER-01. A customer-supplied ID or tier without service authorization is insufficient.

#### Example Request

```json
{
  "customerId": "00000000-0000-4000-8000-000000000088",
  "membershipTier": "PREMIUM",
  "roomId": "00000000-0000-4000-8000-000000000001",
  "checkIn": "2027-02-10",
  "checkOut": "2027-02-12",
  "roomQuantity": 1,
  "adults": 2,
  "children": 0
}
```

#### Response Fields

| Field | Type | Description |
|---|---|---|
| quoteId | string | Quote ID, starting with `US-` or `CA-` |
| expiresAt | string (timestamp) | When the hold ends, 15 minutes after the quote was made |
| nights | integer | Number of nights |
| subtotal | Money | Price before the discount |
| discount | Money | Discount amount; `0.00` when there is none |
| total | Money | Amount CP must charge |
| discountPolicyId | string or null | Applied discount package, if any |
| payeeMerchantId | string | PayPal merchant ID of the hotel to pay |

#### Example Response — 201 Created

```json
{
  "quoteId": "US-00000000-0000-4000-8000-000000000301",
  "expiresAt": "2027-01-20T15:00:00Z",
  "nights": 2,
  "subtotal": {
    "amount": 240.00,
    "currency": "USD"
  },
  "discount": {
    "amount": 24.00,
    "currency": "USD"
  },
  "total": {
    "amount": 216.00,
    "currency": "USD"
  },
  "discountPolicyId": "00000000-0000-4000-8000-000000000007",
  "payeeMerchantId": "PAYPAL-MERCHANT-12"
}
```

#### Business Rules

- Validate `checkOut > checkIn`, positive `roomQuantity` and `adults`, non-negative `children`, and `roomQuantity <= adults + children`. A `checkIn` before today in the property's local calendar returns `400 VALIDATION_FAILED`, like any other wrong value. Quantity exceeding guests returns `422 QUANTITY_EXCEEDS_GUESTS`.
- Quote IDs use a `US-` or `CA-` UUID prefix.
- PP checks overlapping pending/confirmed bookings and live holds over `[checkIn, checkOut)` and saves the quote/hold as one operation, so concurrent requests cannot reserve the same remaining rooms. Held rooms are excluded from availability until expiry or consumption. A new quote replaces that customer's earlier unused hold for the same room.
- An unknown room, a room with too few left for the dates, or a hotel that cannot take PayPal payments yet returns `409 ROOM_NOT_AVAILABLE`.
- **Checking a quote again:** CP may send the same request with the earlier `quoteId` just before payment. PP returns `201` with the same quote and the same `expiresAt`; the hold is not made longer. If the quote has expired it returns `422 QUOTE_EXPIRED`. If any detail differs, or the quote was already used, it returns `422 QUOTE_MISMATCH`.
- Lock the quote's percentage discount and Money values using §3.7. CP charges exactly `total` to `payeeMerchantId` through PayPal, creating the PayPal order with `custom_id` set to `quoteId`, then calls BOOK-01 with `quoteId` and the verified capture reference.
- An expired hold stops reserving inventory; CP must not capture a payment after `expiresAt`; it asks for a new quote instead. A consumed quote cannot create a second booking. BOOK-01 defines recovery for payment already captured when the hold expires.
- Pending bookings do not automatically expire; only quote holds have the 15-minute expiry.

#### Example Error — 409 Conflict

```json
{
  "code": "ROOM_NOT_AVAILABLE",
  "message": "Not enough rooms are available for the selected dates.",
  "correlationId": "req-1001"
}
```

No payout is initiated by this pre-payment quote failure. For verified payment followed by unavailable inventory, BOOK-01 returns a payout reference.

**Related Requirements:** PP-BOOK-S01/S02, PP-DISCOUNT-S01/S02, CP-MONEY-M01, PP-MONEY-M01; D03/D04/D11/D25.

---

### 5.4 BOOK-01 — Create Booking

**Called by:** CP<br>
**Answered by:** PP<br>
**Method:** POST<br>
**Endpoint:** `/partner/v1/bookings`<br>
**Authentication:** CP_SERVICE, scope `booking:write`<br>
**Fields:** Locked in v1.0

**Purpose:** Create the authoritative reservation after successful PayPal sandbox payment, consuming the quote and reserving inventory for receptionist approval.

#### Request Fields

| Field | Type | Required | Meaning |
|---|---|---|---|
| requestId | string | Yes | Stable identifier reused on retries of this request. At most 255 characters. |
| quoteId | string | Yes | Quote from BOOK-00; supplies customer, membership, room, dates, guests and price. |
| paymentReference | string | Yes | Successful PayPal capture ID. At most 255 characters. |
| payerOrderId | string | Yes | PayPal order ID of that payment. At most 255 characters. |
| customerEmail | string | Yes | Contact email for the receptionist. A valid address, at most 254 characters. |
| customerPhone | string | Yes | `+`, then 2–15 digits with no spaces, the first not 0: `^\+[1-9][0-9]{1,14}$`. |
| customerCountryOfResidence | string | Yes | Two-letter ISO 3166-1 country code, e.g. `US`. |

Room, provider, dates, quantities, membership and discount fields are read from the quote rather than resubmitted. If supplied redundantly, they must match the quote; a mismatch returns `422 QUOTE_MISMATCH`. CP must only submit a quote belonging to the authenticated customer. Birthday and passport data are not sent.

#### Example Request

```json
{
  "requestId": "req-1001",
  "quoteId": "US-00000000-0000-4000-8000-000000000301",
  "paymentReference": "sandbox-capture-555",
  "payerOrderId": "order-444",
  "customerEmail": "guest@example.com",
  "customerPhone": "+12125550123",
  "customerCountryOfResidence": "US"
}
```

#### Response Fields

The response is `BookingDetail` (§3.7). A first successful creation returns `201`; an identical retry returns `200` with the original booking identity and no new reservation or charge.

#### Example Response — 201 Created

```json
{
  "bookingId": "US-00000000-0000-4000-8000-000000000900",
  "quoteId": "US-00000000-0000-4000-8000-000000000301",
  "customerId": "00000000-0000-4000-8000-000000000088",
  "providerId": "00000000-0000-4000-8000-000000000012",
  "providerName": "Example Hotel",
  "branchId": "00000000-0000-4000-8000-000000000003",
  "branchName": "Downtown",
  "branchAddress": "100 Example Street",
  "city": "San Francisco",
  "countryCode": "US",
  "propertyTimeZone": "America/Los_Angeles",
  "roomId": "00000000-0000-4000-8000-000000000001",
  "roomName": "Deluxe Double",
  "checkIn": "2027-02-10",
  "checkOut": "2027-02-12",
  "roomQuantity": 1,
  "adults": 2,
  "children": 0,
  "membershipTier": "PREMIUM",
  "totalPaid": {
    "amount": 216.00,
    "currency": "USD"
  },
  "discount": {
    "amount": 24.00,
    "currency": "USD"
  },
  "discountPolicyId": "00000000-0000-4000-8000-000000000007",
  "customerEmail": "guest@example.com",
  "customerPhone": "+12125550123",
  "customerCountryOfResidence": "US",
  "paymentReference": "sandbox-capture-555",
  "payerOrderId": "order-444",
  "bookingStatus": "PENDING_RECEPTIONIST",
  "paymentStatus": "CAPTURED",
  "cancelledBy": null,
  "returnPayoutStatus": null,
  "returnPayoutReference": null,
  "failureCause": null,
  "createdAt": "2027-01-20T14:45:00Z",
  "updatedAt": "2027-01-20T14:45:00Z",
  "version": 1
}
```

#### Business Rules

1. CP captures payment before calling BOOK-01. PP verifies the capture, payee, amount and currency through Payment; amount and currency must match the stored quote. Do not trust an unverified payment reference.
2. CP creates the PayPal order with `custom_id` set to the BOOK-00 `quoteId`. If the payment's `custom_id` is not the `quoteId` in this request, PP returns `422 PAYMENT_NOT_VERIFIED` and starts no payout. The payment still belongs to its own quote, so CP corrects the `quoteId` and sends BOOK-01 again. The customer must pay with a PayPal account, because the money can only be returned to one. A payment with no PayPal payer ID returns the same error, so CP's checkout must ask the customer to log in to PayPal.
3. Any return payout goes to the PayPal account that paid. PP reads it from PayPal when it checks the payment.
4. PP uses the quote once and creates the booking in the same operation, replacing its hold rather than counting both. Concurrent requests cannot book the same remaining rooms.
5. The new reservation is `PENDING_RECEPTIONIST` on the API (`PENDING` in the database). Only receptionist approval changes it to `CONFIRMED`, without another charge. Pending reservations never automatically expire; a quote hold does expire after 15 minutes.
6. Reuse `requestId` when retrying. If a call times out, CP sends it again with the same `requestId` and the same body until it gets an answer. PP checks for a previous result before checking whether the quote has expired or has already been used. The same ID and same request content returns the stored outcome (the booking, or the error with its payout), never a second booking or a second payout; the same ID with different content returns `409 DUPLICATE_REQUEST_CONFLICT`. Each request ID, payment reference and quote ID can create at most one booking. A payment already used by another request returns `409 PAYMENT_ALREADY_USED`.
7. If payment was captured but the hold expired, PP rechecks availability while preventing concurrent requests from taking the same remaining rooms. Expiry alone does not mean the room is gone. If inventory is still available, PP creates the booking at the locked quote price. If inventory is unavailable, PP initiates a separate full return payout and returns `409 ROOM_NOT_AVAILABLE` with the payout tracking reference and actual status. This is not a successful booking and must not be represented as one.
8. When retrying a failed booking after payment, PP uses the quote and original payment reference to find the existing payout and return the recorded outcome without sending money again. A pending payout is not a completed return of money. Authentication, payment-verification and validation failures are reported by their own error codes, not ROOM_NOT_AVAILABLE.
9. If PP cannot reach PayPal to check the payment, it returns `503 PAYMENT_SERVICE_UNAVAILABLE` and saves nothing. CP sends the same request again, with the same `requestId`, and must not charge the customer again.
10. PP saves booking changes together with their BOOK-04 notices, sends the notices promptly and retries delivery if CP is unavailable.

#### Example Error — 409 Conflict after verified payment

```json
{
  "code": "ROOM_NOT_AVAILABLE",
  "message": "Payment was verified, but the room is no longer available. A return payout has been initiated.",
  "correlationId": "req-1001",
  "returnPayoutReference": "US-return-777",
  "returnPayoutStatus": "PENDING"
}
```

#### What CP Does After Each Answer

CP waits 30 s for an answer. It saves the exact body it sent and uses that saved body for every retry.

| Answer | Booking made? | What CP does |
|---|---|---|
| 201 or 200 | Yes | Stop. |
| No answer, or 500, 502, 503, 504 | Not known | Send the same saved body again after 10 s, 30 s, 1 min, 2 min, 5 min, then every 10 min. Never charge again. |
| 409 `ROOM_NOT_AVAILABLE`, 422 `PAYMENT_AMOUNT_MISMATCH` | No | PP returns the money. Show the payout status and wait for BOOK-04. |
| 400 `VALIDATION_FAILED`, 422 `QUOTE_MISMATCH`, 422 `PAYMENT_NOT_VERIFIED` | No | PP saved nothing and returns no money. If the request was wrong, correct it and send it with the same `requestId`. |
| 409 `DUPLICATE_REQUEST_CONFLICT` | Not known | The body changed since the first try. Send the saved body. |
| 409 `PAYMENT_ALREADY_USED` | Not by this request | Stop. An earlier request used this payment. Look for its booking with BOOK-05. |
| 401 or 403 | No | The pass or key is wrong. Fix it, then send the same body. |

All errors use BookingError (§3.7).

#### Example Error — 422 Quote Mismatch

```json
{
  "code": "QUOTE_MISMATCH",
  "message": "The roomQuantity supplied with the booking does not match the saved quote.",
  "correlationId": "req-1002"
}
```

**Related Requirements:** CP-BOOK-S01/S02, CP-MONEY-M01, PP-BOOK-S01/S02, PP-MONEY-M01; D03/D04/D18/D19.

---

### 5.5 BOOK-02 — Retrieve Booking Status

**Called by:** CP<br>
**Answered by:** PP<br>
**Method:** GET<br>
**Endpoint:** `/partner/v1/bookings/{bookingId}`<br>
**Authentication:** CP_SERVICE, scope `booking:read`<br>
**Fields:** Locked in v1.0

**Purpose:** Retrieve the authoritative booking and actual payout outcome for the authorized customer.

#### Request Fields

| Field | Type | Location | Required |
|---|---|---|---|
| bookingId | string | Path | Yes |
| customerId | string | Query | Yes |

CP verifies the signed-in customer before invoking the partner API; PP verifies service authorization and booking ownership. A bare customerId is not authentication. GET has no JSON request body.

#### Example Request

```http
GET /partner/v1/bookings/US-00000000-0000-4000-8000-000000000900?customerId=00000000-0000-4000-8000-000000000088
Authorization: Bearer <CP-service-token>
Accept: application/json
```

#### Response Fields

The response is `BookingDetail` (§3.7). Reservation and payout states are independent. If PP cannot look up the branch's city and time zone, it returns `503 SERVICE_UNAVAILABLE`. Try again later.

#### Example Response — 200 OK

```json
{
  "bookingId": "US-00000000-0000-4000-8000-000000000900",
  "quoteId": "US-00000000-0000-4000-8000-000000000301",
  "customerId": "00000000-0000-4000-8000-000000000088",
  "providerId": "00000000-0000-4000-8000-000000000012",
  "providerName": "Example Hotel",
  "branchId": "00000000-0000-4000-8000-000000000003",
  "branchName": "Downtown",
  "branchAddress": "100 Example Street",
  "city": "San Francisco",
  "countryCode": "US",
  "propertyTimeZone": "America/Los_Angeles",
  "roomId": "00000000-0000-4000-8000-000000000001",
  "roomName": "Deluxe Double",
  "checkIn": "2027-02-10",
  "checkOut": "2027-02-12",
  "roomQuantity": 1,
  "adults": 2,
  "children": 0,
  "membershipTier": "PREMIUM",
  "totalPaid": {
    "amount": 216.00,
    "currency": "USD"
  },
  "discount": {
    "amount": 24.00,
    "currency": "USD"
  },
  "discountPolicyId": "00000000-0000-4000-8000-000000000007",
  "customerEmail": "guest@example.com",
  "customerPhone": "+12125550123",
  "customerCountryOfResidence": "US",
  "paymentReference": "sandbox-capture-555",
  "payerOrderId": "order-444",
  "bookingStatus": "CONFIRMED",
  "paymentStatus": "CAPTURED",
  "cancelledBy": null,
  "returnPayoutStatus": null,
  "returnPayoutReference": null,
  "failureCause": null,
  "createdAt": "2027-01-20T14:45:00Z",
  "updatedAt": "2027-01-20T14:50:00Z",
  "version": 2
}
```

#### Example Error — 404 Not Found

```json
{
  "code": "BOOKING_NOT_FOUND",
  "message": "No booking was found in the authorized customer scope.",
  "correlationId": "req-1001"
}
```

**Related Requirements:** CP-BOOK-S02, PP-BOOK-S01; D18.

---

### 5.5a BOOK-05 — List Bookings of a Customer

**Called by:** CP<br>
**Answered by:** PP<br>
**Method:** GET<br>
**Endpoint:** `/partner/v1/customers/{customerId}/bookings`<br>
**Authentication:** CP_SERVICE, scope `booking:read`<br>
**Fields:** Locked in v1.0

**Purpose:** Supply PP-owned booking data for CP to display Pending & Active, Not Reviewed and Past groups (CP-BOOK-S02).

#### Request Fields

| Field | Type | Location | Required |
|---|---|---|---|
| customerId | string | Path | Yes |
| providerId | string | Query | No; restrict to one provider |
| cursor | string | Query | No; omit for first page |
| limit | integer | Query | No; bookings per page, 1–50. Default 20 |

GET has no JSON request body. Pass nextCursor unchanged to fetch the next page with the same filters.

#### Example Request

```http
GET /partner/v1/customers/00000000-0000-4000-8000-000000000088/bookings?providerId=00000000-0000-4000-8000-000000000012&limit=20
Authorization: Bearer <CP-service-token>
Accept: application/json
```

#### Response Fields

| Field | Type |
|---|---|
| bookings | BookingDetail[] |
| nextCursor | string or null |

#### Example Response — 200 OK

```json
{
  "bookings": [
    {
      "bookingId": "US-00000000-0000-4000-8000-000000000900",
      "quoteId": "US-00000000-0000-4000-8000-000000000301",
      "customerId": "00000000-0000-4000-8000-000000000088",
      "providerId": "00000000-0000-4000-8000-000000000012",
      "providerName": "Example Hotel",
      "branchId": "00000000-0000-4000-8000-000000000003",
      "branchName": "Downtown",
      "branchAddress": "100 Example Street",
      "city": "San Francisco",
      "countryCode": "US",
      "propertyTimeZone": "America/Los_Angeles",
      "roomId": "00000000-0000-4000-8000-000000000001",
      "roomName": "Deluxe Double",
      "checkIn": "2027-02-10",
      "checkOut": "2027-02-12",
      "roomQuantity": 1,
      "adults": 2,
      "children": 0,
      "membershipTier": "PREMIUM",
      "totalPaid": {
        "amount": 216.00,
        "currency": "USD"
      },
      "discount": {
        "amount": 24.00,
        "currency": "USD"
      },
      "discountPolicyId": "00000000-0000-4000-8000-000000000007",
      "customerEmail": "guest@example.com",
      "customerPhone": "+12125550123",
      "customerCountryOfResidence": "US",
      "paymentReference": "sandbox-capture-555",
      "payerOrderId": "order-444",
      "bookingStatus": "PENDING_RECEPTIONIST",
      "paymentStatus": "CAPTURED",
      "cancelledBy": null,
      "returnPayoutStatus": null,
      "returnPayoutReference": null,
      "failureCause": null,
      "createdAt": "2027-01-20T14:45:00Z",
      "updatedAt": "2027-01-20T14:45:00Z",
      "version": 1
    }
  ],
  "nextCursor": null
}
```

#### Business Rules

- PP is the authoritative booking source. CP may cache BOOK-05 results in its own Redis to improve page loading. This cache is disposable and is not a second authoritative booking database.
- PP sends BOOK-04 promptly after booking/payout changes. CP uses the notice to refresh or invalidate affected cached records/lists, de-duplicates eventId and avoids replacing newer data with a lower `version`. On a cache miss or when reconciling after missed notices, CP reloads from BOOK-05 or BOOK-02. No booking-cache TTL is prescribed here; the 10-minute rating cache is a different feature.
- Lists span both US and Canada shards when needed, merge in deterministic newest-created-first order with bookingId as tie-break, and use an opaque cursor. nextCursor is null on the final page. Empty results return an empty array.
- Workflow archiving only hides a booking from PP's receptionist work list. It does not cancel it, release rooms or remove it from CP's customer list.
- CP derives review eligibility from the customer's CONFIRMED bookings: the property's local date must be on or after checkIn. Reviews apply to the provider, not a physical room. CP continues to enforce its own review creation/edit/archive rules. **Decided for v1.0 (D15):** there is no separate review-eligibility endpoint, because this list has everything CP needs.
- If PP cannot look up a branch's city and time zone, it returns `503 SERVICE_UNAVAILABLE`. Try again later.
- PP verifies CP service access and the requested customer scope. Customer contact/payout details must not be exposed to another customer.

#### Example Error — 400 Bad Request

```json
{
  "code": "VALIDATION_FAILED",
  "message": "limit must be between 1 and 50.",
  "correlationId": "req-1001"
}
```

**Related Requirements:** CP-BOOK-S02, CP-RATING-S01, PP-BOOK-S01; D15/D17/D18.

---

### 5.6 BOOK-03 — Customer Cancellation Request

**Called by:** CP<br>
**Answered by:** PP<br>
**Method:** POST<br>
**Endpoint:** `/partner/v1/bookings/{bookingId}/cancellation-requests`<br>
**Authentication:** CP_SERVICE, scope `booking:write`<br>
**Fields:** Locked in v1.0

**Purpose:** Let an authorized customer cancel a booking through Customer Portal. PP cancels the reservation, releases the rooms and starts a separate payout that returns the full amount to the customer.

#### Request Fields

| Field | Type | Location | Required | Description |
|---|---|---|---|---|
| bookingId | string | Path | Yes | Booking to cancel |
| customerId | string | Body | Yes | Customer who owns the booking |
| requestId | string | Body | Yes | CP's unique ID for this cancellation request, at most 255 characters |
| reason | string or null | Body | No | Free text from the customer, at most 500 characters |

CP verifies the signed-in customer before calling PP; PP checks service authorization and that `customerId` owns the booking.

#### Example Request

```http
POST /partner/v1/bookings/US-00000000-0000-4000-8000-000000000900/cancellation-requests
Authorization: Bearer <CP-service-token>
Content-Type: application/json
```

```json
{
  "customerId": "00000000-0000-4000-8000-000000000088",
  "requestId": "cancel-100",
  "reason": "Change of plans"
}
```

#### Response Fields

The response is `BookingDetail` (§3.7), showing the booking after cancellation.

#### Example Response — 200 OK

Only the fields that change are shown; every other `BookingDetail` field is returned unchanged, as in BOOK-02.

```json
{
  "bookingId": "US-00000000-0000-4000-8000-000000000900",
  "bookingStatus": "CANCELLED",
  "paymentStatus": "CAPTURED",
  "cancelledBy": "CUSTOMER",
  "totalPaid": {
    "amount": 216.00,
    "currency": "USD"
  },
  "paymentReference": "sandbox-capture-555",
  "returnPayoutStatus": "PENDING",
  "returnPayoutReference": "US-return-777",
  "failureCause": null,
  "updatedAt": "2027-01-25T09:30:00Z",
  "version": 3
}
```

#### Business Rules

1. **Who may cancel, and when.** A customer may cancel a `PENDING_RECEPTIONIST` or `CONFIRMED` booking only **before the check-in date**, i.e. until the day before check-in, in the property's local calendar (`propertyTimeZone`). A receptionist may cancel any time before check-in through the PP website; that path does not use this endpoint.
2. **A receptionist declining a pending booking is a cancellation.** It is recorded as `CANCELLED` with `cancelledBy: RECEPTIONIST` and is repaid the same way.
3. **Full amount back.** The customer always gets back the full `totalPaid`. There are no partial refunds or fees.
4. **Who cancelled is recorded.** Every cancelled booking has `cancelledBy` set to `CUSTOMER` or `RECEPTIONIST`.
5. **Separate payout.** PP returns the money as a separate PayPal payout to the PayPal account that paid. It is not a refund of the original payment, which stays recorded under `paymentReference`. The payout starts as `PENDING`; its result arrives later in BOOK-04.
6. **Saved together.** The cancellation, the first payout attempt and the BOOK-04 notice are saved together: either all three are saved or none is.
7. **Repeats.** The same `requestId` with the same body returns the recorded result and never starts a second payout. The same `requestId` with a different body returns `409 DUPLICATE_REQUEST_CONFLICT`. If CP gets no answer or a 5xx, it sends the same saved body again, including the same `reason`, before it checks whether the booking can still be cancelled.
8. CP must not show a `PENDING` payout as money already returned.

#### Errors

| HTTP | Code | When |
|---|---|---|
| 400 | `VALIDATION_FAILED` | A field is missing or too long |
| 404 | `BOOKING_NOT_FOUND` | No such booking for this customer |
| 409 | `DUPLICATE_REQUEST_CONFLICT` | `requestId` reused with a different body |
| 422 | `BOOKING_NOT_CANCELLABLE` | On or after the check-in date, or already cancelled |

#### Example Error — 422 Unprocessable Entity

```json
{
  "code": "BOOKING_NOT_CANCELLABLE",
  "message": "Customers can cancel only before the check-in date (2027-02-10).",
  "correlationId": "cancel-100"
}
```

**Related Requirements:** CP-MONEY-M02/M03, PP-MONEY-M02/M03; D06, D19.

---

### 5.7 BOOK-04 — Booking Outcome Notification

**Called by:** PP<br>
**Answered by:** CP<br>
**Method:** POST<br>
**Endpoint:** `/partner/v1/booking-outcomes`<br>
**Authentication:** PP_SERVICE, scope `booking:webhook`<br>
**Fields:** Locked in v1.0

**Purpose:** Tell CP when a booking is approved or cancelled, and what happened to a return payout. CP also uses it to update or clear its booking cache. The booking is sent as `BookingDetail` (§3.7).

#### Request Fields

| Field | Type | Description |
|---|---|---|
| eventId | string | Unique ID of this notice. CP uses it to ignore repeats. |
| eventType | string (enum: `BOOKING_CONFIRMED`, `BOOKING_CANCELLED`, `PAYOUT_UPDATED`) | What happened. |
| booking | BookingDetail or null | The booking after the change. `null` only for a payout whose booking could not be created (see below). |
| returnPayout | ReturnPayout or null | Set for `PAYOUT_UPDATED` when `booking` is `null`; otherwise `null`, because the payout fields are already inside `booking`. |
| occurredAt | string (timestamp) | When the change happened, UTC. |

All fields are present; nullable fields are explicitly `null`.

**Which change sends which notice:**

| Change | Notice |
|---|---|
| Booking created | None. BOOK-01 is the answer. |
| Approved | `BOOKING_CONFIRMED` |
| Cancelled by the customer or the receptionist | One `BOOKING_CANCELLED`, with the payout `PENDING` |
| Paid, but no booking could be made | `PAYOUT_UPDATED` with `booking: null`, payout `PENDING` |
| Payout succeeded or failed | `PAYOUT_UPDATED` |
| Receptionist starts a new payout after a failure | `PAYOUT_UPDATED` with a new reference, payout `PENDING` |

A notice can arrive before the BOOK-01 or BOOK-03 answer. CP saves it and answers `200`, even if it does not know the booking yet. Any other answer makes PP send it again.

**ReturnPayout** describes a payout that has no booking. This happens when the customer has paid but no booking can be made: the room was taken first (BOOK-01 returns `409 ROOM_NOT_AVAILABLE`) or the amount or currency paid does not match the quote (`422 PAYMENT_AMOUNT_MISMATCH`). Either response carries a payout reference, and the payout's result arrives here.

| Field | Type | Description |
|---|---|---|
| returnPayoutReference | string | This attempt's reference. The first attempt's is the one BOOK-01 returned in its 409 error. |
| quoteId | string | The quote the customer paid for. |
| paymentReference | string | The original PayPal payment being returned. |
| amount | Money | Full amount returned. |
| status | string (enum: `PENDING`, `SUCCEEDED`, `FAILED`) | Payout result (§6.5). |
| failureCause | string or null | PayPal's reason, when the payout failed. |
| version | integer | Starts at 1 and rises by one with each status change. It continues across payout attempts for the same payment. |

#### Example Request

```json
{
  "eventId": "booking-event-1",
  "eventType": "PAYOUT_UPDATED",
  "booking": {
    "bookingId": "US-00000000-0000-4000-8000-000000000900",
    "quoteId": "US-00000000-0000-4000-8000-000000000301",
    "customerId": "00000000-0000-4000-8000-000000000088",
    "providerId": "00000000-0000-4000-8000-000000000012",
    "providerName": "Example Hotel",
    "branchId": "00000000-0000-4000-8000-000000000003",
    "branchName": "Downtown",
    "branchAddress": "100 Example Street",
    "city": "San Francisco",
    "countryCode": "US",
    "propertyTimeZone": "America/Los_Angeles",
    "roomId": "00000000-0000-4000-8000-000000000001",
    "roomName": "Deluxe Double",
    "checkIn": "2027-02-10",
    "checkOut": "2027-02-12",
    "roomQuantity": 1,
    "adults": 2,
    "children": 0,
    "membershipTier": "PREMIUM",
    "totalPaid": {
      "amount": 216.00,
      "currency": "USD"
    },
    "discount": {
      "amount": 24.00,
      "currency": "USD"
    },
    "discountPolicyId": "00000000-0000-4000-8000-000000000007",
    "customerEmail": "guest@example.com",
    "customerPhone": "+12125550123",
    "customerCountryOfResidence": "US",
    "paymentReference": "sandbox-capture-555",
    "payerOrderId": "order-444",
    "bookingStatus": "CANCELLED",
    "paymentStatus": "CAPTURED",
    "cancelledBy": "CUSTOMER",
    "returnPayoutStatus": "FAILED",
    "returnPayoutReference": "US-return-777",
    "failureCause": "Sandbox destination rejected",
    "createdAt": "2027-01-20T14:45:00Z",
    "updatedAt": "2027-01-25T09:40:00Z",
    "version": 4
  },
  "returnPayout": null,
  "occurredAt": "2027-01-25T09:40:00Z"
}
```

#### Example Request — payout with no booking

```json
{
  "eventId": "booking-event-2",
  "eventType": "PAYOUT_UPDATED",
  "booking": null,
  "returnPayout": {
    "returnPayoutReference": "CA-return-778",
    "quoteId": "CA-00000000-0000-4000-8000-000000000302",
    "paymentReference": "sandbox-capture-556",
    "amount": {
      "amount": 180.00,
      "currency": "USD"
    },
    "status": "SUCCEEDED",
    "failureCause": null,
    "version": 2
  },
  "occurredAt": "2027-01-20T15:10:00Z"
}
```

#### Response Fields

| Field | Type | Description |
|---|---|---|
| accepted | boolean | `true` when CP has saved the notice, also for a repeat |
| eventId | string | Copied from the request |

#### Example Response — 200 OK

```json
{
  "accepted": true,
  "eventId": "booking-event-1"
}
```

#### Business Rules

- **Save first, then send right away.** PP saves each notice together with the change it reports, then sends it immediately, because CP keeps its booking cache up to date from these notices. Either both are saved or neither is.
- **Retries.** If CP does not answer with `200`, or does not answer in time, PP sends the same notice again after 10 s, 30 s, 1 min, 2 min, 5 min, then every 10 min, with no limit, until CP accepts it. Every retry reuses the saved `eventId` and the unchanged payload. A timeout counts as not delivered. A notice can be late but is never dropped.
- **Pass refused.** If CP answers `401` or `403`, PP alerts its team at the first failure. It keeps the notice and sends it again on the same steps, at most once every 10 minutes, each time with a new pass.
- **Order.** Notices can arrive twice or out of order. CP orders them by `version`, not `updatedAt`: it keeps the highest `booking.version` per booking and ignores older ones. For a payout with no booking, CP keeps the highest `returnPayout.version` per `paymentReference`.
- CP acknowledges after safely accepting the notice, de-duplicates eventId, and refreshes or invalidates the relevant Redis cache. Repeat delivery returns accepted true without repeating customer notifications.
- CP displays the actual reservation/payout outcomes, including real-time cancellation notification. A cancelled booking can have a pending, succeeded or failed payout. Include failureCause when the payout provider supplies it, and preserve the original payment and payout references.
- Only bookings with a captured payment are sent. `booking.paymentStatus` is always `CAPTURED`; payout status never overwrites it.
- A payout's result produces its own `PAYOUT_UPDATED` notice, separate from the earlier `BOOKING_CANCELLED` notice.

#### Example Error — 401 Unauthorized

```json
{
  "code": "UNAUTHORIZED",
  "message": "A valid PP service token is required.",
  "correlationId": "req-1001"
}
```

**Related Requirements:** PP-MONEY-M03, CP-MONEY-M02; D18/D20.

---

### 5.9 RATING-01 — Retrieve Provider Rating Statistics

**Called by:** PP  
**Answered by:** CP  
**Method:** GET  
**Endpoint:** `/partner/v1/providers/{providerId}/ratings`  
**Authentication:** PP_SERVICE, scope `rating:read`  
**Fields:** Locked in v1.0

**Purpose:**

Allow Provider Portal to retrieve Customer Portal's authoritative rating statistics and comments for an accommodation provider. PP shows them on the provider's statistics page.

#### Request Fields

Path and query parameters:

| Field | Type | Required | Description |
|---|---|---|---|
| providerId | string | Yes | Path value |
| includeComments | boolean | No | Default `true`. When `false`, `comments` is `[]` |
| includeSubcategories | boolean | No | Default `true`. When `false`, `subcategories` is `null` |
| includePresetFeedback | boolean | No | Default `true`. When `false`, `presetFeedback` is `[]` |
| cursor | string | No | `nextCursor` from the previous page of comments; left out for the first page |
| limit | integer | No | Comments per page, 1–50. Default 20 |

#### Example Request

```http
GET /partner/v1/providers/00000000-0000-4000-8000-000000000012/ratings?includeComments=true&includeSubcategories=true&includePresetFeedback=true&limit=20
Authorization: Bearer <PP-service-token>
Accept: application/json
```

The same path and query values as JSON (a GET request has no body):

```json
{
  "providerId": "00000000-0000-4000-8000-000000000012",
  "includeComments": true,
  "includeSubcategories": true,
  "includePresetFeedback": true,
  "limit": 20
}
```

#### Response Fields

| Field | Type | Description |
|---|---|---|
| providerId | string | Provider the statistics are about |
| reviewCount | integer | Number of active reviews |
| overall | RatingAggregate | Overall rating, entered separately by customers |
| subcategories | SubcategoryRatings or null | Service, Friendliness and Room ratings |
| presetFeedback | PresetFeedback[] | One entry per preset option |
| comments | RatingComment[] | Active review comments, one page at a time |
| nextCursor | string or null | Next page of comments; `null` on the last page |

**RatingAggregate:**

| Field | Type | Description |
|---|---|---|
| average | number or null | 1.0–5.0; `null` when there are no ratings |
| ratingCount | integer | Number of reviews that gave this rating |

**SubcategoryRatings:**

| Field | Type |
|---|---|
| service | RatingAggregate |
| friendliness | RatingAggregate |
| room | RatingAggregate |

**PresetFeedback:**

| Field | Type | Description |
|---|---|---|
| subcategory | string | `service`, `friendliness` or `room` |
| optionId | string | ID of the option |
| starGroup | string | `1-2`, `3` or `4-5` |
| label | string | Text PP displays for the option |
| count | integer | Number of reviews that selected the option |
| percentage | integer or null | See the percentage rule below; `null` when no review is in that star group |

**RatingComment:**

| Field | Type | Description |
|---|---|---|
| reviewId | string | ID of the review |
| overallScore | integer | 1–5 |
| comment | string | Comment text |
| reviewerDisplayName | string | Masked name, e.g. `du***` |

#### Example Response

This example shows two of the preset options.

```json
{
  "providerId": "00000000-0000-4000-8000-000000000012",
  "reviewCount": 20,
  "overall": {
    "average": 4.5,
    "ratingCount": 20
  },
  "subcategories": {
    "service": {
      "average": 4.2,
      "ratingCount": 20
    },
    "friendliness": {
      "average": 4.6,
      "ratingCount": 20
    },
    "room": {
      "average": 4.1,
      "ratingCount": 20
    }
  },
  "presetFeedback": [
    {
      "subcategory": "service",
      "optionId": "service-positive-1",
      "starGroup": "4-5",
      "label": "The food is delicious",
      "count": 6,
      "percentage": 60
    },
    {
      "subcategory": "service",
      "optionId": "service-positive-2",
      "starGroup": "4-5",
      "label": "Check-in was quick",
      "count": 4,
      "percentage": 40
    }
  ],
  "comments": [
    {
      "reviewId": "review-11",
      "overallScore": 5,
      "comment": "Good stay",
      "reviewerDisplayName": "du***"
    }
  ],
  "nextCursor": null
}
```

#### Example Error

`400 Bad Request`: the page size is not valid.

```json
{
  "code": "VALIDATION_FAILED",
  "message": "Request validation failed",
  "correlationId": "req-2003",
  "details": [
    {
      "field": "limit",
      "message": "must be between 1 and 50"
    }
  ]
}
```

#### Business Rules

- CP calculates and owns all authoritative rating statistics, including the preset feedback percentages. PP displays them and never recalculates them.
- Statistics cover the whole provider, all branches together (D16).
- Overall rating is independently entered on a 1–5 scale. It is not calculated from the subcategories and has no preset options.
- Service, Friendliness and Room are each rated on a 1–5 scale.
- The stars given in a subcategory decide which star group applies: 1–2, 3 or 4–5. Each star group has two preset options. A customer may select zero, one or both.
- **Percentage (D16, star group, CP meeting 28 Nov):** `percentage = reviews that selected the option / reviews whose rating of that subcategory is in the option's star group × 100`. Only those reviewers saw the option. In the example, 10 of the 20 reviews gave Service 4–5 stars, and 6 of those 10 selected the first option, so it is 60%. Out of all 20 it would be 30%, which would count 10 reviewers who never saw the option. A customer can select both options, so the percentages in one star group do not have to add up to 100.
- **Rounding (D16):** averages have 1 decimal and percentages are whole numbers, both rounded half up.
- **No data (D16):** CP sends `null` for an average or percentage it cannot calculate, not `0`. Counts are `0`.
- Archived reviews are not counted in any figure and their comments are not returned.
- **Reviewer display:** registration has no name field, so `reviewerDisplayName` is the first 2 characters of the email local part + `***`. No email or phone is returned.
- Real-time rating updates are not required. PP keeps each answer for 10 minutes (D13).

**Related Requirements:** CP-RATING-M01/M02/M03, PP-RATING-S01/M01.

---

### 5.9a RATING-02 — Rating Summaries for Many Providers

**Called by:** PP  
**Answered by:** CP  
**Method:** POST  
**Endpoint:** `/partner/v1/rating-summaries/batch`  
**Authentication:** PP_SERVICE, scope `rating:read`  
**Fields:** Locked in v1.0

**Purpose:** EVENT-02 needs ratings to pick the top two (PP-EVENT-S02). CP owns the ratings and PP must not recalculate them (PP-RATING-S01), so PP asks for many providers in one request (D13).

#### Request Fields

| Field | Type | Required | Description |
|---|---|---|---|
| providerIds | string[] | Yes | 1–50 different provider IDs |

#### Example Request

```json
{
  "providerIds": ["00000000-0000-4000-8000-000000000012", "00000000-0000-4000-8000-000000000013"]
}
```

#### Response Fields

| Field | Type | Description |
|---|---|---|
| summaries | RatingSummary[] | One entry for each requested provider ID |

**RatingSummary:**

| Field | Type | Description |
|---|---|---|
| providerId | string | Requested provider ID |
| overallRating | number or null | Average Overall rating with 1 decimal, same value as `overall.average` in RATING-01 |
| reviewCount | integer | Number of active reviews |

#### Example Response

```json
{
  "summaries": [
    {
      "providerId": "00000000-0000-4000-8000-000000000012",
      "overallRating": 4.5,
      "reviewCount": 20
    },
    {
      "providerId": "00000000-0000-4000-8000-000000000013",
      "overallRating": null,
      "reviewCount": 0
    }
  ]
}
```

#### Example Error

`400 Bad Request`: the list of provider IDs is empty.

```json
{
  "code": "VALIDATION_FAILED",
  "message": "Request validation failed",
  "correlationId": "req-2004",
  "details": [
    {
      "field": "providerIds",
      "message": "must contain between 1 and 50 provider IDs"
    }
  ]
}
```

#### Business Rules

- A provider without reviews returns `overallRating: null` and `reviewCount: 0`.
- The rating covers the whole provider, all branches together (D16).
- When PP needs more than 50 providers, it sends several requests.
- PP keeps each answer for 10 minutes, including answers for providers without reviews (D13).
- **Review comments are not included (D14)**, for the reason given in SEARCH-01: CP already owns them and adds them to its own pages.

**Related Requirements:** PP-EVENT-S02, PP-RATING-S01.

---

### 5.10 DISCOUNT-01 — Removed

Not part of v1.0. The price quote (BOOK-00, §5.3a) already includes any discount, and CP must not calculate prices itself.

---

### 5.12 EVENT-01 — Request Regional Event Recommendations

**Called by:** CP  
**Answered by:** PP  
**Method:** STOMP `SEND`  
**Destination:** `/app/events.recommendation-requests`  
**Protocol:** STOMP over WebSocket, on CP's existing EVENT-02 connection (§5.13)  
**Authentication:** CP_SERVICE, scope `event:recommend`  
**Fields:** Locked in v1.0

**Purpose:**

When a Premium customer favorites an event, CP sends the event and its city to PP as a STOMP message on its open connection. PP picks the two most highly rated accommodation providers in that city and replies with EVENT-02 on the same connection, only to CP (D23, revised in v0.5).

#### Request Fields

| Field | Type | Required | Description |
|---|---|---|---|
| requestId | string | Yes | Created by CP for this request. CP reuses it when it sends the same request again |
| eventId | string | Yes | CP's event ID |
| eventName | string | Yes | Event name |
| city | string | Yes | City of the event |
| country | string | Yes | Country code of the event: `US` or `CA` |
| startsAt | string (timestamp) | Yes | Event start, in UTC |
| endsAt | string (timestamp) | Yes | Event end, in UTC, not before `startsAt` |
| requestedAt | string (timestamp) | Yes | When CP sent the request, in UTC |

PP does not need a search link. CP builds the link to its own search page from `city` and `country`.

#### Example Request

```text
SEND
destination:/app/events.recommendation-requests
content-type:application/json

<JSON body below>^@
```

The frame body:

```json
{
  "requestId": "event-request-100",
  "eventId": "event-88",
  "eventName": "Example City Festival",
  "city": "Toronto",
  "country": "CA",
  "startsAt": "2027-02-20T15:00:00Z",
  "endsAt": "2027-02-22T23:00:00Z",
  "requestedAt": "2027-01-20T08:00:00Z"
}
```

#### Response

There is no separate response. PP answers with the EVENT-02 message (§5.13), which carries the same `requestId`.

#### Example Error

If the message is not valid, for example the city is missing, PP sends a STOMP `ERROR` frame with this JSON body and closes the connection, as in EVENT-02. `correlationId` is the `requestId` of the bad message, or a new ID if that is missing. CP reconnects as described in §5.13 and must not send the bad request again.

```json
{
  "code": "VALIDATION_FAILED",
  "message": "Request validation failed",
  "correlationId": "event-request-100",
  "details": [
    {
      "field": "city",
      "message": "is required"
    }
  ]
}
```

#### Business Rules

- CP connects and subscribes to `/user/queue/event.recommendations` (EVENT-02) before it sends EVENT-01.
- CP creates the `requestId`. If CP gets no EVENT-02 reply within 30 s, or the connection was lost, it sends the same request again with the same `requestId`.
- PP does not store requests. It works out the answer again on every resend, so the answer can differ if a rating changed in between. The request only reads data, so sending it again is safe.
- CP sends no customer details. Only CP knows which customer favorited the event.

**Related Requirements:** CP-EVENT-M01/M02, PP-EVENT-S01/M01.

---

### 5.13 EVENT-02 — Real-Time Event Recommendation Message

**Sent by:** PP  
**Received by:** CP  
**Protocol:** Real-time Socket: STOMP over WebSocket (Spring WebSocket on PP)  
**Connection address:** `wss://{provider-backend-host}/partner/v1/live`  
**Destination (CP subscribes):** `/user/queue/event.recommendations`  
**Authentication:** CP_SERVICE, scope `event:recommend`  
**Fields:** Locked in v1.0

**Purpose:**

Provider Portal replies to an EVENT-01 request with accommodation recommendations for a favorited regional event. The reply goes only to CP, on the connection that sent the request, never to a shared topic.

Customer Portal then displays a real-time in-app notification to the eligible customer.

#### Connection

| Step | Rule |
|---|---|
| Who runs it | PP runs the socket server. CP's backend connects as the client and passes notifications on to the customer's browser. Browsers never connect to this address. |
| Signing in | CP sends its signed pass (§3.3) in the STOMP `CONNECT` frame, in the header `Authorization: Bearer <CP-service-token>`. PP checks the pass before it accepts the connection and refuses an invalid or expired one. The pass needs the scope `event:recommend`. |
| Planned close | PP checks the pass when CP connects. One hour later PP closes the connection with WebSocket close code `4000` and reason `PLANNED_ROTATION`, with no `ERROR` frame before it. Nothing is wrong: CP reconnects at once with a new pass. |
| Refused pass | PP sends a STOMP `ERROR` frame with code `UNAUTHORIZED` or `FORBIDDEN` (example below), then closes the connection. CP alerts its team and tries again more slowly. The close code after an `ERROR` frame does not matter. |
| Subscribing | After PP replies `CONNECTED`, CP sends a STOMP `SUBSCRIBE` frame for `/user/queue/event.recommendations`. CP then sends EVENT-01 requests on the same connection. |
| Noticing a lost connection | Both sides send a STOMP heartbeat every 10 seconds. |
| Reconnecting after a lost connection | CP reconnects after 1 s, 2 s, 4 s and so on, up to 30 s between tries, until it succeeds. It uses a new pass each time, then subscribes again. |
| Missed messages | PP does not store EVENT-02 messages or send them again. After reconnecting, CP sends EVENT-01 again, with the same `requestId`, for each request that got no reply, except one PP refused as not valid. |
| Confirming delivery | CP does not send an acknowledgement. |

#### Example Subscription

```text
SUBSCRIBE
id:event-recommendations
destination:/user/queue/event.recommendations

^@
```

`^@` is the NULL character that ends every STOMP frame. EVENT-02 is a message from PP, so it has no JSON request. The EVENT-01 JSON request starts it.

#### Message Fields

| Field | Type | Description |
|---|---|---|
| eventId | string | Copied from EVENT-01 |
| requestId | string | Copied from EVENT-01 (created by CP) |
| city | string | Copied from EVENT-01 |
| country | string | Copied from EVENT-01 |
| providers | EventProviderSummary[] | 0, 1 or 2 results, best first |
| generatedAt | string (timestamp) | When PP created the message, in UTC |

**EventProviderSummary:** every `ProviderSummary` field (§5.1), plus the rating, which PP-EVENT-S02 requires:

| Field | Type | Description |
|---|---|---|
| overallRating | number or null | Provider's rating from CP, all branches together |
| reviewCount | integer or null | Number of active reviews for the provider, from CP |

PP gets both through RATING-02 and keeps each answer for 10 minutes (D13). A provider with no reviews has `overallRating: null` and `reviewCount: 0`. If CP cannot be reached and PP has no saved answer, both are `null`.

An event message has no stay dates or room filters. So `startingPricePerNight` is the branch's cheapest room, and `amenities`, `availableRoomQuantity` and `roomBedTypesOffered` cover all rooms at the branch.

#### Example Socket Payload

```json
{
  "eventId": "event-88",
  "requestId": "event-request-100",
  "city": "Toronto",
  "country": "CA",
  "providers": [
    {
      "providerId": "00000000-0000-4000-8000-000000000021",
      "providerName": "Example Hotel",
      "branchId": "00000000-0000-4000-8000-000000000031",
      "branchName": "Downtown",
      "branchAddress": "200 Example Street West",
      "accommodationType": "HOTEL",
      "city": "Toronto",
      "country": "CA",
      "logoUrl": "https://example.com/logo1.png",
      "overallRating": 4.5,
      "reviewCount": 20,
      "startingPricePerNight": {
        "amount": 120.00,
        "currency": "USD"
      },
      "amenities": ["FREE_WIFI", "AIR_CONDITIONING"],
      "availableRoomQuantity": 12,
      "roomBedTypesOffered": ["DOUBLE_BED"]
    },
    {
      "providerId": "00000000-0000-4000-8000-000000000022",
      "providerName": "Sample Hostel",
      "branchId": "00000000-0000-4000-8000-000000000032",
      "branchName": "Harbourfront",
      "branchAddress": "300 Sample Avenue",
      "accommodationType": "MOTEL_HOSTEL",
      "city": "Toronto",
      "country": "CA",
      "logoUrl": "https://example.com/logo2.png",
      "overallRating": 4.4,
      "reviewCount": 15,
      "startingPricePerNight": {
        "amount": 65.00,
        "currency": "USD"
      },
      "amenities": ["FREE_WIFI"],
      "availableRoomQuantity": 8,
      "roomBedTypesOffered": ["BUNK_BED"]
    }
  ],
  "generatedAt": "2027-01-20T08:00:01Z"
}
```

#### Example Error

If the pass is not accepted, PP sends this body in the `ERROR` frame. With a good pass that lacks the scope, `code` is `FORBIDDEN`.

```json
{
  "code": "UNAUTHORIZED",
  "message": "A valid CP service token is required",
  "correlationId": "req-2007"
}
```

If CP subscribes to any other destination, PP sends a STOMP `ERROR` frame with this JSON body and closes the connection.

```json
{
  "code": "VALIDATION_FAILED",
  "message": "Subscription validation failed",
  "correlationId": "req-2006",
  "details": [
    {
      "field": "destination",
      "message": "must be /user/queue/event.recommendations"
    }
  ]
}
```

#### Business Rules

1. CP owns regional events and their administrative data.
2. CP owns customer event favorites.
3. Only active Premium customers may favorite events.
4. PP picks the two most highly rated accommodation providers that have a branch with at least one room listing in the event's city. It gets the ratings through RATING-02.
5. **Ranking (D24):** highest `overallRating`, then more reviews (`reviewCount`), then the provider that joined PP first. Providers without reviews rank last and only fill an empty place. If CP cannot be reached and PP has no saved rating for a provider, PP ranks that provider as if it had no reviews.
6. **Number of results (D24):** PP sends 0, 1 or 2 results. With none, `providers` is `[]` and PP still sends the message.
7. **Branches (D08):** each provider appears at most once. If it has several branches in the city, PP sends the one with the cheapest room. If prices are equal, PP sends the branch that was created first.
8. CP matches the message to its request with `requestId` and ignores a `requestId` it has already handled.
9. CP displays the event information, city, recommendations and a search link. CP builds this link itself, and it opens CP's search page for the event city.
10. CP must ensure notifications reach only eligible customers associated with the relevant event. PP's message contains no customer details.

**Related Requirements:** CP-EVENT-M01/M02/M03, PP-EVENT-S01/S02/M01.

---

## 6. Medium Payment Workflow

The following describes the payment workflow required at Medium.

### 6.1 Successful Booking

1. CP calls BOOK-00. PP checks availability in the branch-country shard, locks the price/discount and holds rooms for 15 minutes.
2. CP displays the quote and captures its exact USD total to the returned PayPal payee, with `custom_id` set to `quoteId`.
3. CP calls BOOK-01 with quoteId, requestId, capture/order references and contact fields. After a timeout CP sends it again with the same requestId.
4. PP verifies payment through Payment, atomically consumes the quote and creates the pending booking. An identical retry returns the original booking without another charge or reservation.
5. The receptionist approves; PP changes the booking to CONFIRMED and saves its BOOK-04 notice in the same transaction.
6. PP sends BOOK-04 to CP. CP updates/invalidates its Redis cache and displays the actual confirmation; the customer receives the required confirmation.

Only the receptionist approves a booking, and approval never charges again. Quote holds expire; pending bookings do not. If verified payment is followed by unavailable inventory, BOOK-01 returns 409 ROOM_NOT_AVAILABLE with the separate return-payout reference and actual status; a verified payment with the wrong amount or currency returns 422 PAYMENT_AMOUNT_MISMATCH the same way; a pending payout must not be displayed as completed.

### 6.2 Booking Cancellation

```text
Customer or Receptionist
          |
          v
Provider Portal
          |
          | Cancel reservation
          v
Reservation Cancelled
          |
          | Release inventory
          v
Provider Payment Account
          |
          | Separate sandbox payout/transfer
          v
Customer Payment Destination
          |
          | Actual return-payout status
          v
Provider Portal
          |
          | Notify CP
          v
Customer Portal
          |
          v
Customer sees cancellation
and actual money-return status
```

At Medium, **the return of customer funds is a separate provider-to-customer sandbox payout/transfer**.

It is not a refund API operation against the original payment capture.

### 6.3 Booking States

| Booking Status | Description |
|---|---|
| PENDING_RECEPTIONIST | Booking awaits approval; maps to booking.status = PENDING in PP storage |
| CONFIRMED | Receptionist approved |
| CANCELLED | Booking cancelled |

### 6.4 Payment States

| Payment Status | Description |
|---|---|
| CAPTURED | Customer's PayPal payment succeeded. |

PP only ever receives payments that have already succeeded: CP sends BOOK-01 only after PayPal confirms the payment. Payments that are still processing or have failed stay on CP's side and never reach PP, so `PENDING` and `FAILED` are not used.

### 6.5 Return Payout States

| Return Payout Status | Description |
|---|---|
| PENDING | The payout is recorded and either waiting to be sent to PayPal or sent and waiting for PayPal's result. The money is not yet returned. |
| SUCCEEDED | PayPal confirmed the money reached the customer. |
| FAILED | PayPal could not send the money. `failureCause` gives PayPal's reason. |

A booking that needs no payout has `returnPayoutStatus: null` (§3.7).

**What changes the status:**

1. A payout is created as `PENDING` when a paid booking is cancelled, or when a paid booking cannot be created (BOOK-01 `409 ROOM_NOT_AVAILABLE` or `422 PAYMENT_AMOUNT_MISMATCH`). It is saved first and sent to PayPal right after, so `PENDING` covers both "not yet sent" and "sent, waiting for the result".
2. PP's payout job runs regularly. On every run it asks PayPal for the result of each payout still waiting, until PayPal says it succeeded or failed (D05).
3. PP then sets `SUCCEEDED` or `FAILED`. Until that, the status stays `PENDING`.
4. PP tells CP about it with BOOK-04. The table in §5.7 shows which notice.
5. `SUCCEEDED` and `FAILED` are final for that attempt. After a failure, a receptionist can start a new attempt from the PP website; PP never retries a payout automatically, so money is never sent twice. Each attempt has its own `returnPayoutReference`; `BookingDetail` always shows the latest attempt.

---

## 7. Security and Validation

### 7.1 Partner API Authentication

All Medium REST integration endpoints and the live WebSocket/STOMP connection (`EVENT-01`, `EVENT-02`) must authenticate the calling partner backend.

The receiving subsystem must reject unauthorized or untrusted requests.

Agreed security controls:

- **HTTPS for all traffic:** Both portals run on public servers with real web addresses and free trusted certificates (via a front-door server: Caddy on PP's own server, or the host's router, such as Render's).
- **Signed short-lived passes:** Service-to-service authentication using asymmetric JWTs (§3.3).
- **Role/scope validation:** The pass must have the scope for the call (§3.3).
- **Short expiry:** Passes expire in ~1 minute.
- **Server-side request validation:** All inputs validated before processing.
- **Restricted access to private data:** Only authorized partner endpoints are exposed.

### 7.2 Data Access

Customer Portal must not directly modify Provider Portal's authoritative booking records.

Provider Portal must not directly modify Customer Portal's authoritative reviews or membership data.

Changes must be performed by the subsystem owning the resource.

### 7.3 Input Validation

Provider Portal validates:

- Provider and room identifiers.
- Valid check-in and check-out dates.
- Requested room quantity.
- Room availability.
- Booking conflicts.
- Payment references.
- Authorization of cancellation and approval actions.

Customer Portal validates:

- Customer authorization.
- Premium membership status.
- Review eligibility, worked out from BOOK-05 (§5.5a). PP has no separate endpoint for it (D15).
- Valid review content.
- Event favorite eligibility.
- Payment initiation results.

### 7.4 Data Privacy

Only fields required for authorized partner operations should be exchanged.

Avoid transferring:

- Passwords.
- Unnecessary customer profile data.
- Unnecessary provider account data.
- Raw payment credentials.
- Private customer information in public search responses.

---

## 8. Shared PMS Integration

### 8.1 Overview

The RoomScanner SRS includes cross-ecosystem accommodation sharing through a Property Management System (PMS).

This is not limited to communication between CP and PP inside the same squad.

A separate agreement with another squad is required to define the shared PMS operations.

### 8.2 Provider PMS Subscription

Provider Portal manages the provider's annual PMS subscription.

Required behavior includes:

- Annual subscription cost: USD 200.
- Purchase through the selected third-party payment integration.
- Subscription activation only after successful payment.
- Persistence of subscription status and active period.
- Display of entitlement in the provider profile.
- Rejection of unauthorized or unentitled access.

### 8.3 Cross-Squad Contract — Pending

The integrating squads must agree on:

| Item | Status |
|---|---|
| Partner squad | TBD |
| Shared PMS implementation owner | TBD |
| Supported operations | TBD |
| Shared room fields | TBD |
| Shared customer fields | TBD |
| Cross-platform identifiers | TBD |
| Authorization mechanism | TBD |
| Booking and availability consistency | TBD |
| Error handling | TBD |

Do not treat this section as a completed agreement with another squad.

The applicable PMS requirements remain in project scope; the specific external interfaces need separate coordination.

---

## 9. Integration Testing Requirements

The following scenarios should be used to verify integration during implementation and demonstration.

| Test ID | Scenario | Expected Result |
|---|---|---|
| TEST-01 | Search providers by city | CP receives correct PP results |
| TEST-02 | Search using FTS and filters | Correct Medium FTS/filter results |
| TEST-03 | Load additional search results | Lazy loading works |
| TEST-04 | Retrieve provider rooms | Correct available room listings |
| TEST-05 | Retrieve room details | Correct room data and quantity |
| TEST-06 | Submit booking before successful payment | Booking rejected or not submitted |
| TEST-07 | Submit valid paid booking | PP stores pending reservation |
| TEST-08 | Request quantity greater than tourist count | Request rejected |
| TEST-09 | Receptionist approves booking | Booking confirmed, no second capture |
| TEST-10 | Customer requests cancellation | PP processes authorized cancellation |
| TEST-11 | Cancel paid booking | Separate return payout initiated |
| TEST-12 | Return payout fails | CP shows actual failure |
| TEST-13 | Unauthorized service calls partner API | Request rejected |
| TEST-14 | Review before stay begins | Review not permitted |
| TEST-15 | Request provider rating statistics | CP provides calculated statistics |
| TEST-16 | Verify expired Premium membership | Premium benefit denied |
| TEST-17 | Apply active room discount | Correct policy and eligibility |
| TEST-18 | Favorite event as Premium customer | Favorite saved |
| TEST-19 | Request event recommendations | PP returns 0, 1 or 2 providers through Socket |
| TEST-20 | Display event notification | CP displays recommendation and search link |
| TEST-21 | Access PMS without entitlement | Access denied |

The tests should use the actual partner subsystem at Medium rather than relying only on standalone mocks.

---

## 10. Pending Decisions

The following decisions are not fixed by the SRS and were to be confirmed by both teams. Boxes still open need an answer before v1.0 is final.

- [x] Integration level selected: Medium.
- [x] Backend architecture selected: Modular Monolith.
- [ ] Frontend architecture choices recorded separately.
- [x] Two service countries confirmed: USA and Canada, prices in USD.
- [ ] REST endpoint paths and HTTP methods approved (locked in this draft, §4; waiting for CP).
- [ ] Request and response field names approved (locked in this draft, §4; waiting for CP).
- [ ] Required versus optional JSON fields confirmed (locked in this draft, §4; waiting for CP).
- [x] Authentication strategy agreed: signed short-lived service passes over HTTPS (§3.3). Credential set-up between the teams still to arrange.
- [x] Error codes and failure responses agreed (§3.5).
- [x] Search filters clarified: "any of" inside one filter, "all of" across filters (§5.1).
- [x] Pagination agreed: 20 results per page with a next-page token (§5.1).
- [x] Booking date/timezone handling documented in §3.7 (property-local dates; UTC timestamps).
- [x] S4 USD quote calculation and rounding documented in §3.7; CP pays the returned total.
- [x] Booking and cancellation state transitions documented (§5.6, §6.3).
- [x] Payment reference verification documented (§5.4).
- [x] Separate return payout through PayPal documented (§5.6, §6.5).
- [x] Successful payment followed by unavailable inventory: automatic return payout and 409 ROOM_NOT_AVAILABLE (§5.4).
- [x] Rating aggregation and percentage formulas agreed with CP on 28 Nov (§5.9).
- [x] Review eligibility (D15): no separate endpoint. CP works it out from BOOK-05 (§5.5a).
- [x] Pass rules agreed with CP: RS256, `kid`, `iat`, `jti`, 1 to 5 minutes, 30 s clock difference, key changes, 401 and 403 (§3.3).
- [ ] Exact scope names (§3.3) and the planned close code and reason (§5.13). Proposed here. CP to confirm.
- [x] BOOK-04 after 401 or 403: keep the notice, alert, and slow down to one try every 10 minutes (§5.7). CP agreed.
- [ ] Country of residence agreed: two-letter code (§5.4). CP to confirm.
- [ ] Waiting and retry times for BOOK-01 and EVENT-01 (§5.4, §5.12). Both to confirm.
- [x] City list agreed with CP (§3.6).
- [ ] Money taken but BOOK-01 refuses the payment without a payout (§5.4): who returns it. Suggested: CP checks everything and requires a PayPal login before it takes the money; if it still happens, the hotel returns it by hand. Both to confirm.
- [ ] Set-up table filled in (§3.8). Both.
- [x] Discounts: percentage only, fixed when the quote is made (§5.3a); DISCOUNT-01 no longer used.
- [x] Socket destinations and delivery rules agreed with CP (§5.12, §5.13).
- [ ] PMS integration ownership and external contract agreed.
- [ ] CP team has reviewed v1.0.
- [ ] PP team has reviewed v1.0.
- [ ] Final agreed version committed to GitHub.

---

## 11. Version History

| Version | Date | Description |
|---|---|---|
| 0.1 | 20 Nov 2026 | Initial proposed API Contract covering multiple achievement levels |
| 0.2 | 20 Nov 2026 | Revised contract targeting Medium integration and Modular Monolith backend architecture |
| 0.3 | 23 Nov 2026 | Customer Portal proposals added |
| 0.4 | 2 Dec 2026 | PP decisions applied: USA and Canada with USD amounts; codes for every fixed list; one search result per branch; price quote with a 15-minute hold (BOOK-00) and one shared booking format; REVIEW-01, MEMBER-01 and DISCOUNT-01 no longer used; cancelling rules, notice retries and return payout states; signed service passes, HTTPS and the fixed error list; event suggestions over STOMP. Still open: the rating percentage rule (D16) and the event top-two flow, to confirm with CP. |
| 0.5 | 4 Dec 2026 | Changes agreed by PP and CP on 4 Dec: EVENT-01 sent as a STOMP message on CP's connection, with a `requestId` created by CP and reused on resend; EVENT-02 replied only to CP on `/user/queue/event.recommendations`; PP closes the connection after one hour; `payoutEmail` removed from BOOK-01 and the shared booking format, return payouts go to the PayPal account that paid; quote ID in the PayPal order's `custom_id`; BOOK-01 resent with the same `requestId` after a timeout; `version` in BOOK-04 (and in `returnPayout`) replaces `updatedAt` for ordering; notices retried with no limit; ratings removed from SEARCH-01 (`ProviderSummary` split, `EventProviderSummary` keeps them for EVENT-02); room name added to the search fields; DISCOUNT-01's leftover overview row removed. |
| 1.0 (draft) | 30 Dec 2026 | **Locked:** the fields, types and required/optional rules of every endpoint. **Pass:** RS256 with `kid`, `iat` and `jti`, 5 minutes at most, a `scope` for each group of calls, and rules for changing keys. **Errors:** new codes `FORBIDDEN`, `NOT_FOUND`, `PAYMENT_SERVICE_UNAVAILABLE` and `SERVICE_UNAVAILABLE`. **SEARCH-03:** required fields, an error example and rules added. **BOOK-00:** optional `quoteId` to check a quote again before paying; check-in dates in the past refused. **BOOK-01:** the customer must pay with a PayPal account; `503` when PayPal can't be reached, and CP sends the same request again; country of residence is a two-letter code. **BOOK-05:** `limit` is 1–50. **Payouts:** PP asks PayPal for the result on every run of its payout job instead of waiting for a message from PayPal. **Review eligibility (D15):** no separate endpoint. **DISCOUNT-01:** its old text removed. **Also:** city list, set-up table, what CP does after each BOOK-01 answer, which change sends which notice, and examples that follow one booking. The full list is at the top of this document. |

---

## 12. Important Notes

1. The purpose of this document is to define the communication contract between Customer Portal and Provider Portal.
2. The selected integration level is Medium.
3. The selected backend architecture is Modular Monolith.
4. Partner service communication uses authorized REST APIs, except where feature-specific requirements prescribe otherwise.
5. Medium regional event recommendations require real-time Socket messages.
6. Kafka request/response integration and escrow payment are not included as selected Medium implementations.
7. Authentication, registration and other internal APIs remain the responsibility of each subsystem unless needed for partner integration.
8. Once both teams approve v1.0, its paths, fields, types and codes change only through a new version that both teams approve.
9. The shared PMS requires a separate cross-squad integration agreement.
10. Both teams must follow the approved version of the API Contract during implementation.

**End of Document**
