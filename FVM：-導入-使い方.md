# 🟩 FVMとは  
FVMとは、Flutterのバージョンをプロジェクトごとに管理してくれるものです。  
利用したい方は任意で導入する。  
  
■公式  
https://fvm.app/  
  
  

.
# 🟩FVMのインストール
`$ dart pub global activate fvm`  

## 🟡 「fvm --version」で下記エラーが出る場合
'fvm' は、内部コマンドまたは外部コマンド、  
操作可能なプログラムまたはバッチ ファイルとして認識されていません。  
  
.  
### 🛑 ★解決策
1. 「$ `dart pub global activate fvm`」再実行すると、Warning 箇所で Path が表示される  
2. 「1」で表示されたPathを環境変数に追加する（Pathを通す）  


.
## 🟡  fvm がインストールされたか確認
※Pathを通したら、以下コマンドでFVMのバージョン表示されるか、**コマンドプロンプト・VSCodeを 立ち上げ直して確認** すること  
  
$ `fvm --version`  
  

.
## 🟡 プロジェクトに指定したFlutterSDKを適用
$ `fvm use 3.13.4`  
  
.  
※上記バージョンがインストールされていなければ聞かれるので、**「y」**    
  
  
.    
### 🛑 useコマンド使用時、下記エラーが出る場合
`Could not install 3.13.4`  
      `or`  
`Seems you don't have the required permissions on　…`  
  
.  
### 💡解決策
管理者コマンドプロンプト から、プロジェクト直下に移動し、「`fvm use 3.13.4`」を実行する  
  
**■※補足※**
FVMを導入したら、ターミナルでflutterコマンドを使用するとき、**先頭に fvm をつける必要**があります。  
  
（例）  
　・導入前 ：flutter clean  
　・導入”後"：**fvm** fllutter clean  
  
  
  
## 🟡 
 
```dart
```
  
    
  
.
# 🟩  プロジェクトに導入する人のみ（Gitで共有されるため）


## 🟡VSCodeに以下追記
https://fvm.app/docs/getting_started/configuration
  
  
.  
## 🟡.gitignore
  
.fvm/flutter_sdk　←追記  
  
  
.  
## 🟡.vscode/settings.json
※↑ファイルの開き方（ワークスペース）  
　　　　・ctrl + P 👉 「settings.json」と入力し、.vscode のものを選択  
  
もしくは・・・・・  
　　　　・「>open settings json」 をVSCode上部から入力  
　　　　・選択肢から、ワークスペースの方を選択  
　　　　・以下を追記  

 
 
```json
{
  "dart.flutterSdkPath": ".fvm/flutter_sdk",
  // Remove .fvm files from search
  "search.exclude": {
    "**/.fvm": true
  },
  // Remove from file watching
  "files.watcherExclude": {
    "**/.fvm": true
  }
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