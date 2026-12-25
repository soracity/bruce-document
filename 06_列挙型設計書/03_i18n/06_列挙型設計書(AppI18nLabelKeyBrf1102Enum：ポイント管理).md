## 列挙型設計書

- 状態：**2026-12-25 開発担当者承認済み（22件）。** ラベルキー・ラベルテキスト初期データの作成およびACG生成は後続工程とする。
- 対象：BRU1102の5種類の画面設計書で共用する固定表示ラベル。既存のポイント選択肢用ラベルキー18件は定義せず、3種類のCodeEnumから引き続き参照する。

#### 列挙型名称
- 論理名：ラベルキー
- 物理名：Brf9010I18nLabelKeyBrf1102Enum
- ファイル名：brf9010-i18n-label-key-brf1102.enum.ts

#### 列挙種別
- [ ] 一般列挙型
- [ ] コード列挙型
- [x] ラベル列挙型
- [ ] メッセージ列挙型

| 列挙種別 | 意味 |
|---|---|
| 一般列挙型 | 列挙名、値で構成される列挙型 |
| コード列挙型 | コード値の列挙型 |
| ラベル列挙型 | ラベルの列挙型 |
| メッセージ列挙型 | メッセージの列挙型 |

#### 列挙型パッケージ
io\github\soracity\bruce\brf9000\brf9010-enum\i18n

#### 列挙型定義
| No | 列挙名 | 値 | 型 | 説明 |
|---|---|---|---|---|
| 01 | LBL_SCORE | lbl.brf1102.score | 文字列 | スコア表の列見出し（現行表示：スコア） |
| 02 | LBL_SERVE_RIGHT | lbl.brf1102.serve.right | 文字列 | サーブ権の列見出し（現行表示：サーブ権） |
| 03 | LBL_POINT | lbl.brf1102.point | 文字列 | セット設定ありの現在ポイント列（Point） |
| 04 | LBL_SET | lbl.brf1102.set | 文字列 | セット番号付き列見出しの接頭語（Set＋番号） |
| 05 | LBL_GAME | lbl.brf1102.game | 文字列 | ゲーム番号付き列見出しの接頭語（G＋番号） |
| 06 | LBL_INPUT | lbl.brf1102.input | 文字列 | ポイント入力タブ（Input） |
| 07 | LBL_STATS | lbl.brf1102.stats | 文字列 | スタッツタブおよびスタッツ見出し（Stats） |
| 08 | LBL_RESULT | lbl.brf1102.result | 文字列 | ポイント取得要因の階層見出し（RESULT） |
| 09 | LBL_SHOT | lbl.brf1102.shot | 文字列 | ショットの階層見出し（SHOT） |
| 10 | LBL_DETAIL | lbl.brf1102.detail | 文字列 | ショット詳細の階層見出し（DETAIL） |
| 11 | LBL_LOCATION | lbl.brf1102.location | 文字列 | 座標入力の階層見出し（LOCATION） |
| 12 | LBL_ACES | lbl.brf1102.aces | 文字列 | サービスエース回数の指標（Aces） |
| 13 | LBL_DOUBLE_FAULTS | lbl.brf1102.double.faults | 文字列 | ダブルフォルト回数の指標（Double Faults） |
| 14 | LBL_FIRST_SERVE_IN_RATE | lbl.brf1102.first.serve.in.rate | 文字列 | ファーストサービス成功率の指標（1st Serve IN） |
| 15 | LBL_SERVE_POINTS_WON | lbl.brf1102.serve.points.won | 文字列 | ファースト／セカンドサービスポイント獲得率の共通指標（Serve Points Won） |
| 16 | LBL_RETURNS_IN_RATE | lbl.brf1102.returns.in.rate | 文字列 | リターン成功率の指標（Returns IN） |
| 17 | LBL_BREAK_POINTS_WON | lbl.brf1102.break.points.won | 文字列 | ブレークポイント獲得数／機会数の共通指標（Break Points Won） |
| 18 | LBL_NET_POINTS_WON | lbl.brf1102.net.points.won | 文字列 | ネットポイント獲得数／機会数の共通指標（Net Points Won） |
| 19 | LBL_ERRORS_WINNERS | lbl.brf1102.errors.winners | 文字列 | アンフォーストエラー／ウィナー回数の共通指標（Errors / Winners） |
| 20 | LBL_GRAPH | lbl.brf1102.graph | 文字列 | グラフ領域の見出し（Graph） |
| 21 | LBL_MOMENTUM | lbl.brf1102.momentum | 文字列 | Momentumグラフの名称・アクセシビリティ名（キー定義は確定、正式な表示契約は未確定） |
| 22 | LBL_SKIP | lbl.brf1102.skip | 文字列 | 座標入力の省略ボタン（Skip） |

