
# 🟩  大きな構成は以下とする
## 🟡 データの流れ
main.dart ...　⇒ Screen　⇔　Controller　⇔　Service　⇔　Repository　⇔　DataSourceIF　⇔　DataSourceImpl（Stub / Remote）
  
  
.  
## 🟡 infrastructure / data_source /

DataSourceIF を作成し、実装として、リモート と ローカル で分ける  
**repository では、DataSourceIF を見る**　ことで、 リモート と ローカル化を気にせず利用できる

### 📚 article_data_source.dart （抽象：データソースIF  ）

```dart
part 'article_rest_client.g.dart'; 🛑忘れずに

@riverpod
ArticleDataSource articleDataSource(ArticleDataSourceRef ref) {
  throw UnimplementedError(); 👈 未実装状態にする（main.dartのProviderScopeで注入）
}

abstract class ArticleDataSource {
  Future<ApiResponse<CategoryNames>> getCategories();

  /// 記事リストを取得する
  Future<ApiResponse<ArticleResponse>> postCategoryArticles(
      FindArticleListRequest reqBody);
}
```
  
.  
### 📚 articlerest_client.dart 
抽象 ：DIO + Retrofit 使用の実際のIF  

```dart
part 'article_rest_client.g.dart';

@riverpod
ArticleRestClient articleRestClient(ArticleRestClientRef ref) {
  return ArticleRestClient(ref.read(dioProvider));
}

@RestApi()
abstract class ArticleRestClient implements ArticleDataSource {
  factory ArticleRestClient(Dio dio) = _ArticleRestClient;

  @override
  @GET('/categories')
  Future<ApiResponse<CategoryNames>> getCategories();

  /// 記事リストを取得する
  @override
  @POST('/category-articles')
  Future<ApiResponse<ArticleResponse>> postCategoryArticles(
    @Body() FindArticleListRequest reqBody,
  );
}
``` 
  
.  
### 📚 stub / stub_article_data_source.dart 
実装：スタブ用のデータソースを返却するクラス）  
```dart
part 'stub_article_data_source.g.dart';

@riverpod
StubArticleDataSource stubArticleDataSource(StubArticleDataSourceRef ref) {
  return StubArticleDataSource();
}

class StubArticleDataSource implements ArticleDataSource {
  @override
  Future<ApiResponse<CategoryNams>> getCategories() async {
    // final content = await json.decode(await rootBundle.loadString(
    //     'assets/stub/articles_data/dummy_category.json')) as List<dynamic>;
    final content = json.decode(await rootBundle
        .loadString('assets/stub/stub_categories.json'));
    // 👇Json変換がネストしている時は、以下のように書く
    return ApiResponse.fromJson(
      content,
      (Object? json) => CategoryNames.fromJson(json as Map<String, dynamic>),
    );
  }

  /// 記事リスト取得
  @override
  Future<ApiResponse<ArticleResponse>> postCategoryArticleList(
      FindArticleListRequest reqBody) async {
    var dataPath = '';
    switch (reqBody.context) {
      case '.*':
        dataPath = 'assets/stub/stub_articles.json';
      case 'ビジネス':
        dataPath = 'assets/stub/stub_articles_favorite.json';
    }

    final content = json.decode(await rootBundle.loadString(dataPath));
    return ApiResponse.fromJson(
      content,
      (Object? json) => ArticleResponse.fromJson(json as Map<String, dynamic>),
    );
  }
```

### 💡TIPS💡　ネストしていなけば以下
```dart
 final content = json.decode(await rootBundle.loadString(
　　'assets/stub/stub_articles.json')) as Iterable<Article>;
 // ✨List <Article> が返却
 return content.map((item) => Article.fromJson(item)).toList();
```

.  
## 🟡 infrastructure / repository /
 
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