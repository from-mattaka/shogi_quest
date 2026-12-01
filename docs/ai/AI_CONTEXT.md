# AI_CONTEXT — 将棋クエスト対局データ仕様書

このファイルは生成 AI に対局傾向の分析を相談する際のインプット用です。リポジトリ構造・データ定義・現在の統計・実データのサンプルをまとめています。

- 対象プレイヤー: `qwalks`
- データ更新日時: 2026-12-01T23:11:08+09:00
- 総対局数: 187（うち悪手検出済み 187）

## 1. ファイル配置

```text
.
├── data/
│   ├── games_summary.csv        # 全対局のマスター（UTF-8, ヘッダ行あり, LF, played_at 昇順）
│   ├── csa/
│   │   ├── shogi10/{game_id}.csa  # 10分切れ負けの棋譜
│   │   ├── shogi5/{game_id}.csa   # 5分切れ負けの棋譜
│   │   └── shogi2/{game_id}.csa   # 2分切れ負けの棋譜
│   └── analysis/                # 将棋AIによる悪手検出の結果（analyze_mistakes.py をローカルで手動実行して追加）
│       ├── analysis_index.csv   # 解析済み対局の台帳（使用エンジン・評価関数・件数）
│       ├── mistakes.csv         # 悪手・疑問手の一覧（全対局分）
│       ├── moves/{game_id}.csv  # 1手ごとの評価値・期待勝率の推移
│       ├── reports/{game_id}.md # 対局別の解析レポート（盤面図・候補手つき）
│       ├── reports/img/{game_id}_{ply}.svg # レポートの盤面画像（テキストの盤面図・SFEN はレポート本文にもある）
│       └── study/               # 序盤研究ドリル（analyze_opening_study.py の出力。盤面画像は study/img/）
├── docs/
│   ├── mistake_analysis.md      # 悪手検出（analyze_mistakes.py）の説明
│   ├── engine_model.md          # 評価関数の確認・切り替え手順
│   └── ai/AI_CONTEXT.md         # 本ファイル（自動生成）
└── README.md                    # 閲覧用ダッシュボード（自動生成）
```

- CSA ファイルは UTF-8・改行 LF。相手のユーザー名は `N+相手(レート)` のように伏せている。将棋クエストの CSA には終局行（`%TORYO` 等）が無いため、勝敗・終局理由は CSV 側を参照。
- `games_summary.csv` の 1 行 = 1 対局。`csa_rel_path` で棋譜と 1:1 対応。

## 2. games_summary.csv カラム定義

| # | カラム | 型 | 格納ルール |
|--:|---|---|---|
| 1 | `game_id` | str | 将棋クエストの対局 ID（英数字12桁程度）。主キー |
| 2 | `time_mode` | str | `shogi10` / `shogi5` / `shogi2`（10分 / 5分 / 2分切れ負け） |
| 3 | `played_at` | str (datetime) | 対局開始日時 `YYYY-MM-DD HH:MM:SS`（JST。API の UTC を変換） |
| 4 | `handicap` | str | 手合い `平手` / `香落ち` / `角落ち` / `飛車落ち` / `飛香落ち` / `二枚落ち` |
| 5 | `sente_name` | str | 先手の表示名（相手の場合は `相手` に置換） |
| 6 | `sente_rating` | int / 空 | 先手の対局時レート |
| 7 | `gote_name` | str | 後手の表示名（相手の場合は `相手` に置換） |
| 8 | `gote_rating` | int / 空 | 後手の対局時レート |
| 9 | `my_turn` | str | 自分の手番 `SENTE` / `GOTE` |
| 10 | `my_rating` | int / 空 | 自分の対局時レート |
| 11 | `opponent_name` | str | 常に `相手`（相手のユーザー名は公開しない方針で伏せている） |
| 12 | `opponent_rating` | int / 空 | 相手の対局時レート |
| 13 | `result` | str | 自分から見た結果 `WIN` / `LOSS` / `DRAW` |
| 14 | `moves_count` | int | CSA 内の実際の指し手数（投了・時間切れ等の終局アクションは含まない） |
| 15 | `end_reason` | str | 終局理由 `投了` / `時間切れ` / `詰み` / `トライ` / `切断` / `千日手` / `反則` / `連続王手千日手` |
| 16 | `csa_rel_path` | str | リポジトリルートからの CSA 相対パス `data/csa/{time_mode}/{game_id}.csa` |
| 17 | `csa_hash` | str | CSA ファイル（UTF-8, LF）の SHA-256 16進 |
| 18 | `fetched_at` | str (ISO8601) | 取得日時（JST, `+09:00` 付き） |

