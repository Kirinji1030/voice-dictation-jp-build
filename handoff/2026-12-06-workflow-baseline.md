# workflow-baseline の引き継ぎ

## やったこと
- 「作業の5つの決まり」の土台を入れた（AGENTS.md の決まりのブロック、handoff/、.github/workflows/main-guard.yml、無ければ GEMINI.md・CLAUDE.md）。設計は ai-ops の docs/workflow-guard.md。コード・設定は変えていない。

## どこまで
- 土台のファイルを入れた PR を出した。マージはしていない（デプロイ先に結ばれている repo があるため。マージは Kazu が判断する）。

## 次にやること
- 差分を読んでマージ。Mac に git フックが入ると（ai-ops の mac-requests/held/ の install-githooks）、この repo でも main 直コミットが止まる。

## 追記（2026-12-07）
- やったこと：.github/workflows/automerge.yml を足した。
- どこまで：この PR に push した。テストが通れば自動でマージされる（上の「マージは Kazu が判断する」は 2026-12-07 の指示で置き換え）。
- 次にやること：マージされたかを確かめる。止めるときは下書きかラベル no-auto-merge。
