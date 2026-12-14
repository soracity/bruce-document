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
| 6 | 無効フラグ | disabled_flg | TEXT |  |  |  |  |  |  |  |  |  |
| 7 | 作成日 | create_date_time | TEXT |  |  |  |  |  |  |  |  |  |
| 8 | 更新日 | update_date_time | TEXT |  |  |  |  |  |  |  |  |  |
| 9 | 削除日 | delete_date_time | TEXT |  |  |  |  |  |  |  |  |  |

#### テーブル関連
| 参照元 | 参照先 | 内容 |
| --- | --- | --- |
| parent_point_relation_id | t_m_point_relation.point_relation_id | 親子関係（第1階層はNULL、子がない場合は末端） |
| label_key | t_m_label_key.label_key | ラベル定義を直接参照 |
| label_key（表示時） | t_m_label_text.label_key | 言語コードに対応する表示文言を取得 |

- ポイント定義テーブル t_m_point は新設しない。
- 同じラベルキーを異なる親の配下で再利用できる。
- 表示順は既存項目を維持する。無効フラグはdisabled_flgの1項目に統合し、利用者による選択肢の無効化に使用する。廃止時の論理削除はdelete_date_timeで管理する。
- 初期データの階層構成は [BRU1102画面設計書](../09_画面設計書/04_画面設計書(BRU1102：ポイント入力).md) のポイント取得要因の関連を参照する。

#### 初期データ（承認済み30レコード）

| point_relation_id | parent_point_relation_id | label_key | default_display_order | user_display_order | disabled_flg | create_date_time | update_date_time | delete_date_time |
|---|---|---|---|---|---|---|---|---|
| 0101 | NULL | lbl.brf1102.point.service.ace | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0102 | NULL | lbl.brf1102.return.error | 2 | 2 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0103 | NULL | lbl.brf1102.double.fault | 3 | 3 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0104 | NULL | lbl.brf1102.return.ace | 4 | 4 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0105 | NULL | lbl.brf1102.unforced.error | 5 | 5 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0106 | NULL | lbl.brf1102.forced.error | 6 | 6 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0107 | NULL | lbl.brf1102.winner | 7 | 7 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0201 | 0101 | lbl.brf1102.service | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0202 | 0102 | lbl.brf1102.service | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0203 | 0103 | lbl.brf1102.return | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0204 | 0104 | lbl.brf1102.return | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0205 | 0105 | lbl.brf1102.ground.stroke | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0206 | 0105 | lbl.brf1102.volley | 2 | 2 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0207 | 0106 | lbl.brf1102.ground.stroke | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0208 | 0106 | lbl.brf1102.volley | 2 | 2 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0209 | 0107 | lbl.brf1102.ground.stroke | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0210 | 0107 | lbl.brf1102.volley | 2 | 2 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0301 | 0205 | lbl.brf1102.net | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0302 | 0205 | lbl.brf1102.out | 2 | 2 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0303 | 0206 | lbl.brf1102.net | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0304 | 0206 | lbl.brf1102.out | 2 | 2 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0305 | 0207 | lbl.brf1102.net | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0306 | 0207 | lbl.brf1102.out | 2 | 2 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0307 | 0208 | lbl.brf1102.net | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0308 | 0208 | lbl.brf1102.out | 2 | 2 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0309 | 0209 | lbl.brf1102.passing | 1 | 1 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0310 | 0209 | lbl.brf1102.lob | 2 | 2 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0311 | 0209 | lbl.brf1102.drop | 3 | 3 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0312 | 0209 | lbl.brf1102.smash | 4 | 4 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |
| 0313 | 0209 | lbl.brf1102.etc | 5 | 5 | NULL | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | NULL |

- 関連IDは階層ごとに一意の4桁文字列とし、表示順変更で変更しない。表示順は親単位。
- 7 RESULT、10 SHOT、13 DETAILの30レコード、末端18経路。ラベルキーは承認済み格納表の値を維持する。Enumの名称と翻訳案は別途確認する。DB投入は未実施。

#### 未確定事項
- 業務コードと関連レコードの対応方法・業務コードのDB保持要否。
- 物理外部キー、追加NOTNULL、インデックス等の制約。表のNOTNULL・PKは既存DDLの制約を引き継いだものとし、空欄は新たな制約の確定を意味しない。
- 既存SQLiteデータへの反映手順、ラベルEnum・多言語初期データの確認。

- DDLはVer.1を維持する方針。現行実装は旧名称のままであり、DDL変更・DB移行は未実施。
