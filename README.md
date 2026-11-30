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
  "amount": 500000,
  "currency": "VND"
}
```

For this draft, amounts are expressed in currency units. Currency precision and rounding rules require team agreement.

### 3.3 Authentication and Authorization

Medium integration requires authenticated and authorized communication between the actual CP and PP backends.

**Proposed implementation:**

```http
Authorization: Bearer <service-token>
```

The service token is issued or configured for an authorized backend service, not for an arbitrary end user.

Proposed roles:

| Role | Description |
|---|---|
| CP_SERVICE | Authorized Customer Portal backend |
| PP_SERVICE | Authorized Provider Portal backend |

Each backend must verify the token and permissions before processing partner requests.

A customer ID in the request body is not sufficient proof of authentication or authorization.

The final token format, signing mechanism, expiry, validation rules and credential rotation must be agreed between the teams.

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

Proposed error schema:

| Field | Type | Description |
|---|---|---|
| code | string | Machine-readable error code |
| message | string | Human-readable description |
| correlationId | string | Identifier for tracing the request |

Example:

```json
{
  "code": "ROOM_NOT_AVAILABLE",
  "message": "The selected room is not available",
  "correlationId": "req-1001"
}
```

Proposed error status codes:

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

Both teams must agree on the final error codes before implementation.

### 3.6 Allowed Classification Values

> **CP proposal — pending PP agreement.** The two SRS files list different services, so both lists are merged so that neither team misses a requirement.

| Field | Allowed values | Source |
|---|---|---|
| Provider type (`providerTypes`, `accommodationType`) | `Resort`, `Hotel`, `Motel/Hostel`, `Homestay` | PP §2.3, PP-SEARCH-S01 |
| Bed type (`roomBedTypes`, `bedType`) | `Bunk Bed`, `Single/Twin Bed`, `Double Bed` | CP-SEARCH-S01 |
| Services (`services`, `amenities`) | `Free WiFi`, `Private Bathroom`, `Air-conditioning`, `Facilities for Disabled Guests`, `Kitchen`, `Washing Machine`, `Pets Allowed` | CP-SEARCH-S02 + PP-ROOM-S06 |

Values are case-sensitive exact strings in requests and responses.

---

## 4. API Overview

The following interfaces are proposed to satisfy the cross-subsystem responsibilities.

The exact paths and methods are design decisions rather than fixed SRS requirements.

| ID | Method | Endpoint | Provider | Consumer |
|---|---|---|---|---|
| SEARCH-01 | POST | `/providers/search` | PP | CP |
| SEARCH-02 | GET | `/branches/{branchId}/rooms` | PP | CP |
| SEARCH-03 | GET | `/rooms/{roomId}` | PP | CP |
| BOOK-00 | POST | `/bookings/quote` *(CP proposal)* | PP | CP |
| BOOK-01 | POST | `/bookings` | PP | CP |
| BOOK-02 | GET | `/bookings/{bookingId}` | PP | CP |
| BOOK-03 | POST | `/bookings/{bookingId}/cancellation-requests` | PP | CP |
| BOOK-04 | POST | `/booking-outcomes` | CP | PP |
| BOOK-05 | GET | `/customers/{customerId}/bookings` *(CP proposal)* | PP | CP |
| REVIEW-01 | POST | `/reviews/eligibility-check` | PP | CP |
| RATING-01 | GET | `/providers/{providerId}/ratings` | CP | PP |
| RATING-02 | POST | `/rating-summaries/batch` | CP | PP |
| DISCOUNT-01 | GET | `/rooms/{roomId}/discount-policy` | PP | CP |
| MEMBER-01 | GET | `/customers/{customerId}/membership` | CP | PP |
| EVENT-01 | POST | `/events/recommendation-requests` | PP | CP |
| EVENT-02 | Socket | `/topic/event.recommendations` | PP | CP |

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
  "city": "Boston",
  "country": "US",
  "keyword": "wifi",
  "providerTypes": ["HOTEL"],
  "roomBedTypes": ["DOUBLE_BED"],
  "services": ["FREE_WIFI"],
  "checkIn": "2026-12-10",
  "checkOut": "2026-12-12",
  "cursor": null,
  "limit": 20
}
```

