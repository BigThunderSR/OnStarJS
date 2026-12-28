# Garage API migration

## Evidence and limits

This comparison uses the supplied assets, details, plans, recalls, and warranty
captures against the fields selected by the library's former `/mbff/garage/v1`
GraphQL queries. It confirms field coverage, not equality of historical values:
no matching old response captures were supplied. These are JSON GET endpoints
with fixed response shapes; no GraphQL query body is needed. Their internal
implementation and the retirement status of the old endpoint were not independently
verified against the live service.

The captures are **not a complete information-equivalent replacement**: vehicle
details, recalls, and warranties retain the previously requested fields (with
the account-permission caveat below), while plans omit substantial collections.
Fields absent in one capture may be conditional rather than permanently removed.

## Requests and compatibility

All paths below are relative to `https://na-mobile-api.gm.com`, use authenticated
GET requests with the captured `channel: MOBILE`, `app: myChevrolet`, and
`app-version: 8.23.0` headers, and do not poll command status or send a request body.
The live assets endpoint returned HTTP 400 as each missing routing header was
identified. The app header matches the library's existing Chevrolet app identity.

Version values are centralized in [onStarAppConfig.json](../src/onStarAppConfig.json):

- `clientVersion`: `8.23.0.8203`, the default EV API client version.
- `appVersion`: `8.23.0`, sent as the garage APIs' `app-version` header.
- `appVersionHeader`: `myOwner-chevrolet-android-8.23.0-0`, sent as the existing
  common `appversion` header (a distinct header from `app-version`).

| Method                       | Replacement path                                                                            |
| ---------------------------- | ------------------------------------------------------------------------------------------- |
| `getAccountVehicles()`       | `/API-10278/mbff/garage-assets/v1/assets`                                                   |
| `getVehicleDetails(vin?)`    | `/API-10276/mbff/vehicle-details/v1/{VIN}/details?include=metadata%2Ccommands%2ConstarInfo` |
| `getOnstarPlan(vin?)`        | `/API-10276/mbff/vehicle-details/v1/{VIN}/plans?accountNumber={ownerAccount}`               |
| `getVehicleRecallInfo(vin?)` | `/API-10276/mbff/vehicle-details/v1/{VIN}/recalls`                                          |
| `getWarrantyInfo(vin?)`      | `/API-10276/mbff/vehicle-details/v1/{VIN}/warranty`                                         |

VINs default to the configured VIN and are uppercased and URL-encoded.
`getOnstarPlan` first calls `getVehicleDetails` for the same VIN. It uses that
vehicle's `onstarInfo.ownerAccount`, not the authenticated user's token account,
and retains `make`, `model`, `year`, and `onstarInfo` in its result. This matters
when the caller selects another vehicle or a shared vehicle.

The library preserves `data.vehicles` and `data.vehicleDetails`, including the
legacy detail field locations described below. The GET responses themselves do
not have those wrappers. GraphQL transport fields `errors`, `extensions`, and
`dataPresent` are no longer returned or fabricated. API errors (except as noted
below for assets), failed requests, missing required sections/collections, and
a missing plan owner account reject explicitly. GM's `error` field and non-empty
`errors` array are included in the thrown error message, including for HTTP
failures. Real empty collections remain
empty; missing collections are not silently converted to empty arrays. The old
GraphQL partial-plan-error behavior no longer applies to these GET requests.

## Assets

GM's Home Energy Management System (HEMS) can fail to parse a Canadian postal
code for a linked home charger. If the assets request succeeds and provides a
valid, non-empty vehicle list, `getAccountVehicles()` returns that list when
`MBFF-HEMS-SERVICE-ERROR-500` is the only reported error code and there is no
top-level `error`. It logs a warning without the postal code. Other errors,
HTTP failures, and HEMS errors without a usable vehicle list still reject.

The following old selections are present under the new top-level `vehicles[]`
and remain at `data.vehicles[]` in library results:

`vin`, `vehicleId`, `make`, `model`, `nickName`, `year`, `imageUrl`,
`onstarCapable`, `vehicleType`, `roleCode`, `onstarStatusCode`,
`onstarAccountNumber`, `preDelivery`.

- `nickName` appears only on one captured vehicle; it remains optional.
- `orderNum` and `orderStatus` are absent from both captured vehicles. Their
  optional type declarations are retained; values are not invented.
- Added fields: `isShoppingEnabled`, `isElectric`, `propulsionType`,
  `primaryVehArchCd`, `bodyStyle`, `supercruiseSupported`,
  `isLocationEntitled`, `isSendToNavEntitled`.
- Owner and driver vehicles are both returned without filtering.
- `year` is a string in assets but a number in details; neither is coerced.
- Vehicle IDs and account numbers remain strings. Image URLs are preserved
  independently: assets and details can supply different rendering URLs.

## Vehicle details

The capture has top-level `vin`, `metadata`, `commands`, and `onstarInfo`.
The doubled `metadata.metadata` and `onstarInfo.onstarInfo` nesting is real.
In this table, public paths are relative to `data.vehicleDetails`.

| Captured GET location                                                                          | Public location / treatment                                     |
| ---------------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| `vin`                                                                                          | `vin`                                                           |
| `metadata.metadata.{vin,make,model,year,imageUrl,rpoCodes,onstarCapable,orderDate,color}`      | Same names at the detail root; top-level `vin` takes precedence |
| `metadata.metadata.{propulsionAndFuelType,unit,configuredCountry,bodyStyle,features,extColor}` | Restored under `vehicleMetaData`, matching the old query        |
| `commands.permissions`                                                                         | `permissions`                                                   |
| `commands.vehicleCommands`                                                                     | `vehicleCommands`                                               |
| `onstarInfo.onstarInfo`                                                                        | `onstarInfo`                                                    |
| `metadata.metadata.{manuf,options}`                                                            | New detail-root fields                                          |
| `metadata.metadata.{primaryVehArchCd,extManufColorCd,extManufColor}`                           | New fields under `vehicleMetaData`                              |

