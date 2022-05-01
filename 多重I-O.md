方法として以下の3つがある
- マルチプロセス
- マルチスレッド
- NON-Blocking I/O

今回はNON-Blocking I/Oを使用する必要がある

# select()

select()はaccept()と同様に処理をブロックするが、複数のディスクリプタを同時に見張ることができる。

いずれかのディスクリプタに変化があった場合に処理を先に進める。

```c
#include <sys/select.h>
int select(int nfds,               // 見張るべきfdのうちの最大値+1
           fd_set *readfds,        // 読みが可能になったら教えて欲しいfd群。接続待ちも。
           fd_set *writefds,       // 書きが可能になったら教えて欲しいfd群
           fd_set *exceptfds,      // エラーが起きたら教えて欲しいfd群
           struct timeval *timeout)// 指定した時間経過でブロック解除
```

| 返り値 | 意味 |
| ---- | ---- |
| -1 | エラー |
| 0 | タイムアウト |
| 1以上 | 準備状態のfdが１つ以上ある |

## select()と一緒に使う関数

```c
// fdsetに指定されたfd_set型のデータの全ビットを0にする
void FD_ZERO(fd_set *fdset);

// fdをfdsetに追加する
void FD_SET(int fd, fd_set *fdset);

// fdsetにfdが含まれていれば0以外を返し、含まれていなければ0を返す
int FD_ISSET(int fd, fd_set *fdset);
```

処理の流れ

1. FD_ZEROでreadfdsを0にする
2. FD_SETで監視するfdをセットする
3. select()を呼び出す
4. FD_ISSETでどのfdが変化したか調べて処理を分岐

# 実装イメージ(echoサーバー)
- `acc`がサーバーのsocket
- `readfds`に含まれるfdが読み込み可能になったら処理を進める

```c
void echo_server() {
  int acc, com;
  fd_set readfds, readfds_save;
  int i, n, maxfds, next_maxfds;

  acc = tcp_acc_port(portno, ip_version);
  if (acc < 0)
    exit(-1);

  FD_ZERO(&readfds_save);
  FD_SET(acc, &readfds_save);
  maxfds = next_maxfds = acc + 1;

  while (1) {
    readfds = readfds_save;
    n = select(maxfds, &readfds, 0, 0, 0);
    if (n <= 0) {
      perror("select");
      exit(1);
    }

    // サーバーが受付可能になった場合
    if (FD_ISSET(acc, &readfds)) {
      FD_CLR(acc, &readfds);
      printf("[%d] accepting incoming connections (fd==%d) ...\n", getpid(),
             acc);
      if ((com = accept(acc, 0, 0)) < 0) {
        perror("accept");
        exit(-1);
      }
      FD_SET(com, &readfds_save);
      if (com + 1 > maxfds) {
        next_maxfds = com + 1;
      }
    }

    for (i = 0; i < maxfds; i++) {
      if (FD_ISSET(i, &readfds)) {
	// 該当のfdからメッセージを読み込んで送信
        if (echo_receive_request_and_send_reply_once(i) <= 0) {
          printf("[%d] connection (fd==%d) closed.\n", getpid(), i);
          close(i);
          FD_CLR(i, &readfds_save);
          if (maxfds == i + 1) {
            next_maxfds = find_maxfds(&readfds_save);
          }
        }
      }
    }
    maxfds = next_maxfds;
  }
}
```
http://www.coins.tsukuba.ac.jp/~syspro/2019/2019-06-12/echo-server-select.html

# 参考記事
https://www.infra.jp/programming/network_programming_3.html