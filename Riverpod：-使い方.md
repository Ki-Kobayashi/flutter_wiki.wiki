* 




# 🟩 Tips  
参考：https://techblog.enechain.com/entry/flutter-rearchitecture-from-mvvm  
     
  
. 
## 🟡  画面単位で状態管理せず、**アプリに必要な状態をグローバルに分割して定義**  
　　🚨画面単位での状態管理： 複数の画面間で状態を共有する必要がでてきたときに黒魔術化しやすい  
　　💡グローバルに分割： 必要な場所で必要なものを購読することで、シンプルに状態を管理できる  
     
  
. 
## 🟡 Riverpod の場合はデフォルトで keepAlive=false
どこからも購読されていない Provider は自動でリソースが解放
  
    
  
.  
## 🟡AsyncValue を返す Provider は、一度取得に成功/失敗すると、invalidate しても AsyncLoading 状態にはならない  
  
下記の2つを満たす状態になる  
`isLoading = true `   
`hasValue = true `   
  
  
.  
### 📚【※補足※】isRefreshing 
* 初回読み込み時：　false 
* 再読込時：　true  
  
  
hasValue のときにコンテンツを描画画させられる  
  
```dart
class DetailPage extends ConsumerWidget {
  const DetailPage({
    super.key,
    required String itemId,
  }) : _itemId = itemId;

  final String _itemId;

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final isRefreshing = ref.watch(
      detailProvider(itemId: _itemId).select((item) => item.isRefreshing),
    );
    return Scaffold(
      appBar: AppBar(
          title: _Title(itemId: _itemId),
          bottom: isRefreshing
              ? const PreferredSize(
                  preferredSize: Size.fromHeight(1),
                  child: LinearProgressIndicator(),
                )
              : null),
      body: _Body(itemId: _itemId),
    );
  }
}
```
    
  
.  
## 🟡 
  
  
.  
## 🟡 
  
  
.  
## 🟡 
  
  
.  
## 🟡 
    
  
.
# 🟩
  
  
.  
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