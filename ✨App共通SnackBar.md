# 🟩  
  
  
## 🟡 AppSnackbarの作成
 
```dart
// 👇以下忘れずに！
final rootScaffoldMessengerKey = GlobalKey<ScaffoldMessengerState>();

class AppSnackBar {
  static ScaffoldFeatureController<SnackBar, SnackBarClosedReason>
      buildSnackBar({
    required String text,
    bool isErrSnackBar = false,
  }) {
    return rootScaffoldMessengerKey.currentState!.showSnackBar(
      SnackBar(
        margin: const EdgeInsets.all(16.0),
        behavior: SnackBarBehavior.floating,
        shape: RoundedRectangleBorder(
          borderRadius: BorderRadius.circular(8.0),
        ),
        backgroundColor: isErrSnackBar ? ConstColor.backgroundErrSnackbar : null,
        content: Text(
          text,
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
# 🟩  

  
  
## 🟡

 
```dart
```
  
    
  
.