- 空値は空文字列（CSV 上は `,,`）。数値列も欠損時は空。
- `sente_*` / `gote_*` は盤上の手番基準、`my_*` / `opponent_*` は自分基準の重複表現。レートは対局開始時点の値。

## 3. 統計サマリー

### ① time_mode 別

| time_mode | 局数 | 勝 | 負 | 分 | 勝率 | 平均手数 | 自レート範囲 | 最新レート | 期間 |
|---|--:|--:|--:|--:|--:|--:|---|--:|---|
| shogi10 | 2 | 2 | 0 | 0 | 100.0% | 66.5 | 1836〜1843 | 1843 | 2026-09-12 〜 2026-09-12 |
| shogi5 | 185 | 98 | 87 | 0 | 53.0% | 83.6 | 1640〜1766 | 1721 | 2026-10-27 〜 2026-12-01 |

### ② time_mode × end_reason 別の勝敗件数

| time_mode | end_reason | 勝 | 負 | 分 | 計 |
|---|---|--:|--:|--:|--:|
| shogi10 | 投了 | 2 | 0 | 0 | 2 |
| shogi5 | 投了 | 47 | 33 | 0 | 80 |
| shogi5 | 詰み | 36 | 15 | 0 | 51 |
| shogi5 | 時間切れ | 11 | 38 | 0 | 49 |
| shogi5 | 切断 | 4 | 1 | 0 | 5 |

### ③ ユニーク値一覧

- `handicap`: `平手` (187)
- `end_reason`: `投了` (82), `詰み` (51), `時間切れ` (49), `切断` (5)

## 4. 最新3件のデータサンプル

### CSV

```csv
game_id,time_mode,played_at,handicap,sente_name,sente_rating,gote_name,gote_rating,my_turn,my_rating,opponent_name,opponent_rating,result,moves_count,end_reason,csa_rel_path,csa_hash,fetched_at
mo7anomt1r08,shogi5,2026-12-01 05:17:49,平手,相手,1693,qwalks,1721,GOTE,1721,相手,1693,WIN,140,詰み,data/csa/shogi5/mo7anomt1r08.csa,94da949d39b3e130948d846f0add9cfc3fdba536a1d09191d0fa44449e5b3509,2026-12-01T08:00:06+09:00
y2mvi77p1q9t,shogi5,2026-12-01 05:05:40,平手,qwalks,1718,相手,1577,SENTE,1718,相手,1577,WIN,79,詰み,data/csa/shogi5/y2mvi77p1q9t.csa,52790c8f0eef5e22139ddb2597d881a5dba93278b2b828aa8730dbaaf04763b5,2026-12-01T08:00:04+09:00
p0r30huiwmh0,shogi5,2026-12-01 03:30:36,平手,相手,1547,qwalks,1717,GOTE,1717,相手,1547,WIN,102,投了,data/csa/shogi5/p0r30huiwmh0.csa,33ac8557fd4fd81983e9e6e83d2f5c71e43107c0baf8623a13a320cfa47689b9,2026-12-01T08:00:02+09:00
```

### 表

| game_id | time_mode | played_at | handicap | sente_name | sente_rating | gote_name | gote_rating | my_turn | my_rating | opponent_name | opponent_rating | result | moves_count | end_reason | csa_rel_path | csa_hash | fetched_at |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| mo7anomt1r08 | shogi5 | 2026-12-01 05:17:49 | 平手 | 相手 | 1693 | qwalks | 1721 | GOTE | 1721 | 相手 | 1693 | WIN | 140 | 詰み | data/csa/shogi5/mo7anomt1r08.csa | 94da949d39b3e130948d846f0add9cfc3fdba536a1d09191d0fa44449e5b3509 | 2026-12-01T08:00:06+09:00 |
| y2mvi77p1q9t | shogi5 | 2026-12-01 05:05:40 | 平手 | qwalks | 1718 | 相手 | 1577 | SENTE | 1718 | 相手 | 1577 | WIN | 79 | 詰み | data/csa/shogi5/y2mvi77p1q9t.csa | 52790c8f0eef5e22139ddb2597d881a5dba93278b2b828aa8730dbaaf04763b5 | 2026-12-01T08:00:04+09:00 |
| p0r30huiwmh0 | shogi5 | 2026-12-01 03:30:36 | 平手 | 相手 | 1547 | qwalks | 1717 | GOTE | 1717 | 相手 | 1547 | WIN | 102 | 投了 | data/csa/shogi5/p0r30huiwmh0.csa | 33ac8557fd4fd81983e9e6e83d2f5c71e43107c0baf8623a13a320cfa47689b9 | 2026-12-01T08:00:02+09:00 |

