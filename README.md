# RoomScanner — Squad API Contract

**Document version:** 0.1 (draft for CP/PP agreement)  
**Prepared:** 20 November 2026  
**GitHub location:** `<squad-github-organization>/api-contract`  
**Customer Portal (CP) lead:** `TBD`  
**Provider Portal (PP) lead:** `TBD`  
**Agreed integration level:** `TBD — Simplex / Medium / Ultimo`  
**Approval from CP team:** `Pending`  
**Approval from PP team:** `Pending`

> **Status and use:** This is a **proposed contract** derived from the supplied SRS documents, not evidence that either team has agreed to the proposed endpoints or schemas. **Keep or revise the applicable tier-specific interfaces, resolve the decisions in §11, and get both teams to approve it before treating it as final.** The SRS defines required behaviors and ownership but does not prescribe most endpoint paths, Kafka topic names, field names, authentication mechanisms, or error codes. All such concrete examples below are design proposals.

## 1. Purpose, scope and sources

This contract defines the **integration between the two RoomScanner subsystems in one squad**, not every internal API in either application. Both teams design and own their own internal account, profile, administration and UI flows. The contract covers information and services passed **across CP ↔ PP boundaries**, including flows involving external payment services, regional-event notifications and the cross-ecosystem Property Management System (PMS).

**Source documents:**

- *RoomScanner — Customer Portal Software Requirements Specification*, v1.0: §§2.4–2.7 and §3.
- *RoomScanner — Provider Portal Software Requirements Specification*, v1.0: §§2.5–2.10 and §3.
- *RoomScanner System — Common Technical Requirements Specification*, v1.0: §4 (TW-S02, TW-S06, TW-M01, TW-U04) and §7 (INT-S01/S02, INT-M01–M03, INT-U01–U03).
- *Project Milestone 1*: design milestone due **4 December 2026, 18:00**.

**Separate deadline:** The Common Requirements prescribe a **separate API-contract repository in the squad's GitHub Organization**, due **18:00 Friday of Week N−2** relative to Milestone N. For Milestone 1 on 4 December 2026, that yields **20 November 2026, 18:00**. Verify any later lecturer clarification separately.

## 2. Responsibility boundaries

| Resource / capability | Authoritative owner | Partner responsibility |
|---|---|---|
| Accommodation providers, branches, rooms, inventory, availability, room classifications and search | **PP** | CP sends search criteria and renders returned results. |
| Bookings, reservation state, receptionist approval, room quantity allocation and cancellation decision | **PP** | CP supplies customer/membership, dates, rooms, quantities and tourist counts; displays actual outcomes. |
| Customer identity, customer Premium membership and customer-side account authorization | **CP** | PP receives only scoped membership/identity information needed to process bookings or discounts. |
| Customer payment initiation | **CP** | PP receives valid payment references and performs beneficiary-side decisions. Exact monetary handling varies by tier. |
| Accommodation-provider reviews and provider rating calculations | **CP** | PP provides booking eligibility evidence and consumes CP's calculated statistics. Reviews target a **provider**, not an individual room. |
| Premium **room discount packages** and room policy selection | **PP** | CP provides membership/order context and applies agreed policy in booking display/payment flow. |
| Regional event administration, favorites, eligible Premium recipients and event Kafka-topic creation | **CP** | PP determines two highest-rated providers in the event city and sends the required recommendation/notification. |
| Annual **provider** PMS subscription and provider access entitlement | **PP** | Cross-ecosystem access is limited to agreed fields and operations and must be coordinated with another squad/shared PMS. |

**Privacy rule:** Public room search must not return private customer/provider account data. CP and PP must not take over one another's authoritative resource ownership.

## 3. Required transport by achievement level

| Integration level | Partner transport | Required contract detail | Key behavior |
|---|---|---|---|
| **Simplex** | Backend service API; standalone mock partner permitted. Event top-provider response explicitly **REST**. | Endpoint/operation, protocol, purpose and abstract request/response objects. | Working interface can use a separately running partner mock. |
| **Medium** | **Authorized REST** between the **actual** CP and PP, subject to the event-specific **real-time Socket** requirement. | Simplex details **plus JSON fields and types** for every endpoint. | Reject untrusted partner calls. **PP sends top-two event providers by Socket**. |
| **Ultimo** | **Kafka request/response** for partner service interactions instead of duplicate REST implementations of the same service; **Kafka event publication**. | Medium's typed details **plus example JSON request and response** for every API/message. | Request and response channels, `correlationId`, resend failed requests; CP creates event topics and consumes PP publications. |

Feature-specific requirements apply even if an architectural choice differs. A review-statistics or room-search Kafka integration is needed when its Ultimo feature is selected. **Select backend/frontend architecture levels independently**; do not assume choosing an Ultimo backend automatically makes every feature Ultimo.

### 3.1 Conventions proposed by both teams (not set by the SRS)

