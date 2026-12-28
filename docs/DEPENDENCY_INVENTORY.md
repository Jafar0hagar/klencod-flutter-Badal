# Dependency inventory
Gradle wrapper 9.3.1; AGP 9.1.1; Kotlin 2.2.10, KSP 2.3.5; Java bytecode 11. Android release minify and resource shrink enabled. Signing expects external keystore and env values; no key is included. Google Services missing-config strategy warns, but required client resources must exist at runtime/build. No Flutter SDK/dependency versions selected or verified.
## Catalog version keys
| Key | Source version |
| --- | --- |
| agp | 9.1.1 |
| coreKtx | 1.18.0 |
| junit | 4.13.2 |
| junitVersion | 1.3.0 |
| espressoCore | 3.7.0 |
| lifecycleRuntimeKtx | 2.8.7 |
| lifecycleViewmodelCompose | 2.8.7 |
| lifecycleRuntimeCompose | 2.8.7 |
| activityCompose | 1.10.1 |
| kotlin | 2.2.10 |
| composeBom | 2024.09.00 |
| googleDevtoolsKsp | 2.3.5 |
| navigationCompose | 2.8.9 |
| roomRuntime | 2.7.0 |
| roomKtx | 2.7.0 |
| roomCompiler | 2.7.0 |
| kotlinxCoroutinesTest | 1.10.2 |
| core | 1.6.1 |
| runner | 1.6.2 |
| coilCompose | 2.7.0 |
| retrofit | 2.12.0 |
| converterMoshi | 2.12.0 |
| kotlinxCoroutinesAndroid | 1.10.2 |
| kotlinxCoroutinesCore | 1.10.2 |
| accompanistPermissions | 0.37.3 |
| playServicesLocation | 21.3.0 |
| cameraCamera2 | 1.5.0 |
| cameraLifecycle | 1.5.0 |
| cameraView | 1.5.0 |
| cameraCore | 1.5.0 |
| loggingInterceptor | 4.10.0 |
| okhttp | 4.10.0 |
| moshiKotlin | 1.15.2 |
| moshiKotlinCodegen | 1.15.2 |
| datastorePreferences | 1.1.7 |
| robolectric | 4.16.1 |
| firebaseBom | 34.17.0 |
| secretsGradlePlugin | 2.0.1 |
| googleServices | 4.5.0 |
| credentials | 1.5.0 |
| googleid | 1.1.1 |
## Declared dependencies
| app/build.gradle.kts line | Status | Declaration |
| --- | --- | --- |
| 87 | active declaration | implementation(platform(libs.androidx.compose.bom)) |
| 88 | active declaration | implementation(platform(libs.firebase.bom)) |
| 89 | inactive/commented | // implementation(libs.accompanist.permissions) |
| 90 | active declaration | implementation(libs.androidx.activity.compose) |
| 91 | inactive/commented | // implementation(libs.androidx.camera.camera2) |
| 92 | inactive/commented | // implementation(libs.androidx.camera.core) |
| 93 | inactive/commented | // implementation(libs.androidx.camera.lifecycle) |
| 94 | inactive/commented | // implementation(libs.androidx.camera.view) |
| 95 | active declaration | implementation(libs.androidx.compose.material.icons.core) |
| 96 | active declaration | implementation(libs.androidx.compose.material.icons.extended) |
| 97 | active declaration | implementation(libs.androidx.compose.material3) |
| 98 | active declaration | implementation(libs.androidx.compose.ui) |
| 99 | active declaration | implementation(libs.androidx.compose.ui.graphics) |
| 100 | active declaration | implementation(libs.androidx.compose.ui.tooling.preview) |
| 101 | active declaration | implementation(libs.androidx.core.ktx) |
| 102 | inactive/commented | // implementation(libs.androidx.datastore.preferences) |
| 103 | active declaration | implementation(libs.androidx.lifecycle.runtime.compose) |
| 104 | active declaration | implementation(libs.androidx.lifecycle.runtime.ktx) |
| 105 | active declaration | implementation(libs.androidx.lifecycle.viewmodel.compose) |
| 106 | inactive/commented | // implementation(libs.androidx.navigation.compose) |
| 107 | inactive/commented | // implementation(libs.androidx.room.ktx) |
| 108 | inactive/commented | // implementation(libs.androidx.room.runtime) |
| 109 | active declaration | implementation(libs.coil.compose) |
| 110 | inactive/commented | // implementation(libs.converter.moshi) |
| 112 | active declaration | implementation(libs.firebase.firestore) |
| 115 | active declaration | implementation(libs.firebase.auth) |
| 116 | active declaration | implementation(libs.androidx.credentials) |
| 117 | active declaration | implementation(libs.androidx.credentials.play.services) |
| 118 | active declaration | implementation(libs.googleid) |
| 119 | inactive/commented | // implementation(libs.firebase.appcheck.recaptcha) |
| 120 | inactive/commented | // implementation(libs.firebase.appcheck.debug) |
| 121 | active declaration | implementation(libs.kotlinx.coroutines.android) |
| 122 | active declaration | implementation(libs.kotlinx.coroutines.core) |
| 123 | inactive/commented | // implementation(libs.logging.interceptor) |
| 124 | inactive/commented | // implementation(libs.moshi.kotlin) |
| 125 | inactive/commented | // implementation(libs.okhttp) |
| 126 | inactive/commented | // implementation(libs.play.services.location) |
| 127 | inactive/commented | // implementation(libs.retrofit) |
| 128 | active declaration | testImplementation(libs.androidx.compose.ui.test.junit4) |
| 129 | active declaration | testImplementation(libs.androidx.core) |
| 130 | active declaration | testImplementation(libs.androidx.junit) |
| 131 | active declaration | testImplementation(libs.junit) |
| 132 | active declaration | testImplementation(libs.kotlinx.coroutines.test) |
| 133 | active declaration | testImplementation(libs.robolectric) |
| 134 | active declaration | androidTestImplementation(platform(libs.androidx.compose.bom)) |
| 135 | active declaration | androidTestImplementation(libs.androidx.compose.ui.test.junit4) |
| 136 | active declaration | androidTestImplementation(libs.androidx.espresso.core) |
| 137 | active declaration | androidTestImplementation(libs.androidx.junit) |
| 138 | active declaration | androidTestImplementation(libs.androidx.runner) |
| 139 | active declaration | debugImplementation(libs.androidx.compose.ui.test.manifest) |
| 140 | active declaration | debugImplementation(libs.androidx.compose.ui.tooling) |
## Candidate migration dependency families (not pinned or installed)
Flutter SDK + flutter_localizations; flutter_riverpod; go_router; firebase_core, firebase_auth, cloud_firestore, google_sign_in; local notifications; a verified decimal arithmetic package; shared_preferences/Android preferences bridge; url_launcher. Select packages only after SDK compatibility verification; add secure storage only for legitimate secrets; no FCM dependency unless separately approved because source has no FCM service.
