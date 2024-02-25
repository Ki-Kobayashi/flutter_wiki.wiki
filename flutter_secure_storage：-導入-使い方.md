# 🟩 公式から、パッケージをインストール
https://pub.dev/packages/flutter_secure_storage  
  
flutter_secure_storageは安全にデータを保存することができます。  
iOSの場合は、キーチェーンを使用してデータを保存し、Androidの場合は、AES暗号化が使用されキースト  アに保存されます。  
iOSの場合は、キーチェーンを使用しているため、アプリを削除してもデータが残ります。  
Androidの場合は、アプリを削除するとデータも削除されるためshared_preferencesと同じ挙動になります。    
   
    
  
.
# 🟩事前設定
[project]/android/app/build.gradle set minSdkVersion to >= 18. 👈これ以上にする
  
  
  
## 🟡 AndroidManifest
https://github.com/mogol/flutter_secure_storage/issues/43
 
```xml
        <application
        ...
            android:allowBackup="false"
            android:fullBackupContent="false"　👈以下かいずれかを設定
　　　　　　android:fullBackupContent="@xml/backup_rules>　👈使用経験ではこちらを設定していた
```
  
  
. 
## 🟡 android/../main/res/xml/backup_rules.xml 
```xml
<?xml version="1.0" encoding="utf-8"?>
<full-backup-content>
    <exclude domain="sharedpref" path="FlutterSecureStorage"/>
</full-backup-content>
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