- Base REST path: `/partner/v1` (internal service-to-service routes; not browser/public endpoints).
- JSON field naming: `camelCase`; identifiers are opaque strings, e.g. `roomId: "room-101"`.
- Dates: `YYYY-MM-DD`; timestamps: ISO-8601 UTC with `Z`.
- Monetary amounts: `{ "amount": 500000, "currency": "VND" }` in **currency units**, not an unspecified smallest-unit convention. Teams must agree on decimal precision, rounding and exchange-rate behavior.
- A request needing an authenticated customer should pass a validated `customerId` and any minimal eligibility claims, **not** customer passwords, access tokens or entire profile objects.
- For Kafka: proposed envelope `{ "messageId", "correlationId", "eventType", "schemaVersion", "sentAt", "payload" }`; response uses the **same** `correlationId`.
- For failed REST requests: proposed error body `{ "code": "ROOM_NOT_FOUND", "message": "Room not found", "correlationId": "..." }`. Teams must agree actual error codes, HTTP statuses, retries and timeout behavior.
- Dates for room availability and booking are interpreted consistently across both systems; **check-in inclusive, check-out exclusive** is a proposal, **not** a rule stated in the SRS.

## 4. Integration operations index

The following operation names and REST paths are **proposals**. Where Ultimo Kafka applies, use the listed logical operation as a **message type** and agree distinct request and response topics (§9). Do not assume all REST paths must also be deployed at Ultimo.

| ID | Who calls / who owns response | Proposed Medium REST interface / logical operation | Purpose | SRS source |
|---|---|---|---|---|
| SEARCH-01 | CP → PP | `POST /partner/v1/search/providers` | Search/filter providers; return matching summaries and pagination. | CP-SEARCH-S01/S02/M01/M02; PP-SEARCH-S01/S02/M01/M02/U01/U02 |
| SEARCH-02 | CP → PP | `GET /partner/v1/providers/{providerId}/rooms` | Retrieve available rooms for a selected provider. | CP-SEARCH-S03; PP-SEARCH-S03 |
| SEARCH-03 | CP → PP | `GET /partner/v1/rooms/{roomId}` | Retrieve the selected room's details and available quantity. | CP-SEARCH-S03; PP-SEARCH-S02/S03 |
| BOOK-01 | CP → PP | `POST /partner/v1/bookings` | Create a reservation after the tier-appropriate payer step. | CP-BOOK-S01/S02; PP-BOOK-S01/S02; CP/PP-MONEY |
| BOOK-02 | CP → PP | `GET /partner/v1/bookings/{bookingId}` | Read authoritative booking, payment-outcome and reservation status. | CP-BOOK-S02; PP-MONEY-S01/M03 |
| BOOK-03 | CP → PP | `POST /partner/v1/bookings/{bookingId}/cancel-requests` | Customer requests cancellation; PP decides and performs beneficiary action. | CP-MONEY-M03/U03; PP-MONEY-S01/M02/U01 |
| BOOK-04 | PP → CP | `POST /partner/v1/booking-outcomes` | Notify CP of receptionist approval, cancellation and payment return state. | PP-MONEY-S01/M03; CP-MONEY-S01/M02/U02 |
| PAY-01 | PP → CP | `POST /partner/v1/payment-orders/{orderId}/decision` | Complete/cancel the CP-created **simulated** transaction (Simplex only). | CP-MONEY-S01; PP-MONEY-S01 |
| RATING-01 | CP → PP | `POST /partner/v1/reviews/eligibility-check` | Check booked-stay eligibility to review a provider. | CP-RATING-S01; PP-BOOK-S01 |
| RATING-02 | PP → CP | `POST /partner/v1/ratings/provider-summary` | Retrieve CP-owned overall/comments, and Medium subcategory statistics. | PP-RATING-S01/M01/U01; CP-RATING-M03/U01 |
| DISC-01 | CP → PP | `GET /partner/v1/rooms/{roomId}/discount-policy` | Obtain PP-selected room discount package and calculation rules. | PP-DISCOUNT-S01/S02 |
| DISC-02 | PP → CP | `POST /partner/v1/memberships/verify` | Validate customer Premium status for booking or discounts. | PP-DISCOUNT-S02; CP-SUB-S02 |
| EVENT-01 | CP → PP | `POST /partner/v1/events/recommendation-requests` | Give PP event ID/city and request the two top-rated providers. | CP-EVENT-M02; PP-EVENT-S01/S02/M01 |
| EVENT-02 | PP → CP | **Simplex REST response** / **Medium Socket** / **Ultimo Kafka publication** | Return/publish top-two provider recommendations and event-city search route. | CP-EVENT-M02/M03/U01–U03; PP-EVENT-S02/M01/U01/U02 |
| PMS-01 | Authorized partner ↔ shared PMS / PP / CP | **Separate cross-squad contract, TBD** | Only approved shared room/customer operations for entitled subscribed providers. | PP-PMS-S01/S02; CP/PP §3 |

**Coverage:** The SRS defines **seven integration areas**, not exactly seven endpoints. This table proposes a usable subdivision; teams may consolidate or split operations provided all required exchanges remain documented.

## 5. Typed request/response schemas and examples

These schema definitions are **proposed**, not lecturer-prescribed. The JSON examples are intended to satisfy the Ultimo **documentation** requirement when agreed and adapted to message transport. For REST `GET` operations, "request" denotes path/query parameters expressed as a JSON object for documentation; the GET has no JSON body.

### 5.1 SEARCH-01 — Search providers and room availability

