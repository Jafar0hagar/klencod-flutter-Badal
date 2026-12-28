# Navigation mapping (draft)
Source: MainActivity.kt BadalAppRoot and BadalViewModel.kt:651–815,981–1046.
| Source route | Flutter route |
| --- | --- |
| SPLASH | /splash |
| ONBOARDING | /onboarding |
| SELECT_COUNTRY | /setup/country |
| SELECT_CITY | /setup/city |
| SELECT_CURRENCY | /setup/currency |
| HOME | / |
| PRICES | /prices |
| CALCULATOR | /calculator |
| PRODUCTS | /products |
| CONTACT | /contact |
| SETTINGS | /settings |
| SETTINGS_LANGUAGE | /settings/language |
| SETTINGS_LOCATION | /settings/location |
| SETTINGS_CURRENCY | /settings/currency |
| SETTINGS_PRIVACY | /settings/privacy |
| SETTINGS_SECURITY | /settings/security |
| SETTINGS_TERMS | /settings/terms |
| SETTINGS_ABOUT | /settings/about |
| ADMIN | /admin |
| SUB_MODERATOR | /moderator |
## State transitions
- First launch SPLASH -> ONBOARDING after 2400ms; completion -> country only if countries/cities exist and no saved location, otherwise HOME. Country -> city when present, otherwise HOME. City -> currency when available, otherwise HOME. Currency confirm persists chosen IDs and completion. Returning SPLASH -> HOME after 5600ms.
- Source supports dismiss/skip paths and explicit replay. Country/city “continue without location” directly navigate home; investigate whether completion persists before any fix.
- Main routes HOME, PRICES, CALCULATOR, PRODUCTS, SETTINGS, CONTACT show bottom bar when selected; visual button list from BadalBottomNav, not a newly added tab. Same PricesScreen for Prices/Calculator.
- Back dismisses inbox then sheets; setup back order currency -> city -> country -> onboarding -> splash; main stack, settings fallback, home fallback. Preserve state restoration and transition fade in/out.
- Admin route gate is shown unless Super Admin local role unlocked. Active moderator entering ADMIN redirects to SUB_MODERATOR. SUB_MODERATOR requires active role. Signout returns HOME; server authorization remains independent.
- Map dialog, legal sheet, notification sheet, supplier picker and toast as overlays; don't create fake separate pages.
