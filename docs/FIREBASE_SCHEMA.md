# Firebase contract inventory
Database ID: `ai-studio-android-c75b02cf-c913-4f0b-b830-edd1647725e4`; from firebase.json and firebase_applet_config.xml. FirestoreManager.kt:86–107 explicitly forbids default-database fallback; persistent 100 MiB cache. Project ID/registration not available in tracked files. **Do not connect or write to production using guessed configuration.**
Default deny with specific exceptions. All fields and roles refer to the tracked schema/rules, not verified deployed rules. Types are Firestore wire types; model values differ on optional defaults.
| Collection | Access in firestore.rules | Blueprint / rules field inventory |
| --- | --- | --- |
| currencies | Public get/list; admin CRUD; assigned currency moderator updates only price/change/history/updatedAt. | `id` (string) required, `name` (string) required, `flag` (string), `unit` (string), `quantity` (number), `calcLabel` (string), `noteText` (string), `buyPrice` (number) required, `sellPrice` (number) required, `defaultAmount` (number), `countryId` (string), `cityId` (string), `quoteCurrencyName` (string), `pairType` (string), `change` (string), `history` (array), `createdAt` (number), `updatedAt` (number) |
| products | Public get/list; admin CRUD; assigned product moderator updates allowed fields, creates/deletes child variants. | `id` (string) required, `name` (string) required, `category` (string), `price` (number) required, `unit` (string) required, `inStock` (boolean), `imageKey` (string), `imageUrl` (string), `image` (string), `subtitle` (string), `productType` (string), `parentProductId` (string), `createdAt` (number), `updatedAt` (number) |
| alerts | Public get/list; admin writes. | `id` (string) required, `title` (string) required, `text` (string) required, `time` (string), `unread` (boolean), `createdAt` (number), `targetCountryId` (string), `targetCityId` (string), `targetCurrencyId` (string) |
| config | Public get, no list; admin writes. Canonical document general. | `whatsapp` (string), `phone` (string), `whatsappChannelUrl` (string), `tiktokUrl` (string), `facebookUrl` (string), `digitFormat` (string), `lastUpdated` (number) |
| custom_countries | Public get/list; admin writes. | `id` (string) required, `name` (string) required, `flag` (string) |
| custom_cities | Public get/list; admin writes. | `id` (string) required, `countryId` (string) required, `name` (string) required, `branchName` (string) |
| commercial_promos | Public get/list; admin writes. | `id` (string) required, `title` (string) required, `subtitle` (string), `badge` (string), `imageUrl` (string), `targetUrl` (string), `whatsapp` (string), `ctaLabel` (string), `durationSeconds` (number), `isActive` (boolean), `createdAt` (number), `targetCityId` (string) |
| orders | Admin or matching signed-in owner reads; pending guest submissions allowed; admin updates/deletes. | `id` (string) required, `productName` (string) required, `price` (number), `unit` (string), `customerName` (string) required, `customerPhone` (string) required, `notes` (string), `status` (string) required, `timestamp` (string), `createdAt` (number); ownerUid optional string (rules + mapper; absent from blueprint) |
| moderators | Admin CRUD/list; verified linked moderator own get only; sensitive hash. | `id` (string) required, `name` (string) required, `targetType` (string) required, `targetId` (string) required, `targetName` (string), `whatsapp` (string), `passcodeHash` (string) required, `email` (string), `createdAt` (number) |
| moderator_access | Admin writes/list; matching verified email may get own mapping. | `email` (string) required, `moderatorId` (string) required, `targetType` (string) required, `targetId` (string) required, `updatedAt` (number) |
| admins | Signed-in UID may get own entry; client writes/list denied. | `email` (string) |
## Query contracts
- currencies ascending createdAt limit 200; products ascending limit 500; alerts descending limit 50; orders descending limit 50 optional status filter; commercial_promos active-only filter when non-admin, descending createdAt limit 30; config/general snapshot; countries/cities listeners; refresh limits 100/200 respectively; moderators/admin access privileged.
- Batch cap 450. Bundle writes create/update linked moderators and access maps; product deletion may cascade. Never run seedIfEmpty/push/delete against production during migration.
- history is embedded timestamp/price map list; writer takeLast(10), rules max 20 and check first only. Epoch milliseconds stored as numbers. Keep exact old field keys and types; avoid silently replacing numbers with strings or Timestamp.
## Index inventory
| Collection | Fields |
| --- | --- |
| orders | status ASCENDING, createdAt DESCENDING |
| orders | ownerUid ASCENDING, createdAt DESCENDING |
| commercial_promos | isActive ASCENDING, createdAt DESCENDING |
| alerts | targetCityId ASCENDING, createdAt DESCENDING |
| alerts | targetCurrencyId ASCENDING, createdAt DESCENDING |
| products | category ASCENDING, createdAt ASCENDING |
| products | parentProductId ASCENDING, createdAt ASCENDING |
| currencies | cityId ASCENDING, createdAt ASCENDING |
## Emulator
firebase.json specifies Firestore 127.0.0.1:8085, named database. Source FirestoreManager does not itself call useEmulator. Test bootstrap must explicitly bind emulators before repository creation; reject production config during automated tests.
