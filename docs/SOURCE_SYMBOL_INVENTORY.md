# Production Kotlin static symbol index
Regex discovery, not an AST or proof of complete semantic inspection. Source filenames/line numbers only; no secret values.

## app/src/main/java/com/example/MainActivity.kt

| Line | Declaration |
| --- | --- |
| 76 | class MainActivity |
| 79 | fun onCreate |
| 140 | fun BadalAppRoot |
| 779 | fun findActivity |

## app/src/main/java/com/example/data/BadalModels.kt

| Line | Declaration |
| --- | --- |
| 5 | class PricePoint |
| 10 | class Currency |
| 29 | class CountryInfo |
| 35 | class CityInfo |
| 42 | object BadalLocations |
| 53 | fun mergedCountries |
| 59 | fun mergedCities |
| 65 | fun countryById |
| 72 | fun cityById |
| 79 | fun citiesForCountry |
| 83 | class CommercialPromo |
| 98 | typealias AdBanner |
| 99 | typealias DaeyaBanner |
| 101 | class Product |
| 116 | class ShopSettings |
| 126 | class MarketAlert |
| 136 | class NotificationType |
| 144 | class AppNotification |
| 158 | class CustomerOrder |
| 170 | class OrderStatus |
| 176 | class OnboardingItem |
| 184 | class AppLanguage |
| 196 | fun fromCode |
| 201 | class BadalScreen |
| 224 | class SheetType |
| 231 | class ModeratorTargetType |
| 236 | class SubModerator |
| 248 | class AdminRole |
| 249 | object None |
| 250 | object SuperAdmin |
| 251 | class Moderator |
| 254 | class SupplierInputDraft |

## app/src/main/java/com/example/data/BadalRepository.kt

| Line | Declaration |
| --- | --- |
| 9 | class BadalRepository |
| 12 | fun getOnboardingItems |
| 36 | fun isFirstLaunch |
| 38 | fun hasCompletedOnboarding |
| 40 | fun setFirstLaunchCompleted |
| 47 | fun isDarkMode |
| 49 | fun setDarkMode |
| 53 | fun loadAppLanguage |
| 56 | fun saveAppLanguage |
| 60 | fun loadSettings |
| 79 | fun saveSettings |
| 91 | fun getAdminPasswordHash |
| 93 | fun setAdminPasswordHash |
| 97 | fun loadCurrencies |
| 206 | fun saveCurrencies |
| 238 | fun hasSavedCurrencies |
| 240 | fun hasSavedProducts |
| 242 | fun loadProducts |
| 348 | fun saveProducts |
| 370 | fun loadFavoriteProductIds |
| 374 | fun saveFavoriteProductIds |
| 379 | fun loadNotifications |
| 413 | fun saveNotifications |
| 434 | fun loadAlerts |
| 484 | fun saveAlerts |
| 501 | fun loadOrders |
| 564 | fun saveOrders |
| 583 | fun loadModerators |
| 667 | fun saveModerators |
| 686 | fun loadCustomCountries |
| 712 | fun saveCustomCountries |
| 725 | fun loadCustomCities |
| 753 | fun saveCustomCities |
| 767 | fun hasSavedLocation |
| 769 | fun loadSavedCountryId |
| 771 | fun loadSavedCityId |
| 773 | fun saveLocation |
| 781 | fun loadSavedCurrencyId |
| 783 | fun saveSelectedCurrencyId |
| 788 | fun loadCommercialPromos |
| 829 | fun saveCommercialPromos |

## app/src/main/java/com/example/data/FirestoreManager.kt

