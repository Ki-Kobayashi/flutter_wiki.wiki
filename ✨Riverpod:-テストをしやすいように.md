# 🟩  パッケージ構成例１
* **💎 presentation**
  * screen （💡画面ごとフォルダーにstate, controllerを管理）
     * article_list
       * article_list_screen.dart
       * state
         * xxxxState.dart(.g .freezedもここ)
       * controler
         * xxxxController.dart(.g もここ)
  * widget（各画面で使用する共通Widgetを配置）
     * button
     * text
     * appbar
     * dialog ....  

  
* **💎 domain**
  * model
  * service
  
* **💎 infrastructure**
  * data_source
  * dto
  * repository
    * api 
       * article
         * article_repository.dart (.g もここ)
    * local 
      * secure_storage
         * secure_storage_repository.dart (.g もここ)

  
* **💎 resource**
  * color
  * dimen
  * string_location
  
* **💎 provider **
  * app_provider.dart
  * dio_provider.dart
  * shared_preferences_provider.dart
  
* **💎 util**
  * env
  * exception
  * logger
  * router
  * date_util.dart
  * form_valudation.dart ...
* application.dart
* main.dart

# 🟩  大きな構成は以下とする
## 🟡 infrastructure / data_source /
* article_data_source.dart （データソースIF）
* articlerest_client.dart （DIO + Retrofit 使用の実際のIF）
* stub / stub_article_data_source.dart （スタブ用のデータソースを返却するクラス）
  
  
.  
## 🟡 
 
```dart
```
  

 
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
# 🟩  

  
  
## 🟡

 
```dart
```
  
    
  
.