**Direction:** CP → PP.  
**Request fields:** `city: string` (required), `country: string` (required), `keyword: string` (optional), `providerTypes: string[]`, `roomBedTypes: string[]`, `services: string[]`, `checkIn: date`, `checkOut: date`, `cursor: string|null`, `limit: integer`.  
**Response fields:** `providers: ProviderSummary[]`, `nextCursor: string|null`; each `ProviderSummary` has `providerId: string`, `providerName: string`, `accommodationType: string`, `city: string`, `logoUrl: string|null`, `overallRating: number|null`, `startingPricePerNight: Money|null`, `amenities: string[]`, `availableRoomQuantity: integer`.  
**Example request:**

```json
{"city":"Hanoi","country":"Vietnam","keyword":"free wifi","providerTypes":["Hotel"],"roomBedTypes":["Double Bed"],"services":["Free WiFi"],"checkIn":"2026-12-10","checkOut":"2026-12-12","cursor":null,"limit":20}
```

**Example response:**

```json
{"providers":[{"providerId":"provider-12","providerName":"Example Hotel","accommodationType":"Hotel","city":"Hanoi","logoUrl":"https://example.invalid/logo.png","overallRating":4.5,"startingPricePerNight":{"amount":500000,"currency":"VND"},"amenities":["Free WiFi"],"availableRoomQuantity":3}],"nextCursor":null}
```

**Rules:** Simplex supports case-insensitive substring search with city/category/bed type and at least four service filters. Medium PP performs multi-field **Full-Text Search** and combines agreed room/service filters with **OR semantics**, with lazy loading. Ultimo PP searches only relevant shard(s) and responds to CP's correlated Kafka request. Teams **must specify the OR grouping/tokenization rules**, service vocabulary, availability period semantics, sorting and rating freshness.

### 5.2 SEARCH-02 — List provider rooms

**Direction:** CP → PP.  
**Request:** `providerId: string` (path), `checkIn: date`, `checkOut: date`, `cursor: string|null`, `limit: integer`.  
**Response:** `rooms: RoomSummary[]`, `nextCursor: string|null`; `RoomSummary` contains `roomId: string`, `roomName: string`, `bedType: string`, `availableQuantity: integer`, `pricePerNight: Money`, `imageUrls: string[]`, `amenities: string[]`.

**Example request:**

```json
{"providerId":"provider-12","checkIn":"2026-12-10","checkOut":"2026-12-12","cursor":null,"limit":20}
```

**Example response:**

```json
{"rooms":[{"roomId":"room-101","roomName":"Deluxe Double","bedType":"Double Bed","availableQuantity":3,"pricePerNight":{"amount":500000,"currency":"VND"},"imageUrls":["https://example.invalid/room.jpg"],"amenities":["Free WiFi"]}],"nextCursor":null}
```

### 5.3 SEARCH-03 — Room detail

**Direction:** CP → PP.  
**Request:** `roomId: string`, `checkIn: date`, `checkOut: date`.  
**Response:** `roomId: string`, `providerId: string`, `roomName: string`, `bedType: string`, `availableQuantity: integer`, `pricePerNight: Money`, `imageUrls: string[]`, `amenities: string[]`, `discountPolicyId: string|null`.

**Example request:**

```json
{"roomId":"room-101","checkIn":"2026-12-10","checkOut":"2026-12-12"}
```

**Example response:**

```json
{"roomId":"room-101","providerId":"provider-12","roomName":"Deluxe Double","bedType":"Double Bed","availableQuantity":3,"pricePerNight":{"amount":500000,"currency":"VND"},"imageUrls":["https://example.invalid/room.jpg"],"amenities":["Free WiFi"],"discountPolicyId":"discount-7"}
```

### 5.4 BOOK-01 — Create reservation

**Direction:** CP → PP.  
**Request:** `requestId: string` (idempotency key, proposed), `customerId: string`, `membershipTier: "STANDARD"|"PREMIUM"`, `providerId: string`, `roomId: string`, `checkIn: date`, `checkOut: date`, `roomQuantity: integer`, `adults: integer`, `children: integer`, `payerOrderId: string`, `paymentReference: string|null`, `paymentStage: string`, `discountPolicyId: string|null`.  
**Response:** `bookingId: string`, `bookingStatus: string`, `reservedQuantity: integer`, `paymentStage: string`, `discountApplied: Money|null`, `createdAt: timestamp`.

**Example request (illustrates Medium successful sandbox payment):**

```json
{"requestId":"req-1001","customerId":"customer-88","membershipTier":"PREMIUM","providerId":"provider-12","roomId":"room-101","checkIn":"2026-12-10","checkOut":"2026-12-12","roomQuantity":1,"adults":2,"children":0,"payerOrderId":"order-444","paymentReference":"sandbox-pay-555","paymentStage":"CAPTURED","discountPolicyId":"discount-7"}
```

**Example response:**

```json
{"bookingId":"booking-900","bookingStatus":"PENDING_RECEPTIONIST","reservedQuantity":1,"paymentStage":"CAPTURED","discountApplied":{"amount":50000,"currency":"VND"},"createdAt":"2026-11-20T08:00:00Z"}
```

**Mandatory rules:**

