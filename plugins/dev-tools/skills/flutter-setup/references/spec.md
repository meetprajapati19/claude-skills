# Flutter base setup spec (GetX + Dio)


You are a senior Flutter developer. Set up the **base architecture** of a new Flutter app. Do NOT build any business features. Build only the skeleton, the shared infrastructure, and two sample screens (Splash/Login and a Home with bottom navigation) that show the patterns. Every file must compile and `flutter analyze` must report no issues.

## Project info

- API base URL: `{{BASE_URL}}`, for example `https://api.example.com/api`
- Storage key prefix: `{{prefix}}`, a short app code such as `abc`. All local storage keys look like `{{prefix}}:key`.
- Brand colours: primary `{{#HEX}}`, accent `{{#HEX}}`
- Font: Google Fonts `{{Manrope}}`
- Languages: English (`en_US`, default) plus `{{hi_IN}}`


## Packages (pubspec.yaml)
```yaml
dependencies:
  flutter: { sdk: flutter }
  get: ^4.7.3                 # state management, routing, DI, translations
  dio: ^5.11.1                # HTTP
  pretty_dio_logger: ^1.4.0   # request logs (debug builds only)
  get_storage: ^2.1.1         # small key/value storage
  google_fonts: ^8.2.1
  # add only when needed: image_picker, file_picker, qr_flutter, flutter_widget_from_html_core
dev_dependencies:
  flutter_test: { sdk: flutter }
  flutter_lints: ^6.0.0
flutter:
  uses-material-design: true
  assets:
    - assets/images/
```
`analysis_options.yaml`: include `package:flutter_lints/flutter.yaml` and exclude `build/**`, `android/**` and `ios/**`.

## Folder structure (create exactly this)
```
lib/
├── main.dart
├── api/
│   ├── api_client.dart        # Dio wrapper + response-envelope helpers
│   ├── api_endpoint.dart      # baseUrl + every route as a constant or function
│   └── api_interceptor.dart   # bearer token, refresh on 401, session expiry
├── model/
│   ├── api_response.dart      # ApiResponse<T>, PagedResult<T>, ApiException
│   ├── auth_model.dart        # AuthSession, AuthUser (fromJson / toJson)
│   └── user_model.dart        # app-side UserModel + UserRole enum
├── services/                  # GetxService singletons, registered in main()
│   ├── api_repository.dart    # one typed method per endpoint
│   ├── auth_service.dart      # login, logout, restore session, current user
│   ├── storage_service.dart   # static GetStorage wrapper (tokens, user, language)
│   └── mock_repository.dart   # in-memory fake data for screens with no API yet
├── route/
│   └── pageroute.dart         # AppRoutes (names) + AppPages (GetPage + bindings)
├── localization/
│   └── app_translations.dart  # GetX Translations; English text is the key
├── utils/
│   ├── app_colors.dart        # brand palette + status colours, Tone enum
│   ├── app_theme.dart         # ThemeData (Material 3, Google Font, inputs, buttons)
│   ├── formatters.dart        # Fmt: date, number, phone formatting helpers
│   └── validators.dart        # Validators: required/email/mobile/password + all()
├── common_widget/             # reusable, app-prefixed widgets
│   ├── app_button.dart        # variants (primary/accent/normal/ghost/danger), sizes, loading, block
│   ├── app_text_field.dart    # label, required mark, obscure toggle, prefix icon, error, validator
│   ├── app_card.dart
│   ├── app_badge.dart
│   ├── app_alert.dart         # inline message box with a Tone
│   ├── app_toast.dart         # AppToast.show(msg, tone:) using a SnackBar
│   ├── app_dialog.dart        # confirm dialog that returns Future<bool>
│   ├── app_logo.dart
│   ├── empty_state.dart       # icon + title + hint
│   └── mobile_screen.dart     # Scaffold: brand AppBar + padded ListView + optional pull-to-refresh
└── ui/                        # one folder per feature: <feature>_screen.dart + <feature>_controller.dart
    ├── splash/   (or onboarding/)
    ├── login/
    ├── shell/                 # bottom navigation host (IndexedStack of tabs)
    ├── home/
    └── more/                  # profile, language, logout
assets/images/                 # logo.png placeholder
test/widget_test.dart
```

## Rules for each layer

