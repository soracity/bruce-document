# DB設計書
- 論理名：ポイント関連
- 物理名：t_m_point_relation

#### DB項目定義
| # | 項目名（論理名） | 項目名（物理名） | 型 | サイズ | 値 | NOTNULL | PK | IDX1 | IDX2 | IDX3 | IDX4 | IDX5 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | ポイント関連ID | point_relation_id | TEXT |  |  | ○ | 1 |  |  |  |  |  |
| 2 | 親ポイント関連ID | parent_point_relation_id | TEXT |  |  |  |  |  |  |  |  |  |
| 3 | ラベルキー | label_key | TEXT |  |  |  |  |  |  |  |  |  |
| 4 | デフォルト表示順 | default_display_order | INTEGER |  |  |  |  |  |  |  |  |  |
| 5 | ユーザー表示順 | user_display_order | INTEGER |  |  |  |  |  |  |  |  |  |
| 6 | システム無効フラグ | system_disabled_flg | TEXT |  |  |  |  |  |  |  |  |  |
| 7 | ユーザー無効フラグ | user_disabled_flg | TEXT |  |  |  |  |  |  |  |  |  |
| 8 | 作成日 | create_date_time | TEXT |  |  |  |  |  |  |  |  |  |
| 9 | 更新日 | update_date_time | TEXT |  |  |  |  |  |  |  |  |  |
| 10 | 削除日 | delete_date_time | TEXT |  |  |  |  |  |  |  |  |  |

#### テーブル関連
| 参照元 | 参照先 | 内容 |
| --- | --- | --- |
| parent_point_relation_id | t_m_point_relation.point_relation_id | 親子関係（第1階層はNULL、子がない場合は末端） |
| label_key | t_m_label_key.label_key | ラベル定義を直接参照 |
| label_key（表示時） | t_m_label_text.label_key | 言語コードに対応する表示文言を取得 |

- ポイント定義テーブル t_m_point は新設しない。
- 同じラベルキーを異なる親の配下で再利用できる。
- 表示順・システム／ユーザー無効化の既存項目を維持する。
- 初期データの階層構成は [BRU1102画面設計書](../09_画面設計書/04_画面設計書(BRU1102：ポイント入力).md) のポイント取得要因の関連を参照する。

#### 未確定事項
- 業務コードと関連レコードの対応方法・業務コードのDB保持要否。
- 物理外部キー、追加NOTNULL、インデックス等の制約。表のNOTNULL・PKは既存DDLの制約を引き継いだものとし、空欄は新たな制約の確定を意味しない。
- 初期データの関連ID・正式ラベルキー・表示順・無効フラグ値、および既存SQLiteデータへの反映手順。

- DDLはVer.1を維持する方針。現行実装は旧名称のままであり、DDL変更・DB移行は未実施。
