# Feature inventory — static evidence
No feature here is marked runtime-tested. “Not found” means no matching dedicated implementation found in the tracked baseline; do not reintroduce it.
| Feature | Source status | Evidence (relative Kotlin file unless root) | Observed semantics |
| --- | --- | --- | --- |
| Splash | implemented | BadalViewModel.kt:651; SplashScreen.kt | 2.4s first / 5.6s returning auto transitions; early dismissal |
| First-launch onboarding | implemented | BadalViewModel.kt:683–782; BadalRepository.kt:36–45 | Saved completion; replay; conditional skip |
| Country selection | implemented | LocationSetupScreens.kt:65 | Custom Firestore countries; skip allowed |
| City selection | implemented | LocationSetupScreens.kt:265 | Country filter, skip allowed |
| Currency selection | implemented | LocationSetupScreens.kt:476 | Setup and settings; preserve global fallback behavior pending decision |
| Saved location preferences | implemented | BadalRepository.kt:767–785 | Android badal_prefs keys |
| Home | implemented | HomeScreen.kt:39 | Original card, banners, 4 quick services, featured products |
| Real-time currency exchange rates | implemented | FirestoreManager.kt:489 | Listener up to 200 ordered by createdAt; ignores empty result in VM |
| Entry and exit prices | implemented | BadalModels.kt:10; CommonComponents.kt:317 | independent buyPrice/sellPrice |
| Currency calculator | implemented | BadalViewModel.kt:1148–1187; 3050–3071 | Double, buyPrice/quantity; integer formatted rounding, both directions |
| Exchange rate history | implemented | FirestoreManager.kt:507–535; PricesScreen.kt:595 | embedded points, sparkline; writes last 10 |
| Currency comparisons | partial/not separate | PricesScreen.kt; BadalModels.kt | Currency selection and displayed dual rates; no branch comparison route or entities |
| Products catalog | implemented | ProductsScreen.kt:62; BadalViewModel.kt:1189–1253 | Filtering, in-stock, variants |
| Product details | embedded only | CommonComponents.kt:691; AdminProductDialogs.kt | Product card info and supplier dialog; no detail route |
| Favorites | implemented | BadalViewModel.kt:1235; ProductsScreen.kt | Favorite filter/IDs, notifications; no independent route |
| Advertisement carousel | implemented | HomeScreen.kt:98; HomeScreenComponents.kt:282 | Active and city logic; hidden if none; per-promo duration |
| Agencies and branches | not implemented independently | BadalModels.kt:33; MainActivity.kt | Only CityInfo.branchName; no agency/branch collection or routes |
| Notifications | implemented with gaps | BadalNotificationManager.kt; BadalViewModel.kt:2698–2880 | Local OS notifications + inbox; no FCM/background worker in manifest/dependencies; product alerts unscoped |
| Contact information | implemented | ContactScreen.kt:66; BadalViewModel.kt:1285–1355 | WhatsApp, call, URLs, supplier contacts |
| Settings | implemented | SettingsScreen.kt:74 | Links, toggle, location and legal |
| Language settings | implemented | SettingsSubPages.kt:105; AppStrings.kt | ar/en/fr; some embedded Arabic literals |
| Appearance settings | embedded only | SettingsScreen.kt; BadalViewModel.kt:1118 | Dark toggle, no separate screen |
| Currency display settings | implemented | SettingsSubPages.kt:480 | Select primary currency; digit formatting in config |
| Notification settings | not found | MainActivity.kt:211; SettingsScreen.kt | Startup permission request; no preference toggle found |
| FAQ | not found | BadalModels.kt:207–229 | No dedicated FAQ route |
| About application | implemented | SettingsInfoDetailScreen; AppStrings.kt | About kind and legal bottom sheet |
| Terms and conditions | implemented | SettingsInfoDetailScreen; LegalInfoSheet.kt | Terms kind |
| Privacy policy | implemented | SettingsInfoDetailScreen; LegalInfoSheet.kt | Privacy kind |
| Administrator authentication | implemented with conflict | AdminAuthManager.kt; BadalViewModel.kt:2009–2171 | Google + local PIN gate, cloud checks and local fallback |
| Administrator dashboard | implemented | AdminScreen.kt:127,203 | Eight tabs, summary ribbon; no independent dashboard route |
| Currency management | implemented | AdminScreen.kt:1065; BadalViewModel.kt:1386–1680 | Draft edit/add/publish/delete; scoped price updates |
| Product management | implemented | AdminScreen.kt:2494; AdminProductDialogs.kt | Catalog, suppliers, variations, stock, cascade |
| Country/city management | implemented | AdminLocationAndAdsTabs.kt:72 | Create/delete custom places |
| Advertisement management | implemented | AdminLocationAndAdsTabs.kt:384 | Create/delete/toggle, Super Admin only |
| Reports | not found independently | AdminScreen.kt:203; firestore.rules | Summary only; no reports collection/tab |
| User permissions | implemented with conflict | firestore.rules; BadalViewModel.kt:463–497 | Super Admin + currency/product moderator; no larger agency role hierarchy |
| Audit logs | not found | firestore.rules; FirestoreManager.kt | Diagnostics logging, no dedicated audit collection or route |
| Orders | implemented administration; customer flow reachability unverified | AdminScreen.kt:3021; BadalViewModel.kt:2880+ | Admin status/delete/contact; customer order methods exist; WhatsApp is wired user route |
| Market alerts | implemented | AdminScreen.kt:3226; BadalViewModel.kt:2661–2697 | Target country/city/currency or global |
| Supplier/variant management | implemented with scope caveat | AdminProductDialogs.kt; SubModeratorScreen.kt | Target product and child variants; independent ownership not verified by supplier ID |
| Security info | implemented | SettingsSubPages.kt:764 | Security legal kind |
| Shop config | implemented | AdminScreen.kt:3576 | Phone/social/digit format |
