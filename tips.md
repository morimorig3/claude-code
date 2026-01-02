# Claude Code Tips

## よく使うコマンド

### 確認

現在のコンテキストの容量を確認

```sh
/context
```

コンテキストをクリア

```sh
/clear
```

### セッション

前回のセッションを復元

```sh
claude --continue
```

復元するセッションを選択する

```sh
claude --resume
```

## 開発フロー

朝一番

```sh
claude --continue
```

コンテキストクリア＆再開

```sh
/clear
@CLAUDE.md を読んで、プロジェクトのコンテキストを復元して
```

1 日の終わりに

```sh
今日の作業内容を要約して、明日やるべきことをリストアップして
```
