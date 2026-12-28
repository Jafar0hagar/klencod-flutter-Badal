# Badal App 00 — source audit (static)
Status: **PARTIALLY VERIFIED / STOP GATE**. Exact snapshot acquisition passed. Source baseline, inventory, declarations, routes, rules, dependency versions, models, state, localization keys, assets and tests were indexed. Targeted semantic inspection covered navigation, cache, calculator, UI theme/structure, authentication, Firestore operations/rules, notifications, and upgrade identity. A full manual per-function behavior review, build, runtime reference screenshots and live backend validation are not asserted complete.
## Scope and evidence
- 96 tracked files; 31 Kotlin files; 28 production Kotlin files; 23,903 Kotlin source/test lines. Static parser found 20 enum routes, 75 @Composable declarations, 350 named production function declarations (regex index; not a Kotlin AST).
- All source files acquired and hashed; local tree equals remote tree `406285200fabe1975bbb8e0874a264de41b0139d`.
- No original remote modification, no production database changes, no publishing.
## Architecture
MainActivity.kt -> BadalAppRoot composables -> BadalViewModel MutableStateFlow -> BadalRepository Android SharedPreferences + FirestoreManager named Firestore database. One Activity, explicit enum state routing, BackHandler, animated fade. Local caches and draft admin edits, live snapshot merge, error callbacks, location/notification/favorite state. AdminAuthManager delegates Google Credential Manager -> Firebase Auth; SecurityHelper local PIN validation.
## UI baseline
Gold/brown primary, existing red/green accents, Light/Dark palettes, Tajawal variants, native Compose icons. 20 routes, 8 admin tabs; exact assets including intro GIF and notification WAV. Visual references require running original; public/assets contains existing reference artifacts but no runtime screenshot acceptance measured. No design restoration for features absent from baseline.
## Source tests
Kotlin unit, Robolectric and instrumented test declarations plus 9 Firestore rules tests. None executed in this environment. Exact test inventory in TEST_REPORT.
## Critical findings
See KNOWN_ISSUES for evidence, source-specific conflicts, and approval decisions. In particular city isolation, legacy embedded verifier, decimal-vs-double, notification/background behavior, and missing production configuration. These cannot be silently resolved without changing original behavior or security contract.
## Gate
Phase 1 acquisition and static inventories completed; semantic/runtime audit not accepted. Phase 2 planning drafts supplied, not marked completed; phase 3 screenshot comparison and phase 4 remote creation have not started. No production Flutter code yet, per strict sequential protocol.
