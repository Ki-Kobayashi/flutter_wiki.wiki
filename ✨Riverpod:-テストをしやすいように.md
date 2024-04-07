# 🟩  パッケージ構成例１
* presentation
  * screens （💡画面ごとフォルダーにstate, controllerを管理）
     * article_list
       * article_list_screen.dart
       * state
         * xxxxState.dart(.g .freezedもここ)
       * controler
         * xxxxController.dart(.g もここ)
  * widgets（各画面で使用する共通Widgetを配置）
     * buttons
     * texts
     * appbars
     * dialogs ....  
* domain
  * models
  * services
* infrastructure
  * 
  * 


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