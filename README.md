# 将棋クエスト対局記録 — qwalks

最終更新: 2026-12-26T01:57:13+09:00　/　総対局数: **332**　/　悪手検出済み: **187**

> 対局は GitHub Actions が毎日自動収集し、悪手検出（将棋AIによる解析）はローカルで手動実行しています。生データ: [`data/games_summary.csv`](data/games_summary.csv)　AI 相談用: [`AI_CONTEXT.md`](docs/ai/AI_CONTEXT.md)　悪手検出の説明: [`docs/mistake_analysis.md`](docs/mistake_analysis.md)

**[次の一手 問題集](https://from-mattaka.github.io/shogi_quest/quiz/)** — 悪手検出で見つかった局面をブラウザで解けます（GitHub Pages）

## 持ち時間別サマリー

| 持ち時間 | 対局数 | 勝 | 負 | 分 | 勝率 | 最新レート | 平均手数 |
|---|--:|--:|--:|--:|--:|--:|--:|
| 10分 | 2 | 2 | 0 | 0 | 100.0% | 1843 | 66.5 |
| 5分 | 330 | 177 | 153 | 0 | 53.6% | 1732 | 81.6 |
| 2分 | 0 | 0 | 0 | 0 | - | - | - |

勝率は引き分けを除いた `勝 / (勝 + 負)`。

## 直近20局

| 日時 | 持ち時間 | 手番 | 相手 | 結果 | 手数 | 終局理由 | 自レート | 棋譜 | 悪手検出 |
|---|---|---|---|:-:|--:|---|--:|---|---|
| 2026-12-25 18:27 | 5分 | ☖後 | 相手(1720) | ● 負 | 103 | 時間切れ | 1732 | [CSA](data/csa/shogi5/3joi884v9qdz.csa) | - |
| 2026-12-25 18:15 | 5分 | ☗先 | 相手(1684) | ○ 勝 | 71 | 詰み | 1731 | [CSA](data/csa/shogi5/ly39wifpzs2t.csa) | - |
| 2026-12-25 18:05 | 5分 | ☖後 | 相手(1854) | ● 負 | 89 | 時間切れ | 1735 | [CSA](data/csa/shogi5/mz0snojxjbja.csa) | - |
| 2026-12-25 08:40 | 5分 | ☗先 | 相手(1688) | ○ 勝 | 103 | 時間切れ | 1729 | [CSA](data/csa/shogi5/plzuy5xlwvxy.csa) | - |
| 2026-12-25 07:27 | 5分 | ☗先 | 相手(1677) | ○ 勝 | 83 | 投了 | 1724 | [CSA](data/csa/shogi5/v17um94zwk8s.csa) | - |
| 2026-12-25 06:40 | 5分 | ☖後 | 相手(1575) | ● 負 | 83 | 時間切れ | 1733 | [CSA](data/csa/shogi5/isve3gm6h1y6.csa) | - |
| 2026-12-25 06:32 | 5分 | ☗先 | 相手(1687) | ○ 勝 | 93 | 詰み | 1732 | [CSA](data/csa/shogi5/t5wrkzy3kmls.csa) | - |
| 2026-12-25 06:26 | 5分 | ☖後 | 相手(1391) | ○ 勝 | 64 | 詰み | 1731 | [CSA](data/csa/shogi5/jp96hqkwooon.csa) | - |
| 2026-12-25 06:24 | 5分 | ☗先 | 相手(1596) | ● 負 | 90 | 時間切れ | 1740 | [CSA](data/csa/shogi5/xwt3p3gpjsi3.csa) | - |
| 2026-12-25 06:13 | 5分 | ☖後 | 相手(1792) | ● 負 | 1 | 切断 | 1744 | [CSA](data/csa/shogi5/as7srkqfi7cw.csa) | - |
| 2026-12-24 12:55 | 5分 | ☗先 | 相手(2260) | ● 負 | 98 | 詰み | 1752 | [CSA](data/csa/shogi5/y7fuindpgysp.csa) | - |
| 2026-12-24 12:46 | 5分 | ☖後 | 相手(1668) | ○ 勝 | 2 | 切断 | 1748 | [CSA](data/csa/shogi5/p86o8xb3vfq2.csa) | - |
| 2026-12-24 07:37 | 5分 | ☗先 | 相手(1703) | ● 負 | 94 | 投了 | 1749 | [CSA](data/csa/shogi5/13c8y6kzu1hd.csa) | - |
| 2026-12-24 07:16 | 5分 | ☖後 | 相手(1924) | ● 負 | 79 | 投了 | 1753 | [CSA](data/csa/shogi5/rdrg7qnez5an.csa) | - |
| 2026-12-24 05:52 | 5分 | ☗先 | 相手(1560) | ○ 勝 | 77 | 時間切れ | 1750 | [CSA](data/csa/shogi5/72mc2314k5sw.csa) | - |
| 2026-12-24 05:42 | 5分 | ☖後 | 相手(2094) | ● 負 | 85 | 時間切れ | 1751 | [CSA](data/csa/shogi5/uac4nwwzz3h8.csa) | - |
| 2026-12-24 05:32 | 5分 | ☗先 | 相手(1472) | ● 負 | 24 | 投了 | 1761 | [CSA](data/csa/shogi5/brl8ns2fzbh2.csa) | - |
| 2026-12-24 05:29 | 5分 | ☖後 | 相手(1668) | ● 負 | 121 | 時間切れ | 1769 | [CSA](data/csa/shogi5/ffq2yk6fazv6.csa) | - |
| 2026-12-23 08:42 | 5分 | ☗先 | 相手(1761) | ● 負 | 120 | 投了 | 1775 | [CSA](data/csa/shogi5/mnfi0hhe26vi.csa) | - |
| 2026-12-23 08:27 | 5分 | ☖後 | 相手(1809) | ● 負 | 111 | 時間切れ | 1781 | [CSA](data/csa/shogi5/78rt3uu3xjs0.csa) | - |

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