1. PP owns the booking, stores it and reserves requested inventory while approval is pending. No automatic pending expiration at Simplex. **`roomQuantity <= adults + children`**; reject invalid quantities/overbooking. Only a provider receptionist may approve.
2. **Simplex:** CP creates a simulated transaction; PP completes or cancels it as appropriate. No external payment capture required.
3. **Medium:** CP must successfully capture direct customer-to-provider payment **before** sending the booking request; PP receives the successful reference and does **not** charge again on approval.
4. **Ultimo:** CP authorizes and captures sandbox escrow funds before the booking can enter beneficiary review; captured funds remain held pending receptionist decision. Send booking services through Kafka and make the PP booking service redundant.
5. CP customer/membership details and room discount must be verified according to agreed trust and calculation rules. Specify race handling when availability changes between payment and reservation creation.

### 5.5 BOOK-02 — Read booking status

**Direction:** CP → PP.  
**Request:** `bookingId: string`, `customerId: string` (or trusted customer scope).  
**Response:** `bookingId: string`, `bookingStatus: string`, `paymentStage: string`, `returnStatus: string|null`, `returnReference: string|null`, `checkIn: date`, `checkOut: date`, `roomQuantity: integer`, `updatedAt: timestamp`.

**Example request:**

```json
{"bookingId":"booking-900","customerId":"customer-88"}
```

**Example response:**

```json
{"bookingId":"booking-900","bookingStatus":"CONFIRMED","paymentStage":"CAPTURED","returnStatus":null,"returnReference":null,"checkIn":"2026-12-10","checkOut":"2026-12-12","roomQuantity":1,"updatedAt":"2026-11-20T08:05:00Z"}
```

**Rules:** CP should show pending/active, not-reviewed and past groupings according to its SRS. A booking's reservation status must **not** be conflated with its payment or return outcome.

### 5.6 BOOK-03 — Customer cancellation request

**Direction:** CP → PP.  
**Request:** `bookingId: string`, `customerId: string`, `reason: string|null`, `requestId: string`.  
**Response:** `bookingId: string`, `bookingStatus: string`, `returnStatus: string|null`, `returnReference: string|null`.

**Example request:**

```json
{"bookingId":"booking-900","customerId":"customer-88","reason":"Change of plans","requestId":"cancel-abc"}
```

**Example response:**

```json
{"bookingId":"booking-900","bookingStatus":"CANCELLED","returnStatus":"PENDING","returnReference":"return-777"}
```

**Rules:** PP decides and performs the permitted beneficiary-side cancellation and inventory release. Customer cancellation request does not itself establish that money has been returned. Medium return money is a **separate sandbox provider-to-customer payout/transfer**, **not** a refund operation on the original captured payment. Ultimo escrow instead returns held/captured funds through the escrow/payment integration and reports actual outcome.

### 5.7 BOOK-04 — Provider outcome notification to CP

**Direction:** PP → CP.  
**Request:** `eventId: string`, `bookingId: string`, `customerId: string`, `bookingStatus: string`, `paymentStage: string`, `returnStatus: string|null`, `returnReference: string|null`, `failureCause: string|null`, `occurredAt: timestamp`.  
**Response:** `accepted: boolean`, `eventId: string` (or correlation-based Kafka acknowledgment).

**Example request:**

```json
{"eventId":"booking-event-1","bookingId":"booking-900","customerId":"customer-88","bookingStatus":"CANCELLED","paymentStage":"CAPTURED","returnStatus":"FAILED","returnReference":"return-777","failureCause":"Sandbox destination rejected","occurredAt":"2026-11-20T08:10:00Z"}
```

**Example response:**

```json
{"accepted":true,"eventId":"booking-event-1"}
```

**Rules:** Approval confirms the reservation without duplicate capture. A cancellation and a failed/pending/successful money return are distinct. CP displays the **actual** outcome and the required customer notification (confirmation email at Simplex; real-time cancellation notification at Medium).

### 5.8 PAY-01 — Simulated payer-order decision (**Simplex only**)

**Direction:** PP → CP, for an order originally initiated by CP.  
**Request:** `orderId: string`, `bookingId: string`, `decision: "COMPLETE"|"CANCEL"`, `requestId: string`.  
**Response:** `orderId: string`, `orderStatus: "COMPLETED"|"CANCELLED"`, `processedAt: timestamp`.

**Example request:**

```json
{"orderId":"order-444","bookingId":"booking-900","decision":"COMPLETE","requestId":"order-decision-1"}
```

**Example response:**

```json
{"orderId":"order-444","orderStatus":"COMPLETED","processedAt":"2026-11-20T08:05:00Z"}
```

**Medium/Ultimo replacement:** Do **not** simulate this as the money movement for those tiers. Medium uses actual sandbox capture plus separate return payout; Ultimo uses escrow authorize/capture/held/release/return as described in BOOK-01/03/04 and relevant PP/CP payment SRS.

### 5.9 RATING-01 — Booking review-eligibility check

**Direction:** CP → PP.  
**Request:** `customerId: string`, `providerId: string`, `bookingId: string|null`, `asOfDate: date`.  
**Response:** `eligible: boolean`, `eligibleBookingId: string|null`, `firstStayDate: date|null`, `reasonCode: string|null`.

**Example request:**

```json
{"customerId":"customer-88","providerId":"provider-12","bookingId":"booking-900","asOfDate":"2026-12-10"}
```

**Example response:**

```json
{"eligible":true,"eligibleBookingId":"booking-900","firstStayDate":"2026-12-10","reasonCode":null}
```

