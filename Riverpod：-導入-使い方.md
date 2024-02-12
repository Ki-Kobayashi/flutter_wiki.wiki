# 🟩公式ページ
https://riverpod.dev/ja/docs/introduction/getting_started
  
  
.  
# 🟩 STEP_0: 必要パッケージの導入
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
# 🟩 STEP_1: MyApp を ProviderScopeで囲う
 
```dart
import 'application.dart';

// 全APIをJson取得にするか
bool isRelease = false;
// 個別にAPIをJson取得（ isRelease が　false　であること）
bool isDevSample = true;

Future<void> main() async {
  // // 初期化が完了するまでSplash表示
  // WidgetsBinding widgetsBinding = WidgetsFlutterBinding.ensureInitialized();
  // FlutterNativeSplash.preserve(widgetsBinding: widgetsBinding);

  // 💡 `runApp` 関数が終わる前に何か処理を実行する場合は `ensureInitialized()` メソッドを追記する必要がある（provider の override を使用するなど）
  WidgetsFlutterBinding.ensureInitialized();

  // 💡アプリを縦画面のみする（画面回転なし）
  SystemChrome.setPreferredOrientations([
    DeviceOrientation.portraitUp,
  ]);

  // google fontsの設定
  GoogleFonts.config.allowRuntimeFetching = kDebugMode;
  // 〇日前表示設定
  timeago.setLocaleMessages("ja", timeago.JaMessages());

  // TODO:検証完了後に以下&関連変数を削除
  if (isRelease) {
    isDevSample = false;
  }

  // 初期化完了後Splash終了
  // FlutterNativeSplash.remove();

  runApp(
    ProviderScope( 👈　ここを追加
      overrides: [
        // 💡SharedPreferences のインスタンス取得は非同期です。
　　　　//    SharedPreferences を使いたいとき、毎回非同期でインスタンスを取得せずに使用するためにも、 Provider を使ってインスタンスをキャッシュ 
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
        xxxDataSourceProvider.overrideWith((ref) => ref.watch(isDevSample
            ? stubXxxDataSourceProvider
            : xxxRestClientProvider)),
      ],
      child: const Application(),
    ),
  );
}

```
  
    
  
.
# 🟩 STEP_2:[Freezed](https://pub.dev/packages/freezed) や [json_serializable](https://pub.dev/packages/json_serializable) なを使用して、状態管理するためのモデルを定義
※以下を参照
[Freezed： 導入+使い方](https://github.com/Ki-Kobayashi/flutter_wiki/wiki/Freezed%EF%BC%9A-%E5%B0%8E%E5%85%A5-%E4%BD%BF%E3%81%84%E6%96%B9)
  
  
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