Nested coverage and additions:

- `color` retains `exteriorColor` and `interiorTrimColor`; adds
  `exteriorBaseColor`, `exteriorColorCode`, and `interiorColorCode`.
- `propulsionAndFuelType` retains `fuelCategory` and `propulsionType`; adds
  `engineTypeCode` and `engineType`.
- `unit` retains `unitGen` (numeric in this capture) and `unitGenDescription`.
  The complete `features` object remains intact; individual feature entries
  were already requested as part of that object, not separately enumerated.
- `permissions` retains `userPermissions`, `accountPermissions`, and
  `devicePermissions`. Captured device entries contain `id`, `permissions`,
  and `disabledPermissions` with `code`/`reason`, matching the old selection.
  **Unverified:** `accountPermissions` is empty, so this capture cannot establish
  coverage of `acctNum`, `permissions`, or `disabledPermissionsResponse`.
- Command entries retain `name`, `url`, `serviceId`, `isEligible`, optional
  `inEligibleReason`, and `metaData.supportedDiagnostics`. Ineligible commands
  and their explanations are not filtered.
- `onstarInfo` retains `onStarStatus`, `ownerAccount`, `isShared`, and
  `associatedDate`; adds `accountType` and `address` (`line1`, `line2`, `city`,
  `stateOrProvince`, `country`, `postalCode`). Be mindful that logging full
  results can now expose an account address. For a shared (driver) account,
  `isShared` is `true` and `associatedDate` and `accountType` are absent.

## Plans

The GET capture supplies only `planInfo[]`, which is returned at
`data.vehicleDetails.planInfo`.

| Category                                      | Fields                                                                                                                  |
| --------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Retained within `planInfo[]`                  | `productCode`, `billingCadence`, `status`, `startDate`, `endDate`, `orderDate`, `pricePlan`, `isTrial`, `orderItemTags` |
| Newly available within `planInfo[]`           | `offeringId`, `planName`, `type`, `planType`, `isExpiring`                                                              |
| Old `planInfo[]` selections absent in capture | `expiryDate`, `cancelDate`, `productType`, `offers`                                                                     |
| Old sibling collections absent in capture     | `offers`, `activePlans`, `orders`, `planExpiryInfo`                                                                     |
| Old identity/status fields not in plans GET   | `model`, `make`, `year`, `onstarInfo`; supplied separately by the details GET                                           |

`offeringId` previously appeared in `activePlans` and `orders`; `planName` and
`type` appeared in `planExpiryInfo`. Their presence in `planInfo` is useful, but
does not reconstruct those collections. Prices/discounts, order identifiers and
sales-product details, expiry features, and radio IDs selected by the old query
are not supplied here. `type` is preserved as-is, not guessed to be an alias for
`productType`. Likewise, `endDate` is not copied into `expiryDate`.
All returned plan entries, including inactive ones, are preserved.

Owner and shared (driver) accounts were compared on the same two vehicles:
`planInfo` was identical, and both sent the vehicle's `ownerAccount`. Only
`onstarInfo` differed (see above). Empty results and errors depend on the
service.

## Recalls and warranties

Only the envelope moves: top-level `recallInfo` and `warrantyInfo` become
`data.vehicleDetails.recallInfo` and `data.vehicleDetails.warrantyInfo`.
All previously selected item fields occur in the captures; no item-field
additions, removals, or renames were observed.

- Recall fields: `recallId`, `title`, `type`, `typeDescription`, `description`,
  `recallStatus`, `repairStatus`, `repairStatusCode`, `repairDescription`,
  `safetyRiskDescription`, `completedDate`.
- Warranty fields: `startMileage`, `endMileage`, `startDate`, `expirationDate`,
  `typeDescription`, `status`, `mileageUnit`, `notes`.

Numeric mileage, string codes/notes (including leading zeros), dates, completed
recalls, and expired warranties are preserved without conversion or filtering.

The recalls endpoint returned HTTP 204 with an empty body for one tested
vehicle (on both owner and shared accounts); `getVehicleRecallInfo` returns
`recallInfo: []` for an empty body. Other garage methods still reject one.

## SiriusXM

No replacement response or endpoint was supplied. `getSxmSubscriptionInfo(vin?)`
is deprecated but remains on both public classes with its existing signature.
It resolves with `data.vehicleDetails.sxmSubscriptionInfo: null`, plus
`deprecated: true` and a `deprecationWarning` string. It logs that warning once
per `RequestService` instance and makes no authentication or HTTP request.
`null` means the data is unavailable, not that the vehicle has no subscription.

## Validation scope

Unit tests use synthetic captures with the observed nesting and field types,
not personal vehicle/account/address data. They cover GET routing, authentication,
legacy output locations, added fields, explicit VINs and account selection,
empty/malformed collections, request errors, garage vehicle-ID lookup, and the
SiriusXM stub. They do not prove live endpoint availability.

Validation completed for this migration:

- `pnpm build`: passed.
- `pnpm test:unit --runInBand --silent`: passed (7 suites, 247 tests; 6 skipped).
- A read-only smoke check using the built library and configured account passed
  for all five migrated methods after adding the captured routing headers.
  Returned data had the expected legacy wrappers and normalized detail fields.
  This does not establish historical value parity.
- Owner and shared (driver) accounts were compared field by field on the same
  two vehicles. Vehicle details differed only in `permissions`, the
  eligibility of `proactiveAlert` and `setHotspotInfo` (ineligible when
  shared), and `onstarInfo`. Plans differed only in `onstarInfo`. Recalls and
  warranties were identical.
