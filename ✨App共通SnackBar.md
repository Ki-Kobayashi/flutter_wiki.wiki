# 🟩 SnackBarの作成と設定 
  
  
## 🟡 AppSnackbarの作成
 
```dart
// 👇以下忘れずに！
final rootScaffoldMessengerKey = GlobalKey<ScaffoldMessengerState>();

class AppSnackBar {
  static ScaffoldFeatureController<SnackBar, SnackBarClosedReason>
      buildSnackBar({
    required String content,
    bool isErrorSnackBar  = false,
  }) {
    return rootScaffoldMessengerKey.currentState!.showSnackBar(
      SnackBar(
        margin: const EdgeInsets.all(16.0),
        behavior: SnackBarBehavior.floating,
        shape: RoundedRectangleBorder(
          borderRadius: BorderRadius.circular(8.0),
        ),
        backgroundColor: isErrorSnackBar ? ConstColor.backgroundErrSnackbar : null,
        content: Text(
          content,
        ),
      ),
    );
  }
}
```
  
    
  
.  
## 🟡 application.dart
 
```dart
@override
  Widget build(BuildContext context) {
    final goRouter = ref.watch(routerProvider);

    return MaterialApp.router(
      scaffoldMessengerKey: rootScaffoldMessengerKey,
      ...
```
  
  
  
.  
# 🟩使い方
 表示させたいタイミングで、以下を呼び出す  
  
```dart
AppSnackBar.buildSnackBar(
  content: errMessage,
  isErrorSnackBar: true,
);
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