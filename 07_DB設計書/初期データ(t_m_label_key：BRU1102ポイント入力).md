# ラベルキーマスタ初期データ（BRU1102：ポイント管理）

- 対象テーブル：`t_m_label_key`。テーブル構造は[catw-i18nのDB設計書](https://github.com/soracity/catw-document/blob/main/catw-i18n/07_DB%E8%A8%AD%E8%A8%88%E6%9B%B8/07_DB%E8%A8%AD%E8%A8%88%E6%9B%B8%28t_m_label_key%EF%BC%9A%E3%83%A9%E3%83%99%E3%83%AB%E3%82%AD%E3%83%BC%E3%83%9E%E3%82%B9%E3%82%BF%29.md)を正本とする。
- 新規22件は[BRU1102ラベルキー列挙型設計書](../06_列挙型設計書/03_i18n/06_列挙型設計書(AppI18nLabelKeyBrf1102Enum：ポイント管理).md)の承認済み定義に基づく初期データ（2026-12-25 開発担当者確認済み）。実装・DB投入は別工程とする。
- 既存のRESULT／SHOT／DETAIL選択肢18件は現行のBruce初期データ（`sqlite/sql/ddl/ver1/t_m_label_key.ts`）と一致することを確認済み。変更・再定義しない。実機DBへの投入状況は未確認。

## 1. 共通設定

| 項目 | 設定値 | 根拠 |
|---|---|---|
| label_key | 列挙型設計書の値 | 承認済みのキーをそのまま使用 |
| label_type | brf1102 | 既存BRU1102のラベルキーデータに合わせる |
| description | 列挙型設計書の説明 | キーの意味・用途。表示翻訳とは区別する |
| icon | NULL | 固定表示ラベルにキー固有のアイコンを追加しない。Input・Statsのアイコンは承認済み画面設計書の部品設定（edit、bar_chart）を維持する |
| disabled_flg | NULL | 既存BRU1102の設定に合わせる |
| create_date_time | CURRENT_TIMESTAMP | 既存初期データの設定に合わせる |
| update_date_time | CURRENT_TIMESTAMP | 既存初期データの設定に合わせる |
| delete_date_time | NULL | 既存初期データの設定に合わせる |

- 以下のデータ表では作成日時・更新日時・削除日時を共通設定として管理する。`NULL`はDBのNULL値であり、文字列「NULL」ではない。

## 2. 既存データ（18件・変更対象外）

| label_key | label_type | description | icon | disabled_flg |
|---|---|---|---|---|
| lbl.brf1102.point.service.ace | brf1102 | サービスエース | NULL | NULL |
| lbl.brf1102.return.error | brf1102 | リターンエラー | NULL | NULL |
| lbl.brf1102.double.fault | brf1102 | ダブルフォルト | NULL | NULL |
| lbl.brf1102.return.ace | brf1102 | リターンエース | NULL | NULL |
| lbl.brf1102.unforced.error | brf1102 | アンフォーストエラー | NULL | NULL |
| lbl.brf1102.forced.error | brf1102 | フォーストエラー | NULL | NULL |
| lbl.brf1102.winner | brf1102 | ウィナー | NULL | NULL |
| lbl.brf1102.service | brf1102 | サーブ | NULL | NULL |
| lbl.brf1102.return | brf1102 | リターン | NULL | NULL |
| lbl.brf1102.ground.stroke | brf1102 | ストローク | NULL | NULL |
| lbl.brf1102.volley | brf1102 | ボレー | NULL | NULL |
| lbl.brf1102.net | brf1102 | ネット | NULL | NULL |
| lbl.brf1102.out | brf1102 | アウト | NULL | NULL |
| lbl.brf1102.passing | brf1102 | パッシング | NULL | NULL |
| lbl.brf1102.lob | brf1102 | ロブ | NULL | NULL |
| lbl.brf1102.drop | brf1102 | ドロップ | NULL | NULL |
| lbl.brf1102.smash | brf1102 | スマッシュ | NULL | NULL |
| lbl.brf1102.etc | brf1102 | その他 | NULL | NULL |

## 3. 新規データ（22件・開発担当者確認済み）

| label_key | label_type | description | icon | disabled_flg |
|---|---|---|---|---|
| lbl.brf1102.score | brf1102 | スコア表の列見出し（現行表示：スコア） | NULL | NULL |
| lbl.brf1102.serve.right | brf1102 | サーブ権の列見出し（現行表示：サーブ権） | NULL | NULL |
| lbl.brf1102.point | brf1102 | セット設定ありの現在ポイント列（Point） | NULL | NULL |
| lbl.brf1102.set | brf1102 | セット番号付き列見出しの接頭語（Set＋番号） | NULL | NULL |
| lbl.brf1102.game | brf1102 | ゲーム番号付き列見出しの接頭語（G＋番号） | NULL | NULL |
| lbl.brf1102.input | brf1102 | ポイント入力タブ（Input） | NULL | NULL |
| lbl.brf1102.stats | brf1102 | スタッツタブおよびスタッツ見出し（Stats） | NULL | NULL |
| lbl.brf1102.result | brf1102 | ポイント取得要因の階層見出し（RESULT） | NULL | NULL |
| lbl.brf1102.shot | brf1102 | ショットの階層見出し（SHOT） | NULL | NULL |
| lbl.brf1102.detail | brf1102 | ショット詳細の階層見出し（DETAIL） | NULL | NULL |
| lbl.brf1102.location | brf1102 | 座標入力の階層見出し（LOCATION） | NULL | NULL |
| lbl.brf1102.aces | brf1102 | サービスエース回数の指標（Aces） | NULL | NULL |
| lbl.brf1102.double.faults | brf1102 | ダブルフォルト回数の指標（Double Faults） | NULL | NULL |
| lbl.brf1102.first.serve.in.rate | brf1102 | ファーストサービス成功率の指標（1st Serve IN） | NULL | NULL |
| lbl.brf1102.serve.points.won | brf1102 | ファースト／セカンドサービスポイント獲得率の共通指標（Serve Points Won） | NULL | NULL |
| lbl.brf1102.returns.in.rate | brf1102 | リターン成功率の指標（Returns IN） | NULL | NULL |
| lbl.brf1102.break.points.won | brf1102 | ブレークポイント獲得数／機会数の共通指標（Break Points Won） | NULL | NULL |
| lbl.brf1102.net.points.won | brf1102 | ネットポイント獲得数／機会数の共通指標（Net Points Won） | NULL | NULL |
| lbl.brf1102.errors.winners | brf1102 | アンフォーストエラー／ウィナー回数の共通指標（Errors / Winners） | NULL | NULL |
| lbl.brf1102.graph | brf1102 | グラフ領域の見出し（Graph） | NULL | NULL |
| lbl.brf1102.momentum | brf1102 | Momentumグラフの名称・アクセシビリティ名（キー定義は確定、正式な表示契約は未確定） | NULL | NULL |
| lbl.brf1102.skip | brf1102 | 座標入力の省略ボタン（Skip） | NULL | NULL |

## 4. 確認結果

| 検査 | 結果 |
|---|---|
| 承認済み列挙型設計書とのキー・説明の一致 | 22件一致 |
| 既存選択肢データとの照合 | 18件一致・変更なし |
| 本書内の主キー重複 | 40件・重複なし |
| 現行Bruce初期ラベルキーデータとの新規キー重複 | 0件（既存133件と照合） |
| 現行Bruce初期ラベルテキストとの新規キー重複 | 0件 |
| 新規データのDB投入・migration・ACG生成 | 未実施 |

- [ラベルテキスト初期データ](初期データ(t_m_label_text：BRU1102ポイント入力).md)で22キー×13言語の翻訳を管理する。既存18キーの翻訳データは維持する。
