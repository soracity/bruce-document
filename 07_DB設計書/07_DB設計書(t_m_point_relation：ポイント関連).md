# DB設計書
- 論理名：ポイント関連
- 物理名：t_m_point_relation

#### DB項目定義
| # | 項目名（論理名） | 項目名（物理名） | 型 | サイズ | 値 | NOTNULL | PK | IDX1 | IDX2 | IDX3 | IDX4 | IDX5 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | ポイント関連ID | point_relation_id | TEXT |  |  | ○ | 1 |  |  |  |  |  |
| 2 | 親ポイント関連ID | parent_point_relation_id | TEXT |  |  |  |  |  |  |  |  |  |
| 3 | 要素コード | element_code | TEXT |  |  |  |  |  |  |  |  |  |
| 4 | デフォルト表示順 | default_display_order | INTEGER |  |  |  |  |  |  |  |  |  |
| 5 | ユーザー表示順 | user_display_order | INTEGER |  |  |  |  |  |  |  |  |  |
| 6 | 無効フラグ | disabled_flg | TEXT |  |  |  |  |  |  |  |  |  |
| 7 | 作成日 | create_date_time | TEXT |  |  |  |  |  |  |  |  |  |
| 8 | 更新日 | update_date_time | TEXT |  |  |  |  |  |  |  |  |  |
| 9 | 削除日 | delete_date_time | TEXT |  |  |  |  |  |  |  |  |  |

#### テーブル関連
| 参照元 | 参照先 | 内容 |
| --- | --- | --- |
| parent_point_relation_id | t_m_point_relation.point_relation_id | 親子関係（第1階層はNULL、子がない場合は末端） |
| element_code | RESULT・SHOT・DETAILのCodeEnumの値 | 業務コードを保持する。親子関係によって階層を判定し、各階層のCodeEnumと対応させる。 |
| CodeEnumのlabelKey（表示時） | t_m_label_key.label_key／t_m_label_text.label_key | element_codeに対応するCodeEnumからラベルキーを取得し、言語コードに対応する表示文言を取得する。関連マスタにラベルキーを保持しない。 |

- ポイント定義テーブル t_m_point は新設しない。
- 同じ業務コードを異なる親の配下で再利用できる。point_relation_idは画面の親子関係を識別するための固定ID、element_codeは履歴保存・業務判定・スタッツ集計に使用するコードとする。element_codeには一意制約を設けない。element_codeはRESULT／SHOT／DETAILの要素を識別する業務コードであり、試合内ポイントを識別するt_t_points.point_codeとは別の項目とする。
- コードの定義は[Brf9010CodePointResultEnum](../06_列挙型設計書/01_CODE/06_列挙型設計書(Brf9010CodePointResultEnum：ポイント取得要因).md)、[Brf9010CodePointShotEnum](../06_列挙型設計書/01_CODE/06_列挙型設計書(Brf9010CodePointShotEnum：ショット).md)、[Brf9010CodePointDetailEnum](../06_列挙型設計書/01_CODE/06_列挙型設計書(Brf9010CodePointDetailEnum：ショット詳細).md)を正本とする。関連マスタにはelement_codeを保持し、ラベルキーを重複保存しない（確定）。ラベルキーの定義はCodeEnumで管理し、既存のラベルキーマスタ・多言語テキストデータは維持する。
- 表示順は既存項目を維持する。無効フラグはdisabled_flgの1項目に統合し、利用者による選択肢の無効化に使用する。廃止時の論理削除はdelete_date_timeで管理する。
- 初期データの階層構成は [BRU1102画面設計書](../09_画面設計書/04_画面設計書(BRU1102：ポイント管理).md) のポイント取得要因の関連を参照する。

#### 初期データ（30レコード）

| point_relation_id | parent_point_relation_id | element_code | default_display_order | user_display_order | disabled_flg | create_date_time | update_date_time | delete_date_time |
|---|---|---|---|---|---|---|---|---|
| 0101 | NULL | 0101 | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0102 | NULL | 0102 | 2 | 2 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0103 | NULL | 0103 | 3 | 3 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0104 | NULL | 0104 | 4 | 4 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0105 | NULL | 0105 | 5 | 5 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0106 | NULL | 0106 | 6 | 6 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0107 | NULL | 0107 | 7 | 7 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0201 | 0101 | 0201 | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0202 | 0102 | 0201 | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0203 | 0103 | 0202 | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0204 | 0104 | 0202 | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0205 | 0105 | 0203 | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0206 | 0105 | 0204 | 2 | 2 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0207 | 0106 | 0203 | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0208 | 0106 | 0204 | 2 | 2 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0209 | 0107 | 0203 | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0210 | 0107 | 0204 | 2 | 2 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0301 | 0205 | 0301 | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0302 | 0205 | 0302 | 2 | 2 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0303 | 0206 | 0301 | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0304 | 0206 | 0302 | 2 | 2 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0305 | 0207 | 0301 | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0306 | 0207 | 0302 | 2 | 2 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0307 | 0208 | 0301 | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0308 | 0208 | 0302 | 2 | 2 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0309 | 0209 | 0303 | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0310 | 0209 | 0304 | 2 | 2 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0311 | 0209 | 0305 | 3 | 3 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0312 | 0209 | 0306 | 4 | 4 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0313 | 0209 | 0307 | 5 | 5 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |

- 関連IDは階層ごとに一意の4桁文字列とし、表示順変更で変更しない。表示順は親単位。
- 7 RESULT、10 SHOT、13 DETAILの30レコード、末端18経路を維持する。業務コードは7 RESULT、4 SHOT、7 DETAILの18種類であり、同じ意味の関連レコードには同じコードを設定する。既存のラベルキーマスタ・翻訳データは変更しない。Ver.1の新規作成DDLではelement_codeを使用する。既存SQLiteデータへの移行は未実施。

#### 未確定事項
- element_codeのCodeEnum・関連階層との整合性チェック、既存レコードの業務コードへの移行方法。移行時は既存の表示順・無効状態等を保持する。
- 物理外部キー、追加NOTNULL、インデックス等の制約。表のNOTNULL・PKは既存DDLの制約を引き継いだものとし、空欄は新たな制約の確定を意味しない。
- 既存SQLiteデータへの反映手順。

- DDLはVer.1を維持する。新規DB作成用のt_m_point_relationはelement_codeを保持し、label_keyは廃止済み。既存のVer.1 DBはこのDDL変更だけでは更新されないため、既存レコードの表示順・無効状態等を保持する移行方法を別途確定する。
- 3種類のCodeEnumはACG生成済みであり、既存ラベルキー18件および13言語の翻訳データを維持する。
