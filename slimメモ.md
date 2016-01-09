# slimアプリの作成
- http://www.slimframework.com/docs/ より

Slimアプリの作成手順は以下の通り。
1. Slimアプリを生成(Instantiate)して設定する
- 作成するアプリのルート(リクエストパスと処理の割り当て)の設定
- Slimアプリの実行

## サンプル
- http://www.slimframework.com/docs/ より抜粋
```
<?php
// Create and configure Slim app
$app = new \Slim\App;

// Define app routes
$app->get('/hello/{name}', function ($request, $response, $args) {
    return $response->write("Hello " . $args['name']);
});

// Run app
$app->run();
```
- (これをどこに配置すれば・・・？)