## 5. 最新 CSA 棋譜（1局分・全文）

`data/csa/shogi5/mo7anomt1r08.csa`（2026-12-01 05:17:49 / shogi5 / 自分=GOTE / WIN）

```csa
'Shogi Quest
N+相手(1693)
N-qwalks(1721)
P1-KY-KE-GI-KI-OU-KI-GI-KE-KY
P2 * -HI *  *  *  *  * -KA * 
P3-FU-FU-FU-FU-FU-FU-FU-FU-FU
P4 *  *  *  *  *  *  *  *  * 
P5 *  *  *  *  *  *  *  *  * 
P6 *  *  *  *  *  *  *  *  * 
P7+FU+FU+FU+FU+FU+FU+FU+FU+FU
P8 * +KA *  *  *  *  * +HI * 
P9+KY+KE+GI+KI+OU+KI+GI+KE+KY
+
+7776FU
-8384FU
+2868HI
-3334FU
+6766FU
-8485FU
+8877KA
-7162GI
+5948OU
-5354FU
+3938GI
-1314FU
+7978GI
-5142OU
+4839OU
-4232OU
+1716FU
-6253GI
+6958KI
-2324FU
+4746FU
-3223OU
+3736FU
-3132GI
+2937KE
-6152KI
+5847KI
-5344GI
+7675FU
-2231KA
+7867GI
-3175KA
+9796FU
-9394FU
+6776GI
-7531KA
+4645FU
-4433GI
+7665GI
-5253KI
+6556GI
-5352KI
+6665FU
-8586FU
+8786FU
-3186KA
+6888HI
-0085FU
+7766KA
-8631KA
+8878HI
-8586FU
+7879HI
-8687TO
+6564FU
-3164KA
+7976HI
-8778TO
+8997KE
-8289RY
+5665GI
-6431KA
+6554GI
-8987RY
+0077FU
-8789RY
+9785KE
-8985RY
+3928OU
-8589RY
+0082FU
-8982RY
+2726FU
-8289RY
+2625FU
-2425FU
+3725KE
-3322GI
+0024FU
-2324OU
+4544FU
-4344FU
+6644KA
-0053FU
+5445GI
-0043FU
+4426KA
-2425OU
+2637KA
-2524OU
+3746KA
-2423OU
+0024FU
-2312OU
+4534GI
-7868TO
+5756FU
-6858TO
+4958KI
-0026FU
+9997KY
-5354FU
+2817OU
-3153KA
+0064FU
-5364KA
+1726OU
-6446KA
+4746KI
-8919RY
+3635FU
-1928RY
+0027KA
-0033FU
+3425GI
-0044KE
+2514GI
-0013FU
+0045FU
-0017KA
+2625OU
-1314FU
+4544FU
-4344FU
+1615FU
-1415FU
+0014FU
-0023FU
+7675HI
-2324FU
+2515OU
-3223GI
+1413TO
-2213GI
+0026KE
-0014FU
+2614KE
-1314GI
+1516OU
-0015KY
```

## 6. 悪手検出データ（analyze_mistakes.py: 将棋AIによる悪手・疑問手の抽出）

やねうら王＋評価関数（水匠など）で全手を評価し、自分の手のうち期待勝率を大きく下げた手を抽出したもの。解析方法の詳細は `docs/mistake_analysis.md`。

- 期待勝率 W(E) = 1 / (1 + exp(−E/600))（E は自分視点の評価値 cp。自分から詰みあり=1、詰まされ=0）
- 判定: `詰み逃し`（着手前に自分から詰みがあったのに逃した）/ `大悪手`（低下 ≥20pt）/ `悪手`（≥10pt）/ `疑問手`（≥5pt）。実戦手が AI 最善手と同じ場合は対象外
- 2段階探索: 第1パスで全局面を短時間評価 → 候補局面のみ第2パスで長時間・MultiPV 3 で再評価し判定を確定
- **評価関数が異なる解析結果は数値の基準が異なる**ため、集計は `model_id` ごとに分けて扱うこと