### main.dart
```dart
Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await StorageService.init();
  Get.put(ApiClient(), permanent: true);
  Get.put(ApiRepository(), permanent: true);
  Get.put(MockRepository(), permanent: true);
  Get.put(AuthService(), permanent: true).restore();
  runApp(const MyApp());
}
```
`MyApp` returns a `GetMaterialApp` with: `title`, `debugShowCheckedModeBanner: false`, `theme: AppTheme.light`, `translations: AppTranslations()`, `locale` taken from `StorageService.language`, `fallbackLocale`, `initialRoute` set to `AuthService.to.isLoggedIn ? AppRoutes.shell : AppRoutes.login`, and `getPages: AppPages.pages`.

### api/
- **ApiEndpoint**: a private constructor, `static const baseUrl`, and one `static const` per route. Routes with parameters are static functions that use `Uri.encodeComponent`. Add a `noRefresh` set (`login`, `refresh`, `logout`) for calls that must never trigger a token refresh.
- **ApiClient extends GetxService** (`static ApiClient get to => Get.find();`):
  - Dio `BaseOptions`: connect/receive timeout 30s, send timeout 60s, header `Accept: application/json`.
  - Interceptors: `ApiInterceptor` first, then `PrettyDioLogger` only when `kDebugMode`.
  - `static Dio plain(baseUrl)`: a Dio with no interceptor, used for the refresh call so it cannot loop.
  - Envelope helpers. The backend always returns `{ success, message, data, errors[] }`:
    - `envelope<T>(method, path, {data, query, parse, options})` returns `ApiResponse<T>` and throws `ApiException` when `success == false` or on any `DioException`.
    - `send<T>` returns only `data`.
    - Shortcuts: `getData`, `postData`, `putData`, `deleteData`.
  - `static ApiException toApiException(DioException e)`: use the server `message` if there is one. Otherwise map timeout, connection, and certificate errors to friendly, translatable (`.tr`) messages.
- **ApiInterceptor extends Interceptor**:
  - `onRequest`: add `Authorization: Bearer <token>` from `StorageService`.
  - `onError`: on a 401 that is not in `noRefresh`, has not been retried yet, and has a refresh token stored, refresh once and retry the request with `extra['retried'] = true`. Share one `Completer<bool>` so parallel 401s wait for a single refresh. If the refresh fails, call `StorageService.clearSession()` and the static callback `onSessionExpired` (`AuthService` sets this callback to send the user to login).

### model/
- `ApiResponse<T>.fromJson(json, T Function(dynamic)? parse)`.
- `PagedResult<T>` with `items`, `totalCount`, `page`, `pageSize`, a `hasMore` getter, and `fromJson(json, itemParser)`.
- `ApiException(message, {statusCode, errors})`. Its `details` getter returns the message plus the errors, one per line. Controllers show `e.details`.
- Models are plain Dart classes with a `factory fromJson` (lenient: use `?.toString()`, `as num?`, and defaults) and `toJson` when needed. Do not use code generation.

### services/
- Every service `extends GetxService` and has a `static X get to => Get.find();` accessor.
- **ApiRepository**: the only class that knows endpoints. Group its methods with comment headers (`// ---- auth`, `// ---- profile`). Each method returns a typed model, for example `Future<AuthSession> login(u, p) => _api.postData(ApiEndpoint.login, data: {...}, parse: (d) => AuthSession.fromJson(d));`
  - **Mandatory response model rule**: Every time you add any new API, it is mandatory to create a model for its response in `model/` first and use that typed model in `ApiRepository` (do not use raw `dynamic` or `Map<String, dynamic>`). If you are unable to create the model (for example, when the response structure is unknown), take the user's permission first before proceeding.
- **StorageService**: static only (private constructor). Provide `init()`, `language`, `accessToken`, `refreshToken`, token expiry times, `saveTokens()`, `saveSession(AuthSession)`, `authUser` (raw JSON) plus a typed `user` getter, `isRefreshExpired`, and `clearSession()`. Prefix every key with `{{prefix}}:`.
- **AuthService**:
  - `Rxn<UserModel> user`, `isLoggedIn`.
  - `me`: returns the last user even after logout, so screens that are closing do not crash.
  - `restore()`: rebuilds the user from storage. If the token is missing, the refresh token has expired, or the role is not allowed, clear the session.
  - `login()`, `startSession()`, `changePassword()`, `logout()`. `logout()` revokes the refresh token on a best-effort basis and then clears storage.
  - `roleFromCode()` maps backend role codes to the app `UserRole` enum.
