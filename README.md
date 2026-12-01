# 将棋クエスト対局記録 — qwalks

最終更新: 2026-12-01T23:11:08+09:00　/　総対局数: **187**　/　悪手検出済み: **187**

> 対局は GitHub Actions が毎日自動収集し、悪手検出（将棋AIによる解析）はローカルで手動実行しています。生データ: [`data/games_summary.csv`](data/games_summary.csv)　AI 相談用: [`AI_CONTEXT.md`](docs/ai/AI_CONTEXT.md)　悪手検出の説明: [`docs/mistake_analysis.md`](docs/mistake_analysis.md)

**[次の一手 問題集](https://from-mattaka.github.io/shogi_quest/quiz/)** — 悪手検出で見つかった局面をブラウザで解けます（GitHub Pages）

## 持ち時間別サマリー

| 持ち時間 | 対局数 | 勝 | 負 | 分 | 勝率 | 最新レート | 平均手数 |
|---|--:|--:|--:|--:|--:|--:|--:|
| 10分 | 2 | 2 | 0 | 0 | 100.0% | 1843 | 66.5 |
| 5分 | 185 | 98 | 87 | 0 | 53.0% | 1721 | 83.6 |
| 2分 | 0 | 0 | 0 | 0 | - | - | - |

勝率は引き分けを除いた `勝 / (勝 + 負)`。

## 直近20局

| 日時 | 持ち時間 | 手番 | 相手 | 結果 | 手数 | 終局理由 | 自レート | 棋譜 | 悪手検出 |
|---|---|---|---|:-:|--:|---|--:|---|---|
| 2026-12-01 05:17 | 5分 | ☖後 | 相手(1693) | ○ 勝 | 140 | 詰み | 1721 | [CSA](data/csa/shogi5/mo7anomt1r08.csa) | [水匠5](data/analysis/reports/mo7anomt1r08.md) 逃3 大1 悪2 疑2 |
| 2026-12-01 05:05 | 5分 | ☗先 | 相手(1577) | ○ 勝 | 79 | 詰み | 1718 | [CSA](data/csa/shogi5/y2mvi77p1q9t.csa) | [水匠5](data/analysis/reports/y2mvi77p1q9t.md) 逃2 大1 悪0 疑3 |
| 2026-12-01 03:30 | 5分 | ☖後 | 相手(1547) | ○ 勝 | 102 | 投了 | 1717 | [CSA](data/csa/shogi5/p0r30huiwmh0.csa) | [水匠5](data/analysis/reports/p0r30huiwmh0.md) 逃4 大0 悪0 疑0 |
| 2026-12-01 03:21 | 5分 | ☗先 | 相手(1558) | ● 負 | 68 | 投了 | 1726 | [CSA](data/csa/shogi5/cyk78jpbpzka.csa) | [水匠5](data/analysis/reports/cyk78jpbpzka.md) 逃0 大1 悪2 疑2 |
| 2026-11-30 12:13 | 5分 | ☖後 | 相手(1842) | ○ 勝 | 74 | 投了 | 1718 | [CSA](data/csa/shogi5/k0bj5jtjpe7d.csa) | [水匠5](data/analysis/reports/k0bj5jtjpe7d.md) 逃0 大3 悪3 疑4 |
| 2026-11-29 22:27 | 5分 | ☗先 | 相手(1578) | ○ 勝 | 81 | 投了 | 1714 | [CSA](data/csa/shogi5/5f4u4b60x8zd.csa) | [水匠5](data/analysis/reports/5f4u4b60x8zd.md) 逃0 大0 悪1 疑2 |
| 2026-11-29 22:20 | 5分 | ☗先 | 相手(1604) | ○ 勝 | 79 | 時間切れ | 1710 | [CSA](data/csa/shogi5/smke8idz9ytp.csa) | [水匠5](data/analysis/reports/smke8idz9ytp.md) 逃0 大2 悪2 疑3 |
| 2026-11-29 18:56 | 5分 | ☖後 | 相手(1673) | ● 負 | 119 | 詰み | 1717 | [CSA](data/csa/shogi5/qp25lc5ck13e.csa) | [水匠5](data/analysis/reports/qp25lc5ck13e.md) 逃0 大2 悪2 疑5 |
| 2026-11-29 13:54 | 5分 | ☗先 | 相手(1601) | ○ 勝 | 91 | 詰み | 1712 | [CSA](data/csa/shogi5/ntfgf20n76q5.csa) | [水匠5](data/analysis/reports/ntfgf20n76q5.md) 逃0 大0 悪3 疑1 |
| 2026-11-29 13:27 | 5分 | ☖後 | 相手(1558) | ○ 勝 | 96 | 詰み | 1709 | [CSA](data/csa/shogi5/63dntodfpkby.csa) | [水匠5](data/analysis/reports/63dntodfpkby.md) 逃0 大3 悪4 疑3 |
| 2026-11-29 13:16 | 5分 | ☖後 | 相手(1757) | ○ 勝 | 66 | 詰み | 1702 | [CSA](data/csa/shogi5/8pa1lmk9ful0.csa) | [水匠5](data/analysis/reports/8pa1lmk9ful0.md) 逃0 大1 悪1 疑1 |
| 2026-11-29 12:01 | 5分 | ☗先 | 相手(1536) | ○ 勝 | 113 | 詰み | 1701 | [CSA](data/csa/shogi5/t3j26s3hfx24.csa) | [水匠5](data/analysis/reports/t3j26s3hfx24.md) 逃0 大3 悪5 疑4 |
| 2026-11-29 09:27 | 5分 | ☗先 | 相手(1650) | ● 負 | 98 | 投了 | 1708 | [CSA](data/csa/shogi5/96sbhk64ho01.csa) | [水匠5](data/analysis/reports/96sbhk64ho01.md) 逃0 大2 悪4 疑7 |
| 2026-11-29 09:17 | 5分 | ☖後 | 相手(1670) | ● 負 | 77 | 時間切れ | 1715 | [CSA](data/csa/shogi5/ympm93iquhf3.csa) | [水匠5](data/analysis/reports/ympm93iquhf3.md) 逃0 大1 悪2 疑1 |
| 2026-11-29 04:58 | 5分 | ☖後 | 相手(1370) | ○ 勝 | 80 | 投了 | 1713 | [CSA](data/csa/shogi5/e9tfs2opu66i.csa) | [水匠5](data/analysis/reports/e9tfs2opu66i.md) 逃2 大1 悪4 疑1 |
| 2026-11-29 04:47 | 5分 | ☗先 | 相手(1748) | ● 負 | 144 | 詰み | 1719 | [CSA](data/csa/shogi5/j86xet9a1xjr.csa) | [水匠5](data/analysis/reports/j86xet9a1xjr.md) 逃0 大8 悪3 疑4 |
| 2026-11-29 04:34 | 5分 | ☖後 | 相手(1661) | ○ 勝 | 94 | 投了 | 1714 | [CSA](data/csa/shogi5/tkwtlv5og6d4.csa) | [水匠5](data/analysis/reports/tkwtlv5og6d4.md) 逃0 大2 悪2 疑3 |
| 2026-11-28 13:36 | 5分 | ☗先 | 相手(1835) | ● 負 | 92 | 時間切れ | 1718 | [CSA](data/csa/shogi5/8proefwn0pk8.csa) | [水匠5](data/analysis/reports/8proefwn0pk8.md) 逃0 大3 悪2 疑4 |
| 2026-11-28 13:22 | 5分 | ☖後 | 相手(1675) | ○ 勝 | 52 | 詰み | 1712 | [CSA](data/csa/shogi5/fnq5v3lmhubk.csa) | [水匠5](data/analysis/reports/fnq5v3lmhubk.md) 逃0 大0 悪1 疑0 |
| 2026-11-28 13:17 | 5分 | ☗先 | 相手(1535) | ○ 勝 | 79 | 詰み | 1709 | [CSA](data/csa/shogi5/8s1mstqwytsp.csa) | [水匠5](data/analysis/reports/8s1mstqwytsp.md) 逃0 大1 悪3 疑0 |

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
