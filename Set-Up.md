## Git commit template
コミットメッセージのテンプレートを追加する

リポジトリpull後、以下実行
```bash
$ git config commit.template .gitmessage
```

## Git pre-commit
[参考](https://github.com/public-jun/webserv/pull/13)

コミット時、clang-formatに沿ってコーディングされているかチェックする。

沿っていない場合、コミットに失敗する。
修正後再びコミットする。

リポジトリpull後、以下実行
```bash
$ git config core.hooksPath ./config
```