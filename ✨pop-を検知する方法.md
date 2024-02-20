# 🟩 画面遷移Action時を検知する方法３つ  
* 【popした画面で検知】画面遷移処理（push）を await して、後続に戻ってきたときの処理を記述  
　　　👉 Widgetで検知できる（go_routerで設定した画面単位でない）  
* 【画面遷移の動作全般検知】RouteAwareを使用して検知  
　　　👉 画面Widgetに定義しないと、上手く検知しない  
　　　　　　🚨（画面内に配置されたWidget内で定義しても無意味） 
* 【popする直前を検知】（A -> B -> A の場合はB）WillPopScope   
　　　🚨 WillPopScope はAndroidのみしか動作しない（バックキー検知を主にするものだから）  
　　　　　　👉 Ios版WillPopScopeを使えるパッケージがあったはず・・・それ使う  
　　　　　　👉 GestureDetectorを使う   
   
    
  
. 
## 🟡 【popした画面で検知】画面遷移処理（push）を await して、後続に戻ってきたときの処理を記述 
 
```dart

```   
    
  
. 
## 🟡 画面遷移の動作全般検知】RouteAwareを使用して検知  
  
.  
### 💎  
```dart

```   
   
.  
### 💎  
```dart

```  
 
```dart

```  
 
```dart

```  
    
  
. 
## 🟡 【popする直前を検知】（A -> B -> A の場合はB）WillPopScope 
以下は、GestureDetectorを使用したケース

◆build内 
```dart

return GestureDetector(
  behavior: HitTestBehavior.opaque,　　👈これとonTapの2つで、キーボードからフォーカスを外す処理（画面タップで）
  onTap: () => primaryFocus?.unfocus(),
  // 👇ここ追加
  onHorizontalDragEnd: (detail) {
     if (details.primaryVelocity! > 0) { 
        context.pop();
     }
  },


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