**Rules:** Review eligibility comes from PP's booking evidence. CP owns the review and may permit creation **from the first day of a booked stay**, not before. Reviews are of the **accommodation provider**, not individual rooms. CP controls review create/edit/archive/deletion; those are not automatically partner APIs.

### 5.10 RATING-02 — CP-calculated provider ratings and comments

**Direction:** PP → CP.  
**Request:** `providerId: string`, `includeComments: boolean`, `includeSubcategories: boolean`, `includePresetFeedback: boolean`, `cursor: string|null`, `limit: integer`.  
**Response:** `providerId: string`, `reviewCount: integer`, `overall: RatingAggregate`, `subcategories: object|null`, `presetFeedback: object[]|null`, `comments: object[]`, `nextCursor: string|null`.

**Example request:**

```json
{"providerId":"provider-12","includeComments":true,"includeSubcategories":true,"includePresetFeedback":true,"cursor":null,"limit":10}
```

**Example response:**

```json
{"providerId":"provider-12","reviewCount":20,"overall":{"average":4.5,"ratingCount":20},"subcategories":{"service":{"average":4.2,"ratingCount":20},"friendliness":{"average":4.6,"ratingCount":20},"room":{"average":4.1,"ratingCount":20}},"presetFeedback":[{"subcategory":"service","optionId":"service-positive-1","count":12,"percentage":60}],"comments":[{"reviewId":"review-11","overallScore":5,"comment":"Good stay"}],"nextCursor":null}
```

**Rules:** Overall is independently entered, not derived from subcategories. Medium adds Service, Friendliness and Room rating statistics, and the number/percentage choosing each applicable preset feedback. The customer can select **0, 1 or 2** preset options for a subcategory. **CP calculates** all authoritative statistics; PP does not recompute them. Agree precise average/percentage denominators and treatment of archived reviews. For the **Ultimo review-statistics feature**, use PP's **on-demand Kafka request** and CP's correlated response (no continuous rating-change event stream). CP must access only relevant shard(s); retries follow the integration policy.

### 5.11 DISC-01 — Room Premium discount policy

**Direction:** CP → PP.  
**Request:** `roomId: string`, `bookingAt: timestamp` (query/documentation).  
**Response:** `roomId: string`, `policyId: string|null`, `active: boolean`, `eligibleMembership: string|null`, `discountType: string|null`, `discountValue: number|null`, `validFrom: timestamp|null`, `validUntil: timestamp|null`.

**Example request:**

```json
{"roomId":"room-101","bookingAt":"2026-11-20T08:00:00Z"}
```

**Example response:**

```json
{"roomId":"room-101","policyId":"discount-7","active":true,"eligibleMembership":"PREMIUM","discountType":"PERCENT","discountValue":10,"validFrom":"2026-11-01T00:00:00Z","validUntil":null}
```

**Rules:** PP owns discount packages and the policy selected for each room. CP/PP agree **eligibility time, rounding, who calculates the amount, and whether existing bookings retain a policy after edits/cancellation**. This example's 10% is illustrative, not an SRS-required discount.

### 5.12 DISC-02 — Customer Premium-membership verification

**Direction:** PP → CP.  
**Request:** `customerId: string`, `at: timestamp`, `purpose: "BOOKING"|"DISCOUNT"`.  
**Response:** `customerId: string`, `tier: "STANDARD"|"PREMIUM"`, `active: boolean`, `expiresAt: timestamp|null`.

**Example request:**

```json
{"customerId":"customer-88","at":"2026-11-20T08:00:00Z","purpose":"DISCOUNT"}
```

**Example response:**

```json
{"customerId":"customer-88","tier":"PREMIUM","active":true,"expiresAt":"2027-03-01T00:00:00Z"}
```

**Rule:** CP is authoritative for membership status/expiry. This is the **customer $100/year Premium** plan, not PP's **provider $200/year PMS** subscription.

### 5.13 EVENT-01 / EVENT-02 — Regional event recommendation and notification

**Direction:** CP supplies event/city and owns recipient favorites; PP supplies ranked provider recommendations.  
**Event request fields:** `eventId: string`, `eventName: string`, `city: string`, `country: string`, `startsAt: timestamp`, `endsAt: timestamp`, `searchUrl: string`, `requestedAt: timestamp`.  
**Recommendation response fields:** `eventId: string`, `city: string`, `providers: EventProvider[]` (**maximum two**), `searchUrl: string`, `generatedAt: timestamp`; `EventProvider` contains `providerId`, `providerName`, `accommodationType`, `logoUrl`, `overallRating`, `pricePerNight`.

**Example event request:**

```json
{"eventId":"event-88","eventName":"Example City Festival","city":"Hanoi","country":"Vietnam","startsAt":"2027-02-20T00:00:00Z","endsAt":"2027-02-22T00:00:00Z","searchUrl":"https://example.invalid/search?city=Hanoi","requestedAt":"2026-11-20T08:00:00Z"}
```

**Example recommendation / notification payload:**

