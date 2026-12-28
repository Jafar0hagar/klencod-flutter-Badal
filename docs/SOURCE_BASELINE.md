# Source baseline
- Repository: https://github.com/Jafar0hagar/Badal-app (private), branch main.
- Commit: `1905d72f7435b366b879a8d20b30013792abb807`; tree: `406285200fabe1975bbb8e0874a264de41b0139d`; commit timestamp 2026-12-21T20:20:47Z.
- Recovered exact 96 Git blobs through authenticated connector (91 unique, duplicate assets preserved). A normal git remote read failed due missing CLI login; certificate-aware retry returned “could not read Username”. Instead verified blob sizes and SHA-1 and reconstructed the full local Git index; `git write-tree` returned the exact remote tree. No remote attached to snapshot.
- Android applicationId: com.aistudio.badal.rateapp; namespace com.example; versionName 21.0; versionCode 21; compile SDK 36 minor API 1; target 36; min 24; Java source/target 11.
- Source named Firestore database ID: ai-studio-android-c75b02cf-c913-4f0b-b830-edd1647725e4. Actual Firebase project registration, deployed rules/data, Google OAuth certificate and Play release history not verified (not in repo).
- Target requested: Jafar0hagar/badal-app-00, private, main and migration/flutter. Connector returned 404 on repository lookup; nonexistence is not definitive because lack of access also yields 404. Connector exposes no create-repository operation. No remote was created or modified.
- Evidence capture date: 2026-12-28. Source app not built or run; no changes to source remote or production Firebase.