#### Response Fields

| Field | Type | Description |
|---|---|---|
| providers | ProviderSummary[] | Matching results, one per branch |
| nextCursor | string or null | Send it back as `cursor` to get the next page; `null` on the last page |

**ProviderSummary** (also used by EVENT-02):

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
| overallRating | number or null | Provider's rating from CP, all branches together |
| reviewCount | integer or null | Number of active reviews for the provider, from CP |
| startingPricePerNight | Money | Cheapest matching room at the branch, before any discount |
| amenities | string[] | Service codes offered by the branch's matching rooms |
| availableRoomQuantity | integer | Total across the branch's matching rooms: rooms free for the whole stay, or all rooms when no dates are sent |
| roomBedTypesOffered | string[] | Bed type codes offered by the branch's matching rooms |

`amenities`, `availableRoomQuantity` and `roomBedTypesOffered` are totals for the branch, not details of individual rooms. PP-SEARCH-S02 requires quantity, services and offered room types in the summary.

**Review comments are not included (D14).** CP already owns every review and comment, so sending them from CP to PP and back to CP would only add delay and a second copy. CP adds its own comments to the results it displays, using `providerId`. PP-SEARCH-S02 lists comments among the data PP returns, so both teams are asking the lecturer whether CP may add them instead. If the answer is no, PP will return them.

#### Example Response

```json
{
  "providers": [
    {
      "providerId": "provider-12",
      "providerName": "Example Hotel",
      "branchId": "branch-03",
      "branchName": "Back Bay",
      "branchAddress": "100 Example Street",
      "accommodationType": "HOTEL",
      "city": "Boston",
      "country": "US",
      "logoUrl": "https://example.com/logo.png",
      "overallRating": 4.5,
      "reviewCount": 20,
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
- **FTS fields:** provider name, provider type, bed type names and service names.
- **Filter combination (D10):** values inside one filter (e.g. two `services`) are combined with OR; different filters and the keyword are combined with AND. This matches the SRS example in PP-SEARCH-M01 ("Single Bed Free WiFi Homestay" returns Homestay providers offering Single Bed **and** Free WiFi).
- **Branches:** a provider with two matching branches in the city appears twice, once per `branchId`. Both results show the same rating, because CP rates the whole provider.
- **Availability (D11):** a room is taken by a pending or confirmed booking, or by a quote hold that has not expired. The check-out day is free. When dates are sent, only branches with at least one matching free room are returned.
- **Paging (D12):** 20 results per page by default, at most 50. CP sends `nextCursor` back unchanged with the same filters and dates. `nextCursor` is `null` on the last page. An invalid `cursor` or `limit` returns `400 VALIDATION_FAILED`.
- **Ratings (D13):** PP gets `overallRating` and `reviewCount` through RATING-02 and keeps each answer for 10 minutes. A provider with no reviews has `overallRating: null` and `reviewCount: 0`. If CP cannot be reached and PP has no saved answer, both are `null` and the search still succeeds.
- Customer Portal displays provider classifications.
- Private provider account data must not be exposed.

**Related Requirements:** CP-SEARCH-S01/S02, CP-SEARCH-M01/M02/M03, PP-SEARCH-S01/S02, PP-SEARCH-M01/M02.

---

### 5.2 SEARCH-02 — Retrieve Branch Rooms

**Provider:** PP  
**Consumer:** CP  
**Method:** GET  
**Endpoint:** `/partner/v1/branches/{branchId}/rooms`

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
GET /partner/v1/branches/branch-03/rooms?checkIn=2026-12-10&checkOut=2026-12-12&limit=20
Authorization: Bearer <CP-service-token>
Accept: application/json
```

The same path and query values as JSON (a GET request has no body):

