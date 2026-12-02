# RoomScanner — Squad API Contract

**Document Version:** 0.3 (CP proposals added)  
**Prepared Date:** 20 November 2026  
**Status:** Draft — Pending CP/PP Team Approval  
**GitHub Organization:** `ISYS3461-ROOMSCANNER-SQUAD-UNICORN`  
**Repository:** `api-contract`  
**Integration Level:** Medium  
**Backend Architecture:** Modular Monolith  
**Primary Communication:** Authorized REST APIs  
**Event Notification Communication:** Real-time Socket  
**Customer Portal (CP) Team Lead:** TBD  
**Provider Portal (PP) Team Lead:** TBD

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

This document assumes that both teams intend to support the applicable Medium-level functional and integration requirements, including the underlying Simplex behaviors that Medium does not replace.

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
     | REST: Send event/city information
     v
Provider Portal
     |
     | Socket: Return top-two providers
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

The following conventions are proposed and must be agreed by both teams.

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

Booking amounts use USD dollars; PP owns quote calculation and rounding. See §3.7 for the S4 Money and date conventions. Other slices must align their examples with these conventions.

### 3.3 Authentication and Authorization

Medium integration requires authenticated and authorized communication between the actual CP and PP backends.

Each system proves its identity using a **signed, short-lived pass** (JWT) sent in the `Authorization` header:

```http
Authorization: Bearer <service-token>
```

- **Signing:** Each system signs its pass with its own private key; the receiving system verifies it with the sender's matching public key. No shared secret is exchanged.
- **Claims:** Every pass states:
  - `iss` (string): who sent it (`CP_SERVICE` or `PP_SERVICE`)
  - `aud` (string): who it is for (`PP_SERVICE` or `CP_SERVICE`)
  - `scope` (string): what it allows (role/permissions)
  - `exp` (integer): when it expires (short-lived, ~1 minute)
- **Live connection:** The real-time WebSocket/STOMP connection (`EVENT-02`) uses the same signed pass.

Roles:

| Role | Description |
|---|---|
| `CP_SERVICE` | Authorized Customer Portal backend |
| `PP_SERVICE` | Authorized Provider Portal backend |

Each backend must verify the token signature, expiry, issuer, audience, and permissions before processing partner requests.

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

These status conventions are proposed.

### 3.5 Standard Error Responses

Standard error schema:

| Field | Type | Description |
|---|---|---|
| code | string | Machine-readable error code from the fixed list below |
| message | string | Human-readable description |
| correlationId | string | Identifier for tracing the request |
| details | array of ValidationError (optional) | Field-level validation errors, present when `code` is `VALIDATION_FAILED` |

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
      "message": "must be a valid YYYY-MM-DD date in the future"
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
| `QUOTE_MISMATCH` | 422 | Booking details supplied again do not match the saved quote |
| `PAYMENT_NOT_VERIFIED` | 422 | PP cannot confirm the payment with PayPal |
| `PAYMENT_AMOUNT_MISMATCH` | 422 | Amount paid does not match the quote |
| `PAYMENT_ALREADY_USED` | 409 | That payment is already attached to a booking |
| `BOOKING_NOT_CANCELLABLE` | 422 | Too late to cancel, or already cancelled |
| `DUPLICATE_REQUEST_CONFLICT` | 409 | Same `requestId` sent with different details |
| `BOOKING_NOT_FOUND` | 404 | No such booking for this customer |
| `UNAUTHORIZED` | 401 | Missing or invalid pass or access token |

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

> **CP proposal — pending PP agreement.** The two SRS files list different services, so both lists are merged so that neither team misses a requirement.

| Field | Allowed values | Source |
|---|---|---|
| Provider type (`providerTypes`, `accommodationType`) | `Resort`, `Hotel`, `Motel/Hostel`, `Homestay` | PP §2.3, PP-SEARCH-S01 |
| Bed type (`roomBedTypes`, `bedType`) | `Bunk Bed`, `Single/Twin Bed`, `Double Bed` | CP-SEARCH-S01 |
| Services (`services`, `amenities`) | `Free WiFi`, `Private Bathroom`, `Air-conditioning`, `Facilities for Disabled Guests`, `Kitchen`, `Washing Machine`, `Pets Allowed` | CP-SEARCH-S02 + PP-ROOM-S06 |

Values are case-sensitive exact strings in requests and responses.

---

### 3.7 Shared Booking Types

The S4 wire contract uses the following types for BOOK-00/01/02/04/05.

**Money** has `amount` (JSON number, USD dollars with two decimal places in examples) and `currency` (string, constant `USD`). PP calculates using integer cents, then serializes dollars. For quotes, `subtotal = nightlyPrice × nights × roomQuantity`; the percentage discount is rounded once to the nearest cent, half up, and `total = subtotal - discount`. CP pays the returned total without recalculating or rounding it. Percentage discounts and their monetary amounts are fixed when the quote is created; later policy or membership changes do not change that quote.

Check-in/check-out use `YYYY-MM-DD` in the property's local calendar; these date values have no UTC offset and must not be converted using the viewer's time zone. `propertyTimeZone` identifies that calendar and supports review eligibility. All timestamps, including `expiresAt`, `createdAt`, `updatedAt` and `occurredAt`, are ISO 8601 UTC.

**BookingDetail** is the complete booking representation shared by BOOK-01 (response), BOOK-02 (response), BOOK-05 (each list item) and BOOK-04 (`booking` payload). It combines saved booking details with the location information described below. Every field below is required; nullable fields are explicitly `null` when absent. CP must restrict contact and payout details to the authorized customer and partner processing; they are not public search data.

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
| city | string | Property city looked up through Property using branchId, e.g. New York. |
| countryCode | string (enum: `US`, `CA`) | Property country derived from the bookingId prefix (`US-` or `CA-`); both countries use USD. |
| propertyTimeZone | string | Property IANA time zone looked up through Property using branchId, e.g. America/New_York. |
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
| customerPhone | string | Guest contact phone with international dialing code. |
| customerCountryOfResidence | string | Customer residence supplied by CP. |
| payoutEmail | string | Customer PayPal email for separate return payouts; private partner data. |
| paymentReference | string | Verified PayPal capture reference. |
| payerOrderId | string | CP payment order reference. |
| bookingStatus | string (enum: `PENDING_RECEPTIONIST`, `CONFIRMED`, `CANCELLED`) | Reservation state; separate from payout state. |
| paymentStatus | string (constant: `CAPTURED`) | Derived from verified payment, not a separate booking database column. |
| cancelledBy | string (enum: `CUSTOMER`, `RECEPTIONIST`) or null | Null unless cancelled. |
| returnPayoutStatus | string (enum: `PENDING`, `SUCCEEDED`, `FAILED`) or null | Status of the latest payout attempt; null when no payout is required. |
| returnPayoutReference | string or null | Each payout attempt has its own reference; the booking shows the latest attempt. Preserve the original paymentReference. Null when no payout is required. |
| failureCause | string or null | Failure cause of the latest payout attempt, when available. |
| createdAt | string (timestamp) | UTC booking creation timestamp. |
| updatedAt | string (timestamp) | UTC timestamp of this booking snapshot. |

