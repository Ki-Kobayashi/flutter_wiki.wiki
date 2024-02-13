# 🟩 エラー対処
## 🟡 Flutterコマンドを叩くと「"Unable to find git in your PATH"」エラーがでる

※FVMが導入されている前提（pathも通してる）で試したこと（FVM導入方法：こちら）
※下記のいずれかの対処で行ける、、、はず、、、

* ★公式DLしたFlutterSDKと、関連する環境変数のPathを削除
* ★システム環境変数のPathに以下の順でPathが通っているか（なければ追加）

![2023-10-07_03h41_00](https://github.com/Ki-Kobayashi/flutter_wiki/assets/98465811/bf5f33c0-7910-4742-829b-50accdd72485)
* ★管理者cmdを開き、`flutter --version` でバージョン表示されるか
　* 表示されるなら、`flutter doctor` を実行し、エラーで出てきたPathを環境変数に追加する
* 最新のGitをインストール
* 「`git config --global --add safe.directory C:/[yourdirectory]/[flutter-base-dir]`」をcmdから叩く
* 「`git config --global --add safe.directory '*'`」をcmdから叩く

  
  
    
  
.
***

## 🟡 環境構築（Win11 +　VSCode）
https://zenn.dev/kazutxt/books/flutter_practice_introduction/viewer/06_chapter1_environment

***  
    
  
.
# 🟩  新規プロジェクトの作成手順
1. ctrl + Shift + p から　コマンドパレットを開き、「flutter」と入力
2. 【Flutter: NewProject】-> 【application】を選択
3. 格納したいフォルダーを選択（flutter_projなど）
4. Project 名を入力
5. 生成されたProjectより、LinuxやWebなど、不要なフォルダーは削除
6. FVMで使用するFlutterSDKのバージョンを指定（**※次項で手順解説**）
7. 以下の設定  
[VSCodeの設定・ショートカット集](https://github.com/Ki-Kobayashi/flutter_wiki/wiki/VSCode%E3%81%AE%E8%A8%AD%E5%AE%9A%E3%83%BB%E3%82%B7%E3%83%A7%E3%83%BC%E3%83%88%E3%82%AB%E3%83%83%E3%83%88%E9%9B%86) 
  
  
## 🟡 
 
```dart
```
  
    
  
.
  
    
  
.
# 🟩 FVMの導入
## 🟡 FVMのインストール
`dart pub global activate fvm`

  
  
## 🟡 「fvm --version」で下記エラーが出る場合
'fvm' は、内部コマンドまたは外部コマンド、操作可能なプログラムまたはバッチ ファイルとして認識されていません。  
  
1. 「`dart pub global activate fvm`」再実行  
2. Warning箇所でpathが表示される  
3. Pathを環境変数に追加する（Pathを通す）  
    
  
    
  
. 
## 🟡 fvmがインストールされたか確認
※Pathを通したら、コマンドプロンプトやVSCodeを立ち上げ直して確認すること  
  
　`fvm --version`  
  
    
  
. 
## 🟡 【🛑FVM導入済 ＋ 新規Proj作成なら、ここから】プロジェクトに指定したFLutterSDKを適用
  
* 最新の安定バージョンの確認　：　`fvm releases`   
　　👉stable となっている最新のバージョンを確認する  
  
* バージョンを変更しコマンドを、実行　:　`fvm use 3.13.4`  
  
※上記バージョンがインストールされていなければ聞かれるので、**「y」押下**  
  
    
  
. 
## 🟡 useコマンドからのSDKインストールで、下記エラー出る場合
```
 　Could not install 3.13.4
  　     or
　 Seems you don't have the required permissions on
```

### 💎管理者コマンドプロンプトから、プロジェクトのルートへ移動し、「`fvm use 3.13.4`」を実行する  
  
    
  
. 
## 🟡※補足※
FVMを導入したら、ターミナルでflutterコマンドを使用するとき、先頭にfvmをつける必要があります。  
（例）  
　・導入前 ：flutter clean  
　・導入”後"：fvm fllutter clean  
  
  
**ーーーーーーーーー　【FVMの続き】プロジェクトに導入する人のみ（Gitで共有されるため）　ーーーーーーーー*
  
    
  
. 
## 🟡■ VSCodeに以下追記
  
.  
### 　💎.gitignore  
  　`.fvm/flutter_sdk`　←追記  
  　　https://fvm.app/docs/getting_started/configuration  
  
   
.   
### 　💎.vscode/settings.json  
　　※↑ファイルの開き方（ワークスペース）  
	・「>open settings json」 をVSCode上部から入力  
	・選択肢から、ワークスペースの方を選択  
	・以下を追記  
    
.  
```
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
# 🟩 Freezedについて
ーーーーーーーーーーーーー【　Freezed　】ーーーーーーーーーーーー
https://note.com/saburo_engineer/n/n2c3774008016

グローバルにステート情報を管理したい場合：Riverpod、
一つのwidgetでステート情報が完結する場合：Flutter Hooks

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