```json
{"eventId":"event-88","city":"Hanoi","providers":[{"providerId":"provider-12","providerName":"Example Hotel","accommodationType":"Hotel","logoUrl":"https://example.invalid/logo.png","overallRating":4.5,"pricePerNight":{"amount":500000,"currency":"VND"}},{"providerId":"provider-13","providerName":"Sample Hostel","accommodationType":"Hostel/Motel","logoUrl":"https://example.invalid/logo2.png","overallRating":4.4,"pricePerNight":{"amount":280000,"currency":"VND"}}],"searchUrl":"https://example.invalid/search?city=Hanoi","generatedAt":"2026-11-20T08:00:01Z"}
```

**Transport and timing by tier:**

- **Simplex (PP-EVENT-S02):** PP **responds through REST** with two top-rated providers in the event city. A proposed interface is `POST /partner/v1/events/recommendation-requests` returning the recommendation payload.
- **Medium (PP-EVENT-M01):** PP sends the **real-time Socket** message with two providers; propose the event name `event.recommendations`. Agree socket connection endpoint, event ID, session authentication, ACK and reconnect behavior. CP displays a real-time in-app notice with the event/city/room-search link.
- **Ultimo (CP-EVENT-U01–U03, PP-EVENT-U01/U02):** **CP creates Kafka topic(s); PP publishes** event recommendations, CP consumes with a dedicated consumer. If a favorite is made while an event is ongoing or starts **within two months**, notify immediately; favorites made earlier receive the notification at the **two-month-before-start** point. CP checks active-Premium membership and exact **event favorite**, and owns who sees the notification. Changing an arbitrary event field must not reset the timing rule.

**Important:** PP does not own event administration, event favorites or recipient eligibility. Tie ranks and zero/one available provider handling must be agreed; the SRS asks for the two most highly rated where available.

### 5.14 PMS-01 — Cross-ecosystem data-sharing agreement (**cross-squad addendum required**)

The v1.0 SRS makes shared PMS cooperation a **cross-ecosystem** integration with another squad, not merely a CP–PP internal endpoint. This API contract cannot honestly finalize its messages without identifying the other squad and their shared service. Document the agreed subset below in a dedicated addendum once the partner squad is known.

**Required responsibility:** PP records the provider's **USD 200/year annual PMS subscription** and enforces active access; the integrating squads agree shared room/customer fields, identifiers, supported operations, authorization and implementation ownership. Share **only** authorized data. This is distinct from a customer's Premium membership.

**Proposed operation request:**

```json
{"requestId":"pms-req-1","providerId":"provider-12","operation":"LIST_SHARED_ROOMS","partnerEcosystemId":"squad-b","filters":{"city":"Hanoi"}}
```

**Proposed response:**

```json
{"requestId":"pms-req-1","authorized":true,"items":[{"externalRoomId":"squad-b:room-7","providerId":"partner-provider-9","city":"Hanoi"}]}
```

**Still TBD with external squad:** owner of shared PMS; API/topic transport; external ID mapping; room availability/booking concurrency; ratings/reviews sharing; allowed customer data and consent; subscription payment service; entitlement validation on every operation; errors, consistency and conflict policy. **Do not represent these proposals as a signed cross-squad contract.**

## 6. Payment workflows and state transitions — do not mix tiers

| Stage | Simplex | Medium | Ultimo |
|---|---|---|---|
| Before request to PP | CP simulates a payer transaction. | CP processes **successful sandbox direct customer→provider payment**; only then sends booking order with captured-payment reference. | CP **authorizes then captures sandbox escrow funds**; funds are **held** before beneficiary review. |
| While pending | PP reserves quantity; no automatic expiration. | PP reserves quantity after successful payment; receptionist reviews. | PP reserves quantity and keeps escrow captured funds held; redundant booking service available. |
| Approval | Only PP receptionist approves; PP completes the simulated order. | Only PP receptionist approves; **no second capture**. | Only PP receptionist approves; held funds are **released/transferred** where supported; **no second capture**. |
| Cancellation | PP cancels simulated order and returns outcome to CP. | PP releases reservation and initiates a **separate provider→customer sandbox payout/transfer**; preserve original capture and outgoing payout references. | PP initiates return/refund of the **held/captured escrow funds**; reports actual refund/return status. |
| Customer display | CP displays booking state and sends confirmation email on successful booking. | CP displays actual booking **and payout state**; cancellation notification is real-time. | CP displays pending/completed/cancelled **and escrow return states** separately. |

**Terminology resolution:** CP's Medium text calls the returned money a *refund*, whereas PP-MONEY-M02 explicitly defines the Medium operation as a **separate outgoing payout/transfer**, **not** a refund API call on the original captured payment. Follow the more specific beneficiary-side PP-MONEY-M02 behavior in the integration design; confirm the wording with the lecturer if the squads interpret it differently.

**Proposed independent state fields (not mandatory enum values):**

- `bookingStatus`: `PENDING_RECEPTIONIST`, `CONFIRMED`, `CANCELLED`.
- `paymentStage`: `SIMULATED`, `CAPTURED`, `ESCROW_HELD`, `ESCROW_RELEASED`, `FAILED`.
- `returnStatus`: `NOT_APPLICABLE`, `PENDING`, `SUCCEEDED`, `FAILED`.

CP/PP must agree exactly when these states change and what is retried after partial payment, queue failure, concurrent booking or duplicate requests.

## 7. Security, validation and error behavior

These items must be agreed before Milestone 2 implementation; Medium's **trusted-partner authorization** is an explicit SRS requirement.