API/database mapping: `bookingStatus: PENDING_RECEPTIONIST` maps to database `booking.status = PENDING`; `CONFIRMED` and `CANCELLED` map directly. `roomId`, `totalPaid`, `discount`, and `customerCountryOfResidence` map to `room_id`, `total_paid`, `discount_amount`, and `customer_country`. `membershipTier` is read from the linked quote. `reservedQuantity` in the old create response is replaced by `roomQuantity`.

Location sources: `countryCode` comes from the booking ID prefix. PP looks up `city` and `propertyTimeZone` through Property using `branchId` when preparing a response or notice; these three fields are not stored as booking columns. Provider, branch and room names and the branch address remain booking-time snapshots. A saved notice retains the location values included when it was prepared, so delivery retries send the same content. These response fields do not add database columns to the #69 model.

The legacy payout marker `NOT_APPLICABLE` (§6.5) is represented by `null` in BookingDetail. The payment states in §6.4 describe payment processing generally; PP booking snapshots only expose `CAPTURED` after verification.

**BookingError** uses the standard `code`, `message`, `correlationId` strings (§3.5). An inventory failure after verified payment additionally returns `returnPayoutReference` (string) and `returnPayoutStatus` (string enum `PENDING`, `SUCCEEDED`, `FAILED`). A payout reference identifies one payout attempt, not proof that money has arrived. Failed payouts also include `failureCause` (string). The same request retry must return the recorded outcome and must not initiate another payout.

---

## 4. API Overview

The following interfaces are proposed to satisfy the cross-subsystem responsibilities.

The exact paths and methods are design decisions rather than fixed SRS requirements.

| ID | Method | Endpoint | Provider | Consumer |
|---|---|---|---|---|
| SEARCH-01 | POST | `/providers/search` | PP | CP |
| SEARCH-02 | GET | `/providers/{providerId}/rooms` | PP | CP |
| SEARCH-03 | GET | `/rooms/{roomId}` | PP | CP |
| BOOK-00 | POST | `/bookings/quote` | PP | CP |
| BOOK-01 | POST | `/bookings` | PP | CP |
| BOOK-02 | GET | `/bookings/{bookingId}` | PP | CP |
| BOOK-03 | POST | `/bookings/{bookingId}/cancellation-requests` | PP | CP |
| BOOK-04 | POST | `/booking-outcomes` | CP | PP |
| BOOK-05 | GET | `/customers/{customerId}/bookings` | PP | CP |
| RATING-01 | GET | `/providers/{providerId}/ratings` | CP | PP |
| RATING-02 | POST | `/rating-summaries/batch` *(CP proposal)* | CP | PP |
| DISCOUNT-01 | GET | `/rooms/{roomId}/discount-policy` | PP | CP |
| EVENT-01 | POST | `/events/recommendation-requests` | PP | CP |
| EVENT-02 | Socket | `event.recommendations` | PP | CP |

The REST paths above are relative to the corresponding backend's `/partner/v1` base URL.

An additional cross-squad PMS agreement is required for cross-ecosystem services.

---

## 5. API Specifications

### 5.1 SEARCH-01 — Search Accommodation Providers

**Provider:** Provider Portal  
**Consumer:** Customer Portal  
**Method:** POST  
**Endpoint:** `/partner/v1/providers/search`  
**Protocol:** HTTPS REST  
**Authentication:** CP_SERVICE

**Purpose:**

Allow customers to search accommodation providers by destination, keyword, room type, provider category and services.

Provider Portal performs authoritative multi-field Full-Text Search (FTS).

At Medium, room and service filters must support the SRS-required OR semantics.

#### Request Fields

| Field | Type | Required | Description |
|---|---|---|---|
| city | string | Yes | Destination city |
| country | string | Yes | Destination country |
| keyword | string | No | Search keyword |
| providerTypes | string[] | No | Provider classifications |
| roomBedTypes | string[] | No | Bed-type filters |
| services | string[] | No | Requested amenities/services |
| checkIn | string (date) | No | Check-in date |
| checkOut | string (date) | No | Check-out date |
| cursor | string or null | No | Pagination cursor |
| limit | integer | No | Maximum results per page |

#### Example Request

```json
{
  "city": "Hanoi",
  "country": "Vietnam",
  "keyword": "wifi",
  "providerTypes": ["Hotel"],
  "roomBedTypes": ["Double Bed"],
  "services": ["Free WiFi"],
  "checkIn": "2026-12-10",
  "checkOut": "2026-12-12",
  "cursor": null,
  "limit": 20
}
```

#### Response Fields

| Field | Type | Description |
|---|---|---|
| providers | ProviderSummary[] | Matching providers |
| nextCursor | string or null | Next pagination cursor |

**ProviderSummary:**

| Field | Type |
|---|---|
| providerId | string |
| providerName | string |
| accommodationType | string |
| city | string |
| logoUrl | string or null |
| overallRating | number or null |
| startingPricePerNight | Money or null |
| amenities | string[] |
| availableRoomQuantity | integer |
| roomBedTypesOffered | string[] |
| reviewCount | integer |
| comments | CommentSummary[] |

> **CP proposal — pending PP agreement.** PP-SEARCH-S02 requires provider summaries to include **offered room types, rating and comments**, so `roomBedTypesOffered`, `reviewCount` and `comments` are added. PP obtains `overallRating`, `reviewCount` and `comments` from CP through RATING-02.

**CommentSummary** (3 most recent active reviews):

| Field | Type |
|---|---|
| reviewId | string |
| overallScore | integer (1–5) |
| excerpt | string (first 200 characters) |
| reviewerDisplayName | string (masked, e.g. `du***`) |
| createdAt | string (timestamp) |

#### Example Response

```json
{
  "providers": [
    {
      "providerId": "provider-12",
      "providerName": "Example Hotel",
      "accommodationType": "Hotel",
      "city": "Hanoi",
      "logoUrl": "https://example.com/logo.png",
      "overallRating": 4.5,
      "startingPricePerNight": {
        "amount": 500000,
        "currency": "VND"
      },
      "amenities": ["Free WiFi"],
      "availableRoomQuantity": 3,
      "roomBedTypesOffered": ["Double Bed"],
      "reviewCount": 20,
      "comments": [
        {
          "reviewId": "review-11",
          "overallScore": 5,
          "excerpt": "Good stay, friendly staff",
          "reviewerDisplayName": "du***",
          "createdAt": "2026-11-18T09:00:00Z"
        }
      ]
    }
  ],
  "nextCursor": null
}
```

