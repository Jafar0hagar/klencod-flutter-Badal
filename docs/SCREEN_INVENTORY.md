# Screen inventory
Exactly 20 BadalScreen routes in BadalModels.kt; 16 distinct routed composable entry points. PRICES/CALCULATOR share one composable; legal settings kinds share one composable. Dialogs/sheets are not additional routes.
| Source route | Composable | Source anchor | Observed behavior |
| --- | --- | --- | --- |
| SPLASH | SplashScreen | `app/src/main/java/com/example/ui/screens/SplashScreen.kt:64` | First-launch static splash; returning GIF; 2.4s / 5.6s VM auto timer, dismiss callback |
| ONBOARDING | OnboardingScreen | `app/src/main/java/com/example/ui/screens/OnboardingScreen.kt:59` | Original slides, dots, next/skip/back, replay |
| SELECT_COUNTRY | SelectCountryScreen | `app/src/main/java/com/example/ui/screens/LocationSetupScreens.kt:65` | Cloud custom countries, admin/skip entry |
| SELECT_CITY | SelectCityScreen | `app/src/main/java/com/example/ui/screens/LocationSetupScreens.kt:265` | Country-scoped city list, admin/skip entry |
| SELECT_CURRENCY | SelectCurrencyScreen | `app/src/main/java/com/example/ui/screens/LocationSetupScreens.kt:476` | City currency selection with global fallback |
| HOME | HomeScreen | `app/src/main/java/com/example/ui/screens/HomeScreen.kt:39` | Location, currency card, conditional carousel, quick services, featured products |
| PRICES | PricesScreen | `app/src/main/java/com/example/ui/screens/PricesScreen.kt:81` | Currency selector, dual rates, sparkline, conversion |
| CALCULATOR | PricesScreen | `app/src/main/java/com/example/ui/screens/PricesScreen.kt:81` | Same source composable as prices; preserve route identity |
| PRODUCTS | ProductsScreen | `app/src/main/java/com/example/ui/screens/ProductsScreen.kt:62` | Category/type/search/favorites, cards, supplier chooser |
| CONTACT | ContactScreen | `app/src/main/java/com/example/ui/screens/ContactScreen.kt:66` | Official channels, calls and supplier contacts |
| SETTINGS | SettingsScreen | `app/src/main/java/com/example/ui/screens/SettingsScreen.kt:74` | Dark mode, language/location/currency links, support/legal/admin |
| SETTINGS_LANGUAGE | SettingsLanguageScreen | `app/src/main/java/com/example/ui/screens/SettingsSubPages.kt:105` | AR/EN/FR, persistent choice |
| SETTINGS_LOCATION | SettingsLocationScreen | `app/src/main/java/com/example/ui/screens/SettingsSubPages.kt:231` | Country and city save |
| SETTINGS_CURRENCY | SettingsCurrencyPickerScreen | `app/src/main/java/com/example/ui/screens/SettingsSubPages.kt:480` | Currency picker scoped by selected city |
| SETTINGS_PRIVACY | SettingsInfoDetailScreen | `app/src/main/java/com/example/ui/screens/SettingsSubPages.kt:764` | Privacy kind |
| SETTINGS_SECURITY | SettingsInfoDetailScreen | `app/src/main/java/com/example/ui/screens/SettingsSubPages.kt:764` | Security kind |
| SETTINGS_TERMS | SettingsInfoDetailScreen | `app/src/main/java/com/example/ui/screens/SettingsSubPages.kt:764` | Terms kind |
| SETTINGS_ABOUT | SettingsInfoDetailScreen | `app/src/main/java/com/example/ui/screens/SettingsSubPages.kt:764` | About kind |
| ADMIN | AdminScreen | `app/src/main/java/com/example/ui/screens/AdminScreen.kt:127` | Passcode gate, Google sign-in, 8 tabs, draft publish/discard |
| SUB_MODERATOR | SubModeratorScreen | `app/src/main/java/com/example/ui/screens/SubModeratorScreen.kt:84` | Role-scoped currency/product and variants, Google sign-in/sign-out |
## Admin tabs
AdminScreen.kt:203: currencies, countries/cities, ads, products/inventory, moderators, orders, alerts, shop (8).
## Overlays
QuickChangeLocationDialog, SupplierPickerDialog, InfoBottomSheet, NotificationsBottomSheet, FloatingToast, AdminPasscodeGate, currency/product/supplier/variant forms, flag picker and inline confirmations; see COMPONENT_MAPPING.
## Important
No dedicated routes for product detail, favorites, notification settings, agencies/branches, FAQ, reports or audit logs. Do not invent such screens.
