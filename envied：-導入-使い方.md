# 🟩flutter_dotenvではなく、「envied」を使用する理由
* 🛑 flutter_dotenv： アセットフォルダに、隠したい情報が暗号化されず、平文保存  
　　　　👉 リリース後、逆コンパイルにより、機密情報が漏洩するリスクがある
  
* 💎 envied（エンビード）: 平文保存されることなく、難読化してくれる  
　　　　👉 gitignoreに**「envファイル」「env.g.dart」**を追加✅  
　　　　👉 リリース時は、**「envファイル」を削除📛**しておく  
　　　　　　　（残しておくと**平文残し**となり、逆コンパイルにより、機密情報が漏洩するリスク） 
  
　　　　　📚aarなどに固めたとき、**ignoreで除外したファイルも、もろもろすべて組み込まれる**（当たり前だが...）
  
    
    
  
.
# 🟩使い方
  
  
  
## 🟡 
flutter pub add envied
flutter pub add build_runner --dev  
flutter pub add envied_generator --dev  
 
```yaml
dependencies:
  flutter:
    sdk: flutter

  envied: ^0.3.0+3 👈追加

dev_dependencies:
  flutter_test:
    sdk: flutter

  build_runner: ^2.4.6　 👈追加
  envied_generator: ^0.3.0+3　 👈追加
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