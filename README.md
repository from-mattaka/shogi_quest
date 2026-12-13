# 将棋クエスト対局記録 — qwalks

最終更新: 2026-12-13T13:30:57+09:00　/　総対局数: **273**　/　悪手検出済み: **187**

> 対局は GitHub Actions が毎日自動収集し、悪手検出（将棋AIによる解析）はローカルで手動実行しています。生データ: [`data/games_summary.csv`](data/games_summary.csv)　AI 相談用: [`AI_CONTEXT.md`](docs/ai/AI_CONTEXT.md)　悪手検出の説明: [`docs/mistake_analysis.md`](docs/mistake_analysis.md)

**[次の一手 問題集](https://from-mattaka.github.io/shogi_quest/quiz/)** — 悪手検出で見つかった局面をブラウザで解けます（GitHub Pages）

## 持ち時間別サマリー

| 持ち時間 | 対局数 | 勝 | 負 | 分 | 勝率 | 最新レート | 平均手数 |
|---|--:|--:|--:|--:|--:|--:|--:|
| 10分 | 2 | 2 | 0 | 0 | 100.0% | 1843 | 66.5 |
| 5分 | 271 | 146 | 125 | 0 | 53.9% | 1750 | 81.9 |
| 2分 | 0 | 0 | 0 | 0 | - | - | - |

勝率は引き分けを除いた `勝 / (勝 + 負)`。

## 直近20局

| 日時 | 持ち時間 | 手番 | 相手 | 結果 | 手数 | 終局理由 | 自レート | 棋譜 | 悪手検出 |
|---|---|---|---|:-:|--:|---|--:|---|---|
| 2026-12-13 10:53 | 5分 | ☖後 | 相手(1797) | ○ 勝 | 108 | 投了 | 1750 | [CSA](data/csa/shogi5/iaiqer32qxeg.csa) | - |
| 2026-12-13 10:09 | 5分 | ☖後 | 相手(1839) | ● 負 | 107 | 詰み | 1755 | [CSA](data/csa/shogi5/656n66r7iwiz.csa) | - |
| 2026-12-13 09:49 | 5分 | ☖後 | 相手(1683) | ○ 勝 | 64 | 投了 | 1750 | [CSA](data/csa/shogi5/9lvawmap8o5p.csa) | - |
| 2026-12-12 11:53 | 5分 | ☗先 | 相手(1689) | ● 負 | 68 | 投了 | 1757 | [CSA](data/csa/shogi5/nlknsffc77as.csa) | - |
| 2026-12-12 11:48 | 5分 | ☗先 | 相手(1669) | ● 負 | 46 | 詰み | 1765 | [CSA](data/csa/shogi5/uenr1i5zc09w.csa) | - |
| 2026-12-12 11:24 | 5分 | ☖後 | 相手(1398) | ● 負 | 63 | 投了 | 1776 | [CSA](data/csa/shogi5/ip99dlcaout2.csa) | - |
| 2026-12-12 09:35 | 5分 | ☖後 | 相手(1801) | ○ 勝 | 94 | 時間切れ | 1769 | [CSA](data/csa/shogi5/djejcth0hod0.csa) | - |
| 2026-12-12 01:24 | 5分 | ☗先 | 相手(1814) | ○ 勝 | 105 | 投了 | 1762 | [CSA](data/csa/shogi5/7x41g42ckld1.csa) | - |
| 2026-12-11 11:16 | 5分 | ☖後 | 相手(1757) | ● 負 | 57 | 詰み | 1768 | [CSA](data/csa/shogi5/s4dmbvvkj24h.csa) | - |
| 2026-12-11 10:29 | 5分 | ☖後 | 相手(1441) | ○ 勝 | 20 | 投了 | 1767 | [CSA](data/csa/shogi5/igxumy66my8k.csa) | - |
| 2026-12-11 07:41 | 5分 | ☗先 | 相手(1692) | ○ 勝 | 91 | 投了 | 1762 | [CSA](data/csa/shogi5/srwwvvzxkkga.csa) | - |
| 2026-12-11 07:19 | 5分 | ☗先 | 相手(1735) | ● 負 | 90 | 詰み | 1769 | [CSA](data/csa/shogi5/i7lli8a12xdc.csa) | - |
| 2026-12-11 04:36 | 5分 | ☗先 | 相手(2119) | ○ 勝 | 81 | 投了 | 1758 | [CSA](data/csa/shogi5/w2vw20jvjk3o.csa) | - |
| 2026-12-11 04:24 | 5分 | ☖後 | 相手(1842) | ● 負 | 95 | 投了 | 1763 | [CSA](data/csa/shogi5/ex2bhulv68uq.csa) | - |
| 2026-12-11 03:01 | 5分 | ☗先 | 相手(1741) | ○ 勝 | 123 | 投了 | 1757 | [CSA](data/csa/shogi5/8u0qupamxpvo.csa) | - |
| 2026-12-11 02:49 | 5分 | ☗先 | 相手(1677) | ○ 勝 | 35 | 投了 | 1753 | [CSA](data/csa/shogi5/ylgeljp90a2g.csa) | - |
| 2026-12-10 18:40 | 5分 | ☖後 | 相手(1811) | ● 負 | 103 | 投了 | 1758 | [CSA](data/csa/shogi5/w83dcnvrxhqm.csa) | - |
| 2026-12-10 18:24 | 5分 | ☖後 | 相手(1306) | ○ 勝 | 62 | 投了 | 1753 | [CSA](data/csa/shogi5/u4kar8j58psi.csa) | - |
| 2026-12-10 18:16 | 5分 | ☖後 | 相手(1793) | ○ 勝 | 98 | 投了 | 1746 | [CSA](data/csa/shogi5/btdedr70e1p0.csa) | - |
| 2026-12-10 12:09 | 5分 | ☖後 | 相手(1706) | ● 負 | 55 | 投了 | 1753 | [CSA](data/csa/shogi5/vjzyjw418h2g.csa) | - |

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
