## エラー対処
### ■ Flutterコマンドを叩くと「"Unable to find git in your PATH"」エラーがでる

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



## 環境構築（Win11 +　VSCode）
https://zenn.dev/kazutxt/books/flutter_practice_introduction/viewer/06_chapter1_environment