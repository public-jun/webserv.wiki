## サンプル
```
server {
  listen 127.0.0.1:4242;
  server_name webserv;
  max_client_body_size 1m;

  root ./docs;
  allowed_method GET POST DELETE;

  location / {
    index index.html;
  }
```


## serverディレクティブ
サーバーの設定を記述

serverディレクティブに書ける項目一覧
| 項目 | 意味 |
| --- | ---- |
| listen | serverのIP, ポート |
| server_name | サーバー名 |
| root | ドキュメントルート |
| allowed_method | 許可するメソッド一覧 |
| max_client_body_size | bodyサイズの上限 |
| error_page | カスタムエラーページ |

## locationディレクティブ
特定パスだけに適用させる設定を記述。
serverディレクティブの内容より優先される。

locationディレクティブに記述できる項目一覧
| 項目 | 意味 |
| ---- | ---- |
| alias | パスを置き換える |
| index | indexファイル |
| return | リダイレクト |
| allowed_method | 許可するメソッド一覧 |
| upload_path | ファイルのアップロード先 |
| cgi_extension | 実行するcgiの種類 |

## rootとalias

`/index.html`にアクセスしたとき、サーバー上のパスを`./docs/index.html`にしたいとき、

rootの場合
```
root ./docs/
```
aliasの場合
```
alias ./docs/index.html
```
と記述することで設定できる。


