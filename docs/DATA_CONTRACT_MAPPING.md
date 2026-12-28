# Data contract mapping (draft)
See FIREBASE_SCHEMA for actual wire fields, access, indexes. The source Kotlin model defaults, field nullability, validation and legacy fallback are the reference.
| Model | Dart candidate |
| --- | --- |
| PricePoint | PricePoint (Dart immutable value / enum) |
| Currency | Currency (Dart immutable value / enum) |
| CountryInfo | CountryInfo (Dart immutable value / enum) |
| CityInfo | CityInfo (Dart immutable value / enum) |
| BadalLocations | BadalLocations (Dart immutable value / enum) |
| CommercialPromo | CommercialPromo (Dart immutable value / enum) |
| Product | Product (Dart immutable value / enum) |
| ShopSettings | ShopSettings (Dart immutable value / enum) |
| MarketAlert | MarketAlert (Dart immutable value / enum) |
| NotificationType | NotificationType (Dart immutable value / enum) |
| AppNotification | AppNotification (Dart immutable value / enum) |
| CustomerOrder | CustomerOrder (Dart immutable value / enum) |
| OrderStatus | OrderStatus (Dart immutable value / enum) |
| OnboardingItem | OnboardingItem (Dart immutable value / enum) |
| AppLanguage | AppLanguage (Dart immutable value / enum) |
| BadalScreen | BadalScreen (Dart immutable value / enum) |
| SheetType | SheetType (Dart immutable value / enum) |
| ModeratorTargetType | ModeratorTargetType (Dart immutable value / enum) |
| SubModerator | SubModerator (Dart immutable value / enum) |
| AdminRole | AdminRole (Dart immutable value / enum) |
| SupplierInputDraft | SupplierInputDraft (Dart immutable value / enum) |
## Existing Android SharedPreferences
File: badal_prefs. Read original native XML through migration bridge (not blindly use default Flutter preferences file); preserve existing keys/JSON layouts for upgrade. Do not copy privileged caches/hash to new insecure storage. Test upgrade with old signed release.
| Key | Disposition |
| --- | --- |
| admin_password_hash | sensitive: secure redesign approval needed |
| alerts_json | preserve and verify |
| app_language_code | preserve and verify |
| commercial_promos_json | preserve and verify |
| currencies_json | preserve and verify |
| custom_cities_json | preserve and verify |
| custom_countries_json | preserve and verify |
| favorite_product_ids | preserve and verify |
| has_saved_location | preserve and verify |
| is_dark_mode | preserve and verify |
| is_first_launch | preserve and verify |
| moderators_json | sensitive: secure redesign approval needed |
| notifications_json | preserve and verify |
| onboarding_v2_completed | preserve and verify |
| orders_json | sensitive: secure redesign approval needed |
| products_json | preserve and verify |
| saved_city_id | preserve and verify |
| saved_country_id | preserve and verify |
| selected_currency_id | preserve and verify |
| shop_dg | preserve and verify |
| shop_facebook | preserve and verify |
| shop_ph | preserve and verify |
| shop_tiktok | preserve and verify |
| shop_upd | preserve and verify |
| shop_wa | preserve and verify |
| shop_wa_channel | preserve and verify |
## Monetary conversion
Internal decimal arithmetic proposed, wire values remain Firestore numbers. Formula: rate = buyPrice / (quantity > 0 ? quantity : 1); amount*rate or amount/rate. Input parser converts Arabic-Indic digits, retains digits and dot, invalid -> zero. Source formats Math.round(Double) with ar-EG or US grouping. Reference vectors required for half/precision/zero and invalid input. Do not claim exact parity until Kotlin and Dart tests match.
