# DB設計書
- 論理名：ポイント関連
- 物理名：t_m_point_relation

#### DB項目定義
| # | 項目名（論理名） | 項目名（物理名） | 型 | サイズ | 値 | NOTNULL | PK | IDX1 | IDX2 | IDX3 | IDX4 | IDX5 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | ポイント関連ID | point_relation_id | TEXT |  |  | ○ | 1 |  |  |  |  |  |
| 2 | 親ポイント関連ID | parent_point_relation_id | TEXT |  |  |  |  |  |  |  |  |  |
| 3 | ポイントコード | point_code | TEXT |  |  |  |  |  |  |  |  |  |
| 4 | ラベルキー | label_key | TEXT |  |  |  |  |  |  |  |  |  |
| 5 | デフォルト表示順 | default_display_order | INTEGER |  |  |  |  |  |  |  |  |  |
| 6 | ユーザー表示順 | user_display_order | INTEGER |  |  |  |  |  |  |  |  |  |
| 7 | 無効フラグ | disabled_flg | TEXT |  |  |  |  |  |  |  |  |  |
| 8 | 作成日 | create_date_time | TEXT |  |  |  |  |  |  |  |  |  |
| 9 | 更新日 | update_date_time | TEXT |  |  |  |  |  |  |  |  |  |
| 10 | 削除日 | delete_date_time | TEXT |  |  |  |  |  |  |  |  |  |

#### テーブル関連
| 参照元 | 参照先 | 内容 |
| --- | --- | --- |
| parent_point_relation_id | t_m_point_relation.point_relation_id | 親子関係（第1階層はNULL、子がない場合は末端） |
| point_code | RESULT・SHOT・DETAILのCodeEnumの値 | 業務コードを保持する。親子関係によって階層を判定し、各階層のCodeEnumと対応させる。 |
| label_key | t_m_label_key.label_key | ラベル定義を直接参照 |
| label_key（表示時） | t_m_label_text.label_key | 言語コードに対応する表示文言を取得 |

- ポイント定義テーブル t_m_point は新設しない。
- 同じ業務コード・ラベルキーを異なる親の配下で再利用できる。point_relation_idは画面の親子関係を識別するための固定ID、point_codeは履歴保存・業務判定・スタッツ集計に使用するコードとする。point_codeには一意制約を設けない。
- コードの定義は[Brf9010CodePointResultEnum](../06_列挙型設計書/01_CODE/06_列挙型設計書(Brf9010CodePointResultEnum：ポイント取得要因).md)、[Brf9010CodePointShotEnum](../06_列挙型設計書/01_CODE/06_列挙型設計書(Brf9010CodePointShotEnum：ショット).md)、[Brf9010CodePointDetailEnum](../06_列挙型設計書/01_CODE/06_列挙型設計書(Brf9010CodePointDetailEnum：ショット詳細).md)を正本とする。既存のlabel_keyと多言語データは維持する。
- 表示順は既存項目を維持する。無効フラグはdisabled_flgの1項目に統合し、利用者による選択肢の無効化に使用する。廃止時の論理削除はdelete_date_timeで管理する。
- 初期データの階層構成は [BRU1102画面設計書](../09_画面設計書/04_画面設計書(BRU1102：ポイント入力).md) のポイント取得要因の関連を参照する。

#### 初期データ（30レコード・業務コードを追加）

| point_relation_id | parent_point_relation_id | point_code | label_key | default_display_order | user_display_order | disabled_flg | create_date_time | update_date_time | delete_date_time |
|---|---|---|---|---|---|---|---|---|---|
| 0101 | NULL | 0101 | lbl.brf1102.point.service.ace | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0102 | NULL | 0102 | lbl.brf1102.return.error | 2 | 2 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0103 | NULL | 0103 | lbl.brf1102.double.fault | 3 | 3 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0104 | NULL | 0104 | lbl.brf1102.return.ace | 4 | 4 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0105 | NULL | 0105 | lbl.brf1102.unforced.error | 5 | 5 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0106 | NULL | 0106 | lbl.brf1102.forced.error | 6 | 6 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0107 | NULL | 0107 | lbl.brf1102.winner | 7 | 7 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0201 | 0101 | 0201 | lbl.brf1102.service | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0202 | 0102 | 0201 | lbl.brf1102.service | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0203 | 0103 | 0202 | lbl.brf1102.return | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0204 | 0104 | 0202 | lbl.brf1102.return | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0205 | 0105 | 0203 | lbl.brf1102.ground.stroke | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0206 | 0105 | 0204 | lbl.brf1102.volley | 2 | 2 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0207 | 0106 | 0203 | lbl.brf1102.ground.stroke | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0208 | 0106 | 0204 | lbl.brf1102.volley | 2 | 2 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0209 | 0107 | 0203 | lbl.brf1102.ground.stroke | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0210 | 0107 | 0204 | lbl.brf1102.volley | 2 | 2 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0301 | 0205 | 0301 | lbl.brf1102.net | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0302 | 0205 | 0302 | lbl.brf1102.out | 2 | 2 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0303 | 0206 | 0301 | lbl.brf1102.net | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0304 | 0206 | 0302 | lbl.brf1102.out | 2 | 2 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0305 | 0207 | 0301 | lbl.brf1102.net | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0306 | 0207 | 0302 | lbl.brf1102.out | 2 | 2 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0307 | 0208 | 0301 | lbl.brf1102.net | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0308 | 0208 | 0302 | lbl.brf1102.out | 2 | 2 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0309 | 0209 | 0303 | lbl.brf1102.passing | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0310 | 0209 | 0304 | lbl.brf1102.lob | 2 | 2 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0311 | 0209 | 0305 | lbl.brf1102.drop | 3 | 3 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0312 | 0209 | 0306 | lbl.brf1102.smash | 4 | 4 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0313 | 0209 | 0307 | lbl.brf1102.etc | 5 | 5 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |

- 関連IDは階層ごとに一意の4桁文字列とし、表示順変更で変更しない。表示順は親単位。
- 7 RESULT、10 SHOT、13 DETAILの30レコード、末端18経路を維持する。業務コードは7 RESULT、4 SHOT、7 DETAILの18種類であり、同じ意味の関連レコードには同じコードを設定する。既存ラベルキー・翻訳データは変更しない。point_codeのDDL追加・初期データへの反映は未実施。

#### 未確定事項
- point_codeに設定する業務コードと関連階層・ラベルキーの整合性チェック、既存データ移行方法。
- 物理外部キー、追加NOTNULL、インデックス等の制約。表のNOTNULL・PKは既存DDLの制約を引き継いだものとし、空欄は新たな制約の確定を意味しない。
- 既存SQLiteデータへの反映手順、ラベルEnum・多言語初期データの確認。

- DDLはVer.1を維持する方針。現行DDLはt_m_point_relationを使用しているが、point_code追加・マイグレーションは未実施。
