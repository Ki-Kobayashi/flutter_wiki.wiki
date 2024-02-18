# 🟩 Dio＋Retrofit： 導入 
  
  
## 🟡 pubspec.yaml
以下に加えて、「[Freezed： 導入+使い方](https://github.com/Ki-Kobayashi/flutter_wiki/wiki/Freezed%EF%BC%9A-%E5%B0%8E%E5%85%A5-%E4%BD%BF%E3%81%84%E6%96%B9)」の追加もしておく  
```dart
fvm flutter pub add dio
fvm flutter pub add retrofit
fvm flutter pub add --dev retrofit_generator
```
 
```yaml
dependencies:
  flutter:
    sdk: flutter
  ...
  // https://pub.dev/packages/dio
  dio: ^5.3.2 👈追加
　// https://pub.dev/packages/retrofit
  retrofit: ^4.0.1 👈追加
  ...

dev_dependencies:
  flutter_test:
    sdk: flutter
  ...
　// https://pub.dev/packages/retrofit_generator
  retrofit_generator: ^7.0.8 👈追加
　...
```
  
    
  
.
# 🟩 設定
Dtoの作成は、「[Freezed： 導入+使い方](https://github.com/Ki-Kobayashi/flutter_wiki/wiki/Freezed%EF%BC%9A-%E5%B0%8E%E5%85%A5-%E4%BD%BF%E3%81%84%E6%96%B9)」を参照  
  
.  
## 🟡 Enviedを使用し、APIKeyなど記載しておく、Envファイルの作成
「[envied： 導入+使い方](https://github.com/Ki-Kobayashi/flutter_wiki/wiki/envied%EF%BC%9A-%E5%B0%8E%E5%85%A5-%E4%BD%BF%E3%81%84%E6%96%B9)」を参照

  
  
    
.  
## 🟡 DioProviderの作成
下記は、「[Riverpod](https://github.com/Ki-Kobayashi/flutter_wiki/wiki/Riverpod%EF%BC%9A-%E5%B0%8E%E5%85%A5---%E5%9F%BA%E6%9C%AC%E8%A8%AD%E5%AE%9A)」導入済が前提
 
```dart
@Riverpod(keepAlive: true)
Dio dio(DioRef ref) {
  var dio = Dio()
    ..options = BaseOptions(
      baseUrl: Env.baseUrl,
      contentType: Headers.jsonContentType,
      connectTimeout: const Duration(seconds: 15), 
      receiveTimeout: const Duration(seconds: 15), 
    );
  dio.options.headers[Env.apiKeyName] = Env.apiKey;

  dio.interceptors
    ..add(LogInterceptor())
    ..add(InterceptorsWrapper(
      onRequest: (options, handler) async {
        switch (options.path) {
          // ログイン確認が必要な API Request
          case '/setting/profile':
          case '/mypage':
            // 最新のログイン情報（sessionIDの有効性）をチェック & ログインステータス更新
            await ref.read(authenticationNotifierProvider.notifier).checkLoggedIn();
            // ログインしていなければリクエストしない
            if (!await ref.read(isLoggedInProvider)) {
              return;
            }
        }
        final appSessionId =
            await ref.read(secureStorageRepositoryProvider).getAppSessionId();
        if (appSessionId != null) {
          options.headers['Cookie'] = 'id=$sessionId';
        }

        return handler.next(options);
      },
      onResponse: (Response<dynamic> response, handler) async {
        List<String>? rowCookies = response.headers['set-cookie'];
        if (rowCookies != null) {
          String appSessionId = _extractAppSessionId(rowCookies);
          if (appSessionId != '') {
            await _saveAppSessionIds(ref, appSessionId);
          }
        }

        return handler.next(response);
      },
    ));

  return dio;
}
```
  
    
  
.
# 🟩 Retrofitの抽象クラスを作成 

  
  
ApiResponse：　API側から、たとえば以下のように固定のパラメタのResponse形式で返される場合のみ、ラップするもの
＜※一般的にラップされない：Header情報に statuscode / message が含まれるため、重複するようだ。＞  
  
* statusCode
* message
* payload
  
.  
```dart

part 'article_rest_client.g.dart';

@riverpod
ExampleRestClient exampleRestClient(ExampleRestClientRef ref) {
  return ExampleRestClient(ref.read(dioProvider));
}

@RestApi()
abstract class ExampleRestClient implements ExampleDatasource {
  factory ExampleRestClientt(Dio dio) = _ExampleRestClient;

  @override
  @GET('/items')
  Future<ApiResponse<List<Item>>> getItemList();

  @override
  @POST('/example/register')
  Future<ApiResponse<ExampleResponse>> registerExample(
    @Body() RegisterExampleRequest requestBody,
  );

  @POST('/item/delete')
  Future<ApiResponse<String>> deleteItem(
    @Body() DeleteItemRequest requestBody,
  );
}
```

API接続処理を、  
  
* Mock用 の Jsonファイル から取得する DataSource  
* サーバーサイドの API 接続から取得する DataSource  
  
で分けたい場合は、以下のように抽象クラス（Interface）を作成しておくと良い  

 
```dart
abstract class ExampleDatasource {
  Future<ApiResponse<List<Item>>> getItemList();

  Future<ApiResponse<ExampleResponse>> registerExample(
    RegisterExampleRequest requestBody,
  );

  Future<ApiResponse<String>> deleteItem(
    DeleteItemRequest requestBody,
  );
}
```

Mock用のJsonファイルは、「assets/mock/ココ」に配置し、  
　　　　　pubspec.yaml に 該当ディレクトリを読み込めるよう、必要設定を追記しておく
  
.  
下記は、MockJsonファイルを読み込むための、MockDataSourceの一例  
  
```dart
abstract class MockExampleDatasource {
  Future<List<Item>> fetchItemList() async {
    final content = await json.decode(await rootBundle
        .loadString('assets/stub/stub_items.json'));
    final res = ApiResponse.fromJson(
      content,
      (Object? json) => ItemList.fromJson(json as Map<String, dynamic>),
    );
    return res.payload.itemList ?? [];
  }
}
```
    
  
.
# 🟩  

  
  
## 🟡

 
```dart
part 'example_repository.g.dart';

@riverpod
ExampleDatasource exampleDatasource(ExampleDatasourceRef ref) {
  throw UnimplementedError();
}

@riverpod
ExampleRepository exampleRepository(ExampleRepositoryRef ref) {
  final repository = ExampleRepository(client: ref.read(exampleDatasourceProvider));
  return repository ;
}

class ExampleRepository {
  ExampleRepository({
    required ExampleDatasource client,
  }) : _client = client;

  final ExampleDatasource _client;

  Future<ArticleResponse> registerExample({
    required RegisterExampleRequest requestBody,
  }) async {
    try {
      final res = await _client.registerExample(requestBody);
      if (res.statusCode != ApiStatusCode.success.statusCode) {
        // エラー情報を表示するログを入れてもOK
        throw NetworkError.getApiError(
          ApiStatusCodeError(apiStatusCode: res.statusCode),
        );
      }
      return res.payload;
    } on Exception catch (e) {
      throw NetworkError.getApiError(e);
    }
  }


```
  
    
  
.
# 🟩 エラーハンドリング 


 下記は、見直しが必要
参考：https://gist.github.com/ashishrawat2911/1dcfde5d713f389dcebbd9a69b863145
参考：https://zenn.dev/dev_tatsuya/articles/cffaa7c50dfad7
参考：https://qiita.com/muttsu-623/items/2fa68fb6689c76f5415f　（Resultの方法は、RivepodのAsyncValue使用してたら、いらなそう。。。）
```dart

sealed class NetworkExceptions implements Exception {
  const NetworkExceptions();

  static NetworkExceptions getApiError(error) {
    if (error is ApiStatusCodeError) {
      return error;
    }
    if (error is Exception) {
      try {
        NetworkExceptions error0 = const _UnexpectedException();
        if (error is DioException) {
          switch (error.type) {
            case DioExceptionType.sendTimeout:
            case DioExceptionType.receiveTimeout:
              logger.e('connection time out.', error: error, stackTrace: error.stackTrace);
              error0 = const _SendTimeoutException();
              break;
            case DioExceptionType.cancel:
              logger.e('connection canceled.', error: error, stackTrace: error.stackTrace);
              error0 = const _RequestCancelledException();
              break;
            case DioExceptionType.badResponse:
              final statusCode = error.response?.statusCode;
              if (statusCode == null) break;

              if (400 <= statusCode && statusCode < 500) {
                logger.e('$statusCode:',
                    error: error, stackTrace: error.stackTrace);
                error0 = const _RequestException();
              } else if (500 <= statusCode) {
                logger.e('$statusCode:',
                    error: error, stackTrace: error.stackTrace);
                error0 = const _ServiceUnavailableException();
              }
              break;
            case DioExceptionType.connectionError:
              logger.e('Communication environment error: ${error.message}');
              error0 = const _NoInternetConnectionException();
              break;
            default:
              if (error.error is SocketException) {
                logger.e('Communication environment error :${error.message}');
                error0 = const _NoInternetConnectionException();
                break;
              }
              error0 = const _UnexpectedException();
          }
        } else if (error is SocketException) {
          logger.e('Communication environment error:${error.message}');
          error0 = const _NoInternetConnectionException();
        } else if (error is _NoInternetConnectionException) {
          logger.e('Communication environment error:${error.errorMessage}');
          error0 = const _NoInternetConnectionException();
        } else {
          logger.e('Unknown error :$error', error: error);
          error0 = const _UnexpectedException();
        }
        return error0;
      } catch (_) {
        logger.e('Unknown error:$error');
        return const _UnexpectedException();
      }
    } else {
      logger.e('Unknown error :$error');
      return const _UnexpectedException();
    }
  }

  String get errorMessage => switch (this) {
        ApiStatusCodeError(apiStatusCode: int apiStatusCode) =>
          ApiStatusCode.getErrMessageFromStatusCode(apiStatusCode),
        _RequestCancelledException() => StringConstants.errNetworkCancel,
        _UnauthorisedRequestException() =>
          StringConstants.errNetworkAuthentication,
        _RequestException() => StringConstants.errNetworkServer, 
        _ServiceUnavailableException() => StringConstants.errNetworkServer,
        _SendTimeoutException() => StringConstants.errNetwork,
        _NoInternetConnectionException() => StringConstants.errNetwork,
        _UnexpectedException() => StringConstants.errNetworkUnexpected,
      };
}

final class ApiStatusCodeError extends NetworkExceptions {
  const ApiStatusCodeError({required this.apiStatusCode});
  final int apiStatusCode;
}

final class _RequestCancelledException extends NetworkExceptions {
  const _RequestCancelledException();
}

final class _UnauthorisedRequestException extends NetworkExceptions {
  const _UnauthorisedRequestException();
}

final class _RequestException extends NetworkExceptions {
  const _RequestException();
}

final class _ServiceUnavailableException extends NetworkExceptions {
  const _ServiceUnavailableException();
}

final class _SendTimeoutException extends NetworkExceptions {
  const _SendTimeoutException();
}

final class _NoInternetConnectionException extends NetworkExceptions {
  const _NoInternetConnectionException();
}

final class _UnexpectedException extends NetworkExceptions {
  const _UnexpectedException();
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