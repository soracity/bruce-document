## 列挙型設計書

#### 列挙型名称
- 論理名：ラベルキー
- 物理名：Brf9010I18nLabelKeyBrf1102Enum
- ファイル名：brf9010-i18n-label-key-brf1102.enum.ts

#### 列挙種別
- [ ] 一般列挙型
- [x] ラベル列挙型
- [ ] メッセージ列挙型

| 列挙種別 | 意味 |
|---|---|
| 一般列挙型 | 列挙名、値で構成される列挙型 |
| ラベル列挙型 | ラベルの列挙型 |
| メッセージ列挙型 | メッセージの列挙型 |

#### 列挙型パッケージ
io\github\soracity\bruce\brf9000\brf9010-enum\i18n

#### 列挙型定義
| No | 列挙名 | 値 | 型 | 説明 |
|---|---|---|---|---|
| 01 | LBL_POINT_SERVICE_ACE | lbl.brf1102.point.service.ace | 文字列 | サービスエース |
| 02 | LBL_RETURN_ERROR | lbl.brf1102.return.error | 文字列 | リターンエラー |
| 03 | LBL_DOUBLE_FAULT | lbl.brf1102.double.fault | 文字列 | ダブルフォルト |
| 04 | LBL_RETURN_ACE | lbl.brf1102.return.ace | 文字列 | リターンエース |
| 05 | LBL_UNFORCED_ERROR | lbl.brf1102.unforced.error | 文字列 | アンフォーストエラー |
| 06 | LBL_FORCED_ERROR | lbl.brf1102.forced.error | 文字列 | フォーストエラー |
| 07 | LBL_WINNER | lbl.brf1102.winner | 文字列 | ウィナー |
| 08 | LBL_SERVICE | lbl.brf1102.service | 文字列 | サーブ |
| 09 | LBL_RETURN | lbl.brf1102.return | 文字列 | リターン |
| 10 | LBL_GROUND_STROKE | lbl.brf1102.ground.stroke | 文字列 | ストローク |
| 11 | LBL_VOLLEY | lbl.brf1102.volley | 文字列 | ボレー |
| 12 | LBL_NET | lbl.brf1102.net | 文字列 | ネット |
| 13 | LBL_OUT | lbl.brf1102.out | 文字列 | アウト |
| 14 | LBL_PASSING | lbl.brf1102.passing | 文字列 | パッシング |
| 15 | LBL_LOB | lbl.brf1102.lob | 文字列 | ロブ |
| 16 | LBL_DROP | lbl.brf1102.drop | 文字列 | ドロップ |
| 17 | LBL_SMASH | lbl.brf1102.smash | 文字列 | スマッシュ |
| 18 | LBL_ETC | lbl.brf1102.etc | 文字列 | その他 |

#### 留意事項
- 承認済み格納表のラベルキー値を維持。列挙名・物理名は既存形式に合わせた確認用案。ACGによる生成は未実施。
- 文字列：string。列挙型定義テーブルの型は統一する。
