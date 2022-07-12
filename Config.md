編集中
# ディレクティブ
serverディレクティブとlocationディレクティブがあり、それぞれ複数記述することができる。

## serverディレクティブ
サーバーの設定を記述

serverディレクティブに書ける項目
| 項目 | 意味 |
| --- | ---- |
| listen | serverのIP, ポート |
| server_name | サーバー名 |
| root | ドキュメントルート |
| allowed_method | 許可するメソッド一覧 |
| max_client_body_size | bodyサイズの上限 |

## locationディレクティブ
特定パスだけに適用させる設定を記述。
serverディレクティブの内容より優先される。

locationディレクティブに記述できる項目
| 項目 | 意味 |
| ---- | ---- |
| alias | |
| index | |
