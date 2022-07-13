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
| 項目 | 意味 | 例 |
| --- | - |---- |
| listen  | serverのIP, ポート |  `127.0.0.1:4242` |
| server_name  | サーバー名 | `webserv` |
| root |  ドキュメントルート | `./docs` |
| allowed_method |  許可するメソッド一覧 | `GET POST DELETE` |
| max_client_body_size |  bodyサイズの上限 | `1k` |
| error_page |  カスタムエラーページ | `404 /error_page/custom_404.html` |

## locationディレクティブ
特定パスだけに適用させる設定を記述。
serverディレクティブの内容より優先される。

locationディレクティブに記述できる項目一覧
| 項目 | 意味 | 例 |
| ---- | ---- | -- |
| alias | パスを置き換える | `./docs` |
| index | indexファイル | `index.html` |
| auto_index | オートインデックス | `on` |
| return | リダイレクト | `301 https://42tokyo.jp/;` |
| allowed_method | 許可するメソッド一覧 | `GET POST DELETE` |
| upload_path | ファイルのアップロード先 | `./docs/upload/` |
| cgi_extension | 実行するcgiの種類 | `.py .pl` |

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