#### 命名基準

- 表示専用部品の物理名が未定義の場合は、以下の名称をラベルキーの命名基準とする。DTOの物理名や項目を増減するものではない。
- 数値DTOと中央列の指標見出しを区別する。複数の数値からなる指標は見出し1件のキーを使用する。

| 列挙名 | 命名基準 | 使用箇所 |
|---|---|---|
| LBL_SCORE | `score` | スコア列見出し |
| LBL_SERVE_RIGHT | `serveRight` | スコア列見出し |
| LBL_POINT | `point` | スコア列見出し |
| LBL_SET | `set` | スコア列見出し |
| LBL_GAME | `game` | スコア列見出し |
| LBL_INPUT | `input` | ポイント入力の見出し／タブ |
| LBL_STATS | `stats` | ポイント入力の見出し／タブ |
| LBL_RESULT | `result` | ポイント入力の見出し／タブ |
| LBL_SHOT | `shot` | ポイント入力の見出し／タブ |
| LBL_DETAIL | `detail` | ポイント入力の見出し／タブ |
| LBL_LOCATION | `location` | ポイント入力の見出し／タブ |
| LBL_ACES | `aces` | スタッツ表示仕様の中央列の指標名 |
| LBL_DOUBLE_FAULTS | `doubleFaults` | スタッツ表示仕様の中央列の指標名 |
| LBL_FIRST_SERVE_IN_RATE | `firstServeInRate` | スタッツ表示仕様の中央列の指標名 |
| LBL_SERVE_POINTS_WON | `servePointsWon` | スタッツ表示仕様の中央列の指標名 |
| LBL_RETURNS_IN_RATE | `returnsInRate` | スタッツ表示仕様の中央列の指標名 |
| LBL_BREAK_POINTS_WON | `breakPointsWon` | スタッツ表示仕様の中央列の指標名 |
| LBL_NET_POINTS_WON | `netPointsWon` | スタッツ表示仕様の中央列の指標名 |
| LBL_ERRORS_WINNERS | `errorsWinners` | スタッツ表示仕様の中央列の指標名 |
| LBL_GRAPH | `graph` | グラフ表示 |
| LBL_MOMENTUM | `momentum` | グラフ表示 |
| LBL_SKIP | `skip` | 座標入力の操作 |

#### 既存キーの取り扱い

| 対象 | 参照元 | 取り扱い |
|---|---|---|
| RESULT選択肢（7件） | Brf9010CodePointResultEnum | labelKeyを参照 |
| SHOT選択肢（4件） | Brf9010CodePointShotEnum | labelKeyを参照 |
| DETAIL選択肢（7件） | Brf9010CodePointDetailEnum | labelKeyを参照 |
| 動画操作 | CatwUiI18nLabelKeyVideoPlayerEnum | CATWの部品内部で管理 |
| A側／B側選手名、スコア・スタッツの数値、座標値 | 画面DTO・試合属性 | 動的なデータであり、固定ラベルキーを付与しない |

#### 留意事項

- Commonラベルキー（保存、キャンセル、OK、編集、削除）に今回の固定表示文言と一致する既存キーはない。BRU1102用の固定表示ラベルとして定義する。BRU1001・BRU1002固有キーは流用しない。
- `LBL_STATS` はInput／Statsタブとスタッツ見出しで共用し、重複定義しない。
- Aces／Double Faultsは集計指標の見出しであり、選択肢のサービスエース／ダブルフォルトとは表示文言・用途が異なるため、独立したラベルキーとする。
- Set・Gの通番は動的に付与し、番号ごとのキーは定義しない。接頭語の翻訳・連結方式はラベルテキスト工程で確定する。
- スタッツ表やコート画像など、独立した表示ラベルがないコンテナーへのキー設定は行わない。Momentumの正式な名称・アクセシビリティ表示契約、フォルトフラグ等の未確定入力部品のラベルは別途確認する。
- 旧ラベルEnumの18件を復活させない。5種類の画面設計書は本列挙型を参照し、開発フローに従って初期データ作成およびACG生成へ進む。
- 型：文字列（string）。列挙型定義テーブルの型は統一する。
