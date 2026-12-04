# Changelog

## v0.2.0 (2026-12-04)

- **Exchange**: new `Shipment.ProductToCollect`. Yalidine sends `product_to_collect` (required by its API when
  `has_exchange` is true; `Create` now refuses an exchange without it). EcoTrack sends `produit_a_recuperer`, NOEST
  and ZR put it in the note / description. Maystro and Procolis return an error wrapping `ErrUnsupported` for an
  exchange (Procolis used to send `TypeColis=1`).
- **Payments**: new `Payment` type (`PaymentNone`, `PaymentNotCollected`, `PaymentCollected`, `PaymentReady`,
  `PaymentPaid`), `Tracking.Payment`/`PaymentRef` and `Update.Payment`/`PaymentRef`.
  - Yalidine `Track` reads `payment_status` and `payment_id` (one extra request per 50 parcels).
  - `ParseWebhook` handles Yalidine `parcel_payment_updated` (Status empty, Payment set) instead of dropping it.
  - EcoTrack money statuses (`livre_non_encaisse`, `encaissed`, `encaisse_non_paye`, `paiements_prets`, `payed`,
    `paye_et_archive`) still give `Status == delivered` and now also set `Payment`.
- `WilayaCode` accepts El Meghaier, El Menia, Aïn Oussera and Boussaâda as aliases.