### ① 集計（評価関数 × time_mode 別）

| 評価関数 | time_mode | 解析局数 | 自分の手数 | 詰み逃し | 大悪手 | 悪手 | 疑問手 | 悪手率 | 疑問手以上率 | 1局あたり悪手 | 1局あたり疑問手以上 |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| 水匠5 (`suisho5`) | shogi10 | 2 | 67 | 0 | 2 | 2 | 7 | 6.0% | 16.4% | 2.00 | 5.50 |
| 水匠5 (`suisho5`) | shogi5 | 185 | 7738 | 63 | 387 | 460 | 407 | 10.9% | 17.0% | 4.58 | 7.12 |

悪手率 = (大悪手 + 悪手) / 自分の手数、疑問手以上率 = (詰み逃し + 大悪手 + 悪手 + 疑問手) / 自分の手数。

### ② 勝敗別の 1 局あたり件数

| 評価関数 | 結果 | 局数 | 1局あたり大悪手 | 1局あたり悪手 | 1局あたり疑問手 | 1局あたり詰み逃し |
|---|---|--:|--:|--:|--:|--:|
| 水匠5 (`suisho5`) | LOSS | 87 | 2.54 | 3.02 | 2.44 | 0.22 |
| 水匠5 (`suisho5`) | WIN | 100 | 1.68 | 1.99 | 2.02 | 0.44 |

### ③ 評価値が大きく動いた局面の傾向（手数帯 × カテゴリ）

| 手数帯 | 詰み逃し | 大悪手 | 悪手 | 疑問手 |
|---|--:|--:|--:|--:|
| 1〜30手 | 0 | 31 | 103 | 125 |
| 31〜60手 | 1 | 182 | 263 | 210 |
| 61〜90手 | 29 | 139 | 78 | 69 |
| 91〜120手 | 26 | 32 | 16 | 9 |
| 121手〜 | 7 | 5 | 2 | 1 |

### ④ `data/analysis/analysis_index.csv` カラム定義（1 行 = 解析済み 1 対局）

| # | カラム | 型 | 内容 |
|--:|---|---|---|
| 1 | `game_id` | str | 対局 ID（games_summary.csv と同じ）。主キー |
| 2 | `csa_hash` | str | 解析時点の CSA の SHA-256。games_summary.csv と異なれば再解析対象 |
| 3 | `analysis_version` | int | 判定ロジックのバージョン（config.json の analysis.analysis_version） |
| 4 | `engine_name` | str | エンジンが USI で返した名前（`id name`） |
| 5 | `engine_tag` | str | やねうら王のビルド元タグとビルド種別（例: `V9.00/YANEURAOU_ENGINE_NNUE/AVX2`） |
| 6 | `model_id` | str | 評価関数の ID（engine/engine.lock.json の models のキー。例: `suisho5`） |
| 7 | `model_name` | str | 評価関数の表示名（例: `水匠5`） |
| 8 | `nn_bin_sha256` | str | 解析に実際に使った nn.bin の SHA-256（解析時に計算） |
| 9 | `pass1_limit` | str | 第1パスの探索制限（例: `movetime=150ms` / `nodes=300000`） |
| 10 | `pass2_limit` | str | 第2パスの探索制限 |
| 11 | `pass2_multipv` | int | 第2パスの候補手数 |
| 12 | `threads` | int | エンジンのスレッド数 |
| 13 | `hash_mb` | int | 置換表サイズ (MB) |
| 14 | `my_moves` | int | 自分の指し手数（判定対象の手数） |
| 15 | `n_candidates` | int | 第1パスで深掘り対象になった局面数 |
| 16 | `n_mate_miss` | int | 詰み逃しの数 |
| 17 | `n_blunder` | int | 大悪手の数 |
| 18 | `n_mistake` | int | 悪手の数 |
| 19 | `n_dubious` | int | 疑問手の数 |
| 20 | `elapsed_sec` | float | 1局の解析にかかった秒数 |
| 21 | `analyzed_at` | str (ISO8601) | 解析日時（JST） |

### ⑤ `data/analysis/mistakes.csv` カラム定義（1 行 = 抽出された 1 手）

