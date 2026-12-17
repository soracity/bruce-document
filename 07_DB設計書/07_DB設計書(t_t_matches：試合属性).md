# DB設計書
- 論理名：試合属性
- 物理名：t_t_matches
- 設計状態：テナント・試合コードによる識別方式は確定。DDL・生成資源・利用側実装への反映は未実施。

#### DB項目定義
| # | 項目名（論理名） | 項目名（物理名） | 型 | サイズ | 値 | NOTNULL | PK | IDX1 | IDX2 | IDX3 | IDX4 | IDX5  |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | テナントID | tenant_id | TEXT |  |  | ○ | 1 |  |  |  |  |  |
| 2 | 試合CODE | match_code | TEXT | 6 |  | ○ | 2 |  |  |  |  |  |
| 3 | 試合日時 | match_date_time | TEXT |  |  |  |  | 1 |  |  |  |   |
| 4 | 試合名 | match_name | TEXT |  |  |  |  |  |  |  |  |   |
| 5 | 試合タイプ | match_type | TEXT |  |  [AppGameTypeCodeEnum](../06_列挙型設計書/01_CODE/06_列挙型設計書(AppGameTypeCodeEnum：ゲーム形式).md)  |  |  |  |  |  |  |   |
| 6 | 選手名（シングル）１ | singles_player1 | TEXT |  |  |  |  |  |  |  |  |   |
| 7 | 選手名（シングル）２ | singles_player2 | TEXT |  |  |  |  |  |  |  |  |   |
| 8 | 選手名（ダブルス）１ | doubles_player_a1 | TEXT |  |  |  |  |  |  |  |  |   |
| 9 | 選手名（ダブルス）２ | doubles_player_a2 | TEXT |  |  |  |  |  |  |  |  |   |
| 10 | 選手名（ダブルス）３ | doubles_player_b1 | TEXT |  |  |  |  |  |  |  |  |   |
| 11 | 選手名（ダブルス）４ | doubles_player_b2 | TEXT |  |  |  |  |  |  |  |  |   |
| 12 | ゲーム設定 | match_setting | TEXT |  |  [AppMatchSettingCodeNnum](../06_列挙型設計書/01_CODE/06_列挙型設計書(AppMatchSettingCodeNnum：試合設定).md)  |  |  |  |  |  |  |   |
| 13 | セット設定 | set_type | TEXT |  |  [AppNumberOfSetsCodeEnum](../06_列挙型設計書/01_CODE/06_列挙型設計書(AppNumberOfSetsCodeEnum：セット数).md)  |  |  |  |  |  |  |   |
| 14 | ゲーム確定 | game_final_type | TEXT |  |  [AppGameFinalCodeEnum](../06_列挙型設計書/01_CODE/06_列挙型設計書(AppGameFinalCodeEnum：ゲーム確定).md)  |  |  |  |  |  |  |   |
| 15 | 状態 | match_status | TEXT |  |  [AppMatchStatusCodeEnum](../06_列挙型設計書/01_CODE/06_列挙型設計書(AppMatchStatusCodeEnum：試合状態).md)  |  |  |  |  |  |  |   |
| 16 | タイブレークモード | tie_break_mode | TEXT |  |  [AppTieBreakCodeEnum](../06_列挙型設計書/01_CODE/06_列挙型設計書(AppTieBreakCodeEnum：タイブレーク).md)  |  |  |  |  |  |  |   |
| 17 | サーバー（第１ゲーム） | first_server_player_id | TEXT |  |  [AppPlayerCodeEnum](../06_列挙型設計書/01_CODE/06_列挙型設計書(AppPlayerCodeEnum：プレイヤー).md)  |  |  |  |  |  |  |   |
| 18 | サーバー（第２ゲーム） | second_server_player_id | TEXT |  |  [AppPlayerCodeEnum](../06_列挙型設計書/01_CODE/06_列挙型設計書(AppPlayerCodeEnum：プレイヤー).md)  |  |  |  |  |  |  |   |
| 19 | レシーバー（第１ゲーム） | first_receiver_player_id | TEXT |  |  [AppPlayerCodeEnum](../06_列挙型設計書/01_CODE/06_列挙型設計書(AppPlayerCodeEnum：プレイヤー).md)  |  |  |  |  |  |  |   |
| 20 | レシーバー（第２ゲーム） | second_receiver_player_id | TEXT |  |  [AppPlayerCodeEnum](../06_列挙型設計書/01_CODE/06_列挙型設計書(AppPlayerCodeEnum：プレイヤー).md)  |  |  |  |  |  |  |   |
| 21 | 動画種別 | video_type | TEXT |  | [Brf9010CodeVideoTypeEnum](../06_列挙型設計書/01_CODE/06_列挙型設計書(Brf9010CodeVideoTypeEnum：動画種別).md) |  |  |  |  |  |  |  |
| 22 | 動画パス | video_path | TEXT |  |  |  |  |  |  |  |  |  |
| 23 | 作成日 | create_date_time | TEXT |  |  |  |  |  |  |  |  |   |
| 24 | 更新日 | update_date_time | TEXT |  |  |  |  |  |  |  |  |   |
| 25 | 削除日 | delete_date_time | TEXT |  |  |  |  |  |  |  |  |   |

#### 識別・採番（確定）

| 項目 | 方針 |
| --- | --- |
| tenant_id | テナントを識別するUUID文字列。ローカル専用でも保持する。 |
| match_code | 同一テナント内の連番。既存の6桁ゼロ埋め文字列形式を維持する。 |
| 主キー | tenant_id, match_code |
| IDX1 | 既存の試合日時インデックスを維持する。 |

- 試合コードの採番先・通信要否・移行方針は[テナント・採番設計](../11_基本設計/03_テナント・採番設計.md)を参照する。
- match_idは廃止し、試合コードの一意性はテナント内で管理する。主キー構成項目は通常更新で変更しない。物理外部キー、インデックス最適化、既存DB移行は別途確定する。

#### 動画情報

- １試合につき動画は１本までとする（確定方針）。動画未登録時は、`video_type`・`video_path`をともにNULLとする。登録時の組み合わせの入力制約は詳細設計で確定する。
- `video_type`は動画種別のコード値を保持する。`video_path`はYouTube動画のURLまたは端末内動画の参照情報を保持する。端末内動画の具体的な参照方式は未確定とする。
- 動画情報は[ポイント設計](../11_基本設計/01_ポイント設計.md)の記録・動画連携方針に従う。既存DBへの列追加方法は別途検討する。