| Line | Declaration |
| --- | --- |
| 31 | class OperationType |
| 40 | class CloudRefreshResult |
| 51 | class ModeratorAccessEvent |
| 52 | class Active |
| 58 | object Revoked |
| 61 | class FirestoreManager |
| 79 | fun safeLong |
| 82 | fun safeDouble |
| 111 | fun handleFirestoreError |
| 158 | fun clearLastSyncError |
| 162 | fun toUserFriendlyError |
| 179 | fun markSynced |
| 187 | fun parseCurrencyDoc |
| 239 | fun parseProductDoc |
| 281 | fun parseAlertDoc |
| 301 | fun parseConfigDoc |
| 320 | fun parseCountryDoc |
| 327 | fun parseCityDoc |
| 335 | fun parsePromoDoc |
| 363 | fun refreshAllFromServer |
| 455 | fun commitBatchedOps |
| 466 | fun commitNext |
| 489 | fun observeCurrencies |
| 507 | fun buildCurrencyMap |
| 528 | fun buildCurrencyPriceUpdateMap |
| 536 | fun pushCurrencies |
| 571 | fun upsertCurrency |
| 588 | fun upsertCurrencyWithBundle |
| 629 | fun updateCurrencyPrices |
| 643 | fun deleteCurrency |
| 673 | fun observeProducts |
| 691 | fun buildProductMap |
| 708 | fun buildProductModeratorUpdateMap |
| 720 | fun upsertProduct |
| 737 | fun updateProductByModerator |
| 754 | fun upsertProductWithBundle |
| 790 | fun deleteProductWithVariantsAndModerators |
| 815 | fun pushProducts |
| 849 | fun deleteProduct |
| 879 | fun observeAlerts |
| 896 | fun loadMoreAlerts |
| 913 | fun broadcastAlert |
| 934 | fun deleteAlert |
| 947 | fun parseOrderDoc |
| 976 | fun buildOrderMap |
| 1000 | fun observeOrders |
| 1026 | fun loadMoreOrders |
| 1052 | fun submitOrder |
| 1062 | fun updateOrderStatus |
| 1073 | fun deleteOrder |
| 1086 | fun observeConfig |
| 1100 | fun buildConfigMap |
| 1110 | fun pushConfig |
| 1125 | fun observeModerators |
| 1170 | fun buildModeratorMap |
| 1185 | fun pushModerator |
| 1195 | fun buildModeratorAccessMap |
| 1204 | fun pushModeratorWithAccess |
| 1225 | fun deleteModeratorWithAccess |
| 1243 | fun fetchModeratorAccessForEmail |
| 1296 | fun observeModeratorAccess |
| 1327 | fun seedIfEmpty |
| 1427 | fun observeCountries |
| 1440 | fun upsertCountry |
| 1458 | fun deleteCountry |
| 1474 | fun observeCities |
| 1487 | fun upsertCity |
| 1506 | fun deleteCity |
| 1522 | fun observeCommercialPromos |
| 1546 | fun upsertPromo |
| 1573 | fun deletePromo |

## app/src/main/java/com/example/ui/BadalViewModel.kt