#### Business Rules

- Provider Portal owns search and availability data.
- Search must support case-insensitive keyword behavior.
- Medium requires multi-field FTS.
- Room and service filters must follow the agreed OR semantics.
- Results must support lazy loading.
- Customer Portal displays provider classifications.
- Private provider account data must not be exposed.

The teams must finalize the exact FTS grouping, OR-filter behavior, sorting and pagination rules.

> **CP proposal — pending PP agreement.**

- **FTS fields:** provider name, provider type, bed type names and service names.
- **Filter combination:** values inside one filter (e.g. two `services`) are combined with OR; different filters and the keyword are combined with AND. This matches the SRS example in CP-SEARCH-M01 ("Single Bed Free WiFi Homestay" returns Homestay providers offering Single Bed **and** Free WiFi).

**Related Requirements:** CP-SEARCH-S01/S02, CP-SEARCH-M01/M02/M03, PP-SEARCH-S01/S02, PP-SEARCH-M01/M02.

---

### 5.2 SEARCH-02 — Retrieve Provider Rooms

**Provider:** PP  
**Consumer:** CP  
**Method:** GET  
**Endpoint:** `/partner/v1/providers/{providerId}/rooms`

**Purpose:** Retrieve available room listings belonging to a selected accommodation provider.

#### Request Fields

Path and query parameters:

| Field | Type | Required |
|---|---|---|
| providerId | string | Yes |
| checkIn | string (date) | No |
| checkOut | string (date) | No |
| cursor | string | No |
| limit | integer | No |

#### Response Fields

| Field | Type |
|---|---|
| rooms | RoomSummary[] |
| nextCursor | string or null |

**RoomSummary:**

| Field | Type |
|---|---|
| roomId | string |
| roomName | string |
| bedType | string |
| availableQuantity | integer |
| pricePerNight | Money |
| imageUrls | string[] |
| amenities | string[] |

#### Example Response

```json
{
  "rooms": [
    {
      "roomId": "room-101",
      "roomName": "Deluxe Double",
      "bedType": "Double Bed",
      "availableQuantity": 3,
      "pricePerNight": {
        "amount": 500000,
        "currency": "VND"
      },
      "imageUrls": [
        "https://example.com/room.jpg"
      ],
      "amenities": [
        "Free WiFi",
        "Air Conditioning"
      ]
    }
  ],
  "nextCursor": null
}
```

**Business Rules:**

- Only available rooms should appear when availability filtering is requested.
- Quantity must reflect authoritative provider-side inventory.
- Images and room classifications must match provider records.

**Related Requirements:** CP-SEARCH-S03, PP-SEARCH-S03.

---

### 5.3 SEARCH-03 — Retrieve Room Details

**Provider:** PP  
**Consumer:** CP  
**Method:** GET  
**Endpoint:** `/partner/v1/rooms/{roomId}`

**Purpose:** Retrieve detailed information about a selected room.

#### Request Fields

| Field | Type | Required |
|---|---|---|
| roomId | string | Yes |
| checkIn | string (date) | No |
| checkOut | string (date) | No |

#### Response Fields

| Field | Type |
|---|---|
| roomId | string |
| providerId | string |
| roomName | string |
| bedType | string |
| availableQuantity | integer |
| pricePerNight | Money |
| imageUrls | string[] |
| amenities | string[] |
| discountPolicyId | string or null |
| description | string |
| branchAddress | string |
| city | string |

> **CP proposal — pending PP agreement.** `description`, `branchAddress` and `city` are added so the customer sees where the room is.

#### Example Response

```json
{
  "roomId": "room-101",
  "providerId": "provider-12",
  "roomName": "Deluxe Double",
  "bedType": "Double Bed",
  "availableQuantity": 3,
  "pricePerNight": {
    "amount": 500000,
    "currency": "VND"
  },
  "imageUrls": [
    "https://example.com/room.jpg"
  ],
  "amenities": [
    "Free WiFi"
  ],
  "discountPolicyId": "discount-7"
}
```

---

### 5.3a BOOK-00 — Price Quote and Room Hold

**Provider:** PP<br>
**Consumer:** CP<br>
**Method:** POST<br>
**Endpoint:** `/partner/v1/bookings/quote`<br>
**Authentication:** CP_SERVICE

**Purpose:** PP calculates and locks the price and percentage discount, and holds the requested rooms for 15 minutes before payment. CP pays the returned total; it does not calculate prices using DISCOUNT-01.

#### Request Fields

| Field | Type | Required |
|---|---|---|
| customerId | string | Yes |
| membershipTier | string (enum: `STANDARD`, `PREMIUM`) | Yes |
| roomId | string | Yes |
| checkIn | string (date) | Yes |
| checkOut | string (date) | Yes |
| roomQuantity | integer | Yes |
| adults | integer | Yes |
| children | integer | Yes |

CP supplies membership in the authenticated request. PP trusts the authorized CP service as the membership owner and does not call MEMBER-01. A customer-supplied ID or tier without service authorization is insufficient.

#### Example Request

```json
{
  "customerId": "customer-88",
  "membershipTier": "PREMIUM",
  "roomId": "room-101",
  "checkIn": "2026-12-10",
  "checkOut": "2026-12-12",
  "roomQuantity": 1,
  "adults": 2,
  "children": 0
}
```

#### Response Fields

| Field | Type |
|---|---|
| quoteId | string |
| expiresAt | string (timestamp) |
| nights | integer |
| subtotal | Money |
| discount | Money |
| total | Money |
| discountPolicyId | string or null |
| payeeMerchantId | string |

#### Example Response — 201 Created

```json
{
  "quoteId": "US-00000000-0000-4000-8000-000000000301",
  "expiresAt": "2026-11-28T15:00:00Z",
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
  "discountPolicyId": "discount-7",
  "payeeMerchantId": "PAYPAL-MERCHANT-12"
}
```

#### Business Rules

- Validate `checkOut > checkIn`, positive `roomQuantity` and `adults`, non-negative `children`, and `roomQuantity <= adults + children`. Quantity exceeding guests returns `422 QUANTITY_EXCEEDS_GUESTS`.
- Resolve provider, branch and country from the room listing. Route the quote to that country's booking shard. Quote IDs use a `US-` or `CA-` UUID prefix.
- PP checks overlapping pending/confirmed bookings and live holds over `[checkIn, checkOut)` and saves the quote/hold as one operation, so concurrent requests cannot reserve the same remaining rooms. Held rooms are excluded from availability until expiry or consumption. A new quote replaces that customer's earlier unused hold for the same room.
- Lock the quote's percentage discount and Money values using §3.7. CP charges exactly `total` to `payeeMerchantId` through PayPal, then calls BOOK-01 with `quoteId` and the verified capture reference.
- An expired hold stops reserving inventory; CP must not start a new payment against an expired quote. A consumed quote cannot create a second booking. BOOK-01 defines recovery for payment already captured when the hold expires.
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

