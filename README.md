# 将棋クエスト対局記録 — qwalks

最終更新: 2026-12-09T06:38:40+09:00　/　総対局数: **242**　/　悪手検出済み: **187**

> 対局は GitHub Actions が毎日自動収集し、悪手検出（将棋AIによる解析）はローカルで手動実行しています。生データ: [`data/games_summary.csv`](data/games_summary.csv)　AI 相談用: [`AI_CONTEXT.md`](docs/ai/AI_CONTEXT.md)　悪手検出の説明: [`docs/mistake_analysis.md`](docs/mistake_analysis.md)

**[次の一手 問題集](https://from-mattaka.github.io/shogi_quest/quiz/)** — 悪手検出で見つかった局面をブラウザで解けます（GitHub Pages）

## 持ち時間別サマリー

| 持ち時間 | 対局数 | 勝 | 負 | 分 | 勝率 | 最新レート | 平均手数 |
|---|--:|--:|--:|--:|--:|--:|--:|
| 10分 | 2 | 2 | 0 | 0 | 100.0% | 1843 | 66.5 |
| 5分 | 240 | 129 | 111 | 0 | 53.8% | 1734 | 81.9 |
| 2分 | 0 | 0 | 0 | 0 | - | - | - |

勝率は引き分けを除いた `勝 / (勝 + 負)`。

## 直近20局

| 日時 | 持ち時間 | 手番 | 相手 | 結果 | 手数 | 終局理由 | 自レート | 棋譜 | 悪手検出 |
|---|---|---|---|:-:|--:|---|--:|---|---|
| 2026-12-09 03:03 | 5分 | ☖後 | 相手(1816) | ○ 勝 | 90 | 時間切れ | 1734 | [CSA](data/csa/shogi5/ej3pckzwg217.csa) | - |
| 2026-12-09 02:11 | 5分 | ☗先 | 相手(1474) | ○ 勝 | 55 | 投了 | 1733 | [CSA](data/csa/shogi5/hm2357n2tdca.csa) | - |
| 2026-12-09 02:04 | 5分 | ☖後 | 相手(1769) | ○ 勝 | 44 | 投了 | 1726 | [CSA](data/csa/shogi5/a1h4ks0q547r.csa) | - |
| 2026-12-08 22:00 | 5分 | ☗先 | 相手(1819) | ○ 勝 | 37 | 投了 | 1719 | [CSA](data/csa/shogi5/ayn9nvtcsbrs.csa) | - |
| 2026-12-08 07:50 | 5分 | ☗先 | 相手(1736) | ● 負 | 54 | 投了 | 1725 | [CSA](data/csa/shogi5/dfol5e1cs7q1.csa) | - |
| 2026-12-08 03:52 | 5分 | ☖後 | 相手(1395) | ○ 勝 | 86 | 投了 | 1723 | [CSA](data/csa/shogi5/22w3qzehccqt.csa) | - |
| 2026-12-08 03:44 | 5分 | ☖後 | 相手(1893) | ● 負 | 37 | 投了 | 1726 | [CSA](data/csa/shogi5/06huftbq9xuz.csa) | - |
| 2026-12-08 03:39 | 5分 | ☗先 | 相手(1795) | ○ 勝 | 83 | 投了 | 1719 | [CSA](data/csa/shogi5/mhsavxqlpzsq.csa) | - |
| 2026-12-08 02:48 | 5分 | ☖後 | 相手(1635) | ○ 勝 | 104 | 詰み | 1715 | [CSA](data/csa/shogi5/tn4r2ztbyoow.csa) | - |
| 2026-12-08 02:38 | 5分 | ☗先 | 相手(822) | ○ 勝 | 55 | 詰み | 1714 | [CSA](data/csa/shogi5/gkxm2xdz9jk3.csa) | - |
| 2026-12-07 12:23 | 5分 | ☖後 | 相手(1738) | ● 負 | 69 | 投了 | 1720 | [CSA](data/csa/shogi5/zs0tz3t8jf80.csa) | - |
| 2026-12-07 06:24 | 5分 | ☖後 | 相手(1937) | ○ 勝 | 100 | 投了 | 1711 | [CSA](data/csa/shogi5/smfblnqlumxn.csa) | - |
| 2026-12-07 06:15 | 5分 | ☗先 | 相手(2033) | ● 負 | 70 | 詰み | 1712 | [CSA](data/csa/shogi5/e80b0zaxfmxr.csa) | - |
| 2026-12-07 03:09 | 5分 | ☗先 | 相手(1798) | ○ 勝 | 95 | 詰み | 1705 | [CSA](data/csa/shogi5/jsq6s3c5464f.csa) | - |
| 2026-12-07 02:59 | 5分 | ☖後 | 相手(1508) | ● 負 | 15 | 投了 | 1712 | [CSA](data/csa/shogi5/hf0d56dyxoly.csa) | - |
| 2026-12-07 02:48 | 5分 | ☗先 | 相手(1432) | ○ 勝 | 55 | 投了 | 1710 | [CSA](data/csa/shogi5/q2eewwbi2gvv.csa) | - |
| 2026-12-06 14:33 | 5分 | ☖後 | 相手(1609) | ● 負 | 95 | 投了 | 1718 | [CSA](data/csa/shogi5/hsy42oz9yzv3.csa) | - |
| 2026-12-06 09:11 | 5分 | ☖後 | 相手(1705) | ● 負 | 95 | 時間切れ | 1724 | [CSA](data/csa/shogi5/crgy6drf6aqg.csa) | - |
| 2026-12-06 07:37 | 5分 | ☗先 | 相手(1966) | ● 負 | 86 | 投了 | 1727 | [CSA](data/csa/shogi5/iugmwukwktq8.csa) | - |
| 2026-12-06 05:02 | 5分 | ☖後 | 相手(1667) | ○ 勝 | 110 | 詰み | 1726 | [CSA](data/csa/shogi5/s2yw435lzsg1.csa) | - |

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