- **MockRepository**: in-memory lists with fake async delays. Use it only for screens whose API does not exist yet, and mark those screens with `// TODO: switch to ApiRepository`.

### route/pageroute.dart
```dart
class AppRoutes { AppRoutes._(); static const login = '/login'; static const shell = '/shell'; ... }
class AppPages {
  AppPages._();
  static final pages = <GetPage>[
    GetPage(name: AppRoutes.login, page: () => const LoginScreen(), binding: BindingsBuilder.put(() => LoginController())),
    GetPage(name: AppRoutes.shell, page: () => const ShellScreen(), binding: BindingsBuilder(() {
      Get.put(ShellController()); Get.put(HomeController()); Get.put(MoreController());
    })),
  ];
}
```
Navigate only by name: `Get.toNamed`, `Get.offAllNamed`. Pass arguments with `arguments:` and read them with `Get.arguments`.

### ui/ (feature pattern; follow it for every screen)
- `xxx_controller.dart`: `class XxxController extends GetxController`.
  - Reactive state: `.obs` fields such as `loading`, `error`, `items`, `busy`.
  - Load data in `onInit()`.
  - Wrap API calls like this: `try { ... } on ApiException catch (e) { error.value = e.details; } finally { loading.value = false; }`.
  - For paged lists, provide `load()` (page 1, also used by pull-to-refresh) and `loadMore()` (append, skip duplicates, guard with `loadingMore` and `hasMore`).
- `xxx_screen.dart`: `class XxxScreen extends GetView<XxxController>`. Build the UI with `MobileScreen` (or a `Scaffold`) and wrap reactive parts in `Obx(() => ...)`. Show a loader, an `AppAlert` for errors, an `EmptyState` for empty data, then the content.
- Keep screens dumb: no API calls and no business logic in widgets.
- Dismiss the keyboard on outside tap (`GestureDetector` that calls `FocusManager.instance.primaryFocus?.unfocus()`) and on scroll (`keyboardDismissBehavior: onDrag`).
- **Shell**: `ShellController` has `tab` (an Rx enum), and the list of tabs is filtered by `user.role`. `ShellScreen` uses an `IndexedStack` and a `NavigationBar` built from Lucide icons.

### utils/
- **AppColors**: private constructor. Include `primary`, `primarySoft`, `accent`, `bg`, `surface`, `border`, `text`, `textMuted`, `success/warning/danger/info` plus a `*Soft` version of each. Add `enum Tone { success, warning, danger, info, neutral }` with `color` and `soft` getters. Add a small `Txt` class for shared text styles such as `Txt.muted`.
- **AppTheme.light**: Material 3 with `ColorScheme.fromSeed(primary)`, a Google Font text theme, a brand-coloured AppBar, filled inputs with radius 10, and matching button themes.
- **Validators**: every rule returns `String?` with a `.tr` message. Provide `all(value, [rules])`, where the first failure wins.
- **Fmt**: date/time formatting, `cleanDigits`, and phone masking.

### localization/
`AppTranslations extends Translations`. The English text itself is the key: write `'Sign in'.tr`, and leave the English map empty. Fill the second language map with every string used in the UI. Provide `static Locale fromCode(String)`. Every user-facing string in the app must use `.tr`, or `.trParams({...})` when it has placeholders.

## Code style
- File names in snake_case. Shared widgets are prefixed `App` (`AppButton`, `AppCard`).
- Relative imports inside `lib/`.
- Use `const` wherever possible. Use Dart 3 features (records, `switch` expressions, pattern matching).
- Keep comments short and explain *why*. Give public service methods a one-line `///` doc.
- No hard-coded colours or strings in screens. Colours come from `AppColors` and strings use `.tr`.
- When adding a new feature, add (1) endpoint constants, (2) a model, (3) a repository method, (4) a controller and screen in `ui/<feature>/`, and (5) a route and binding in `pageroute.dart`.

## Deliverables
1. The full file tree above with working code.
2. A Login screen that calls `ApiRepository.login`, stores the session, and goes to the Shell.
3. A Shell with Home and More tabs. More shows the user name, a language switch (it saves to storage and calls `Get.updateLocale`), and Logout (confirm with `AppDialog`, then `Get.offAllNamed(AppRoutes.login)`).
4. A short README covering the folder purpose, how to add a feature (the 5 steps above), and how to change the base URL.
5. Then run `flutter pub get` and `flutter analyze` and fix every issue.