| # | カラム | 型 | 内容 |
|--:|---|---|---|
| 1 | `game_id` | str | 対局 ID |
| 2 | `played_at` | str | 対局日時（JST） |
| 3 | `time_mode` | str | `shogi10` / `shogi5` / `shogi2` |
| 4 | `my_turn` | str | 自分の手番 `SENTE` / `GOTE` |
| 5 | `ply` | int | 手数（その手が何手目か） |
| 6 | `category` | str | `詰み逃し` / `大悪手` / `悪手` / `疑問手` |
| 7 | `winrate_before` | float | 着手前の期待勝率（自分視点, 0〜1） |
| 8 | `winrate_after` | float | 着手後の期待勝率（自分視点, 0〜1） |
| 9 | `winrate_drop` | float | 期待勝率の低下幅 = before − after |
| 10 | `eval_before` | str | 着手前の評価値（自分視点）。`+350` のような cp、詰みは `#+5`（5手で詰ませる）/`#-3`（3手で詰まされる） |
| 11 | `eval_after` | str | 着手後の評価値（自分視点, 同上） |
| 12 | `move_usi` | str | 実戦の指し手（USI 形式） |
| 13 | `move_ja` | str | 実戦の指し手（日本語。`▲７六歩(77)` 形式） |
| 14 | `reply_pv` | str | 実戦手の後の相手からの反撃手順（読み筋の先頭, 日本語, 空白区切り） |
| 15 | `cand1_move` | str | AI 推奨1位の指し手（日本語） |
| 16 | `cand1_usi` | str | AI 推奨1位の指し手（USI） |
| 17 | `cand1_eval` | str | AI 推奨1位を指した場合の評価値（自分視点） |
| 18 | `cand1_pv` | str | AI 推奨1位の読み筋（日本語, 空白区切り） |
| 19 | `cand2_move` | str | 2位（以下同様。候補が無い場合は空） |
| 20 | `cand2_usi` | str | 同上 |
| 21 | `cand2_eval` | str | 同上 |
| 22 | `cand2_pv` | str | 同上 |
| 23 | `cand3_move` | str | 3位 |
| 24 | `cand3_usi` | str | 同上 |
| 25 | `cand3_eval` | str | 同上 |
| 26 | `cand3_pv` | str | 同上 |
| 27 | `sfen_before` | str | 着手直前の局面（SFEN） |
| 28 | `model_id` | str | 解析に使った評価関数の ID |
| 29 | `nn_bin_sha12` | str | 解析に使った nn.bin の SHA-256 先頭12文字 |

### ⑥ `data/analysis/moves/{game_id}.csv` カラム定義（1 行 = 1 手）

| # | カラム | 型 | 内容 |
|--:|---|---|---|
| 1 | `ply` | int | 手数。0 は開始局面 |
| 2 | `mover` | str | その手を指した側 `SENTE` / `GOTE`（ply 0 は空） |
| 3 | `is_my_move` | int | 自分の手なら 1 |
| 4 | `move_usi` | str | 指し手（USI） |
| 5 | `move_ja` | str | 指し手（日本語） |
| 6 | `best_usi` | str | 着手前の局面での第1パス最善手（USI） |
| 7 | `best_ja` | str | 同（日本語） |
| 8 | `eval` | str | 着手後の評価値（自分視点。形式は mistakes.csv の eval_* と同じ） |
| 9 | `winrate` | float | 着手後の期待勝率（自分視点） |
| 10 | `winrate_drop` | float | 自分の手のみ: 着手前後の期待勝率の低下幅（第1パス値） |
| 11 | `category` | str | 第2パスで判定が確定した場合のカテゴリ |
| 12 | `model_id` | str | 評価関数の ID |

### ⑦ 低下幅が大きい手 上位5件（mistakes.csv の抜粋）

