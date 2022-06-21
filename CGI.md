# CGI 概要
## CGI とは
Common Gateway Interface の略、通常のサイトは予め用意したHTMLを返す(静的ページ)だけですがCGIを用いることでウェブページからの入力に応答したり、**動的な出力**を行うことができます。
例えば、サイトページの訪問者の表示やアクセス時間を表示、お問い合わせフォームなど作成することができます。

## CGI の処理の流れ
<p align="center">
  <img src="https://github.com/public-jun/figure/blob/main/cgi-image.drawio.png" />
</p>

1. ブラウザ(クライアント)が ウェブサーバーに要求(リクエスト)をする。
2. ウェブサーバーがCGIプログラムを起動する。
3. CGIプログラムの実行結果をウェブサーバーが受け取る。
4. ウェブサーバーが応答（レスポンス)をブラウザ(クライアント）に返す。

## CGIプログラムの仕事
CGIはウェブサーバーから**メタ変数**(環境変数)や**引数**、必要であれば標準入力からHTTPリクエストの**ボディ**を受け取ります。
それらをもとにCGIプログラムは子プロセスで実行され、結果は標準出力されます。

# 実装手順
今回は**GET**と**POST**のメソッドを実装する必要がある。
### GET

### POST

# リクエスト

# レスポンス
CGIスクリプトは常に空ではないレスポンスを返す必要があります。特に定義されていない場合、
CGIには4種類のレスポンスがあります。
## Document Response

## Local Redirect Response

## Client Redirect Response

## Client Redirect Response with Document