1. **Trusted-partner access:** Authenticate CP→PP and PP→CP service calls; reject untrusted systems. Select a concrete service credential strategy (e.g. signed service tokens or mTLS) **TBD**. Do not accept a caller-supplied `customerId` or `providerId` as sufficient proof of authorization.
2. **Authorization:** PP alone approves booking requests using the provider/receptionist account. CP alone creates/edits/archive customer reviews and manages favorites/Premium eligibility.
3. **Input validation:** Check country/city, provider/room existence, date ranges, available quantity, `roomQuantity <= adults + children`, membership/discount eligibility and payment verification. Validate on backend even if frontend checks exist.
4. **Payment references:** Verify sandbox gateway state with its trusted source; never rely on an unverified `paymentStage: "CAPTURED"` string sent by the client.
5. **Duplicate handling:** Use stable `requestId`/`messageId` to make booking creation, cancellation, payout and event notification idempotent; agree deduplication period.
6. **Failure response:** Do not report a successful payout, escrow release or booked room until an authoritative provider result confirms it. Include concrete provider failure causes when available.
7. **PII scope:** Transfer only authorized customer/member/provider data. Public search excludes private account data; no passwords or payment credentials pass between CP and PP.

**Proposed status handling** (confirm with both teams): `400` invalid input; `401` unauthenticated partner; `403` unauthorized; `404` unknown resource; `409` inventory/state conflict; `422` business-rule violation; `502/503` payment/integration unavailability. For asynchronous Kafka, these become typed error payloads rather than HTTP codes.

## 8. REST interface rules (when applicable)

- Document every actual partner endpoint using its **method, path, protocol, provider, consumer, authorization, request fields/types, response fields/types, failure cases and examples**.
- Treat SEARCH/BOOK/DISC/RATING REST paths above as **candidate implementations** to be confirmed, not fixed requirements. Existing team routes may be substituted if both sides agree.
- PP's event response at Simplex is **REST**; PP's event response at Medium is a **Socket message**. Do not erase these feature-specific rules by making everything generic REST.
- The actual partner is required at **Medium**: mocks alone are insufficient.

## 9. Kafka message contract (Ultimo or explicitly required Kafka features)

**Topic names below are proposals.** Each request/response exchange must have a sending channel, receiving channel and matching `correlationId`; failed requests must be resent under the agreed policy.

| Logical exchange | Proposed request topic | Proposed response topic | Producer → consumer |
|---|---|---|---|
| SEARCH-01/02/03 | `cp.pp.search.request.v1` | `pp.cp.search.response.v1` | CP → PP → CP |
| BOOK-01/02/03 | `cp.pp.bookings.request.v1` | `pp.cp.bookings.response.v1` | CP → PP → CP |
| BOOK-04 outcomes | `pp.cp.booking-outcome.event.v1` | `cp.pp.booking-outcome.ack.v1` if treated as request/ack | PP → CP; decide acknowledgment handling |
| RATING-01 eligibility | `cp.pp.review-eligibility.request.v1` | `pp.cp.review-eligibility.response.v1` | CP → PP → CP |
| RATING-02 provider stats | `pp.cp.rating-statistics.request.v1` | `cp.pp.rating-statistics.response.v1` | PP → CP → PP |
| DISC-01 policies | `cp.pp.discount-policy.request.v1` | `pp.cp.discount-policy.response.v1` | CP → PP → CP |
| DISC-02 membership | `pp.cp.membership.request.v1` | `cp.pp.membership.response.v1` | PP → CP → PP |
| EVENT-01/02 recommendation | **CP creates topic**, e.g. `cp.events.favorites.v1` | **CP creates notification topic**, e.g. `cp.events.recommendations.v1` | CP publishes event info; PP publishes recommendations; CP consumes |
| PMS-01 cross-squad | `TBD with another squad` | `TBD with another squad` | Authenticated participants only |

**Example Kafka request (SEARCH-01):**

```json
{
  "messageId": "msg-100",
  "correlationId": "corr-100",
  "eventType": "rooms.search.requested",
  "schemaVersion": "1.0",
  "sentAt": "2026-11-20T08:00:00Z",
  "payload": {"city":"Hanoi","country":"Vietnam","keyword":"wifi","providerTypes":["Hotel"],"roomBedTypes":[],"services":["Free WiFi"],"checkIn":"2026-12-10","checkOut":"2026-12-12","cursor":null,"limit":20}
}
```

**Example Kafka response:**

```json
{
  "messageId": "msg-101",
  "correlationId": "corr-100",
  "eventType": "rooms.search.completed",
  "schemaVersion": "1.0",
  "sentAt": "2026-11-20T08:00:01Z",
  "payload": {"providers":[{"providerId":"provider-12","providerName":"Example Hotel","accommodationType":"Hotel","city":"Hanoi","logoUrl":null,"overallRating":4.5,"startingPricePerNight":{"amount":500000,"currency":"VND"},"amenities":["Free WiFi"],"availableRoomQuantity":3}],"nextCursor":null}
}
```

**Failure example:**

```json
{"messageId":"msg-102","correlationId":"corr-100","eventType":"rooms.search.failed","schemaVersion":"1.0","sentAt":"2026-11-20T08:00:02Z","payload":{"code":"SERVICE_UNAVAILABLE","message":"Search service temporarily unavailable","retryable":true}}
```

