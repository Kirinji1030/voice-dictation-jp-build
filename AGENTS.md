<!-- workflow-guard:start -->
## 作業の5つの決まり（目印 PP-5。Claude・Codex・Gemini 共通）

1. 始める前に pull：`git fetch origin && git switch main && git pull --ff-only`
2. 作業ごとに枝：`git switch -c <種類>/<短い名前>`。main に直接コミットしない
3. 終わったら push して PR：`git push -u origin HEAD` のあと PR を開く。main へ直接 push しない
4. 引き継ぎメモ：`handoff/TEMPLATE.md` を写して `handoff/<日付>-<枝名>.md` に、やったこと・どこまで・次にやることを書き、PR に含める
5. 相談は Issue：決められないこと・人や別の AI の判断が要ることは Issue に書く

git のフック（pre-commit・pre-push）が 2〜4 を機械で止める。迂回（`--no-verify`）はしない。
<!-- workflow-guard:end -->
