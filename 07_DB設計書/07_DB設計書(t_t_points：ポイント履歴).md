# DB設計書
- 論理名：ポイント履歴
- 物理名：t_t_points
- 設計状態：初稿（テナント・試合コードによる関連キー、ポイントコードの試合内連番管理、RESULT／SHOT／DETAILおよび3項目の真偽値フラグのCodeEnum管理は確定。残る物理制約・採番詳細は設計案。）
- 業務仕様、記録対象、保存・再構築方針は[ポイント設計](../11_基本設計/01_ポイント設計.md)を正本とする。

#### DB項目定義
| # | 項目名（論理名） | 項目名（物理名） | 型 | サイズ | 値 | NOTNULL | PK | IDX1 | IDX2 | IDX3 | IDX4 | IDX5 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | テナントID | tenant_id | TEXT |  |  | ○ | 1 | 1 |  |  |  |  |
| 2 | 試合CODE | match_code | TEXT | 6 |  | ○ | 2 | 2 |  |  |  |  |
| 3 | ポイントCODE | point_code | TEXT |  |  | ○ | 3 |  |  |  |  |  |
| 4 | ポイント連番 | point_order | TEXT | 12 |  |  |  | 3 |  |  |  |  |
| 5 | ポイント取得者 | point_winner | TEXT |  | [Brf9010CodeLogicalTeamNameEnum](../06_列挙型設計書/01_CODE/06_列挙型設計書(AppCodeLogicalTeamNameEnum：論理チーム名).md) |  |  |  |  |  |  |  |
| 6 | フォルトフラグ | first_serve_fault | TEXT |  | [CatwCommonCodeBooleanEnum](https://github.com/soracity/catw-document/blob/main/catw-common/03_列挙型設計書/01_code/06_列挙型設計書(真偽値).md) |  |  |  |  |  |  |  |
| 7 | RESULT | result_code | TEXT |  | [Brf9010CodePointResultEnum](../06_列挙型設計書/01_CODE/06_列挙型設計書(Brf9010CodePointResultEnum：ポイント取得要因).md) |  |  |  |  |  |  |  |
| 8 | RESULT対象選手 | result_player_id | TEXT |  | [Brf9010CodePlayerEnum](../06_列挙型設計書/01_CODE/06_列挙型設計書(AppCodePlayerEnum：プレイヤー).md) |  |  |  |  |  |  |  |
| 9 | SHOT | shot_code | TEXT |  | [Brf9010CodePointShotEnum](../06_列挙型設計書/01_CODE/06_列挙型設計書(Brf9010CodePointShotEnum：ショット).md) |  |  |  |  |  |  |  |
| 10 | DETAIL | detail_code | TEXT |  | [Brf9010CodePointDetailEnum](../06_列挙型設計書/01_CODE/06_列挙型設計書(Brf9010CodePointDetailEnum：ショット詳細).md) |  |  |  |  |  |  |  |
| 11 | X座標 | location_x | TEXT |  |  |  |  |  |  |  |  |  |
| 12 | Y座標 | location_y | TEXT |  |  |  |  |  |  |  |  |  |
| 13 | A側ネットアプローチフラグ | net_approach_a | TEXT |  | [CatwCommonCodeBooleanEnum](https://github.com/soracity/catw-document/blob/main/catw-common/03_列挙型設計書/01_code/06_列挙型設計書(真偽値).md) |  |  |  |  |  |  |  |
| 14 | B側ネットアプローチフラグ | net_approach_b | TEXT |  | [CatwCommonCodeBooleanEnum](https://github.com/soracity/catw-document/blob/main/catw-common/03_列挙型設計書/01_code/06_列挙型設計書(真偽値).md) |  |  |  |  |  |  |  |
| 15 | 動画再生位置 | video_position | TEXT |  |  |  |  |  |  |  |  |  |
| 16 | 作成日時 | create_date_time | TEXT |  |  |  |  |  |  |  |  |  |
| 17 | 更新日時 | update_date_time | TEXT |  |  |  |  |  |  |  |  |  |
| 18 | 削除日時 | delete_date_time | TEXT |  |  |  |  |  |  |  |  |  |

- 全項目をTEXTとし、NOT NULL制約は主キー構成項目のみに設定する（確定方針）。
- 空欄のNOTNULLはNULL許容を示す。ポイント確定に必要な業務上の情報は入力・保存時の検証で管理する。数値・真偽値等の業務上の型はDBの物理型とは区別する。
- PKはテナント・試合コードとポイントコードで構成する。IDX1は以下の設計案とし、正式な採用は開発担当者の承認後とする。

#### 主キー・インデックス・参照関係

| 種類 | 対象項目 | 内容 |
| --- | --- | --- |
| 主キー | tenant_id, match_code, point_code | テナント・試合コードと試合内で不変のポイントコードでポイントを識別する（確定）。 |
| IDX1（一意インデックス案） | tenant_id, match_code, point_order | 同一試合内の設定済み順序値の重複を防止し、順序取得で利用する。 |
| 試合属性への参照 | tenant_id, match_code → t_t_matchesの主キー | 試合属性との論理的な関連。テナント・採番方針は[テナント・採番設計](../11_基本設計/03_テナント・採番設計.md)に従う。物理外部キーの設定・削除時の動作は別途確定する。 |

#### ポイントコード・ポイント連番の保存形式

| 項目 | 保存形式 | 採番例 | 状態 |
| --- | --- | --- | --- |
| point_code | 試合内の正の整数連番を表す文字列 | `"1"`, `"2"`, `"3"` | 試合内連番は確定、詳細な桁数・ゼロ埋め形式は設計案 |
| point_order | 12桁の数字文字列（左側をゼロで補完） | `"000000001000"`, `"000000002000"`, `"000000003000"` | 確定 |

- ポイントコードは対象試合（tenant_id, match_code）単位でローカル採番する。既存レコードの取消・途中挿入・訂正・順序変更等で変更せず、採番済みの値を再利用しない。具体的なシーケンス管理・排他制御・永続化時の検証は詳細設計で確定する。
- ポイント連番は通常1000ずつ間隔を空けて採番する案とする。途中挿入は、数値として前後の間の未使用値を選ぶ。確定済みの12桁固定長にすることで文字列順と数値順を一致させ、同一試合の記録順に `point_order` で並べて取得する。
- DB項目定義のサイズ12はポイント連番の確定済みの文字列表現を示す。物理型はTEXTとし、形式の検証方法は詳細設計で確定する。
- ポイント連番はDBではNULL許容とし、確定済みポイントに必要な順序値の検証は業務処理で行う。採番間隔が不足した場合・取消済みポイントの取扱い・上限超過時の処理は別途確定する。

| 操作例 | point_code | point_order |
| --- | --- | --- |
| 1件目 | 1 | 000000001000 |
| 2件目 | 2 | 000000002000 |
| 途中挿入 | 4 | 000000002500 |
| 3件目 | 3 | 000000003000 |

#### 値・コードの管理（確定事項と設計案）

| 項目 | 値の意味・保存方針 |
| --- | --- |
| point_winner | 論理チーム名のコード値。既存のBrf9010CodeLogicalTeamNameEnumを再利用する案とする。 |
| result_player_id | RESULT対象の個人選手のコード値。既存のBrf9010CodePlayerEnumを再利用する案とする。ポイント取得側の判定方法はポイント設計に従う。 |
| first_serve_fault | ファーストサービスのフォルト有無。下記の真偽値フラグ共通の保存形式に従う。 |
| result_code・shot_code・detail_code | 各CodeEnumの業務コードを保持する（確定）。ポイント関連マスタ（t_m_point_relation）のpoint_codeから取得する。ポイント履歴（t_t_points）のpoint_codeは別の項目であり、試合内のポイント識別用連番を意味する。関連レコードID・ラベルキーは保存値に使用しない。マスタの対応は[ポイント関連DB設計書](07_DB設計書(t_m_point_relation：ポイント関連).md)を参照する。 |
| location_x・location_y | コート基準の正規化座標を数値文字列で保持する案。座標の表現・精度は詳細設計で確定する。 |
| net_approach_a・net_approach_b | 各側のネットアプローチ有無。下記の真偽値フラグ共通の保存形式に従う。 |
| video_position | 1試合1動画の動画位置をミリ秒単位の数値文字列で保持する。未紐付けはNULL、開始位置は`"0"`（確定）。 |

#### 真偽値フラグ共通の保存形式（確定）

- `first_serve_fault`、`net_approach_a`、`net_approach_b` は、`@catw/common` の既存の `CatwCommonCodeBooleanEnum` を再利用する。新規Enumは作成しない。
- DBにはEnumインスタンスではなく列挙値（value）をTEXTとして保存する。未記録のNULLはEnumの列挙値ではない。

| Enum | DB保存値 | 意味 |
| --- | --- | --- |
| FALSE | `"0"` | なし（当該事象が発生していない） |
| TRUE | `"1"` | あり（当該事象が発生した） |
| ― | NULL | 未記録 |

#### 未確定事項

- 残るテーブル名・物理項目名の確定、インデックス・物理参照制約、ポイントコードの詳細な保存形式・採番の排他制御・永続化検証、ポイント連番の初期間隔。
- RESULT／SHOT／DETAILコードの組み合わせの検証条件、座標の保存精度、業務上の入力・保存時の検証条件。
- 取消・訂正時の論理削除／物理削除、日時の設定規則、順序値の間隔枯渇への対応、将来の共有・複数端末環境での同一試合の同時編集・同期競合管理。
- DDL、DB移行、ACGによる生成、DAO等の実装は未実施。承認後に後続工程で対応する。
