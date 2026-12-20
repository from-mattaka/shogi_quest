# 将棋クエスト対局記録 — qwalks

最終更新: 2026-12-21T00:29:24+09:00　/　総対局数: **306**　/　悪手検出済み: **187**

> 対局は GitHub Actions が毎日自動収集し、悪手検出（将棋AIによる解析）はローカルで手動実行しています。生データ: [`data/games_summary.csv`](data/games_summary.csv)　AI 相談用: [`AI_CONTEXT.md`](docs/ai/AI_CONTEXT.md)　悪手検出の説明: [`docs/mistake_analysis.md`](docs/mistake_analysis.md)

**[次の一手 問題集](https://from-mattaka.github.io/shogi_quest/quiz/)** — 悪手検出で見つかった局面をブラウザで解けます（GitHub Pages）

## 持ち時間別サマリー

| 持ち時間 | 対局数 | 勝 | 負 | 分 | 勝率 | 最新レート | 平均手数 |
|---|--:|--:|--:|--:|--:|--:|--:|
| 10分 | 2 | 2 | 0 | 0 | 100.0% | 1843 | 66.5 |
| 5分 | 304 | 166 | 138 | 0 | 54.6% | 1788 | 81.9 |
| 2分 | 0 | 0 | 0 | 0 | - | - | - |

勝率は引き分けを除いた `勝 / (勝 + 負)`。

## 直近20局

| 日時 | 持ち時間 | 手番 | 相手 | 結果 | 手数 | 終局理由 | 自レート | 棋譜 | 悪手検出 |
|---|---|---|---|:-:|--:|---|--:|---|---|
| 2026-12-20 12:40 | 5分 | ☗先 | 相手(1763) | ● 負 | 128 | 時間切れ | 1788 | [CSA](data/csa/shogi5/a1yehl973oyv.csa) | - |
| 2026-12-20 12:29 | 5分 | ☖後 | 相手(1749) | ○ 勝 | 60 | 投了 | 1782 | [CSA](data/csa/shogi5/4wf6lkfdc3o9.csa) | - |
| 2026-12-20 12:25 | 5分 | ☗先 | 相手(1977) | ● 負 | 58 | 時間切れ | 1784 | [CSA](data/csa/shogi5/71gt6za7boi6.csa) | - |
| 2026-12-20 10:21 | 5分 | ☖後 | 相手(1696) | ○ 勝 | 98 | 詰み | 1779 | [CSA](data/csa/shogi5/5r0xymapvgoz.csa) | - |
| 2026-12-20 10:14 | 5分 | ☖後 | 相手(1834) | ● 負 | 101 | 投了 | 1784 | [CSA](data/csa/shogi5/ago633mzifh6.csa) | - |
| 2026-12-20 08:14 | 5分 | ☗先 | 相手(1656) | ○ 勝 | 109 | 詰み | 1780 | [CSA](data/csa/shogi5/lcnunufp3414.csa) | - |
| 2026-12-20 07:04 | 5分 | ☗先 | 相手(1627) | ○ 勝 | 127 | 詰み | 1777 | [CSA](data/csa/shogi5/1zn0u2ei41ei.csa) | - |
| 2026-12-19 20:28 | 5分 | ☗先 | 相手(1781) | ○ 勝 | 77 | 投了 | 1768 | [CSA](data/csa/shogi5/ctbrjk5slqns.csa) | - |
| 2026-12-19 08:52 | 5分 | ☖後 | 相手(1748) | ○ 勝 | 76 | 時間切れ | 1762 | [CSA](data/csa/shogi5/klxax7olbfvl.csa) | - |
| 2026-12-19 08:42 | 5分 | ☖後 | 相手(1713) | ○ 勝 | 48 | 時間切れ | 1757 | [CSA](data/csa/shogi5/2h9b8vijqvvz.csa) | - |
| 2026-12-19 07:14 | 5分 | ☗先 | 相手(1639) | ○ 勝 | 135 | 投了 | 1753 | [CSA](data/csa/shogi5/gi96dduu4oje.csa) | - |
| 2026-12-19 06:24 | 5分 | ☖後 | 相手(1700) | ● 負 | 93 | 時間切れ | 1760 | [CSA](data/csa/shogi5/0b21is7pt33p.csa) | - |
| 2026-12-18 22:00 | 5分 | ☖後 | 相手(1701) | ● 負 | 111 | 時間切れ | 1767 | [CSA](data/csa/shogi5/42gob9lk057i.csa) | - |
| 2026-12-18 21:50 | 5分 | ☗先 | 相手(1659) | ○ 勝 | 53 | 投了 | 1763 | [CSA](data/csa/shogi5/2dkto90hc5qu.csa) | - |
| 2026-12-18 21:09 | 5分 | ☗先 | 相手(1793) | ● 負 | 68 | 詰み | 1769 | [CSA](data/csa/shogi5/yj2bpxrtgibu.csa) | - |
| 2026-12-18 21:02 | 5分 | ☖後 | 相手(1832) | ○ 勝 | 58 | 投了 | 1761 | [CSA](data/csa/shogi5/eqdcjuj6o2g0.csa) | - |
| 2026-12-18 20:55 | 5分 | ☗先 | 相手(1861) | ● 負 | 50 | 投了 | 1766 | [CSA](data/csa/shogi5/9k08sp73vqcr.csa) | - |
| 2026-12-18 20:52 | 5分 | ☗先 | 相手(1685) | ○ 勝 | 35 | 投了 | 1761 | [CSA](data/csa/shogi5/adlk7krv8fpp.csa) | - |
| 2026-12-18 12:53 | 5分 | ☖後 | 相手(1793) | ● 負 | 111 | 時間切れ | 1766 | [CSA](data/csa/shogi5/9dxipo7bqx10.csa) | - |
| 2026-12-17 12:20 | 5分 | ☖後 | 相手(1444) | ○ 勝 | 96 | 詰み | 1765 | [CSA](data/csa/shogi5/qocmdozjw6k0.csa) | - |

悪手検出の列: 評価関数名（レポートへのリンク）と、逃=詰み逃し・大=大悪手・悪=悪手・疑=疑問手 の件数。

## 悪手検出サマリー（評価関数・持ち時間別）

| 評価関数 | 持ち時間 | 解析局数 | 自分の手数 | 詰み逃し | 大悪手 | 悪手 | 疑問手 | 悪手率 | 1局あたり悪手 |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|
| 水匠5 (`suisho5`) | 10分 | 2 | 67 | 0 | 2 | 2 | 7 | 6.0% | 2.00 |
| 水匠5 (`suisho5`) | 5分 | 185 | 7738 | 63 | 387 | 460 | 407 | 10.9% | 4.58 |

悪手率 = (大悪手 + 悪手) / 自分の手数。一覧: [`data/analysis/mistakes.csv`](data/analysis/mistakes.csv)

## ローカルでの分析手順（定期的に手動で実行）

対局の収集は Actions が自動で行います。分析は次の順にローカルで実行します（初回セットアップは [`docs/mistake_analysis.md`](docs/mistake_analysis.md) の「初回セットアップ」）。
2・3 は 1 の結果（`data/analysis/`）を読むだけなので、必ず 1 の後に実行します。

```bash
git pull                                         # 0. Actions が収集した対局を取り込む
.venv/bin/python analyze_mistakes.py             # 1. 局面の解析（悪手検出。未解析の対局だけ。1局30〜60秒）
.venv/bin/python make_quiz.py                    # 2. 悪手の問題集（quiz/index.html）を作り直す
.venv/bin/python analyze_opening_study.py        # 3. 序盤の同一局面での悪手の分析（data/analysis/study/）
git add data/analysis quiz README.md docs/ai/AI_CONTEXT.md
git commit -m "analysis: ..." && git push
```

| 手順 | 内容 | 説明 |
|---|---|---|
| 1. `analyze_mistakes.py` | 将棋AIで対局を解析し、レポート・`mistakes.csv`・README を更新 | [`docs/mistake_analysis.md`](docs/mistake_analysis.md) |
| 2. `make_quiz.py` | `mistakes.csv` から次の一手問題集を作る（エンジン不要・数秒） | [`docs/mistake_analysis.md`](docs/mistake_analysis.md) の「次の一手問題集」 |
| 3. `analyze_opening_study.py` | 序盤に繰り返し出た同じ局面での悪手をまとめる（エンジン不要・数秒） | [`docs/opening_study.md`](docs/opening_study.md) |

- 解析対象の確認だけなら `analyze_mistakes.py --dry-run`。途中で Ctrl+C しても、次回は続きから再開します
- push で README が競合したら `analyze_mistakes.py --regen-only` で作り直します