```json
{
  "branchId": "branch-03",
  "checkIn": "2026-12-10",
  "checkOut": "2026-12-12",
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
      "roomId": "room-101",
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
- An unknown `branchId` returns HTTP `404`.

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

> **CP proposal — pending PP agreement.** This closes the "Important integration decision" in BOOK-01: a payment can no longer succeed for a room that has just been taken.

**Provider:** PP
**Consumer:** CP
**Method:** POST
**Endpoint:** `/partner/v1/bookings/quote`

**Purpose:** Before payment, PP calculates the amount to charge (including any Premium discount from DISCOUNT-01) and **holds the requested rooms for 15 minutes** while the customer pays.

#### Request Fields

| Field | Type | Required |
|---|---|---|
| customerId | string | Yes |
| roomId | string | Yes |
| checkIn | string (date) | Yes |
| checkOut | string (date) | Yes |
| roomQuantity | integer | Yes |
| adults | integer | Yes |
| children | integer | Yes |

PP verifies membership through MEMBER-01.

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

#### Example Response

```json
{
  "quoteId": "quote-301",
  "expiresAt": "2026-11-20T08:15:00Z",
  "nights": 2,
  "subtotal": { "amount": 1000000, "currency": "VND" },
  "discount": { "amount": 100000, "currency": "VND" },
  "total": { "amount": 900000, "currency": "VND" },
  "discountPolicyId": "discount-7",
  "payeeMerchantId": "PAYPAL-MERCHANT-12"
}
```

#### Business Rules

- `roomQuantity <= adults + children`, otherwise rejected.
- Held rooms are excluded from `availableQuantity` until the quote expires or is used.
- CP charges exactly `total` to `payeeMerchantId` through the PayPal sandbox, then calls BOOK-01 with `quoteId`.
- If the quote expires after payment but before BOOK-01: **pending decision**.

**Related Requirements:** PP-DISCOUNT-S01/S02, CP-MONEY-M01, PP-MONEY-M01.

---

### 5.4 BOOK-01 — Create Booking

**Provider:** PP  
**Consumer:** CP  
**Method:** POST  
**Endpoint:** `/partner/v1/bookings`

**Purpose:**

Allow Customer Portal to create a reservation in Provider Portal after a successful Medium-level sandbox payment.

Provider Portal owns the authoritative reservation and inventory.

#### Request Fields

| Field | Type | Required | Description |
|---|---|---|---|
| requestId | string | Yes | Unique request identifier |
| customerId | string | Yes | Customer identifier |
| membershipTier | string | Yes | STANDARD or PREMIUM |
| providerId | string | Yes | Accommodation provider |
| roomId | string | Yes | Selected room |
| checkIn | string (date) | Yes | Check-in date |
| checkOut | string (date) | Yes | Check-out date |
| roomQuantity | integer | Yes | Number of rooms |
| adults | integer | Yes | Number of adults |
| children | integer | Yes | Number of children |
| paymentReference | string | Yes | Successful sandbox payment reference |
| payerOrderId | string | Yes | CP payment order reference |
| discountPolicyId | string or null | No | Selected discount policy |
| quoteId | string | Yes | Quote from BOOK-00 *(CP proposal)* |
| customerEmail | string | Yes | Contact for the receptionist *(CP proposal)* |
| customerPhone | string | Yes | International dialing code + digits *(CP proposal)* |
| customerCountryOfResidence | string | Yes | As registered *(CP proposal)* |
| payoutEmail | string | Yes | Customer's PayPal email for return payouts *(CP proposal)* |

> **CP proposal — pending PP agreement.** PP-MONEY-M02 requires a separate provider-to-customer payout on cancellation, so PP needs the customer's payout destination. With the PayPal sandbox, PayPal Payouts sends money to an email address. Customer registration has no name field (CP §2.1); birthday and passport number are not sent (BE-M05). Payment sandbox: **PayPal**.

#### Example Request

```json
{
  "requestId": "req-1001",
  "customerId": "customer-88",
  "membershipTier": "PREMIUM",
  "providerId": "provider-12",
  "roomId": "room-101",
  "checkIn": "2026-12-10",
  "checkOut": "2026-12-12",
  "roomQuantity": 1,
  "adults": 2,
  "children": 0,
  "paymentReference": "sandbox-pay-555",
  "payerOrderId": "order-444",
  "discountPolicyId": "discount-7",
  "quoteId": "quote-301",
  "customerEmail": "duy@example.com",
  "customerPhone": "+84901234567",
  "customerCountryOfResidence": "Vietnam",
  "payoutEmail": "duy@example.com"
}
```

#### Response Fields

| Field | Type |
|---|---|
| bookingId | string |
| bookingStatus | string |
| reservedQuantity | integer |
| paymentStatus | string |
| createdAt | string (timestamp) |

#### Example Response

```json
{
  "bookingId": "booking-900",
  "bookingStatus": "PENDING_RECEPTIONIST",
  "reservedQuantity": 1,
  "paymentStatus": "CAPTURED",
  "createdAt": "2026-11-20T08:00:00Z"
}
```

#### Business Rules

1. Customer Portal initiates payment through a third-party sandbox.
2. Payment must succeed before CP sends the booking request.
3. Provider Portal validates the payment reference and booking information.
4. Provider Portal creates the reservation and reserves the requested quantity.
5. The booking remains pending until receptionist approval.
6. Only the receptionist can approve the booking.
7. Receptionist approval must not charge the customer again.
8. Pending reservations do not automatically expire under the Simplex booking rule retained at Medium.

The following validation is mandatory:

```text
roomQuantity <= adults + children
```

Provider Portal must also prevent invalid inventory allocation and overbooking.

**Important integration decision:** The teams must agree on how to handle a payment that succeeds but cannot subsequently be converted into a reservation because inventory becomes unavailable.

**Related Requirements:** CP-BOOK-S01/S02, CP-MONEY-M01, PP-BOOK-S01/S02, PP-MONEY-M01.

---

### 5.5 BOOK-02 — Retrieve Booking Status

**Provider:** PP  
**Consumer:** CP  
**Method:** GET  
**Endpoint:** `/partner/v1/bookings/{bookingId}`

**Purpose:** Allow Customer Portal to retrieve the authoritative booking and monetary outcome.

#### Request Fields

| Field | Type | Required |
|---|---|---|
| bookingId | string | Yes |
| customerId | string | Yes |

The customer identity and scope must be verified, not blindly trusted.

#### Response Fields

| Field | Type |
|---|---|
| bookingId | string |
| bookingStatus | string |
| paymentStatus | string |
| returnPayoutStatus | string or null |
| returnPayoutReference | string or null |
| checkIn | string (date) |
| checkOut | string (date) |
| roomQuantity | integer |
| updatedAt | string (timestamp) |

#### Example Response

```json
{
  "bookingId": "booking-900",
  "bookingStatus": "CONFIRMED",
  "paymentStatus": "CAPTURED",
  "returnPayoutStatus": null,
  "returnPayoutReference": null,
  "checkIn": "2026-12-10",
  "checkOut": "2026-12-12",
  "roomQuantity": 1,
  "updatedAt": "2026-11-20T08:05:00Z"
}
```

#### Business Rules

Reservation status and payment status must remain separate.

A confirmed reservation does not imply that a cancellation payout has occurred.

Customer Portal must use authoritative booking information to display the required booking lists.

---

### 5.5a BOOK-05 — List Bookings of a Customer

> **CP proposal — pending PP agreement.**

**Provider:** PP
**Consumer:** CP
**Method:** GET
**Endpoint:** `/partner/v1/customers/{customerId}/bookings`

**Purpose:** CP displays bookings in three groups — Pending & Active, Not Reviewed, Past (CP-BOOK-S02). CP keeps a local copy updated by BOOK-04 and uses this endpoint to re-sync from PP's authoritative data.

#### Request Fields

| Field | Type | Required |
|---|---|---|
| customerId | string | Yes |
| cursor | string or null | No |
| limit | integer | No |

#### Response Fields

| Field | Type |
|---|---|
| bookings | BookingStatusResponse[] (same fields as BOOK-02, plus providerId, providerName, roomId, roomName) |
| nextCursor | string or null |

**Related Requirements:** CP-BOOK-S02.

---

### 5.6 BOOK-03 — Customer Cancellation Request

**Provider:** PP  
**Consumer:** CP  
**Method:** POST  
**Endpoint:** `/partner/v1/bookings/{bookingId}/cancellation-requests`

**Purpose:**

Allow an authorized customer to request cancellation of a booking through Customer Portal.

The actual reservation cancellation and provider-side monetary operation are handled by Provider Portal.

#### Request Fields

| Field | Type | Required |
|---|---|---|
| bookingId | string | Yes |
| customerId | string | Yes |
| requestId | string | Yes |
| reason | string or null | No |

#### Example Request

```json
{
  "bookingId": "booking-900",
  "customerId": "customer-88",
  "requestId": "cancel-100",
  "reason": "Change of plans"
}
```

#### Response Fields

| Field | Type |
|---|---|
| bookingId | string |
| cancellationRequestStatus | string |
| bookingStatus | string |
| returnPayoutStatus | string or null |
| returnPayoutReference | string or null |

#### Example Response

```json
{
  "bookingId": "booking-900",
  "cancellationRequestStatus": "ACCEPTED",
  "bookingStatus": "CANCELLED",
  "returnPayoutStatus": "PENDING",
  "returnPayoutReference": "return-777"
}
```

#### Business Rules

- CP submits the authorized cancellation request.
- PP performs the beneficiary-side reservation cancellation.
- Reserved inventory is released according to PP's booking rules.
- For a paid booking, PP initiates a separate sandbox provider-to-customer payout/transfer.
- This payment is distinct from the original captured payment.
- The operation must preserve original payment and return-payout references.
- Customer Portal must not treat a pending payout as a completed return of money.

> **CP proposal — pending PP agreement.** A customer may cancel a `PENDING_RECEPTIONIST` or `CONFIRMED` booking only **before the check-in date**; `reason` is optional. A later request is rejected with `422`.

**Related Requirements:** CP-MONEY-M02/M03, PP-MONEY-M02/M03.

---

### 5.7 BOOK-04 — Booking Outcome Notification

**Provider:** CP (receives the API request)  
**Consumer/Caller:** PP  
**Method:** POST  
**Endpoint:** `/partner/v1/booking-outcomes`

**Purpose:**

Notify Customer Portal of booking approvals, cancellations and return-payout outcomes.

#### Request Fields

| Field | Type |
|---|---|
| eventId | string |
| bookingId | string |
| customerId | string |
| bookingStatus | string |
| paymentStatus | string |
| returnPayoutStatus | string or null |
| returnPayoutReference | string or null |
| failureCause | string or null |
| occurredAt | string (timestamp) |

#### Example Request

```json
{
  "eventId": "booking-event-1",
  "bookingId": "booking-900",
  "customerId": "customer-88",
  "bookingStatus": "CANCELLED",
  "paymentStatus": "CAPTURED",
  "returnPayoutStatus": "FAILED",
  "returnPayoutReference": "return-777",
  "failureCause": "Sandbox destination rejected",
  "occurredAt": "2026-11-20T08:10:00Z"
}
```

#### Response Fields

| Field | Type |
|---|---|
| accepted | boolean |
| eventId | string |

#### Example Response

```json
{
  "accepted": true,
  "eventId": "booking-event-1"
}
```

#### Business Rules

- CP must display actual booking outcomes.
- Confirmation and cancellation are different states.
- A cancellation may have a pending, failed or successful return payout.
- CP must show a real-time cancellation notification to the customer.
- PP should report the payment provider's failure cause when available.
- Duplicate notifications must not produce duplicate customer-side processing.

The final delivery/retry mechanism for these REST notifications must be agreed.

**Related Requirements:** PP-MONEY-M03, CP-MONEY-M02.

---

### 5.8 REVIEW-01 — Verify Customer Review Eligibility

**Provider:** PP  
**Consumer:** CP  
**Method:** POST  
**Endpoint:** `/partner/v1/reviews/eligibility-check`

**Purpose:** Verify whether a customer is eligible to review an accommodation provider based on a relevant booking.

#### Request Fields

| Field | Type | Required |
|---|---|---|
| customerId | string | Yes |
| providerId | string | Yes |
| bookingId | string or null | No |
| asOfDate | string (date) | Yes |

#### Example Request

```json
{
  "customerId": "customer-88",
  "providerId": "provider-12",
  "bookingId": "booking-900",
  "asOfDate": "2026-12-10"
}
```

#### Response Fields

| Field | Type |
|---|---|
| eligible | boolean |
| eligibleBookingId | string or null |
| firstStayDate | string or null |
| reasonCode | string or null |

#### Example Response

```json
{
  "eligible": true,
  "eligibleBookingId": "booking-900",
  "firstStayDate": "2026-12-10",
  "reasonCode": null
}
```

#### Business Rules

- PP provides booking evidence.
- A customer can begin reviewing from the first day of the relevant booked stay.
- Reviews apply to accommodation providers as a whole, not individual rooms.
- CP owns the creation, editing and archiving of reviews.
- Unauthorized or pre-stay reviews must be rejected.

**Related Requirements:** CP-RATING-S01, PP-BOOK-S01.

---

### 5.9 RATING-01 — Retrieve Provider Rating Statistics

**Provider:** CP  
**Consumer:** PP  
**Method:** GET  
**Endpoint:** `/partner/v1/providers/{providerId}/ratings`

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
GET /partner/v1/providers/provider-12/ratings?includeComments=true&includeSubcategories=true&includePresetFeedback=true&limit=20
Authorization: Bearer <PP-service-token>
Accept: application/json
```

