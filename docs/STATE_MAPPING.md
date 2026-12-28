# Riverpod state mapping (draft)
State declarations detected from StateFlow annotations. Source controller methods below are a full regex inventory; map semantics, not just names. No state or function marked migrated. Source test-only hooks must stay test-only.
| State | Kotlin type | Source | Candidate |
| --- | --- | --- | --- |
| adminUserEmail | String? | `app/src/main/java/com/example/ui/BadalViewModel.kt:57` | immutable feature provider / selector, preserve lifecycle |
| isCloudAuthenticated | Boolean | `app/src/main/java/com/example/ui/BadalViewModel.kt:60` | immutable feature provider / selector, preserve lifecycle |
| currentScreen | BadalScreen | `app/src/main/java/com/example/ui/BadalViewModel.kt:71` | immutable feature provider / selector, preserve lifecycle |
| isReturningUser | Boolean | `app/src/main/java/com/example/ui/BadalViewModel.kt:74` | immutable feature provider / selector, preserve lifecycle |
| showReturningSplash | Boolean | `app/src/main/java/com/example/ui/BadalViewModel.kt:76` | immutable feature provider / selector, preserve lifecycle |
| cloudSyncError | String? | `app/src/main/java/com/example/ui/BadalViewModel.kt:80` | immutable feature provider / selector, preserve lifecycle |
| lastServerSyncAt | Long | `app/src/main/java/com/example/ui/BadalViewModel.kt:81` | immutable feature provider / selector, preserve lifecycle |
| isDarkMode | Boolean | `app/src/main/java/com/example/ui/BadalViewModel.kt:93` | immutable feature provider / selector, preserve lifecycle |
| appLanguage | AppLanguage | `app/src/main/java/com/example/ui/BadalViewModel.kt:96` | immutable feature provider / selector, preserve lifecycle |
| settings | ShopSettings | `app/src/main/java/com/example/ui/BadalViewModel.kt:99` | immutable feature provider / selector, preserve lifecycle |
| currencies | List<Currency> | `app/src/main/java/com/example/ui/BadalViewModel.kt:102` | immutable feature provider / selector, preserve lifecycle |
| activeCurrencyIndex | Int | `app/src/main/java/com/example/ui/BadalViewModel.kt:105` | immutable feature provider / selector, preserve lifecycle |
| products | List<Product> | `app/src/main/java/com/example/ui/BadalViewModel.kt:108` | immutable feature provider / selector, preserve lifecycle |
| allCountries | List<CountryInfo> | `app/src/main/java/com/example/ui/BadalViewModel.kt:112` | immutable feature provider / selector, preserve lifecycle |
| customCities | List<CityInfo> | `app/src/main/java/com/example/ui/BadalViewModel.kt:115` | immutable feature provider / selector, preserve lifecycle |
| commercialPromos | List<CommercialPromo> | `app/src/main/java/com/example/ui/BadalViewModel.kt:118` | immutable feature provider / selector, preserve lifecycle |
| selectedCountryId | String | `app/src/main/java/com/example/ui/BadalViewModel.kt:121` | immutable feature provider / selector, preserve lifecycle |
| selectedCityId | String | `app/src/main/java/com/example/ui/BadalViewModel.kt:124` | immutable feature provider / selector, preserve lifecycle |
| selectedCurrencyId | String | `app/src/main/java/com/example/ui/BadalViewModel.kt:127` | immutable feature provider / selector, preserve lifecycle |
| showLocationDialog | Boolean | `app/src/main/java/com/example/ui/BadalViewModel.kt:143` | immutable feature provider / selector, preserve lifecycle |
| favoriteProductIds | Set<String> | `app/src/main/java/com/example/ui/BadalViewModel.kt:147` | immutable feature provider / selector, preserve lifecycle |
| notifications | List<AppNotification> | `app/src/main/java/com/example/ui/BadalViewModel.kt:150` | immutable feature provider / selector, preserve lifecycle |
| unreadNotificationCount | Int | `app/src/main/java/com/example/ui/BadalViewModel.kt:153` | immutable feature provider / selector, preserve lifecycle |
| showNotificationsSheet | Boolean | `app/src/main/java/com/example/ui/BadalViewModel.kt:162` | immutable feature provider / selector, preserve lifecycle |
| onboardingIndex | Int | `app/src/main/java/com/example/ui/BadalViewModel.kt:166` | immutable feature provider / selector, preserve lifecycle |
| calcForeign | String | `app/src/main/java/com/example/ui/BadalViewModel.kt:171` | immutable feature provider / selector, preserve lifecycle |
| calcSdg | String | `app/src/main/java/com/example/ui/BadalViewModel.kt:174` | immutable feature provider / selector, preserve lifecycle |
| searchQuery | String | `app/src/main/java/com/example/ui/BadalViewModel.kt:178` | immutable feature provider / selector, preserve lifecycle |
| selectedCategory | String | `app/src/main/java/com/example/ui/BadalViewModel.kt:181` | immutable feature provider / selector, preserve lifecycle |
| selectedProductType | String | `app/src/main/java/com/example/ui/BadalViewModel.kt:184` | immutable feature provider / selector, preserve lifecycle |
| productCategories | List<String> | `app/src/main/java/com/example/ui/BadalViewModel.kt:187` | immutable feature provider / selector, preserve lifecycle |
| productTypes | List<String> | `app/src/main/java/com/example/ui/BadalViewModel.kt:190` | immutable feature provider / selector, preserve lifecycle |
| filteredProducts | List<Product> | `app/src/main/java/com/example/ui/BadalViewModel.kt:195` | immutable feature provider / selector, preserve lifecycle |
| topProducts | List<Product> | `app/src/main/java/com/example/ui/BadalViewModel.kt:198` | immutable feature provider / selector, preserve lifecycle |
| activeSheet | SheetType | `app/src/main/java/com/example/ui/BadalViewModel.kt:219` | immutable feature provider / selector, preserve lifecycle |
| toastMessage | String? | `app/src/main/java/com/example/ui/BadalViewModel.kt:222` | immutable feature provider / selector, preserve lifecycle |
| supplierPickerState | Pair<Product, List<SubModerator>>? | `app/src/main/java/com/example/ui/BadalViewModel.kt:227` | immutable feature provider / selector, preserve lifecycle |
| isAdminUnlocked | Boolean | `app/src/main/java/com/example/ui/BadalViewModel.kt:231` | immutable feature provider / selector, preserve lifecycle |
| isAuthLoading | Boolean | `app/src/main/java/com/example/ui/BadalViewModel.kt:234` | immutable feature provider / selector, preserve lifecycle |
| authErrorMessage | String? | `app/src/main/java/com/example/ui/BadalViewModel.kt:237` | immutable feature provider / selector, preserve lifecycle |
| alerts | List<MarketAlert> | `app/src/main/java/com/example/ui/BadalViewModel.kt:245` | immutable feature provider / selector, preserve lifecycle |
| hasMoreAlerts | Boolean | `app/src/main/java/com/example/ui/BadalViewModel.kt:248` | immutable feature provider / selector, preserve lifecycle |
| isLoadingMoreAlerts | Boolean | `app/src/main/java/com/example/ui/BadalViewModel.kt:251` | immutable feature provider / selector, preserve lifecycle |
| orders | List<CustomerOrder> | `app/src/main/java/com/example/ui/BadalViewModel.kt:254` | immutable feature provider / selector, preserve lifecycle |
| hasMoreOrders | Boolean | `app/src/main/java/com/example/ui/BadalViewModel.kt:257` | immutable feature provider / selector, preserve lifecycle |
| isLoadingMoreOrders | Boolean | `app/src/main/java/com/example/ui/BadalViewModel.kt:260` | immutable feature provider / selector, preserve lifecycle |
| draftSettings | ShopSettings | `app/src/main/java/com/example/ui/BadalViewModel.kt:264` | immutable feature provider / selector, preserve lifecycle |
| draftCurrencies | List<Currency> | `app/src/main/java/com/example/ui/BadalViewModel.kt:267` | immutable feature provider / selector, preserve lifecycle |
| draftProducts | List<Product> | `app/src/main/java/com/example/ui/BadalViewModel.kt:270` | immutable feature provider / selector, preserve lifecycle |
| moderators | List<SubModerator> | `app/src/main/java/com/example/ui/BadalViewModel.kt:274` | immutable feature provider / selector, preserve lifecycle |
| adminRole | AdminRole | `app/src/main/java/com/example/ui/BadalViewModel.kt:277` | immutable feature provider / selector, preserve lifecycle |
| currentSubModerator | SubModerator? | `app/src/main/java/com/example/ui/BadalViewModel.kt:280` | immutable feature provider / selector, preserve lifecycle |
## Controller method inventory
| Method | Source | Target responsibility |
| --- | --- | --- |
| getOnboardingItems | `app/src/main/java/com/example/data/BadalRepository.kt:12` | data/datasources/local_preferences.dart |
| isFirstLaunch | `app/src/main/java/com/example/data/BadalRepository.kt:36` | data/datasources/local_preferences.dart |
| hasCompletedOnboarding | `app/src/main/java/com/example/data/BadalRepository.kt:38` | data/datasources/local_preferences.dart |
| setFirstLaunchCompleted | `app/src/main/java/com/example/data/BadalRepository.kt:40` | data/datasources/local_preferences.dart |
| isDarkMode | `app/src/main/java/com/example/data/BadalRepository.kt:47` | data/datasources/local_preferences.dart |
| setDarkMode | `app/src/main/java/com/example/data/BadalRepository.kt:49` | data/datasources/local_preferences.dart |
| loadAppLanguage | `app/src/main/java/com/example/data/BadalRepository.kt:53` | data/datasources/local_preferences.dart |
| saveAppLanguage | `app/src/main/java/com/example/data/BadalRepository.kt:56` | data/datasources/local_preferences.dart |
| loadSettings | `app/src/main/java/com/example/data/BadalRepository.kt:60` | data/datasources/local_preferences.dart |
| saveSettings | `app/src/main/java/com/example/data/BadalRepository.kt:79` | data/datasources/local_preferences.dart |
| getAdminPasswordHash | `app/src/main/java/com/example/data/BadalRepository.kt:91` | data/datasources/local_preferences.dart |
| setAdminPasswordHash | `app/src/main/java/com/example/data/BadalRepository.kt:93` | data/datasources/local_preferences.dart |
| loadCurrencies | `app/src/main/java/com/example/data/BadalRepository.kt:97` | data/datasources/local_preferences.dart |
| saveCurrencies | `app/src/main/java/com/example/data/BadalRepository.kt:206` | data/datasources/local_preferences.dart |
| hasSavedCurrencies | `app/src/main/java/com/example/data/BadalRepository.kt:238` | data/datasources/local_preferences.dart |
| hasSavedProducts | `app/src/main/java/com/example/data/BadalRepository.kt:240` | data/datasources/local_preferences.dart |
| loadProducts | `app/src/main/java/com/example/data/BadalRepository.kt:242` | data/datasources/local_preferences.dart |
| saveProducts | `app/src/main/java/com/example/data/BadalRepository.kt:348` | data/datasources/local_preferences.dart |
| loadFavoriteProductIds | `app/src/main/java/com/example/data/BadalRepository.kt:370` | data/datasources/local_preferences.dart |
| saveFavoriteProductIds | `app/src/main/java/com/example/data/BadalRepository.kt:374` | data/datasources/local_preferences.dart |
| loadNotifications | `app/src/main/java/com/example/data/BadalRepository.kt:379` | data/datasources/local_preferences.dart |
| saveNotifications | `app/src/main/java/com/example/data/BadalRepository.kt:413` | data/datasources/local_preferences.dart |
| loadAlerts | `app/src/main/java/com/example/data/BadalRepository.kt:434` | data/datasources/local_preferences.dart |
| saveAlerts | `app/src/main/java/com/example/data/BadalRepository.kt:484` | data/datasources/local_preferences.dart |
| loadOrders | `app/src/main/java/com/example/data/BadalRepository.kt:501` | data/datasources/local_preferences.dart |
| saveOrders | `app/src/main/java/com/example/data/BadalRepository.kt:564` | data/datasources/local_preferences.dart |
| loadModerators | `app/src/main/java/com/example/data/BadalRepository.kt:583` | data/datasources/local_preferences.dart |
| saveModerators | `app/src/main/java/com/example/data/BadalRepository.kt:667` | data/datasources/local_preferences.dart |
| loadCustomCountries | `app/src/main/java/com/example/data/BadalRepository.kt:686` | data/datasources/local_preferences.dart |
| saveCustomCountries | `app/src/main/java/com/example/data/BadalRepository.kt:712` | data/datasources/local_preferences.dart |
| loadCustomCities | `app/src/main/java/com/example/data/BadalRepository.kt:725` | data/datasources/local_preferences.dart |
| saveCustomCities | `app/src/main/java/com/example/data/BadalRepository.kt:753` | data/datasources/local_preferences.dart |
| hasSavedLocation | `app/src/main/java/com/example/data/BadalRepository.kt:767` | data/datasources/local_preferences.dart |
| loadSavedCountryId | `app/src/main/java/com/example/data/BadalRepository.kt:769` | data/datasources/local_preferences.dart |
| loadSavedCityId | `app/src/main/java/com/example/data/BadalRepository.kt:771` | data/datasources/local_preferences.dart |
| saveLocation | `app/src/main/java/com/example/data/BadalRepository.kt:773` | data/datasources/local_preferences.dart |
| loadSavedCurrencyId | `app/src/main/java/com/example/data/BadalRepository.kt:781` | data/datasources/local_preferences.dart |
| saveSelectedCurrencyId | `app/src/main/java/com/example/data/BadalRepository.kt:783` | data/datasources/local_preferences.dart |
| loadCommercialPromos | `app/src/main/java/com/example/data/BadalRepository.kt:788` | data/datasources/local_preferences.dart |
| saveCommercialPromos | `app/src/main/java/com/example/data/BadalRepository.kt:829` | data/datasources/local_preferences.dart |
| safeLong | `app/src/main/java/com/example/data/FirestoreManager.kt:79` | data/datasources/firestore_datasource.dart |
| safeDouble | `app/src/main/java/com/example/data/FirestoreManager.kt:82` | data/datasources/firestore_datasource.dart |
| handleFirestoreError | `app/src/main/java/com/example/data/FirestoreManager.kt:111` | data/datasources/firestore_datasource.dart |
| clearLastSyncError | `app/src/main/java/com/example/data/FirestoreManager.kt:158` | data/datasources/firestore_datasource.dart |
| toUserFriendlyError | `app/src/main/java/com/example/data/FirestoreManager.kt:162` | data/datasources/firestore_datasource.dart |
| markSynced | `app/src/main/java/com/example/data/FirestoreManager.kt:179` | data/datasources/firestore_datasource.dart |
| parseCurrencyDoc | `app/src/main/java/com/example/data/FirestoreManager.kt:187` | data/datasources/firestore_datasource.dart |
| parseProductDoc | `app/src/main/java/com/example/data/FirestoreManager.kt:239` | data/datasources/firestore_datasource.dart |
| parseAlertDoc | `app/src/main/java/com/example/data/FirestoreManager.kt:281` | data/datasources/firestore_datasource.dart |
| parseConfigDoc | `app/src/main/java/com/example/data/FirestoreManager.kt:301` | data/datasources/firestore_datasource.dart |
| parseCountryDoc | `app/src/main/java/com/example/data/FirestoreManager.kt:320` | data/datasources/firestore_datasource.dart |
| parseCityDoc | `app/src/main/java/com/example/data/FirestoreManager.kt:327` | data/datasources/firestore_datasource.dart |
| parsePromoDoc | `app/src/main/java/com/example/data/FirestoreManager.kt:335` | data/datasources/firestore_datasource.dart |
| refreshAllFromServer | `app/src/main/java/com/example/data/FirestoreManager.kt:363` | data/datasources/firestore_datasource.dart |
| commitBatchedOps | `app/src/main/java/com/example/data/FirestoreManager.kt:455` | data/datasources/firestore_datasource.dart |
| commitNext | `app/src/main/java/com/example/data/FirestoreManager.kt:466` | data/datasources/firestore_datasource.dart |
| observeCurrencies | `app/src/main/java/com/example/data/FirestoreManager.kt:489` | data/datasources/firestore_datasource.dart |
| buildCurrencyMap | `app/src/main/java/com/example/data/FirestoreManager.kt:507` | data/datasources/firestore_datasource.dart |
| buildCurrencyPriceUpdateMap | `app/src/main/java/com/example/data/FirestoreManager.kt:528` | data/datasources/firestore_datasource.dart |
| pushCurrencies | `app/src/main/java/com/example/data/FirestoreManager.kt:536` | data/datasources/firestore_datasource.dart |
| upsertCurrency | `app/src/main/java/com/example/data/FirestoreManager.kt:571` | data/datasources/firestore_datasource.dart |
| upsertCurrencyWithBundle | `app/src/main/java/com/example/data/FirestoreManager.kt:588` | data/datasources/firestore_datasource.dart |
| updateCurrencyPrices | `app/src/main/java/com/example/data/FirestoreManager.kt:629` | data/datasources/firestore_datasource.dart |
| deleteCurrency | `app/src/main/java/com/example/data/FirestoreManager.kt:643` | data/datasources/firestore_datasource.dart |
| observeProducts | `app/src/main/java/com/example/data/FirestoreManager.kt:673` | data/datasources/firestore_datasource.dart |
| buildProductMap | `app/src/main/java/com/example/data/FirestoreManager.kt:691` | data/datasources/firestore_datasource.dart |
| buildProductModeratorUpdateMap | `app/src/main/java/com/example/data/FirestoreManager.kt:708` | data/datasources/firestore_datasource.dart |
| upsertProduct | `app/src/main/java/com/example/data/FirestoreManager.kt:720` | data/datasources/firestore_datasource.dart |
| updateProductByModerator | `app/src/main/java/com/example/data/FirestoreManager.kt:737` | data/datasources/firestore_datasource.dart |
| upsertProductWithBundle | `app/src/main/java/com/example/data/FirestoreManager.kt:754` | data/datasources/firestore_datasource.dart |
| deleteProductWithVariantsAndModerators | `app/src/main/java/com/example/data/FirestoreManager.kt:790` | data/datasources/firestore_datasource.dart |
| pushProducts | `app/src/main/java/com/example/data/FirestoreManager.kt:815` | data/datasources/firestore_datasource.dart |
| deleteProduct | `app/src/main/java/com/example/data/FirestoreManager.kt:849` | data/datasources/firestore_datasource.dart |
| observeAlerts | `app/src/main/java/com/example/data/FirestoreManager.kt:879` | data/datasources/firestore_datasource.dart |
| loadMoreAlerts | `app/src/main/java/com/example/data/FirestoreManager.kt:896` | data/datasources/firestore_datasource.dart |
| broadcastAlert | `app/src/main/java/com/example/data/FirestoreManager.kt:913` | data/datasources/firestore_datasource.dart |
| deleteAlert | `app/src/main/java/com/example/data/FirestoreManager.kt:934` | data/datasources/firestore_datasource.dart |
| parseOrderDoc | `app/src/main/java/com/example/data/FirestoreManager.kt:947` | data/datasources/firestore_datasource.dart |
| buildOrderMap | `app/src/main/java/com/example/data/FirestoreManager.kt:976` | data/datasources/firestore_datasource.dart |
| observeOrders | `app/src/main/java/com/example/data/FirestoreManager.kt:1000` | data/datasources/firestore_datasource.dart |
| loadMoreOrders | `app/src/main/java/com/example/data/FirestoreManager.kt:1026` | data/datasources/firestore_datasource.dart |
| submitOrder | `app/src/main/java/com/example/data/FirestoreManager.kt:1052` | data/datasources/firestore_datasource.dart |
| updateOrderStatus | `app/src/main/java/com/example/data/FirestoreManager.kt:1062` | data/datasources/firestore_datasource.dart |
| deleteOrder | `app/src/main/java/com/example/data/FirestoreManager.kt:1073` | data/datasources/firestore_datasource.dart |
| observeConfig | `app/src/main/java/com/example/data/FirestoreManager.kt:1086` | data/datasources/firestore_datasource.dart |
| buildConfigMap | `app/src/main/java/com/example/data/FirestoreManager.kt:1100` | data/datasources/firestore_datasource.dart |
| pushConfig | `app/src/main/java/com/example/data/FirestoreManager.kt:1110` | data/datasources/firestore_datasource.dart |
| observeModerators | `app/src/main/java/com/example/data/FirestoreManager.kt:1125` | data/datasources/firestore_datasource.dart |
| buildModeratorMap | `app/src/main/java/com/example/data/FirestoreManager.kt:1170` | data/datasources/firestore_datasource.dart |
| pushModerator | `app/src/main/java/com/example/data/FirestoreManager.kt:1185` | data/datasources/firestore_datasource.dart |
| buildModeratorAccessMap | `app/src/main/java/com/example/data/FirestoreManager.kt:1195` | data/datasources/firestore_datasource.dart |
| pushModeratorWithAccess | `app/src/main/java/com/example/data/FirestoreManager.kt:1204` | data/datasources/firestore_datasource.dart |
| deleteModeratorWithAccess | `app/src/main/java/com/example/data/FirestoreManager.kt:1225` | data/datasources/firestore_datasource.dart |
| fetchModeratorAccessForEmail | `app/src/main/java/com/example/data/FirestoreManager.kt:1243` | data/datasources/firestore_datasource.dart |
| observeModeratorAccess | `app/src/main/java/com/example/data/FirestoreManager.kt:1296` | data/datasources/firestore_datasource.dart |
| seedIfEmpty | `app/src/main/java/com/example/data/FirestoreManager.kt:1327` | data/datasources/firestore_datasource.dart |
| observeCountries | `app/src/main/java/com/example/data/FirestoreManager.kt:1427` | data/datasources/firestore_datasource.dart |
| upsertCountry | `app/src/main/java/com/example/data/FirestoreManager.kt:1440` | data/datasources/firestore_datasource.dart |
| deleteCountry | `app/src/main/java/com/example/data/FirestoreManager.kt:1458` | data/datasources/firestore_datasource.dart |
| observeCities | `app/src/main/java/com/example/data/FirestoreManager.kt:1474` | data/datasources/firestore_datasource.dart |
| upsertCity | `app/src/main/java/com/example/data/FirestoreManager.kt:1487` | data/datasources/firestore_datasource.dart |
| deleteCity | `app/src/main/java/com/example/data/FirestoreManager.kt:1506` | data/datasources/firestore_datasource.dart |
| observeCommercialPromos | `app/src/main/java/com/example/data/FirestoreManager.kt:1522` | data/datasources/firestore_datasource.dart |
| upsertPromo | `app/src/main/java/com/example/data/FirestoreManager.kt:1546` | data/datasources/firestore_datasource.dart |
| deletePromo | `app/src/main/java/com/example/data/FirestoreManager.kt:1573` | data/datasources/firestore_datasource.dart |
| reportSyncFailure | `app/src/main/java/com/example/ui/BadalViewModel.kt:85` | features/*/application/ |
| setNotifications | `app/src/main/java/com/example/ui/BadalViewModel.kt:155` | features/*/application/ |
| recomputeProductDerivedStates | `app/src/main/java/com/example/ui/BadalViewModel.kt:200` | features/*/application/ |
| setProducts | `app/src/main/java/com/example/ui/BadalViewModel.kt:212` | features/*/application/ |
| clearAuthError | `app/src/main/java/com/example/ui/BadalViewModel.kt:239` | features/*/application/ |
| startPromosListener | `app/src/main/java/com/example/ui/BadalViewModel.kt:292` | features/*/application/ |
| startModeratorAccessListener | `app/src/main/java/com/example/ui/BadalViewModel.kt:302` | features/*/application/ |
| startAdminCloudListeners | `app/src/main/java/com/example/ui/BadalViewModel.kt:358` | features/*/application/ |
| stopAdminCloudListeners | `app/src/main/java/com/example/ui/BadalViewModel.kt:418` | features/*/application/ |
| loadMoreAlerts | `app/src/main/java/com/example/ui/BadalViewModel.kt:428` | features/*/application/ |
| loadMoreOrders | `app/src/main/java/com/example/ui/BadalViewModel.kt:445` | features/*/application/ |
| isSuperAdminActive | `app/src/main/java/com/example/ui/BadalViewModel.kt:463` | features/*/application/ |
| requireSuperAdmin | `app/src/main/java/com/example/ui/BadalViewModel.kt:466` | features/*/application/ |
| activeModerator | `app/src/main/java/com/example/ui/BadalViewModel.kt:472` | features/*/application/ |
| canManageCurrency | `app/src/main/java/com/example/ui/BadalViewModel.kt:478` | features/*/application/ |
| canActAsProductModerator | `app/src/main/java/com/example/ui/BadalViewModel.kt:484` | features/*/application/ |
| authenticateSubModeratorForTest | `app/src/main/java/com/example/ui/BadalViewModel.kt:491` | features/*/application/ |
| scheduleSplashAutoTransition | `app/src/main/java/com/example/ui/BadalViewModel.kt:651` | features/*/application/ |
| dismissSplash | `app/src/main/java/com/example/ui/BadalViewModel.kt:670` | features/*/application/ |
| setOnboardingSlide | `app/src/main/java/com/example/ui/BadalViewModel.kt:683` | features/*/application/ |
| nextOnboarding | `app/src/main/java/com/example/ui/BadalViewModel.kt:689` | features/*/application/ |
| previousOnboarding | `app/src/main/java/com/example/ui/BadalViewModel.kt:697` | features/*/application/ |
| skipOnboarding | `app/src/main/java/com/example/ui/BadalViewModel.kt:708` | features/*/application/ |
| restartOnboardingFlow | `app/src/main/java/com/example/ui/BadalViewModel.kt:712` | features/*/application/ |
| markOnboardingComplete | `app/src/main/java/com/example/ui/BadalViewModel.kt:726` | features/*/application/ |
| completeOnboarding | `app/src/main/java/com/example/ui/BadalViewModel.kt:733` | features/*/application/ |
| selectOnboardingCountry | `app/src/main/java/com/example/ui/BadalViewModel.kt:744` | features/*/application/ |
| selectOnboardingCity | `app/src/main/java/com/example/ui/BadalViewModel.kt:759` | features/*/application/ |
| completeCurrencySetup | `app/src/main/java/com/example/ui/BadalViewModel.kt:775` | features/*/application/ |
| selectPrimaryCurrency | `app/src/main/java/com/example/ui/BadalViewModel.kt:784` | features/*/application/ |
| selectCountryAndCity | `app/src/main/java/com/example/ui/BadalViewModel.kt:793` | features/*/application/ |
| openLocationSelector | `app/src/main/java/com/example/ui/BadalViewModel.kt:807` | features/*/application/ |
| closeLocationSelector | `app/src/main/java/com/example/ui/BadalViewModel.kt:811` | features/*/application/ |
| handlePromoClick | `app/src/main/java/com/example/ui/BadalViewModel.kt:815` | features/*/application/ |
| saveCustomCountry | `app/src/main/java/com/example/ui/BadalViewModel.kt:834` | features/*/application/ |
| deleteCustomCountry | `app/src/main/java/com/example/ui/BadalViewModel.kt:847` | features/*/application/ |
| saveCustomCity | `app/src/main/java/com/example/ui/BadalViewModel.kt:855` | features/*/application/ |
| deleteCustomCity | `app/src/main/java/com/example/ui/BadalViewModel.kt:870` | features/*/application/ |
| citiesForCountry | `app/src/main/java/com/example/ui/BadalViewModel.kt:878` | features/*/application/ |
| currenciesForCity | `app/src/main/java/com/example/ui/BadalViewModel.kt:881` | features/*/application/ |
| currenciesForSelectedCity | `app/src/main/java/com/example/ui/BadalViewModel.kt:890` | features/*/application/ |
| matchesUserTarget | `app/src/main/java/com/example/ui/BadalViewModel.kt:892` | features/*/application/ |
| saveCommercialPromo | `app/src/main/java/com/example/ui/BadalViewModel.kt:916` | features/*/application/ |
| togglePromoActive | `app/src/main/java/com/example/ui/BadalViewModel.kt:950` | features/*/application/ |
| deleteCommercialPromo | `app/src/main/java/com/example/ui/BadalViewModel.kt:961` | features/*/application/ |
| onGoogleAdminAuthenticatedForTest | `app/src/main/java/com/example/ui/BadalViewModel.kt:970` | features/*/application/ |
| navigateTo | `app/src/main/java/com/example/ui/BadalViewModel.kt:981` | features/*/application/ |
| handleBack | `app/src/main/java/com/example/ui/BadalViewModel.kt:1003` | features/*/application/ |
| activeCurrency | `app/src/main/java/com/example/ui/BadalViewModel.kt:1047` | features/*/application/ |
| selectCurrency | `app/src/main/java/com/example/ui/BadalViewModel.kt:1053` | features/*/application/ |
| refreshRates | `app/src/main/java/com/example/ui/BadalViewModel.kt:1061` | features/*/application/ |
| toggleDarkMode | `app/src/main/java/com/example/ui/BadalViewModel.kt:1118` | features/*/application/ |
| setAppLanguage | `app/src/main/java/com/example/ui/BadalViewModel.kt:1124` | features/*/application/ |
| showToast | `app/src/main/java/com/example/ui/BadalViewModel.kt:1130` | features/*/application/ |
| openSheet | `app/src/main/java/com/example/ui/BadalViewModel.kt:1139` | features/*/application/ |
| closeSheet | `app/src/main/java/com/example/ui/BadalViewModel.kt:1143` | features/*/application/ |
| updateCalcFromForeign | `app/src/main/java/com/example/ui/BadalViewModel.kt:1148` | features/*/application/ |
| updateCalcFromSdg | `app/src/main/java/com/example/ui/BadalViewModel.kt:1162` | features/*/application/ |
| swapCalculator | `app/src/main/java/com/example/ui/BadalViewModel.kt:1176` | features/*/application/ |
| setSearchQuery | `app/src/main/java/com/example/ui/BadalViewModel.kt:1189` | features/*/application/ |
| selectCategory | `app/src/main/java/com/example/ui/BadalViewModel.kt:1194` | features/*/application/ |
| selectProductType | `app/src/main/java/com/example/ui/BadalViewModel.kt:1200` | features/*/application/ |
| resetProductFilters | `app/src/main/java/com/example/ui/BadalViewModel.kt:1205` | features/*/application/ |
| reconcileActiveFilters | `app/src/main/java/com/example/ui/BadalViewModel.kt:1212` | features/*/application/ |
| getFilteredProducts | `app/src/main/java/com/example/ui/BadalViewModel.kt:1231` | features/*/application/ |
| getTopProducts | `app/src/main/java/com/example/ui/BadalViewModel.kt:1233` | features/*/application/ |
| toggleFavoriteProduct | `app/src/main/java/com/example/ui/BadalViewModel.kt:1235` | features/*/application/ |
| getSuppliersForProduct | `app/src/main/java/com/example/ui/BadalViewModel.kt:1254` | features/*/application/ |
| dismissSupplierPicker | `app/src/main/java/com/example/ui/BadalViewModel.kt:1269` | features/*/application/ |
| orderProductFromSpecificSupplier | `app/src/main/java/com/example/ui/BadalViewModel.kt:1273` | features/*/application/ |
| orderProductViaWhatsApp | `app/src/main/java/com/example/ui/BadalViewModel.kt:1285` | features/*/application/ |
| inquireCurrencyViaWhatsApp | `app/src/main/java/com/example/ui/BadalViewModel.kt:1294` | features/*/application/ |
| openWhatsApp | `app/src/main/java/com/example/ui/BadalViewModel.kt:1302` | features/*/application/ |
| openWebUrl | `app/src/main/java/com/example/ui/BadalViewModel.kt:1320` | features/*/application/ |
| openPhoneCall | `app/src/main/java/com/example/ui/BadalViewModel.kt:1338` | features/*/application/ |
| initAdminDraft | `app/src/main/java/com/example/ui/BadalViewModel.kt:1357` | features/*/application/ |
| updateDraftShopSettings | `app/src/main/java/com/example/ui/BadalViewModel.kt:1363` | features/*/application/ |
| updateDraftCurrency | `app/src/main/java/com/example/ui/BadalViewModel.kt:1386` | features/*/application/ |
| addDraftCurrency | `app/src/main/java/com/example/ui/BadalViewModel.kt:1403` | features/*/application/ |
| addCustomCurrency | `app/src/main/java/com/example/ui/BadalViewModel.kt:1417` | features/*/application/ |
| linkCurrencyLocation | `app/src/main/java/com/example/ui/BadalViewModel.kt:1548` | features/*/application/ |
| publishSingleDraftCurrency | `app/src/main/java/com/example/ui/BadalViewModel.kt:1570` | features/*/application/ |
| deleteDraftCurrency | `app/src/main/java/com/example/ui/BadalViewModel.kt:1637` | features/*/application/ |
| setDraftActiveCurrency | `app/src/main/java/com/example/ui/BadalViewModel.kt:1674` | features/*/application/ |
| updateDraftProduct | `app/src/main/java/com/example/ui/BadalViewModel.kt:1681` | features/*/application/ |
| addDraftProduct | `app/src/main/java/com/example/ui/BadalViewModel.kt:1702` | features/*/application/ |
| addCustomProduct | `app/src/main/java/com/example/ui/BadalViewModel.kt:1716` | features/*/application/ |
| publishSingleDraftProduct | `app/src/main/java/com/example/ui/BadalViewModel.kt:1834` | features/*/application/ |
| deleteDraftProduct | `app/src/main/java/com/example/ui/BadalViewModel.kt:1885` | features/*/application/ |
| publishAdminChanges | `app/src/main/java/com/example/ui/BadalViewModel.kt:1942` | features/*/application/ |
| discardAdminChanges | `app/src/main/java/com/example/ui/BadalViewModel.kt:2000` | features/*/application/ |
| unlockAdmin | `app/src/main/java/com/example/ui/BadalViewModel.kt:2009` | features/*/application/ |
| signInAdminWithGoogle | `app/src/main/java/com/example/ui/BadalViewModel.kt:2089` | features/*/application/ |
| lockAdmin | `app/src/main/java/com/example/ui/BadalViewModel.kt:2158` | features/*/application/ |
| addModerator | `app/src/main/java/com/example/ui/BadalViewModel.kt:2173` | features/*/application/ |
| deleteModerator | `app/src/main/java/com/example/ui/BadalViewModel.kt:2249` | features/*/application/ |
| resolveModeratorPrimaryProduct | `app/src/main/java/com/example/ui/BadalViewModel.kt:2267` | features/*/application/ |
| getModeratorScopedProducts | `app/src/main/java/com/example/ui/BadalViewModel.kt:2278` | features/*/application/ |
| updateSubModeratorCurrencyPrice | `app/src/main/java/com/example/ui/BadalViewModel.kt:2309` | features/*/application/ |
| updateSubModeratorProductPrice | `app/src/main/java/com/example/ui/BadalViewModel.kt:2362` | features/*/application/ |
| saveSubModeratorProductVariant | `app/src/main/java/com/example/ui/BadalViewModel.kt:2453` | features/*/application/ |
| deleteSubModeratorProductVariant | `app/src/main/java/com/example/ui/BadalViewModel.kt:2568` | features/*/application/ |
| updateModeratorWhatsAppIfNeeded | `app/src/main/java/com/example/ui/BadalViewModel.kt:2600` | features/*/application/ |
| quickAdjustDraftCurrencyPrice | `app/src/main/java/com/example/ui/BadalViewModel.kt:2621` | features/*/application/ |
| toggleDraftProductStock | `app/src/main/java/com/example/ui/BadalViewModel.kt:2635` | features/*/application/ |
| quickAdjustDraftProductPrice | `app/src/main/java/com/example/ui/BadalViewModel.kt:2645` | features/*/application/ |
| broadcastAlert | `app/src/main/java/com/example/ui/BadalViewModel.kt:2658` | features/*/application/ |
| deleteAlert | `app/src/main/java/com/example/ui/BadalViewModel.kt:2695` | features/*/application/ |
| openNotificationsSheet | `app/src/main/java/com/example/ui/BadalViewModel.kt:2704` | features/*/application/ |
| closeNotificationsSheet | `app/src/main/java/com/example/ui/BadalViewModel.kt:2708` | features/*/application/ |
| markAllNotificationsAsRead | `app/src/main/java/com/example/ui/BadalViewModel.kt:2713` | features/*/application/ |
| clearAllNotifications | `app/src/main/java/com/example/ui/BadalViewModel.kt:2720` | features/*/application/ |
| onNotificationClicked | `app/src/main/java/com/example/ui/BadalViewModel.kt:2725` | features/*/application/ |
| pushInAppNotification | `app/src/main/java/com/example/ui/BadalViewModel.kt:2749` | features/*/application/ |
| notifyCurrencyChanged | `app/src/main/java/com/example/ui/BadalViewModel.kt:2756` | features/*/application/ |
| isProductFavorited | `app/src/main/java/com/example/ui/BadalViewModel.kt:2790` | features/*/application/ |
| notifyProductChanged | `app/src/main/java/com/example/ui/BadalViewModel.kt:2795` | features/*/application/ |
| notifyProductAdded | `app/src/main/java/com/example/ui/BadalViewModel.kt:2833` | features/*/application/ |
| emitMarketAlertNotification | `app/src/main/java/com/example/ui/BadalViewModel.kt:2862` | features/*/application/ |
| submitCustomerOrder | `app/src/main/java/com/example/ui/BadalViewModel.kt:2882` | features/*/application/ |
| updateOrderStatus | `app/src/main/java/com/example/ui/BadalViewModel.kt:2911` | features/*/application/ |
| deleteOrder | `app/src/main/java/com/example/ui/BadalViewModel.kt:2922` | features/*/application/ |
| contactOrderCustomerViaWhatsApp | `app/src/main/java/com/example/ui/BadalViewModel.kt:2931` | features/*/application/ |
| callOrderCustomer | `app/src/main/java/com/example/ui/BadalViewModel.kt:2943` | features/*/application/ |
| normalizeArabic | `app/src/main/java/com/example/ui/BadalViewModel.kt:2962` | features/*/application/ |
| extractCoreKeyword | `app/src/main/java/com/example/ui/BadalViewModel.kt:2981` | features/*/application/ |
| computeProductCategories | `app/src/main/java/com/example/ui/BadalViewModel.kt:2988` | features/*/application/ |
| computeProductTypes | `app/src/main/java/com/example/ui/BadalViewModel.kt:2995` | features/*/application/ |
| filterProductsList | `app/src/main/java/com/example/ui/BadalViewModel.kt:3011` | features/*/application/ |
| formatNumber | `app/src/main/java/com/example/ui/BadalViewModel.kt:3050` | features/*/application/ |
| parseNumber | `app/src/main/java/com/example/ui/BadalViewModel.kt:3058` | features/*/application/ |
| getCurrentUser | `app/src/main/java/com/example/util/AdminAuthManager.kt:30` | features/authentication/data/ |
| isVerifiedCloudSession | `app/src/main/java/com/example/util/AdminAuthManager.kt:32` | features/authentication/data/ |
| isAuthorizedAdmin | `app/src/main/java/com/example/util/AdminAuthManager.kt:37` | features/authentication/data/ |
| signInWithGoogleAnyAccount | `app/src/main/java/com/example/util/AdminAuthManager.kt:43` | features/authentication/data/ |
| signInWithGoogle | `app/src/main/java/com/example/util/AdminAuthManager.kt:99` | features/authentication/data/ |
| signOut | `app/src/main/java/com/example/util/AdminAuthManager.kt:113` | features/authentication/data/ |
| createNotificationChannels | `app/src/main/java/com/example/util/BadalNotificationManager.kt:40` | core/services/notifications/ |
| playInAppChime | `app/src/main/java/com/example/util/BadalNotificationManager.kt:101` | core/services/notifications/ |
| hasNotificationPermission | `app/src/main/java/com/example/util/BadalNotificationManager.kt:123` | core/services/notifications/ |
| getPendingIntent | `app/src/main/java/com/example/util/BadalNotificationManager.kt:134` | core/services/notifications/ |
| showPriceUpdateNotification | `app/src/main/java/com/example/util/BadalNotificationManager.kt:146` | core/services/notifications/ |
| showProductUpdateNotification | `app/src/main/java/com/example/util/BadalNotificationManager.kt:172` | core/services/notifications/ |
| showFavoriteProductNotification | `app/src/main/java/com/example/util/BadalNotificationManager.kt:195` | core/services/notifications/ |
| showMarketAlertNotification | `app/src/main/java/com/example/util/BadalNotificationManager.kt:220` | core/services/notifications/ |
| showNewOrderNotification | `app/src/main/java/com/example/util/BadalNotificationManager.kt:243` | core/services/notifications/ |
| sha256 | `app/src/main/java/com/example/util/SecurityHelper.kt:16` | core/security/ |
| constantTimeEquals | `app/src/main/java/com/example/util/SecurityHelper.kt:22` | core/security/ |
| verifyAdminPassword | `app/src/main/java/com/example/util/SecurityHelper.kt:30` | core/security/ |
| isSafeWebUrl | `app/src/main/java/com/example/util/SecurityHelper.kt:38` | core/security/ |
| sanitizePhoneDigits | `app/src/main/java/com/example/util/SecurityHelper.kt:52` | core/security/ |
| isValidOrderPhone | `app/src/main/java/com/example/util/SecurityHelper.kt:54` | core/security/ |
| sanitizeText | `app/src/main/java/com/example/util/SecurityHelper.kt:59` | core/security/ |
| isValidNonNegativePrice | `app/src/main/java/com/example/util/SecurityHelper.kt:62` | core/security/ |
| isValidPositivePrice | `app/src/main/java/com/example/util/SecurityHelper.kt:64` | core/security/ |
## Derived and lifecycle rules
Keep local state vs cloud snapshot distinct, dispose listeners, preserve selected IDs, merge live drafts only if unchanged locally, handle empty snapshots explicitly after approved behavior decision. Preserve loading and errors as shown, not new decoration. Notification dedup/inbox limit and navigation match source until decisions approved.