| Line | Declaration |
| --- | --- |
| 48 | class BadalViewModel |
| 85 | fun reportSyncFailure |
| 155 | fun setNotifications |
| 200 | fun recomputeProductDerivedStates |
| 212 | fun setProducts |
| 239 | fun clearAuthError |
| 292 | fun startPromosListener |
| 302 | fun startModeratorAccessListener |
| 358 | fun startAdminCloudListeners |
| 418 | fun stopAdminCloudListeners |
| 428 | fun loadMoreAlerts |
| 445 | fun loadMoreOrders |
| 463 | fun isSuperAdminActive |
| 466 | fun requireSuperAdmin |
| 472 | fun activeModerator |
| 478 | fun canManageCurrency |
| 484 | fun canActAsProductModerator |
| 491 | fun authenticateSubModeratorForTest |
| 651 | fun scheduleSplashAutoTransition |
| 670 | fun dismissSplash |
| 683 | fun setOnboardingSlide |
| 689 | fun nextOnboarding |
| 697 | fun previousOnboarding |
| 708 | fun skipOnboarding |
| 712 | fun restartOnboardingFlow |
| 726 | fun markOnboardingComplete |
| 733 | fun completeOnboarding |
| 744 | fun selectOnboardingCountry |
| 759 | fun selectOnboardingCity |
| 775 | fun completeCurrencySetup |
| 784 | fun selectPrimaryCurrency |
| 793 | fun selectCountryAndCity |
| 807 | fun openLocationSelector |
| 811 | fun closeLocationSelector |
| 815 | fun handlePromoClick |
| 834 | fun saveCustomCountry |
| 847 | fun deleteCustomCountry |
| 855 | fun saveCustomCity |
| 870 | fun deleteCustomCity |
| 878 | fun citiesForCountry |
| 881 | fun currenciesForCity |
| 890 | fun currenciesForSelectedCity |
| 892 | fun matchesUserTarget |
| 916 | fun saveCommercialPromo |
| 950 | fun togglePromoActive |
| 961 | fun deleteCommercialPromo |
| 970 | fun onGoogleAdminAuthenticatedForTest |
| 981 | fun navigateTo |
| 1003 | fun handleBack |
| 1047 | fun activeCurrency |
| 1053 | fun selectCurrency |
| 1061 | fun refreshRates |
| 1118 | fun toggleDarkMode |
| 1124 | fun setAppLanguage |
| 1130 | fun showToast |
| 1139 | fun openSheet |
| 1143 | fun closeSheet |
| 1148 | fun updateCalcFromForeign |
| 1162 | fun updateCalcFromSdg |
| 1176 | fun swapCalculator |
| 1189 | fun setSearchQuery |
| 1194 | fun selectCategory |
| 1200 | fun selectProductType |
| 1205 | fun resetProductFilters |
| 1212 | fun reconcileActiveFilters |
| 1231 | fun getFilteredProducts |
| 1233 | fun getTopProducts |
| 1235 | fun toggleFavoriteProduct |
| 1254 | fun getSuppliersForProduct |
| 1269 | fun dismissSupplierPicker |
| 1273 | fun orderProductFromSpecificSupplier |
| 1285 | fun orderProductViaWhatsApp |
| 1294 | fun inquireCurrencyViaWhatsApp |
| 1302 | fun openWhatsApp |
| 1320 | fun openWebUrl |
| 1338 | fun openPhoneCall |
| 1357 | fun initAdminDraft |
| 1363 | fun updateDraftShopSettings |
| 1386 | fun updateDraftCurrency |
| 1403 | fun addDraftCurrency |
| 1417 | fun addCustomCurrency |
| 1548 | fun linkCurrencyLocation |
| 1570 | fun publishSingleDraftCurrency |
| 1637 | fun deleteDraftCurrency |
| 1674 | fun setDraftActiveCurrency |
| 1681 | fun updateDraftProduct |
| 1702 | fun addDraftProduct |
| 1716 | fun addCustomProduct |
| 1834 | fun publishSingleDraftProduct |
| 1885 | fun deleteDraftProduct |
| 1942 | fun publishAdminChanges |
| 2000 | fun discardAdminChanges |
| 2009 | fun unlockAdmin |
| 2089 | fun signInAdminWithGoogle |
| 2158 | fun lockAdmin |
| 2173 | fun addModerator |
| 2249 | fun deleteModerator |
| 2267 | fun resolveModeratorPrimaryProduct |
| 2278 | fun getModeratorScopedProducts |
| 2309 | fun updateSubModeratorCurrencyPrice |
| 2362 | fun updateSubModeratorProductPrice |
| 2453 | fun saveSubModeratorProductVariant |
| 2568 | fun deleteSubModeratorProductVariant |
| 2600 | fun updateModeratorWhatsAppIfNeeded |
| 2621 | fun quickAdjustDraftCurrencyPrice |
| 2635 | fun toggleDraftProductStock |
| 2645 | fun quickAdjustDraftProductPrice |
| 2658 | fun broadcastAlert |
| 2695 | fun deleteAlert |
| 2704 | fun openNotificationsSheet |
| 2708 | fun closeNotificationsSheet |
| 2713 | fun markAllNotificationsAsRead |
| 2720 | fun clearAllNotifications |
| 2725 | fun onNotificationClicked |
| 2749 | fun pushInAppNotification |
| 2756 | fun notifyCurrencyChanged |
| 2790 | fun isProductFavorited |
| 2795 | fun notifyProductChanged |
| 2833 | fun notifyProductAdded |
| 2862 | fun emitMarketAlertNotification |
| 2882 | fun submitCustomerOrder |
| 2911 | fun updateOrderStatus |
| 2922 | fun deleteOrder |
| 2931 | fun contactOrderCustomerViaWhatsApp |
| 2943 | fun callOrderCustomer |
| 2962 | fun normalizeArabic |
| 2981 | fun extractCoreKeyword |
| 2988 | fun computeProductCategories |
| 2995 | fun computeProductTypes |
| 3011 | fun filterProductsList |
| 3050 | fun formatNumber |
| 3058 | fun parseNumber |