The same path and query values as JSON (a GET request has no body):

```json
{
  "providerId": "provider-12",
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
| percentage | integer or null | See the percentage rule below; `null` when no review rated the subcategory |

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
    },
    {
      "subcategory": "service",
      "optionId": "service-positive-2",
      "starGroup": "4-5",
      "label": "Check-in was quick",
      "count": 7,
      "percentage": 35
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
- **Percentage (D16):** `percentage = reviews that selected the option / reviews that rated that subcategory × 100`. In the example, 12 of the 20 reviews that rated Service selected the first option, so it is 60%. A customer can select both options, so percentages do not have to add up to 100.
- **Rounding (D16):** averages have 1 decimal and percentages are whole numbers, both rounded half up.
- **No data (D16):** CP sends `null` for an average or percentage it cannot calculate, not `0`. Counts are `0`.
- Archived reviews are not counted in any figure and their comments are not returned.
- **Reviewer display:** registration has no name field, so `reviewerDisplayName` is the first 2 characters of the email local part + `***`. No email or phone is returned.
- Real-time rating updates are not required. PP keeps each answer for 10 minutes (D13).

**Related Requirements:** CP-RATING-M01/M02/M03, PP-RATING-S01/M01.

---

### 5.9a RATING-02 — Rating Summaries for Many Providers

**Provider:** CP  
**Consumer:** PP  
**Method:** POST  
**Endpoint:** `/partner/v1/rating-summaries/batch`

**Purpose:** SEARCH-01 shows a rating for every result (PP-SEARCH-S02), and EVENT-02 needs ratings to pick the top two (PP-EVENT-S02). CP owns the ratings and PP must not recalculate them (PP-RATING-S01), so PP asks for many providers in one request (D13).

#### Request Fields

| Field | Type | Required | Description |
|---|---|---|---|
| providerIds | string[] | Yes | 1–50 different provider IDs |

#### Example Request

```json
{
  "providerIds": ["provider-12", "provider-13"]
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
      "providerId": "provider-12",
      "overallRating": 4.5,
      "reviewCount": 20
    },
    {
      "providerId": "provider-13",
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
- **Review comments are not included (D14)**, for the reason given in SEARCH-01: CP already owns them and adds them to its own pages. The same lecturer question applies. If PP must return comments in SEARCH-01, they are added here as well.

**Related Requirements:** PP-SEARCH-S02, PP-EVENT-S02, PP-RATING-S01.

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

### 5.11 MEMBER-01 — Verify Customer Premium Membership

**Provider:** CP  
**Consumer:** PP  
**Method:** GET  
**Endpoint:** `/partner/v1/customers/{customerId}/membership`

**Purpose:** Allow Provider Portal to verify the customer's membership status when processing Premium-related booking or discount operations.

#### Request Fields

| Field | Type | Required |
|---|---|---|
| customerId | string | Yes |
| at | string (timestamp) | No |
| purpose | string | Yes |

Proposed `purpose` values:

- `BOOKING`
- `DISCOUNT`

#### Response Fields

| Field | Type |
|---|---|
| customerId | string |
| tier | string |
| active | boolean |
| expiresAt | string or null |

#### Example Response

```json
{
  "customerId": "customer-88",
  "tier": "PREMIUM",
  "active": true,
  "expiresAt": "2027-03-01T00:00:00Z"
}
```

#### Business Rules

- CP owns customer membership data.
- Customer membership is Standard or Premium.
- Customer Premium costs USD 100 per year.
- Premium status is activated only after successful sandbox payment.
- Expired Premium memberships must not receive active Premium benefits.
- PP must not rely solely on unverified client-provided membership values.

**Related Requirements:** CP-SUB-S01/S02, PP-DISCOUNT-S02.

---

### 5.12 EVENT-01 — Request Regional Event Recommendations

**Provider:** PP  
**Consumer:** CP  
**Method:** POST  
**Endpoint:** `/partner/v1/events/recommendation-requests`  
**Protocol:** Authorized HTTPS REST

**Purpose:**

When a Premium customer favorites an event, CP sends the event and its city to PP. PP accepts the request, picks the two most highly rated accommodation providers in that city, and sends them in the real-time EVENT-02 message (D23).

#### Request Fields

| Field | Type | Required | Description |
|---|---|---|---|
| eventId | string | Yes | CP's event ID |
| eventName | string | Yes | Event name |
| city | string | Yes | City of the event |
| country | string | Yes | Country code of the event: `US` or `CA` |
| startsAt | string (timestamp) | Yes | Event start, in UTC |
| endsAt | string (timestamp) | Yes | Event end, in UTC, not before `startsAt` |
| requestedAt | string (timestamp) | Yes | When CP sent the request, in UTC |

PP does not need a search link. CP builds the link to its own search page from `city` and `country`.

#### Example Request

```json
{
  "eventId": "event-88",
  "eventName": "Example City Festival",
  "city": "Toronto",
  "country": "CA",
  "startsAt": "2027-02-20T15:00:00Z",
  "endsAt": "2027-02-22T23:00:00Z",
  "requestedAt": "2026-11-20T08:00:00Z"
}
```

#### Response Fields

`202 Accepted`

| Field | Type | Description |
|---|---|---|
| accepted | boolean | Always `true` in a `202` response |
| eventId | string | Copied from the request |
| requestId | string | New ID created by PP for this request and copied into EVENT-02 |

#### Example Response

```json
{
  "accepted": true,
  "eventId": "event-88",
  "requestId": "event-request-100"
}
```

#### Example Error

`400 Bad Request`: the city is missing.

```json
{
  "code": "VALIDATION_FAILED",
  "message": "Request validation failed",
  "correlationId": "req-2005",
  "details": [
    {
      "field": "city",
      "message": "is required"
    }
  ]
}
```

#### Business Rules

- The REST response only says that PP accepted the request. The recommendations always come in the EVENT-02 message.
- CP connects and subscribes to EVENT-02 before it calls EVENT-01.
- EVENT-02 can arrive before the EVENT-01 response. CP then keeps the message until it has the response with the same `requestId`.
- CP sends no customer details. Only CP knows which customer favorited the event.

**Related Requirements:** CP-EVENT-M01/M02, PP-EVENT-S01/M01.

---

### 5.13 EVENT-02 — Real-Time Event Recommendation Message

**Provider/Publisher:** PP  
**Consumer/Receiver:** CP  
**Protocol:** Real-time Socket: STOMP over WebSocket (Spring WebSocket on PP)  
**Connection address:** `wss://{provider-backend-host}/partner/v1/live`  
**Topic:** `/topic/event.recommendations`

**Purpose:**

Provider Portal sends accommodation recommendations for a favorited regional event.

Customer Portal then displays a real-time in-app notification to the eligible customer.

#### Connection

| Step | Rule |
|---|---|
| Who runs it | PP runs the socket server. CP's backend connects as the client and passes notifications on to the customer's browser. Browsers never connect to this address. |
| Signing in | CP sends its signed pass (§3.3) in the STOMP `CONNECT` frame, in the header `Authorization: Bearer <CP-service-token>`. PP checks the pass before it accepts the connection and refuses an invalid or expired one. Only `CP_SERVICE` may subscribe. |
| Pass expiry | PP checks the pass when CP connects. An open connection stays open after the pass expires. Every new connection needs a new pass. |
| Subscribing | After PP replies `CONNECTED`, CP sends a STOMP `SUBSCRIBE` frame for `/topic/event.recommendations`. |
| Noticing a lost connection | Both sides send a STOMP heartbeat every 10 seconds. |
| Reconnecting | CP reconnects after 1 s, 2 s, 4 s and so on, up to 30 s between tries, until it succeeds. It uses a new pass each time, then subscribes again. |
| Missed messages | PP does not store EVENT-02 messages or send them again. After reconnecting, CP calls EVENT-01 again for each request that got no EVENT-02 message. It gets a new `requestId` and ignores any later message with the old one. |
| Confirming delivery | CP does not send an acknowledgement. |

#### Example Subscription

```text
SUBSCRIBE
id:event-recommendations
destination:/topic/event.recommendations

^@
```

`^@` is the NULL character that ends every STOMP frame. EVENT-02 is a message from PP, so it has no JSON request. The EVENT-01 JSON request starts it.

#### Message Fields

| Field | Type | Description |
|---|---|---|
| eventId | string | Copied from EVENT-01 |
| requestId | string | The `requestId` PP returned for EVENT-01 |
| city | string | Copied from EVENT-01 |
| country | string | Copied from EVENT-01 |
| providers | ProviderSummary[] | 0, 1 or 2 results, best first. Same format as SEARCH-01 (§5.1) |
| generatedAt | string (timestamp) | When PP created the message, in UTC |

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
      "providerId": "provider-21",
      "providerName": "Example Hotel",
      "branchId": "branch-31",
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
      "providerId": "provider-22",
      "providerName": "Sample Hostel",
      "branchId": "branch-32",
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
  "generatedAt": "2026-11-20T08:00:01Z"
}
```

#### Example Error

If CP subscribes to a topic that does not exist, PP sends a STOMP `ERROR` frame with this JSON body and closes the connection.

```json
{
  "code": "VALIDATION_FAILED",
  "message": "Subscription validation failed",
  "correlationId": "req-2006",
  "details": [
    {
      "field": "destination",
      "message": "must be /topic/event.recommendations"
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

```text
Customer
   |
   v
Customer Portal
   |
   | 1. Initiate payment
   v
Third-Party Payment Sandbox
   |
   | 2. Successful payment capture
   v
Customer Portal
   |
   | 3. POST /bookings
   |    Includes successful payment reference
   v
Provider Portal
   |
   | 4. Verify payment and reserve rooms
   v
Pending Receptionist Approval
   |
   | 5. Receptionist approves
   v
Confirmed Booking
   |
   | 6. Notify Customer Portal
   v
Customer sees confirmation
```

**Important conditions:**

- Booking order submission occurs only after successful sandbox payment.
- Only the receptionist approves a booking.
- Approval does not charge the customer a second time.
- CP displays the actual provider booking outcome.
- The confirmed customer must receive the required booking confirmation.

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
| PENDING_RECEPTIONIST | Booking awaits approval |
| CONFIRMED | Receptionist approved |
| CANCELLED | Booking cancelled |

### 6.4 Proposed Payment States

| Payment Status | Description |
|---|---|
| PENDING | Payment processing |
| CAPTURED | Successful sandbox payment |
| FAILED | Payment failed |

### 6.5 Proposed Return Payout States

| Return Payout Status | Description |
|---|---|
| NOT_APPLICABLE | No return payout required |
| PENDING | Return payout initiated |
| SUCCEEDED | Return payout completed |
| FAILED | Return payout failed |

The exact state transitions, retry rules and error codes must be agreed.

---

## 7. Security and Validation

### 7.1 Partner API Authentication

All Medium REST integration endpoints must authenticate the calling partner backend.

The receiving subsystem must reject unauthorized or untrusted requests.

Proposed security controls:

- HTTPS for all service-to-service traffic.
- Service credentials for CP and PP.
- Role/scope validation.
- Credential expiry and rotation.
- Server-side request validation.
- Restricted access to private data.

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
- [ ] Date/timezone handling agreed.
- [ ] Currency and rounding rules agreed.
- [ ] Booking and cancellation state transitions confirmed.
- [ ] Payment reference verification agreed.
- [ ] Separate Medium payout/transfer mechanism agreed.
- [ ] Handling of successful payment followed by booking failure agreed.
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
