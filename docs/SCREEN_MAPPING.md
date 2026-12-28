# Proposed 1:1 screen mapping (not implemented)
Every route must be preserved; no new routes. The proposed route names are internal only, not visible redesign.
| Kotlin enum | Source widget | Anchor | Flutter route | Flutter feature | Acceptance notes |
| --- | --- | --- | --- | --- | --- |
| SPLASH | SplashScreen | `app/src/main/java/com/example/ui/screens/SplashScreen.kt:64` | /splash | splash | First-launch static splash; returning GIF; 2.4s / 5.6s VM auto timer, dismiss callback |
| ONBOARDING | OnboardingScreen | `app/src/main/java/com/example/ui/screens/OnboardingScreen.kt:59` | /onboarding | onboarding | Original slides, dots, next/skip/back, replay |
| SELECT_COUNTRY | SelectCountryScreen | `app/src/main/java/com/example/ui/screens/LocationSetupScreens.kt:65` | /setup/country | location | Cloud custom countries, admin/skip entry |
| SELECT_CITY | SelectCityScreen | `app/src/main/java/com/example/ui/screens/LocationSetupScreens.kt:265` | /setup/city | location | Country-scoped city list, admin/skip entry |
| SELECT_CURRENCY | SelectCurrencyScreen | `app/src/main/java/com/example/ui/screens/LocationSetupScreens.kt:476` | /setup/currency | location | City currency selection with global fallback |
| HOME | HomeScreen | `app/src/main/java/com/example/ui/screens/HomeScreen.kt:39` | / | home | Location, currency card, conditional carousel, quick services, featured products |
| PRICES | PricesScreen | `app/src/main/java/com/example/ui/screens/PricesScreen.kt:81` | /prices | currencies | Currency selector, dual rates, sparkline, conversion |
| CALCULATOR | PricesScreen | `app/src/main/java/com/example/ui/screens/PricesScreen.kt:81` | /calculator | currencies | Same source composable as prices; preserve route identity |
| PRODUCTS | ProductsScreen | `app/src/main/java/com/example/ui/screens/ProductsScreen.kt:62` | /products | products | Category/type/search/favorites, cards, supplier chooser |
| CONTACT | ContactScreen | `app/src/main/java/com/example/ui/screens/ContactScreen.kt:66` | /contact | contact | Official channels, calls and supplier contacts |
| SETTINGS | SettingsScreen | `app/src/main/java/com/example/ui/screens/SettingsScreen.kt:74` | /settings | settings | Dark mode, language/location/currency links, support/legal/admin |
| SETTINGS_LANGUAGE | SettingsLanguageScreen | `app/src/main/java/com/example/ui/screens/SettingsSubPages.kt:105` | /settings/language | settings | AR/EN/FR, persistent choice |
| SETTINGS_LOCATION | SettingsLocationScreen | `app/src/main/java/com/example/ui/screens/SettingsSubPages.kt:231` | /settings/location | settings | Country and city save |
| SETTINGS_CURRENCY | SettingsCurrencyPickerScreen | `app/src/main/java/com/example/ui/screens/SettingsSubPages.kt:480` | /settings/currency | settings | Currency picker scoped by selected city |
| SETTINGS_PRIVACY | SettingsInfoDetailScreen | `app/src/main/java/com/example/ui/screens/SettingsSubPages.kt:764` | /settings/privacy | legal | Privacy kind |
| SETTINGS_SECURITY | SettingsInfoDetailScreen | `app/src/main/java/com/example/ui/screens/SettingsSubPages.kt:764` | /settings/security | legal | Security kind |
| SETTINGS_TERMS | SettingsInfoDetailScreen | `app/src/main/java/com/example/ui/screens/SettingsSubPages.kt:764` | /settings/terms | legal | Terms kind |
| SETTINGS_ABOUT | SettingsInfoDetailScreen | `app/src/main/java/com/example/ui/screens/SettingsSubPages.kt:764` | /settings/about | legal | About kind |
| ADMIN | AdminScreen | `app/src/main/java/com/example/ui/screens/AdminScreen.kt:127` | /admin | administration | Passcode gate, Google sign-in, 8 tabs, draft publish/discard |
| SUB_MODERATOR | SubModeratorScreen | `app/src/main/java/com/example/ui/screens/SubModeratorScreen.kt:84` | /moderator | administration | Role-scoped currency/product and variants, Google sign-in/sign-out |