## app/src/main/java/com/example/ui/components/CommonComponents.kt

| Line | Declaration |
| --- | --- |
| 125 | fun BadalHeader |
| 243 | fun LiveClockCard |
| 300 | fun ChadFlagView |
| 317 | fun GoldenCurrencyCard |
| 652 | fun ProductTypeGreenBadge |
| 691 | fun ProductCardItem |
| 941 | fun BadalBottomNav |
| 1013 | fun FloatingToast |
| 1045 | fun NotificationsBottomSheet |

## app/src/main/java/com/example/ui/components/HomeScreenComponents.kt

| Line | Declaration |
| --- | --- |
| 83 | fun HomeScreenTopBar |
| 193 | fun HomeScreenLocationBar |
| 282 | fun HomeScreenAdsBanner |
| 495 | fun HomeScreenQuickServices |
| 548 | fun QuickServiceGoldenCard |

## app/src/main/java/com/example/ui/components/LegalInfoSheet.kt

| Line | Declaration |
| --- | --- |
| 84 | class LegalSection |
| 92 | class LegalDocumentContent |
| 103 | fun InfoBottomSheet |
| 385 | fun TransparencyNoticeBanner |
| 442 | fun SourcePillarsRow |
| 478 | fun SourcePillarChip |
| 525 | fun LegalSectionCard |
| 601 | fun buildLegalDocument |

## app/src/main/java/com/example/ui/screens/AdminLocationAndAdsTabs.kt

| Line | Declaration |
| --- | --- |
| 72 | fun AdminCountriesAndCitiesTab |
| 384 | fun AdminCommercialAdsTab |

## app/src/main/java/com/example/ui/screens/AdminProductDialogs.kt

| Line | Declaration |
| --- | --- |
| 80 | fun AddCustomProductDialog |
| 605 | fun AddProductSupplierDialog |
| 776 | fun SupplierPickerDialog |

## app/src/main/java/com/example/ui/screens/AdminScreen.kt

| Line | Declaration |
| --- | --- |
| 127 | fun AdminScreen |
| 605 | fun AdminPasscodeGate |
| 962 | fun AdminSummaryRibbon |
| 992 | fun KpiChip |
| 1011 | class CurrencyFlagPreset |
| 1040 | fun sanitizeFlagInput |
| 1055 | fun formatAdminRate |
| 1065 | fun AdminCurrenciesTab |
| 1907 | fun AddCurrencyDialog |
| 2370 | fun FlagPickerDialog |
| 2462 | fun AdminQuickStepButton |
| 2494 | fun AdminProductsTab |
| 3021 | fun AdminOrdersTab |
| 3226 | fun AdminAlertsTab |
| 3576 | fun AdminShopSettingsTab |
| 3662 | fun AdminModeratorsTab |
| 4138 | fun ModeratorItemCard |

## app/src/main/java/com/example/ui/screens/ContactScreen.kt

| Line | Declaration |
| --- | --- |
| 66 | fun ContactScreen |
| 347 | fun OfficialChannelItem |
| 428 | fun SupplierContactRow |

## app/src/main/java/com/example/ui/screens/HomeScreen.kt

| Line | Declaration |
| --- | --- |
| 39 | fun HomeScreen |

## app/src/main/java/com/example/ui/screens/LocationSetupScreens.kt

| Line | Declaration |
| --- | --- |
| 65 | fun SelectCountryScreen |
| 265 | fun SelectCityScreen |
| 476 | fun SelectCurrencyScreen |
| 651 | fun QuickChangeLocationDialog |

## app/src/main/java/com/example/ui/screens/OnboardingScreen.kt

| Line | Declaration |
| --- | --- |
| 59 | fun OnboardingScreen |
| 280 | fun DotItem |

## app/src/main/java/com/example/ui/screens/PricesScreen.kt