**Provider:** PP<br>
**Consumer:** CP<br>
**Method:** POST<br>
**Endpoint:** `/partner/v1/bookings`<br>
**Authentication:** CP_SERVICE

**Purpose:** Create the authoritative reservation after successful PayPal sandbox payment, consuming the quote and reserving inventory for receptionist approval.

#### Request Fields

| Field | Type | Required | Meaning |
|---|---|---|---|
| requestId | string | Yes | Stable identifier reused on retries of this request. |
| quoteId | string | Yes | Quote from BOOK-00; supplies customer, membership, room, dates, guests and price. |
| paymentReference | string | Yes | Successful PayPal capture ID. |
| payerOrderId | string | Yes | CP payment order reference. |
| customerEmail | string | Yes | Contact email for the receptionist. |
| customerPhone | string | Yes | International dialing code and digits. |
| customerCountryOfResidence | string | Yes | Residence supplied by CP. |
| payoutEmail | string | Yes | Customer PayPal email for a separate return payout. |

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
  "customerCountryOfResidence": "United States",
  "payoutEmail": "guest@example.com"
}
```

#### Response Fields

The response is `BookingDetail` (§3.7). A first successful creation returns `201`; an identical retry returns `200` with the original booking identity and no new reservation or charge.

#### Example Response — 201 Created

```json
{
  "bookingId": "US-00000000-0000-4000-8000-000000000900",
  "quoteId": "US-00000000-0000-4000-8000-000000000301",
  "customerId": "customer-88",
  "providerId": "provider-12",
  "providerName": "Example Hotel",
  "branchId": "branch-nyc-1",
  "branchName": "Example Hotel Manhattan",
  "branchAddress": "123 Example Street, New York, NY 10001, USA",
  "city": "New York",
  "countryCode": "US",
  "propertyTimeZone": "America/New_York",
  "roomId": "room-101",
  "roomName": "Deluxe Double",
  "checkIn": "2026-12-10",
  "checkOut": "2026-12-12",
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
  "discountPolicyId": "discount-7",
  "customerEmail": "guest@example.com",
  "customerPhone": "+12125550123",
  "customerCountryOfResidence": "United States",
  "payoutEmail": "guest@example.com",
  "paymentReference": "sandbox-capture-555",
  "payerOrderId": "order-444",
  "bookingStatus": "PENDING_RECEPTIONIST",
  "paymentStatus": "CAPTURED",
  "cancelledBy": null,
  "returnPayoutStatus": null,
  "returnPayoutReference": null,
  "failureCause": null,
  "createdAt": "2026-11-28T14:45:00Z",
  "updatedAt": "2026-11-28T14:45:00Z"
}
```

#### Business Rules

1. CP captures payment before calling BOOK-01. PP verifies the capture, payee, amount and currency through Payment; amount and currency must match the stored quote. Do not trust an unverified payment reference.
2. PP uses the quote once and creates the booking in the same operation, replacing its hold rather than counting both. Concurrent requests cannot book the same remaining rooms.
3. The new reservation is `PENDING_RECEPTIONIST` on the API (`PENDING` in the database). Only receptionist approval changes it to `CONFIRMED`, without another charge. Pending reservations never automatically expire; a quote hold does expire after 15 minutes.
4. Reuse `requestId` when retrying. PP checks for a previous result before checking whether the quote has expired or has already been used. The same ID and same request content returns the original booking; the same ID with different content returns `409 DUPLICATE_REQUEST_CONFLICT`. Each request ID, payment reference and quote ID can create at most one booking. A payment already used by another request returns `409 PAYMENT_ALREADY_USED`.
5. If payment was captured but the hold expired, PP rechecks availability while preventing concurrent requests from taking the same remaining rooms. Expiry alone does not mean the room is gone. If inventory is still available, PP creates the booking at the locked quote price. If inventory is unavailable, PP initiates a separate full return payout and returns `409 ROOM_NOT_AVAILABLE` with the payout tracking reference and actual status. This is not a successful booking and must not be represented as one.
6. When retrying a failed booking after payment, PP uses the quote and original payment reference to find the existing payout and return the recorded outcome without sending money again. A pending payout is not a completed return of money. Authentication, payment-verification and validation failures are reported by their own error codes, not ROOM_NOT_AVAILABLE.
7. PP saves booking changes together with their BOOK-04 notices, sends the notices promptly and retries delivery if CP is unavailable.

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

Other failures: `422 QUOTE_MISMATCH`, `422 PAYMENT_NOT_VERIFIED`, `422 PAYMENT_AMOUNT_MISMATCH`, `409 DUPLICATE_REQUEST_CONFLICT`, `409 PAYMENT_ALREADY_USED`; all use BookingError (§3.7).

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

**Provider:** PP<br>
**Consumer:** CP<br>
**Method:** GET<br>
**Endpoint:** `/partner/v1/bookings/{bookingId}`<br>
**Authentication:** CP_SERVICE

**Purpose:** Retrieve the authoritative booking and actual payout outcome for the authorized customer.

#### Request Fields

| Field | Type | Location | Required |
|---|---|---|---|
| bookingId | string | Path | Yes |
| customerId | string | Query | Yes |

CP verifies the signed-in customer before invoking the partner API; PP verifies service authorization and booking ownership. A bare customerId is not authentication. GET has no JSON request body.

#### Example Request

```http
GET /partner/v1/bookings/US-00000000-0000-4000-8000-000000000900?customerId=customer-88
Authorization: Bearer <CP-service-token>
Accept: application/json
```

#### Response Fields

The response is `BookingDetail` (§3.7). Reservation and payout states are independent.

#### Example Response — 200 OK

```json
{
  "bookingId": "US-00000000-0000-4000-8000-000000000900",
  "quoteId": "US-00000000-0000-4000-8000-000000000301",
  "customerId": "customer-88",
  "providerId": "provider-12",
  "providerName": "Example Hotel",
  "branchId": "branch-nyc-1",
  "branchName": "Example Hotel Manhattan",
  "branchAddress": "123 Example Street, New York, NY 10001, USA",
  "city": "New York",
  "countryCode": "US",
  "propertyTimeZone": "America/New_York",
  "roomId": "room-101",
  "roomName": "Deluxe Double",
  "checkIn": "2026-12-10",
  "checkOut": "2026-12-12",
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
  "discountPolicyId": "discount-7",
  "customerEmail": "guest@example.com",
  "customerPhone": "+12125550123",
  "customerCountryOfResidence": "United States",
  "payoutEmail": "guest@example.com",
  "paymentReference": "sandbox-capture-555",
  "payerOrderId": "order-444",
  "bookingStatus": "CONFIRMED",
  "paymentStatus": "CAPTURED",
  "cancelledBy": null,
  "returnPayoutStatus": null,
  "returnPayoutReference": null,
  "failureCause": null,
  "createdAt": "2026-11-28T14:45:00Z",
  "updatedAt": "2026-11-28T14:50:00Z"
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

**Provider:** PP<br>
**Consumer:** CP<br>
**Method:** GET<br>
**Endpoint:** `/partner/v1/customers/{customerId}/bookings`<br>
**Authentication:** CP_SERVICE

**Purpose:** Supply PP-owned booking data for CP to display Pending & Active, Not Reviewed and Past groups (CP-BOOK-S02).

#### Request Fields

| Field | Type | Location | Required |
|---|---|---|---|
| customerId | string | Path | Yes |
| providerId | string | Query | No; restrict to one provider |
| cursor | string | Query | No; omit for first page |
| limit | integer | Query | No; default 20, positive integer |

GET has no JSON request body. Pass nextCursor unchanged to fetch the next page with the same filters.

#### Example Request

```http
GET /partner/v1/customers/customer-88/bookings?providerId=provider-12&limit=20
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
      "customerId": "customer-88",
      "providerId": "provider-12",
      "providerName": "Example Hotel",
      "branchId": "branch-nyc-1",
      "branchName": "Example Hotel Manhattan",
      "branchAddress": "123 Example Street, New York, NY 10001, USA",
      "city": "New York",
      "countryCode": "US",
      "propertyTimeZone": "America/New_York",
      "roomId": "room-101",
      "roomName": "Deluxe Double",
      "checkIn": "2026-12-10",
      "checkOut": "2026-12-12",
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
      "discountPolicyId": "discount-7",
      "customerEmail": "guest@example.com",
      "customerPhone": "+12125550123",
      "customerCountryOfResidence": "United States",
      "payoutEmail": "guest@example.com",
      "paymentReference": "sandbox-capture-555",
      "payerOrderId": "order-444",
      "bookingStatus": "PENDING_RECEPTIONIST",
      "paymentStatus": "CAPTURED",
      "cancelledBy": null,
      "returnPayoutStatus": null,
      "returnPayoutReference": null,
      "failureCause": null,
      "createdAt": "2026-11-28T14:45:00Z",
      "updatedAt": "2026-11-28T14:45:00Z"
    }
  ],
  "nextCursor": null
}
```

#### Business Rules

- PP is the authoritative booking source. CP may cache BOOK-05 results in its own Redis to improve page loading. This cache is disposable and is not a second authoritative booking database.
- PP sends BOOK-04 promptly after booking/payout changes. CP uses the notice to refresh or invalidate affected cached records/lists, de-duplicates eventId and avoids replacing newer data with older updatedAt values. On a cache miss or when reconciling after missed notices, CP reloads from BOOK-05 or BOOK-02. No booking-cache TTL is prescribed here; the 10-minute rating cache is a different feature.
- Lists span both US and Canada shards when needed, merge in deterministic newest-created-first order with bookingId as tie-break, and use an opaque cursor. nextCursor is null on the final page. Empty results return an empty array.
- Workflow archiving only hides a booking from PP's receptionist work list. It does not cancel it, release rooms or remove it from CP's customer list.
- CP derives review eligibility from the customer's CONFIRMED bookings: the property's local date must be on or after checkIn. Reviews apply to the provider, not a physical room. CP continues to enforce its own review creation/edit/archive rules. A separate review-eligibility API call is not used.
- PP verifies CP service access and the requested customer scope. Customer contact/payout details must not be exposed to another customer.

#### Example Error — 400 Bad Request

```json
{
  "code": "VALIDATION_FAILED",
  "message": "limit must be a positive integer.",
  "correlationId": "req-1001"
}
```

**Related Requirements:** CP-BOOK-S02, CP-RATING-S01, PP-BOOK-S01; D15/D17/D18.

---

### 5.6 BOOK-03 — Customer Cancellation Request

**Provider:** PP<br>
**Consumer:** CP<br>
**Method:** POST<br>
**Endpoint:** `/partner/v1/bookings/{bookingId}/cancellation-requests`<br>
**Authentication:** CP_SERVICE

**Purpose:** Let an authorized customer cancel a booking through Customer Portal. PP cancels the reservation, releases the rooms and starts a separate payout that returns the full amount to the customer.

#### Request Fields

| Field | Type | Location | Required | Description |
|---|---|---|---|---|
| bookingId | string | Path | Yes | Booking to cancel |
| customerId | string | Body | Yes | Customer who owns the booking |
| requestId | string | Body | Yes | CP's unique ID for this cancellation request |
| reason | string or null | Body | No | Free text from the customer |

CP verifies the signed-in customer before calling PP; PP checks service authorization and that `customerId` owns the booking.

#### Example Request

```http
POST /partner/v1/bookings/US-00000000-0000-4000-8000-000000000900/cancellation-requests
Authorization: Bearer <CP-service-token>
Content-Type: application/json
```

```json
{
  "customerId": "customer-88",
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
  "payoutEmail": "guest@example.com",
  "returnPayoutStatus": "PENDING",
  "returnPayoutReference": "US-return-777",
  "failureCause": null,
  "updatedAt": "2026-12-05T09:30:00Z"
}
```

#### Business Rules

1. **Who may cancel, and when.** A customer may cancel a `PENDING_RECEPTIONIST` or `CONFIRMED` booking only **before the check-in date**, i.e. until the day before check-in, in the property's local calendar (`propertyTimeZone`). A receptionist may cancel any time before check-in through the PP website; that path does not use this endpoint.
2. **A receptionist declining a pending booking is a cancellation.** It is recorded as `CANCELLED` with `cancelledBy: RECEPTIONIST` and is repaid the same way.
3. **Full amount back.** The customer always gets back the full `totalPaid`. There are no partial refunds or fees.
4. **Who cancelled is recorded.** Every cancelled booking has `cancelledBy` set to `CUSTOMER` or `RECEPTIONIST`.
5. **Separate payout.** PP returns the money as a separate PayPal payout to `payoutEmail`. It is not a refund of the original payment, which stays recorded under `paymentReference`. The payout starts as `PENDING`; its result arrives later in BOOK-04.
6. **Saved together.** The cancellation, the first payout attempt and the BOOK-04 notice are saved together: either all three are saved or none is.
7. **Repeats.** The same `requestId` with the same body returns the recorded result and never starts a second payout. The same `requestId` with a different body returns `409 DUPLICATE_REQUEST_CONFLICT`.
8. CP must not show a `PENDING` payout as money already returned.

#### Errors

| HTTP | Code | When |
|---|---|---|
| 404 | `BOOKING_NOT_FOUND` | No such booking for this customer |
| 409 | `DUPLICATE_REQUEST_CONFLICT` | `requestId` reused with a different body |
| 422 | `BOOKING_NOT_CANCELLABLE` | On or after the check-in date, or already cancelled |

#### Example Error — 422 Unprocessable Entity

```json
{
  "code": "BOOKING_NOT_CANCELLABLE",
  "message": "Customers can cancel only before the check-in date (2026-12-10).",
  "correlationId": "cancel-100"
}
```

**Related Requirements:** CP-MONEY-M02/M03, PP-MONEY-M02/M03; D06, D19.

---

### 5.7 BOOK-04 — Booking Outcome Notification

**Provider:** CP (receives the request)<br>
**Consumer/Caller:** PP<br>
**Method:** POST<br>
**Endpoint:** `/partner/v1/booking-outcomes`<br>
**Authentication:** PP_SERVICE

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

**ReturnPayout** describes a payout that has no booking. This happens when the customer has paid but the room was taken before the booking was created: BOOK-01 then returns `409 ROOM_NOT_AVAILABLE` with a payout reference, and the payout's result arrives here.

| Field | Type | Description |
|---|---|---|
| returnPayoutReference | string | Same reference BOOK-01 returned in its 409 error. |
| quoteId | string | The quote the customer paid for. |
| paymentReference | string | The original PayPal payment being returned. |
| amount | Money | Full amount returned. |
| status | string (enum: `PENDING`, `SUCCEEDED`, `FAILED`) | Payout result (§6.5). |
| failureCause | string or null | PayPal's reason, when the payout failed. |

#### Example Request

```json
{
  "eventId": "booking-event-1",
  "eventType": "PAYOUT_UPDATED",
  "booking": {
    "bookingId": "US-00000000-0000-4000-8000-000000000900",
    "quoteId": "US-00000000-0000-4000-8000-000000000301",
    "customerId": "customer-88",
    "providerId": "provider-12",
    "providerName": "Example Hotel",
    "branchId": "branch-nyc-1",
    "branchName": "Example Hotel Manhattan",
    "branchAddress": "123 Example Street, New York, NY 10001, USA",
    "city": "New York",
    "countryCode": "US",
    "propertyTimeZone": "America/New_York",
    "roomId": "room-101",
    "roomName": "Deluxe Double",
    "checkIn": "2026-12-10",
    "checkOut": "2026-12-12",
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
    "discountPolicyId": "discount-7",
    "customerEmail": "guest@example.com",
    "customerPhone": "+12125550123",
    "customerCountryOfResidence": "United States",
    "payoutEmail": "guest@example.com",
    "paymentReference": "sandbox-capture-555",
    "payerOrderId": "order-444",
    "bookingStatus": "CANCELLED",
    "paymentStatus": "CAPTURED",
    "cancelledBy": "CUSTOMER",
    "returnPayoutStatus": "FAILED",
    "returnPayoutReference": "US-return-777",
    "failureCause": "Sandbox destination rejected",
    "createdAt": "2026-11-28T14:45:00Z",
    "updatedAt": "2026-11-28T14:55:00Z"
  },
  "returnPayout": null,
  "occurredAt": "2026-11-28T14:55:00Z"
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
    "failureCause": null
  },
  "occurredAt": "2026-11-28T15:10:00Z"
}
```

#### Response Fields

| Field | Type |
|---|---|
| accepted | boolean |
| eventId | string |

#### Example Response — 200 OK

```json
{
  "accepted": true,
  "eventId": "booking-event-1"
}
```

#### Business Rules

- **Save first, then send right away.** PP saves each notice together with the change it reports, then sends it immediately, because CP keeps its booking cache up to date from these notices. Either both are saved or neither is.
- **Retries.** If CP does not answer with `200`, or does not answer in time, PP sends the same notice again after 10 s, 30 s, 1 min, 2 min, 5 min, 10 min, 30 min, 1 h and 2 h: up to 10 tries in total. Every retry reuses the saved `eventId` and the unchanged payload. A timeout counts as not delivered.
- **After 10 failed tries** PP stops and marks the notice as not delivered, on a list the PP team checks. When a booking exists, CP can still read its current state with BOOK-02 or BOOK-05. When `booking` is `null` (a payout with no booking), those endpoints do not show the payout: the PP team contacts the CP team with the `quoteId` and `returnPayoutReference` so both sides can match the payout and its result.
- CP acknowledges after safely accepting the notice, de-duplicates eventId, and refreshes or invalidates the relevant Redis cache. Repeat delivery returns accepted true without repeating customer notifications. Older booking.updatedAt snapshots must not overwrite newer cached data.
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

**Provider:** CP  
**Consumer:** PP  
**Method:** GET  
**Endpoint:** `/partner/v1/providers/{providerId}/ratings`

**Purpose:**

Allow Provider Portal to retrieve Customer Portal's authoritative rating statistics and comments for an accommodation provider.

#### Request Fields

| Field | Type | Required |
|---|---|---|
| providerId | string | Yes |
| includeComments | boolean | No |
| includeSubcategories | boolean | No |
| includePresetFeedback | boolean | No |
| cursor | string or null | No |
| limit | integer | No |

#### Response Fields

| Field | Type |
|---|---|
| providerId | string |
| reviewCount | integer |
| overall | RatingAggregate |
| subcategories | object |
| presetFeedback | object[] |
| comments | object[] |
| nextCursor | string or null |

**RatingAggregate:**

| Field | Type |
|---|---|
| average | number |
| ratingCount | integer |

**PresetFeedback entry:**

| Field | Type |
|---|---|
| subcategory | string |
| optionId | string |
| starGroup | string (`1-2`, `3`, `4-5`) *(CP proposal)* |
| label | string *(CP proposal — PP needs the text to display the option)* |
| count | integer |
| percentage | number |

#### Example Response

```json
{
  "providerId": "provider-12",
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
      "count": 12,
      "percentage": 60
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

#### Business Rules

- CP calculates and owns all authoritative rating statistics.
- PP retrieves and displays CP's calculated results.
- Overall rating is independently entered on a 1–5 scale.
- Overall is not calculated from the subcategories.
- Medium supports Service, Friendliness and Room subcategories.
- Each subcategory has a 1–5 rating scale.
- Each applicable star group has two preset feedback options.
- A customer may select zero, one or both applicable options.
- CP returns the counts and percentages for preset feedback.
- Archived reviews must be excluded from ordinary active statistics.
- Real-time rating synchronization is not required.

The exact aggregation formulas, rounding and percentage denominators must be agreed.

> **CP proposal — pending PP agreement.**

- **Percentage denominator:** `percentage = count of reviews that selected the option / number of reviews that rated that subcategory × 100`.
- **Reviewer display:** registration has no name field, so `reviewerDisplayName` is the first 2 characters of the email local part + `***`. No email or phone is returned.

---

### 5.9a RATING-02 — Rating Summaries for Many Providers

> **CP proposal — pending PP agreement.**

**Provider:** CP
**Consumer:** PP
**Method:** POST
**Endpoint:** `/partner/v1/rating-summaries/batch`

**Purpose:** SEARCH-01 returns rating and comments for every provider (PP-SEARCH-S02), and EVENT-02 needs ratings to pick the top two (PP-EVENT-S02). Ratings are owned by CP and must not be recalculated by PP (PP-RATING-S01), so PP requests them for many providers in one call.

#### Request Fields

| Field | Type | Required |
|---|---|---|
| providerIds | string[] (max 50) | Yes |

#### Response Fields

| Field | Type |
|---|---|
| summaries | object[] |
| summaries[].providerId | string |
| summaries[].overallRating | number or null |
| summaries[].reviewCount | integer |
| summaries[].comments | CommentSummary[] (3 most recent) |

Providers without reviews return `overallRating: null`, `reviewCount: 0`, `comments: []`.

**Related Requirements:** PP-SEARCH-S02, PP-EVENT-S02, PP-RATING-S01.

**Related Requirements:** CP-RATING-M01/M02/M03, PP-RATING-S01/M01.

---

### 5.10 DISCOUNT-01 — Retrieve Room Premium Discount Policy

**Provider:** PP  
**Consumer:** CP  
**Method:** GET  
**Endpoint:** `/partner/v1/rooms/{roomId}/discount-policy`

**Purpose:** Retrieve the Premium discount package assigned to a selected room.

#### Request Fields

| Field | Type | Required |
|---|---|---|
| roomId | string | Yes |
| bookingAt | string (timestamp) | No |

#### Response Fields

| Field | Type |
|---|---|
| roomId | string |
| policyId | string or null |
| active | boolean |
| eligibleMembership | string or null |
| discountType | string or null |
| discountValue | number or null |
| validFrom | string or null |
| validUntil | string or null |

#### Example Response

```json
{
  "roomId": "room-101",
  "policyId": "discount-7",
  "active": true,
  "eligibleMembership": "PREMIUM",
  "discountType": "PERCENT",
  "discountValue": 10,
  "validFrom": "2026-11-01T00:00:00Z",
  "validUntil": null
}
```

#### Business Rules

- PP creates and manages room discount packages.
- PP selects the policy applicable to each room.
- An eligible Premium customer receives the applicable discount.
- A discount remains effective until its program is cancelled, subject to the agreed policy rules.
- CP must use the correct discount when displaying prices and initiating payment.
- Both teams must agree on rounding, eligibility timing and treatment of existing bookings after policy changes.

The example percentage is illustrative.

**Related Requirements:** PP-DISCOUNT-S01/S02.

---

### 5.12 EVENT-01 — Request Regional Event Recommendations

**Provider:** PP  
**Consumer:** CP  
**Method:** POST  
**Endpoint:** `/partner/v1/events/recommendation-requests`  
**Protocol:** Authorized HTTPS REST

**Purpose:**

Customer Portal supplies regional event and city information to Provider Portal.

Provider Portal identifies the two most highly rated accommodation providers in the selected city.

At Medium, the recommendation result must be sent through a real-time Socket message.

#### Request Fields

| Field | Type |
|---|---|
| eventId | string |
| eventName | string |
| city | string |
| country | string |
| startsAt | string (timestamp) |
| endsAt | string (timestamp) |
| searchUrl | string |
| requestedAt | string (timestamp) |

#### Example Request

```json
{
  "eventId": "event-88",
  "eventName": "Example City Festival",
  "city": "Hanoi",
  "country": "Vietnam",
  "startsAt": "2027-02-20T00:00:00Z",
  "endsAt": "2027-02-22T00:00:00Z",
  "searchUrl": "https://example.com/search?city=Hanoi",
  "requestedAt": "2026-11-20T08:00:00Z"
}
```

#### Response Fields

| Field | Type |
|---|---|
| accepted | boolean |
| eventId | string |
| requestId | string |

#### Example Response

```json
{
  "accepted": true,
  "eventId": "event-88",
  "requestId": "event-request-100"
}
```

The REST response acknowledges that the request was accepted. It is not a replacement for the required real-time Socket recommendation response.

**Related Requirements:** CP-EVENT-M01/M02, PP-EVENT-S01/M01.

---

### 5.13 EVENT-02 — Real-Time Event Recommendation Message

**Provider/Publisher:** PP  
**Consumer/Receiver:** CP  
**Protocol:** Real-time Socket  
**Proposed Socket Event:** `event.recommendations`

**Purpose:**

Provider Portal sends accommodation recommendations for a favorited regional event.

Customer Portal then displays a real-time in-app notification to the eligible customer.

#### Message Fields

| Field | Type |
|---|---|
| eventId | string |
| requestId | string |
| city | string |
| country | string |
| providers | EventProvider[] |
| searchUrl | string |
| generatedAt | string (timestamp) |

**EventProvider:**

| Field | Type |
|---|---|
| providerId | string |
| providerName | string |
| accommodationType | string |
| logoUrl | string or null |
| overallRating | number |
| pricePerNight | Money |

#### Example Socket Payload

```json
{
  "eventId": "event-88",
  "requestId": "event-request-100",
  "city": "Hanoi",
  "country": "Vietnam",
  "providers": [
    {
      "providerId": "provider-12",
      "providerName": "Example Hotel",
      "accommodationType": "Hotel",
      "logoUrl": "https://example.com/logo1.png",
      "overallRating": 4.5,
      "pricePerNight": {
        "amount": 500000,
        "currency": "VND"
      }
    },
    {
      "providerId": "provider-13",
      "providerName": "Sample Hostel",
      "accommodationType": "Hostel",
      "logoUrl": "https://example.com/logo2.png",
      "overallRating": 4.4,
      "pricePerNight": {
        "amount": 280000,
        "currency": "VND"
      }
    }
  ],
  "searchUrl": "https://example.com/search?city=Hanoi",
  "generatedAt": "2026-11-20T08:00:01Z"
}
```

#### Business Rules

1. CP owns regional events and their administrative data.
2. CP owns customer event favorites.
3. Only active Premium customers may favorite events.
4. PP retrieves the two most highly rated accommodation providers in the event's city.
5. PP returns the recommendation through a real-time Socket message.
6. CP displays the event information, city, recommendations and search link.
7. CP must ensure notifications reach only eligible customers associated with the relevant event.
8. The search link opens CP's accommodation search interface for the event city.

The teams must agree on:

- Socket endpoint and connection ownership.
- Authentication for the connection.
- Event and request correlation.
- Delivery acknowledgements.
- Reconnection behavior.
- Rules for handling fewer than two available providers.
- Provider rating tie-breaking.

> **CP proposal — pending PP agreement.**

- **Connection ownership:** PP runs the socket server; CP's backend connects as the client and forwards notifications to the customer's browser.
- **Correlation:** PP copies the `requestId` returned by EVENT-01 into the socket message.
- **Ranking:** highest `overallRating` → more `reviewCount` → lower `pricePerNight`. Providers without reviews rank last. If fewer than two providers exist in the city, `providers` contains only those found (possibly empty).

**Related Requirements:** CP-EVENT-M01/M02/M03, PP-EVENT-S01/S02/M01.

---

## 6. Medium Payment Workflow

The following describes the payment workflow required at Medium.

### 6.1 Successful Booking

1. CP calls BOOK-00. PP checks availability in the branch-country shard, locks the price/discount and holds rooms for 15 minutes.
2. CP displays the quote and captures its exact USD total to the returned PayPal payee.
3. CP calls BOOK-01 with quoteId, requestId, capture/order references and contact/payout fields.
4. PP verifies payment through Payment, atomically consumes the quote and creates the pending booking. An identical retry returns the original booking without another charge or reservation.
5. The receptionist approves; PP changes the booking to CONFIRMED and saves its BOOK-04 notice in the same transaction.
6. PP sends BOOK-04 to CP. CP updates/invalidates its Redis cache and displays the actual confirmation; the customer receives the required confirmation.

Only the receptionist approves a booking, and approval never charges again. Quote holds expire; pending bookings do not. If verified payment is followed by unavailable inventory, BOOK-01 returns 409 ROOM_NOT_AVAILABLE with the separate return-payout reference and actual status; a pending payout must not be displayed as completed.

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

### 6.3 Proposed Booking States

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

1. A payout is created as `PENDING` when a paid booking is cancelled, or when a paid booking cannot be created (BOOK-01 `409 ROOM_NOT_AVAILABLE`). It is saved first and sent to PayPal right after, so `PENDING` covers both "not yet sent" and "sent, waiting for the result".
2. PayPal sends PP a signed message with the result. PP checks the signature, then sets `SUCCEEDED` or `FAILED`. A repeated message changes nothing.
3. If PayPal has not answered after 10 minutes, PP asks PayPal for the result once.
4. Every change is reported to CP with BOOK-04 (`PAYOUT_UPDATED`).
5. `SUCCEEDED` and `FAILED` are final for that attempt. After a failure, a receptionist can start a new attempt from the PP website; PP never retries a payout automatically, so money is never sent twice. Each attempt has its own `returnPayoutReference`; `BookingDetail` always shows the latest attempt.

---

## 7. Security and Validation

### 7.1 Partner API Authentication

All Medium REST integration endpoints and the live WebSocket/STOMP connection (`EVENT-02`) must authenticate the calling partner backend.

The receiving subsystem must reject unauthorized or untrusted requests.

Agreed security controls:

- **HTTPS for all traffic:** Both portals run on public servers with real web addresses and free trusted certificates (e.g. via a front-door server such as Caddy or Nginx).
- **Signed short-lived passes:** Service-to-service authentication using asymmetric JWTs (§3.3).
- **Role/scope validation:** Verify `CP_SERVICE` / `PP_SERVICE` claims.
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
- Review eligibility.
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
| TEST-19 | Request event recommendations | PP returns two providers through Socket |
| TEST-20 | Display event notification | CP displays recommendation and search link |
| TEST-21 | Access PMS without entitlement | Access denied |

The tests should use the actual partner subsystem at Medium rather than relying only on standalone mocks.

---

## 10. Pending Decisions

The following decisions are not fixed by the SRS and must be confirmed by both teams before the contract is considered final.

- [ ] CP and PP team leads identified.
- [x] Integration level selected: Medium.
- [x] Backend architecture selected: Modular Monolith.
- [ ] Frontend architecture choices recorded separately.
- [ ] Two service countries confirmed.
- [ ] REST endpoint paths and HTTP methods approved.
- [ ] Request and response field names approved.
- [ ] Required versus optional JSON fields confirmed.
- [ ] Authentication and service credential strategy agreed.
- [ ] Error codes and failure responses agreed.
- [ ] Search filters and OR semantics clarified.
- [ ] Pagination and lazy-loading rules agreed.
- [x] Booking date/timezone handling documented in §3.7 (property-local dates; UTC timestamps).
- [x] S4 USD quote calculation and rounding documented in §3.7; CP pays the returned total.
- [ ] Booking and cancellation state transitions confirmed.
- [ ] Payment reference verification agreed.
- [ ] Separate Medium payout/transfer mechanism agreed.
- [x] Successful payment followed by unavailable inventory: automatic return payout and 409 ROOM_NOT_AVAILABLE (§5.4).
- [ ] Rating aggregation and percentage formulas approved.
- [ ] Discount calculation and eligibility timing agreed.
- [ ] Socket endpoint, events and delivery rules approved.
- [ ] PMS integration ownership and external contract agreed.
- [ ] CP team has reviewed the contract.
- [ ] PP team has reviewed the contract.
- [ ] Final agreed version committed to GitHub.

---

## 11. Approval Record

| Role | Reviewer | Approval Status | Date |
|---|---|---|---|
| Customer Portal Team Lead | TBD | Pending | TBD |
| Provider Portal Team Lead | TBD | Pending | TBD |
| Squad Integration Reviewer | TBD | Pending | TBD |

Once both teams have reviewed the APIs and agreed on the interfaces, this document can be updated from Draft to Approved.

---

## 12. Version History

| Version | Date | Description |
|---|---|---|
| 0.1 | 20 Nov 2026 | Initial proposed API Contract covering multiple achievement levels |
| 0.2 | 20 Nov 2026 | Revised contract targeting Medium integration and Modular Monolith backend architecture |

---

## 13. Important Notes

1. The purpose of this document is to define the communication contract between Customer Portal and Provider Portal.
2. The selected integration level is Medium.
3. The selected backend architecture is Modular Monolith.
4. Partner service communication uses authorized REST APIs, except where feature-specific requirements prescribe otherwise.
5. Medium regional event recommendations require real-time Socket messages.
6. Kafka request/response integration and escrow payment are not included as selected Medium implementations.
7. Authentication, registration and other internal APIs remain the responsibility of each subsystem unless needed for partner integration.
8. The endpoint paths, JSON field names, status enums and examples in this document are proposed designs and require agreement from both teams.
9. The shared PMS requires a separate cross-squad integration agreement.
10. Both teams must follow the approved version of the API Contract during implementation.

**End of Document**
