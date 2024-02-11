# 🟩 パッケージの導入 

  
  
## 🟡 pubspec.yaml
 
```xml
	dependencies:
	  # https://pub.dev/packages/json_serializable　👈追加
	  json_serializable: ^6.2.0 
	  # https://pub.dev/packages/freezed_annotation 👈追加
	  freezed_annotation: ^2.0.3
	  
	dev_dependencies:
		…
	  # https://pub.dev/packages/build_runner/install　 👈追加
	  build_runner: ^2.1.11
	  # https://pub.dev/packages/freezed/install　 👈追加
	  freezed: ^2.0.3+1
```
  
    
  
.
# 🟩 【VSCode】Freezedスぺニット追加
@freezedと打つと、Freezedコードが自動追記されるようにする
  
  
  
## 🟡 
 
```dart
```
  
    
  
.
# 🟩 【AndroidStudio】Freezedスぺニット追加
@freezedと打つと、Freezedコードが自動追記されるようにする

1．File/configuration/Editor/Live Templates  
	→ Flutter →　右上の＋　→　LiveTemplate  
2．以下登録  
	・Abbreviation→@freezed  
		入力補完する時の文字列。自分で分かりやすい名前を命名  
	・Description  
		テンプレートの説明。自分で分かりやすい説明を入力  
	・Template Text  
		以下のテンプレートを入力  
 
```dart
import 'package:flutter/foundation.dart';
import 'package:freezed_annotation/freezed_annotation.dart';
part '$FILE_NAME$.freezed.dart';
// Json用の生成コード
part '$FILE_NAME$.g.dart';
// モデルの定義
@freezed
class $CLASS_NAME$ with _$$$CLASS_NAME$ {
  // 自動生成される_$Userはmixinなので拡張ができず、そのままだと、メソッドを追加できない。。
  // 独自のメソッドを利用できるよう、単一のプライベートコンストラクタを追記する必要がある。
  const User._(); // メソッドを追加しないなら削除（privateコンストラクタ）
  const factory $CLASS_NAME$({}) = _$CLASS_NAME$;
 factory $CLASS_NAME$.fromJson(Map<String, dynamic> json) => _$$$CLASS_NAME$FromJson(json);
}
```
  
3．Edit variables 押下し、以下のように登録  
		FILE_NAME  
			Expression  
				fileNameWithoutExtension()  
			Default value  
				fileNameWithExtension()  
			Skip if defined  
				checked  
		CLASS_NAME  
			Expression  
				underscoresToCamelCase(String)  
			Default value  
				capitalize(underscoresToCamelCase(fileNameWithoutExtension()))  
			Skip if defined  
				checked  
				
4. 下のdefine直下のChange押下  
	→ Dart/Top-level　だけにチェック  
  
  
  
## 🟡 使い方
ファイルを作成し、「@freezed」と入力すると自動補完で登録したコードが反映される
 

  
    
  
.
# 🟩 【AndroidStudio】Freezedスぺニット追加
@freezedと打つと、Freezedコードが自動追記されるようにする
  
  
  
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