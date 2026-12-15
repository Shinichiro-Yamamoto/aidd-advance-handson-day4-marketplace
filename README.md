# aidd-advance-handson-day4-marketplace

AI駆動開発実践編 第4回 ハンズオン②で使う、プラグインの置き場所（マーケットプレイス）です。講師が版を上げて push すると、受講者は更新で新しい版を受け取ります。

## 使い方（受講者）

VS Code の Claude Code のチャット欄で `/plugins` を開き、Marketplaces タブに次の URL を貼って追加します。

```
https://github.com/Shinichiro-Yamamoto/aidd-advance-handson-day4-marketplace.git
```

Plugins タブで `aidd-ops` を Install すると、`/aidd-ops:escalate` が使えるようになります。

## 中身

| 版 | 入っているスキル |
|---|---|
| 1.0.0 | `/aidd-ops:escalate`（保留の票を課題管理表に起票する） |
| 1.0.1 | 1.0.0 に `/aidd-ops:issue-status`（障害票の状態を一覧にする。読むだけ）を足した |

どちらのスキルも、研修の配布リポジトリ（`aidd-cp4`）の中で使う前提です。