```csv
game_id,played_at,time_mode,my_turn,ply,category,winrate_before,winrate_after,winrate_drop,eval_before,eval_after,move_usi,move_ja,reply_pv,cand1_move,cand1_usi,cand1_eval,cand1_pv,cand2_move,cand2_usi,cand2_eval,cand2_pv,cand3_move,cand3_usi,cand3_eval,cand3_pv,sfen_before,model_id,nn_bin_sha12
5rtfbpyzr3ec,2026-10-29 18:53:36,shogi5,SENTE,103,大悪手,1.0000,0.0000,1.0000,+6398,#-3,6f6e,▲同玉(66),△６四金打 ▲６六玉(65) △５四桂打,▲５五玉(66),6f5e,+6398,▲５五玉(66) △７七馬(87) ▲６六桂打 △同銀(65) ▲４四玉(55) △３二桂打,▲同玉(66),6f6e,#-4,▲同玉(66) △６四金打 ▲６六玉(65) △５四桂打,▲７五玉(66),6f7e,#-2,▲７五玉(66) △７四金打,ln1S2+R1l/1ks+L3+P1/pppp4p/5ppN1/3s5/2PKP4/P+b1P4P/3gg4/8L b RBGSN4Pgnp 103,suisho5,768068f0d534
qxiged1ahfsn,2026-11-08 15:08:47,shogi5,GOTE,100,詰み逃し,1.0000,0.0000,1.0000,#+13,#-7,9i5i,△同龍(99),▲６七香打 △６六角打 ▲同龍(46) △５四玉(65) ▲６五龍(66) △４四玉(54),△３九金打,G*3i,#+13,△３九金打 ▲同玉(38) △５九龍(99) ▲４九金打 △１七角打 ▲同桂(29),△４九角打,B*4i,#+15,△４九角打 ▲同玉(38) △３九金打 ▲同玉(49) △５九龍(99) ▲４九金打,△２八金打,G*2h,#+15,△２八金打 ▲同玉(38) △３九角打 ▲同玉(28) △５九龍(99) ▲４九金打,l7l/5G3/4p1nS1/p1p4pp/3k5/5+R2P/PP3PPP1/6K2/+r3S2NL w L7P2b3g2s2n 100,suisho5,768068f0d534
ql7oz28chpmw,2026-11-27 05:22:29,shogi5,GOTE,116,詰み逃し,1.0000,0.0000,1.0000,#+9,-5965,3e3c,△同飛(35),▲５一飛打 △４一角打 ▲同飛成(51) △３一銀打 ▲４三角打 △３二金打,△４六金打,G*4f,#+9,△４六金打 ▲同玉(47) △４五金(54) ▲４七玉(46) △４六歩打 ▲４八玉(47),△５八銀打,S*5h,#+13,△５八銀打 ▲同金(49) △４六金打 ▲同玉(47) △４五金(54) ▲４七玉(46),△３六銀打,S*3f,+766,△３六銀打 ▲５六玉(47) △４五銀(36) ▲６七玉(56) △３三飛(35) ▲４一飛打,l6k1/8l/6+B2/p1ppg3p/3n1Pr2/1PP5P/P3pK3/9/LN3G2L w RBG2SN8Pg2sn 116,suisho5,768068f0d534
smke8idz9ytp,2026-11-29 22:20:43,shogi5,SENTE,69,大悪手,0.9998,0.0000,0.9998,+5072,-6620,R*5a,▲５一飛打,△４二玉(31) ▲６三銀打 △５一玉(42) ▲６二銀不成(63) △同玉(51) ▲６三歩打,▲２二歩成(23),2c2b+,+5072,▲２二歩成(23) △同金(32) ▲同飛成(24) △同玉(31) ▲４二飛打 △３二歩打,▲７一飛打,R*7a,-2946,▲７一飛打 △６一歩打 ▲２二歩成(23) △同金(32) ▲４二銀打 △３二玉(31),▲８一飛打,R*8a,-3075,▲８一飛打 △６一歩打 ▲６四歩打 △６六角打 ▲９七玉(86) △６八馬(78),l5knl/3g2g2/4pp1P1/p4sPRp/3s5/PKp2P2P/4PGN2/2+bS5/LN6L b RSN5Pbg2p 69,suisho5,768068f0d534
wv7xqb77e7lx,2026-11-28 03:29:31,shogi5,SENTE,93,大悪手,0.9996,0.0000,0.9996,+4643,#-13,7g8f,▲８六玉(77),△８八龍(79) ▲８七歩打 △８五歩打 ▲７六玉(86) △６五金打 ▲８五玉(76),▲７八金打,G*7h,+4643,▲７八金打 △８八桂成(76) ▲８二飛打 △６二歩打 ▲７九金(78) △６五桂打,▲７八金(88),8h7h,+3094,▲７八金(88) △６五桂打 ▲８六玉(77) △７八龍(79) ▲８五角打 △６三金打,▲７八飛打,R*7h,+175,▲７八飛打 △１九龍(79) ▲８三角打 △８八と(89) ▲６一銀打 △４二玉(52),ln5+Pl/4k4/2p1ppg1n/4ss2p/p1S6/2n5P/P1KPPP3/1G2G4/L+p+r5L b R2BGS3Pn3p 93,suisho5,768068f0d534
```