**Agree:** Topic ownership and creation; request/response topic routing; keys/partitions; authentication/ACLs; timeouts, retry intervals and max retry attempts; dead-letter handling; duplicates and out-of-order delivery; message versioning; response when no results; correlation storage. The SRS explicitly requires request resend after Kafka failures, but does not prescribe these concrete mechanisms.

**Special requirements:**

- PP search must use relevant shard(s), not scan unrelated shards, at its Ultimo search feature.
- PP booking requests must continue through a redundant PP booking service when primary fails (PP-BOOK-U01).
- CP must provide on-demand **provider-level** rating statistics via correlated Kafka response; **no unsolicited rating push**.
- For event messages, **CP creates the topic**, **PP publishes** recommendations, and **CP consumes** to notify only eligible Premium users who favorited that exact event.

## 10. Minimum integration test / demonstration matrix

| Scenario | Expected result | Main source |
|---|---|---|
| Search selected city, provider category, bed type and four supported services | CP receives matching PP listings without private data. | CP-SEARCH-S01/S02, PP-SEARCH-S01/S02 |
| Search keyword and filters (Medium) | PP's FTS uses the agreed OR logic and CP lazy-loads results. | CP/PP-SEARCH-M01/M02 |
| Create booking for `roomQuantity > adults + children` | PP rejects the request. | CP-BOOK-S02, PP-BOOK-S02 |
| Book valid quantity | PP reserves inventory while receptionist review is pending. | PP-BOOK-S01/S02 |
| Approve booking | PP only allows receptionist approval; CP receives correct outcome without second payment. | PP-MONEY-S01/M01; CP-MONEY-M01 |
| Cancel paid Medium booking | PP cancels and separately initiates outgoing customer return payout; CP distinguishes `PENDING`/`FAILED`/`SUCCEEDED`. | PP-MONEY-M02/M03 |
| Attempt review before stay start | CP rejects based on PP's eligibility evidence. | CP-RATING-S01 |
| Request provider-level ratings | PP gets CP-calculated Overall and applicable subcategories/presets; no PP re-aggregation. | CP-RATING-M03/U01, PP-RATING-M01/U01 |
| Apply active Premium discount | Customer membership and PP room policy are verified, amount matches agreed rules. | PP-DISCOUNT-S01/S02 |
| Favorite event as Standard/expired Premium | No Premium-only notification. | CP-EVENT-M01/U02 |
| Event start within two months / earlier favorite | Notify immediately / at two-month trigger, respectively; link opens event city's search. | CP-EVENT-U03, PP-EVENT-U02 |
| Kafka response lost or primary booking service unavailable (Ultimo) | Request is resent/correlated; redundant booking instance continues normal entry points. | INT-U02/U03, PP-BOOK-U01 |
| Cross-PMS access without active provider entitlement | Denied. | PP-PMS-S01/S02 |

## 11. Decisions the two teams must confirm **before calling this final**

- [ ] **CP and PP reviewers/leads** identified; both teams approved this contract/version.
- [ ] **Achievement levels** selected for integration, each relevant feature, backend and frontend. Remove alternative transports not used or clearly mark them future/advanced.
- [ ] **Countries/sub-region** chosen and country/city identifiers standardized.
- [ ] **Actual endpoint names** and Kafka/Socket names approved; all supplied APIs from each team covered.
- [ ] **Schemas** finalized: required vs optional fields, enums, prices/currencies, timezone/date semantics, filters, sorting, pagination, no-result behavior.
- [ ] **Booking state machine** agreed, including quantity reservation, authorization, cancellations, race conditions, payment retry and inventory restoration.
- [ ] **Medium return-payment language** confirmed: PP-MONEY-M02 specifies a **separate payout**, not original-payment refund; CP uses "refund" in places.
- [ ] **Ultimo escrow implementation** agreed, including how hold/capture/release/return will be demonstrated and what gateway sandbox supports.
- [ ] **Review calculation** approved: Overall vs subcategories, counts/denominators, preset-feedback selection and deleted/archive exclusion.
- [ ] **Event notifications** approved: exact top-two ranking criteria, ties, topic creator/producer/consumer, Premium recipient eligibility and timing.
- [ ] **Security** decided for authorized partner calls, Kafka ACLs and privacy.
- [ ] **Kafka reliability** decided: correlation, timeout, request resend, dedupe, redundant booking service.
- [ ] **PMS addendum** coordinated with another squad: identifiers, owned data, permitted operations, provider entitlement, external integration protocol.
- [ ] Final documentation **committed and pushed** to `<squad-github-organization>/api-contract`, and GitHub commit URL recorded.

## 12. Approval record

| Role | Reviewer | Approval date | Commit SHA / issue URL |
|---|---|---|---|
| CP lead | TBD | Pending | TBD |
| PP lead | TBD | Pending | TBD |
| Squad integration reviewer | TBD | Pending | TBD |

---

**Document scope caution:** The SRS requires agreement on APIs and messages, but **the above endpoint paths, schemas, sample IDs, sample prices, topic names and error codes are proposed**. Do not claim the API contract has been agreed just because it was uploaded. Update this document through GitHub commits and record changes jointly as the two subsystems finalize their implementation.
