# 🟩公式ページ
https://riverpod.dev/ja/docs/introduction/getting_started
  
  
.  
# 🟩 必要パッケージの導入
【[pubdev](https://pub.dev/)】より下記追加  
   
## 🟡 pubspec.yaml
以下は、**riverpod と flutter_hooksの 2つ を利用**する場合の例
 
```yaml
dependencies:
  flutter:
    sdk: flutter

  cupertino_icons: ^1.0.2
  freezed_annotation: ^2.4.1
  json_annotation: ^4.8.1
  flutter_hooks: ^0.20.1  👈追加
  hooks_riverpod: ^2.4.0  👈追加
  riverpod_annotation: ^2.1.5    👈追加
  
 ・・・

dev_dependencies:
  flutter_test:
    sdk: flutter

  flutter_lints: ^2.0.0
  freezed: ^2.4.1
  json_serializable: ^6.7.1
  build_runner: ^2.4.6
  riverpod_generator: ^2.3.2  👈追加
  riverpod_lint: ^2.1.0  👈追加
  custom_lint: ^0.5.3  👈追加
　・・・  
```
  
  
### 💎追加コマンド参考   
.
``` dart
flutter pub add 【dependenciesに追加したいパッケージ名】
flutter pub add dev:【**dev_**dependenciesに追加したいパッケージ名】
```
  
    
  
.
# 🟩　MyApp を ProviderScopeで囲う

  
  
  
## 🟡 
 
```dart
import 'application.dart';

// 全APIをJson取得にするか
bool isRelease = false;
// 個別にAPIをJson取得（ isRelease が　false　であること）
bool isDevArticle = true;
bool isDevComment = true;
bool isDevOrder = true;
bool isDevPurchase = true;
bool isDevReaction = true;
bool isDevFollowedMedia = true;
bool isDevNotice = true;

Future<void> main() async {
  // // 初期化が完了するまでSplash表示
  // WidgetsBinding widgetsBinding = WidgetsFlutterBinding.ensureInitialized();
  // FlutterNativeSplash.preserve(widgetsBinding: widgetsBinding);

  WidgetsFlutterBinding.ensureInitialized();

  SystemChrome.setPreferredOrientations([
    DeviceOrientation.portraitUp,
  ]);

  // google fontsの設定
  GoogleFonts.config.allowRuntimeFetching = kDebugMode;
  // 〇日前表示設定
  timeago.setLocaleMessages("ja", timeago.JaMessages());

  // TODO:検証完了後に以下&関連変数を削除
  if (isRelease) {
    isDevArticle = false;
    isDevComment = false;
    isDevOrder = false;
    isDevPurchase = false;
    isDevReaction = false;
    isDevFollowedMedia = false;
    isDevNotice = false;
  }

  // 初期化完了後Splash終了
  // FlutterNativeSplash.remove();

  // TODO:初回起動時はログイン画面、それ以外はサービスTOP（初回起動の判定はSplash後のtop画面でいずれかのボタンを押下したか）

  runApp(
    ProviderScope(
      overrides: [
        // SharedPreferenceを 
        // https://riverpod.dev/ja/docs/concepts/scopes#initialization-of-synchronous-provider-for-async-apis
        sharedPreferencesProvider.overrideWithValue(
          await SharedPreferences.getInstance(),
        ),
        // 
        flutterSecureStorageProvider.overrideWithValue(
          const FlutterSecureStorage(),
        ),
        // TODO:リリース時は、stub用を見ないよう「isDev～」の分岐削除（RestClientのみにする）
        // サンプルデータソース
        sapmleDataSourceProvider.overrideWith((ref) => ref.watch(isDevSample
            ? stubSapmleDataSourceProvider
            : sapmleRestClientProvider)),
      ],
      child: const Application(),
    ),
  );
}

```
  
    
  
.
# 🟩  

  
  
## 🟡

 
```dart
```
  
    
  
.
# 🟩  

  
  
## 🟡

 
```dart
```
  
    
  
.
# 🟩  

  
  
## 🟡

 
```dart
```
  
    
  
.
# 🟩  

  
  
## 🟡

 
```dart
```
  
    
  
.
# 🟩  

  
  
## 🟡

 
```dart
```
  
    
  
.
# 🟩  

  
  
## 🟡

 
```dart
```
  
    
  
.
# 🟩  

  
  
## 🟡

 
```dart
```
  
    
  
.