| Line | Declaration |
| --- | --- |
| 81 | fun PricesScreen |
| 595 | fun PriceSparklineCanvas |

## app/src/main/java/com/example/ui/screens/ProductsScreen.kt

| Line | Declaration |
| --- | --- |
| 62 | fun ProductsScreen |

## app/src/main/java/com/example/ui/screens/SettingsScreen.kt

| Line | Declaration |
| --- | --- |
| 74 | fun SettingsScreen |
| 368 | fun SummaryPill |
| 395 | fun SettingsSectionHeader |
| 408 | fun SettingsGroupCard |
| 429 | fun SettingsDivider |
| 438 | fun SettingRowItem |

## app/src/main/java/com/example/ui/screens/SettingsSubPages.kt

| Line | Declaration |
| --- | --- |
| 105 | fun SettingsLanguageScreen |
| 231 | fun SettingsLocationScreen |
| 480 | fun SettingsCurrencyPickerScreen |
| 720 | fun RateChip |
| 756 | class SettingsInfoPageKind |
| 764 | fun SettingsInfoDetailScreen |
| 1016 | fun mapInfoIcon |
| 1040 | fun StepLabelRow |
| 1062 | fun EmptySettingsStateCard |

## app/src/main/java/com/example/ui/screens/SplashScreen.kt

| Line | Declaration |
| --- | --- |
| 64 | fun SplashScreen |
| 200 | fun ReturningAnimatedSplashScreen |
| 258 | fun AnimatedRawGifView |
| 297 | class LegacyGifView |
| 313 | fun onDraw |

## app/src/main/java/com/example/ui/screens/SubModeratorScreen.kt

| Line | Declaration |
| --- | --- |
| 84 | fun SubModeratorScreen |
| 589 | fun formatEditableRate |
| 595 | fun CurrencyModeratorCard |
| 1026 | fun ProductModeratorCard |
| 1319 | fun ModeratorVariantRowCard |
| 1486 | fun AddOrEditProductVariantDialog |
| 1721 | fun QuickDeltaButton |

## app/src/main/java/com/example/ui/theme/Color.kt

| Line | Declaration |
| --- | --- |

## app/src/main/java/com/example/ui/theme/Theme.kt

| Line | Declaration |
| --- | --- |
| 44 | fun BadalTheme |

## app/src/main/java/com/example/ui/theme/Type.kt

| Line | Declaration |
| --- | --- |

## app/src/main/java/com/example/util/AdminAuthManager.kt

| Line | Declaration |
| --- | --- |
| 20 | class AdminAuthManager |
| 30 | fun getCurrentUser |
| 32 | fun isVerifiedCloudSession |
| 37 | fun isAuthorizedAdmin |
| 43 | fun signInWithGoogleAnyAccount |
| 99 | fun signInWithGoogle |
| 113 | fun signOut |

## app/src/main/java/com/example/util/AppStrings.kt

| Line | Declaration |
| --- | --- |
| 5 | class InfoSection |
| 11 | class LocalizedStrings |
| 109 | object AppStrings |
| 110 | fun get |

## app/src/main/java/com/example/util/BadalNotificationManager.kt

| Line | Declaration |
| --- | --- |
| 19 | class BadalNotificationManager |
| 40 | fun createNotificationChannels |
| 101 | fun playInAppChime |
| 123 | fun hasNotificationPermission |
| 134 | fun getPendingIntent |
| 146 | fun showPriceUpdateNotification |
| 172 | fun showProductUpdateNotification |
| 195 | fun showFavoriteProductNotification |
| 220 | fun showMarketAlertNotification |
| 243 | fun showNewOrderNotification |

## app/src/main/java/com/example/util/SecurityHelper.kt

| Line | Declaration |
| --- | --- |
| 11 | object SecurityHelper |
| 16 | fun sha256 |
| 22 | fun constantTimeEquals |
| 30 | fun verifyAdminPassword |
| 38 | fun isSafeWebUrl |
| 52 | fun sanitizePhoneDigits |
| 54 | fun isValidOrderPhone |
| 59 | fun sanitizeText |
| 62 | fun isValidNonNegativePrice |
| 64 | fun isValidPositivePrice |

