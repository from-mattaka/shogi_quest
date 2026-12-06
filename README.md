# 将棋クエスト対局記録 — qwalks

最終更新: 2026-12-07T03:24:21+09:00　/　総対局数: **229**　/　悪手検出済み: **187**

> 対局は GitHub Actions が毎日自動収集し、悪手検出（将棋AIによる解析）はローカルで手動実行しています。生データ: [`data/games_summary.csv`](data/games_summary.csv)　AI 相談用: [`AI_CONTEXT.md`](docs/ai/AI_CONTEXT.md)　悪手検出の説明: [`docs/mistake_analysis.md`](docs/mistake_analysis.md)

**[次の一手 問題集](https://from-mattaka.github.io/shogi_quest/quiz/)** — 悪手検出で見つかった局面をブラウザで解けます（GitHub Pages）

## 持ち時間別サマリー

| 持ち時間 | 対局数 | 勝 | 負 | 分 | 勝率 | 最新レート | 平均手数 |
|---|--:|--:|--:|--:|--:|--:|--:|
| 10分 | 2 | 2 | 0 | 0 | 100.0% | 1843 | 66.5 |
| 5分 | 227 | 120 | 107 | 0 | 52.9% | 1705 | 82.7 |
| 2分 | 0 | 0 | 0 | 0 | - | - | - |

勝率は引き分けを除いた `勝 / (勝 + 負)`。

## 直近20局

| 日時 | 持ち時間 | 手番 | 相手 | 結果 | 手数 | 終局理由 | 自レート | 棋譜 | 悪手検出 |
|---|---|---|---|:-:|--:|---|--:|---|---|
| 2026-12-07 03:09 | 5分 | ☗先 | 相手(1798) | ○ 勝 | 95 | 詰み | 1705 | [CSA](data/csa/shogi5/jsq6s3c5464f.csa) | - |
| 2026-12-07 02:59 | 5分 | ☖後 | 相手(1508) | ● 負 | 15 | 投了 | 1712 | [CSA](data/csa/shogi5/hf0d56dyxoly.csa) | - |
| 2026-12-07 02:48 | 5分 | ☗先 | 相手(1432) | ○ 勝 | 55 | 投了 | 1710 | [CSA](data/csa/shogi5/q2eewwbi2gvv.csa) | - |
| 2026-12-06 14:33 | 5分 | ☖後 | 相手(1609) | ● 負 | 95 | 投了 | 1718 | [CSA](data/csa/shogi5/hsy42oz9yzv3.csa) | - |
| 2026-12-06 09:11 | 5分 | ☖後 | 相手(1705) | ● 負 | 95 | 時間切れ | 1724 | [CSA](data/csa/shogi5/crgy6drf6aqg.csa) | - |
| 2026-12-06 07:37 | 5分 | ☗先 | 相手(1966) | ● 負 | 86 | 投了 | 1727 | [CSA](data/csa/shogi5/iugmwukwktq8.csa) | - |
| 2026-12-06 05:02 | 5分 | ☖後 | 相手(1667) | ○ 勝 | 110 | 詰み | 1726 | [CSA](data/csa/shogi5/s2yw435lzsg1.csa) | - |
| 2026-12-06 04:09 | 5分 | ☗先 | 相手(1769) | ● 負 | 108 | 詰み | 1727 | [CSA](data/csa/shogi5/4qkqos4oh9g9.csa) | - |
| 2026-12-06 04:02 | 5分 | ☖後 | 相手(1595) | ● 負 | 85 | 時間切れ | 1735 | [CSA](data/csa/shogi5/wg3ovassbywj.csa) | - |
| 2026-12-05 20:04 | 5分 | ☗先 | 相手(1498) | ○ 勝 | 85 | 詰み | 1733 | [CSA](data/csa/shogi5/lvaayn9svwkk.csa) | - |
| 2026-12-05 14:13 | 5分 | ☗先 | 相手(1638) | ● 負 | 64 | 投了 | 1741 | [CSA](data/csa/shogi5/s7pfgna6d3hr.csa) | - |
| 2026-12-05 14:05 | 5分 | ☖後 | 相手(1700) | ○ 勝 | 0 | 切断 | 1736 | [CSA](data/csa/shogi5/yh4z27vuirh0.csa) | - |
| 2026-12-05 14:02 | 5分 | ☗先 | 相手(1664) | ○ 勝 | 49 | 投了 | 1732 | [CSA](data/csa/shogi5/ddbg86vcvifc.csa) | - |
| 2026-12-05 13:58 | 5分 | ☗先 | 相手(1606) | ● 負 | 118 | 時間切れ | 1740 | [CSA](data/csa/shogi5/2i16fwhfq1cj.csa) | - |
| 2026-12-05 06:29 | 5分 | ☖後 | 相手(1691) | ○ 勝 | 50 | 詰み | 1739 | [CSA](data/csa/shogi5/yh0p0vf3r9fm.csa) | - |
| 2026-12-05 06:26 | 5分 | ☖後 | 相手(1911) | ● 負 | 55 | 投了 | 1742 | [CSA](data/csa/shogi5/1hcd9aztfsgf.csa) | - |
| 2026-12-05 06:17 | 5分 | ☗先 | 相手(1622) | ● 負 | 82 | 詰み | 1744 | [CSA](data/csa/shogi5/y0f4niy3uedp.csa) | - |
| 2026-12-05 06:13 | 5分 | ☖後 | 相手(1729) | ○ 勝 | 100 | 詰み | 1743 | [CSA](data/csa/shogi5/iewm9w306qu0.csa) | - |
| 2026-12-05 04:25 | 5分 | ☗先 | 相手(1735) | ● 負 | 120 | 時間切れ | 1749 | [CSA](data/csa/shogi5/ej767j18swet.csa) | - |
| 2026-12-05 04:11 | 5分 | ☗先 | 相手(1466) | ○ 勝 | 83 | 時間切れ | 1747 | [CSA](data/csa/shogi5/bhhrj7sq2vax.csa) | - |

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
