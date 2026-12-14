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

#### 初期データ案（開発担当者確認前）

| point_relation_id | parent_point_relation_id | ラベル識別名（正式キー未確定） | 表示名（参考） | default_display_order | user_display_order |
| --- | --- | --- | --- | --- | --- |
| R0101 | NULL | SERVICE_ACE | サービスエース | 1 | 1 |
| R0102 | NULL | RETURN_ERROR | リターンエラー | 2 | 2 |
| R0103 | NULL | DOUBLE_FAULT | ダブルフォルト | 3 | 3 |
| R0104 | NULL | RETURN_ACE | リターンエース | 4 | 4 |
| R0105 | NULL | UNFORCED_ERROR | アンフォーストエラー | 5 | 5 |
| R0106 | NULL | FORCED_ERROR | フォーストエラー | 6 | 6 |
| R0107 | NULL | WINNER | ウィナー | 7 | 7 |
| R0101-0201 | R0101 | SERVICE | サーブ | 1 | 1 |
| R0102-0201 | R0102 | SERVICE | サーブ | 1 | 1 |
| R0103-0202 | R0103 | RETURN | リターン | 1 | 1 |
| R0104-0202 | R0104 | RETURN | リターン | 1 | 1 |
| R0105-0203 | R0105 | GROUND_STROKE | ストローク | 1 | 1 |
| R0105-0204 | R0105 | VOLLEY | ボレー | 2 | 2 |
| R0106-0203 | R0106 | GROUND_STROKE | ストローク | 1 | 1 |
| R0106-0204 | R0106 | VOLLEY | ボレー | 2 | 2 |
| R0107-0203 | R0107 | GROUND_STROKE | ストローク | 1 | 1 |
| R0107-0204 | R0107 | VOLLEY | ボレー | 2 | 2 |
| R0105-0203-0301 | R0105-0203 | NET | ネット | 1 | 1 |
| R0105-0203-0302 | R0105-0203 | OUT | アウト | 2 | 2 |
| R0105-0204-0301 | R0105-0204 | NET | ネット | 1 | 1 |
| R0105-0204-0302 | R0105-0204 | OUT | アウト | 2 | 2 |
| R0106-0203-0301 | R0106-0203 | NET | ネット | 1 | 1 |
| R0106-0203-0302 | R0106-0203 | OUT | アウト | 2 | 2 |
| R0106-0204-0301 | R0106-0204 | NET | ネット | 1 | 1 |
| R0106-0204-0302 | R0106-0204 | OUT | アウト | 2 | 2 |
| R0107-0203-0303 | R0107-0203 | PASSING | パッシング | 1 | 1 |
| R0107-0203-0304 | R0107-0203 | LOB | ロブ | 2 | 2 |
| R0107-0203-0305 | R0107-0203 | DROP | ドロップ | 3 | 3 |
| R0107-0203-0306 | R0107-0203 | SMASH | スマッシュ | 4 | 4 |
| R0107-0203-0307 | R0107-0203 | ETC | その他 | 5 | 5 |

| 共通項目 | 初期値案 |
| --- | --- |
| disabled_flg | NULL（有効） |
| create_date_time | CURRENT_TIMESTAMP |
| update_date_time | CURRENT_TIMESTAMP |
| delete_date_time | NULL |

- 関連IDは親からの業務コードの経路を連結した候補。業務コード自体の保存・集計方式の確定を意味しない。初期登録後は表示順変更によって関連IDを変更しない方針。
- 表のラベル識別名はBRU1102の関連表に対応する仮の識別名であり、label_keyの実際のDB値ではない。旧DDLのmenu.*キーはBruceの現行ラベルキー・ラベルテキスト初期データに確認できないため、正式なラベルEnum・多言語初期データとの照合後に置換する。
- 7 RESULT、10 SHOT、13 DETAILの計30レコード、末端18経路。親子関係・重複・経路を画面設計書と照合済み。初期値は現行DDLの登録方式を踏襲した候補であり、DB投入は未実施。

#### 未確定事項
- 業務コードと関連レコードの対応方法・業務コードのDB保持要否。
- 物理外部キー、追加NOTNULL、インデックス等の制約。表のNOTNULL・PKは既存DDLの制約を引き継いだものとし、空欄は新たな制約の確定を意味しない。
- 上記初期データ案の関連ID・表示順・無効フラグ値の承認、正式ラベルキー、および既存SQLiteデータへの反映手順。

- DDLはVer.1を維持する方針。現行実装は旧名称のままであり、DDL変更・DB移行は未実施。
