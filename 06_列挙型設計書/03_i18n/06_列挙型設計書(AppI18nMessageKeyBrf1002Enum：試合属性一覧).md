## 列挙型設計書

#### 列挙型名称
- 論理名：試合属性一覧メッセージキー
- 物理名：Brf9010I18nMessageKeyBrf1002Enum
- ファイル名：brf9010-i18n-message-key-brf1002.enum.ts


#### 列挙種別
- [ ] 一般列挙型
- [ ] ラベル列挙型
- [x] メッセージ列挙型

| 列挙種別 | 意味 |
|---|---|
| 一般列挙型 | 列挙名、値で構成される列挙型 |
| ラベル列挙型 | ラベルの列挙型 |
| メッセージ列挙型 | メッセージの列挙型 |

#### 列挙型パッケージ
io\github\soracity\bruce\brf9000\brf9010-enum\i18n


#### 列挙型定義
| No | 列挙名 | 値 | 型 | 説明  |
|---|---|---|---|---|
| 01 | MSG_SELECT_MODE | msg.brf1102.select.mode | 文字列 | ポイント入力モードを選択してください |
| 02 | MSG_SELECT_MODE_LIVE | msg.brf1102.select.mode.live | 文字列 | ライブモード |
| 03 | MSG_SELECT_MODE_ON_DEMAND | msg.brf1102.select.mode.on.demand | 文字列 | オンデマンドモード |

#### 留意事項
- 型
  - 文字列：string
  - 数値：number
- 列挙型定義テーブルの型はすべて同じ必要があります
