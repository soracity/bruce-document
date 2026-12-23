# DB設計書
- 論理名：試合属性
- 物理名：t_t_matches
- 設計状態：試合コード単独による識別方式は確定し、Ver1 DDL・生成資源・利用側実装に反映済み（テナント導入は後続課題）。

#### DB項目定義
| # | 項目名（論理名） | 項目名（物理名） | 型 | サイズ | 値 | NOTNULL | PK | IDX1 | IDX2 | IDX3 | IDX4 | IDX5  |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 試合CODE | match_code | TEXT | 6 |  | ○ | 1 |  |  |  |  |  |
| 2 | 試合日時 | match_date_time | TEXT |  |  |  |  | 1 |  |  |  |  |
| 3 | 試合名 | match_name | TEXT | 20 |  |  |  |  |  |  |  |  |
| 4 | 試合タイプ | match_type | TEXT |  | `Brf9010CodeMatchTypeEnum` |  |  |  |  |  |  |  |
| 5 | 場所 | match_place | TEXT | 30 |  |  |  |  |  |  |  |  |
| 6 | サーフェス | surface | TEXT | 20 |  |  |  |  |  |  |  |  |
| 7 | 選手名（シングル）１ | singles_player1 | TEXT | 20 |  |  |  |  |  |  |  |  |
| 8 | 選手名（シングル）２ | singles_player2 | TEXT | 20 |  |  |  |  |  |  |  |  |
| 9 | 選手名（ダブルス）１ | doubles_player_a1 | TEXT | 20 |  |  |  |  |  |  |  |  |
| 10 | 選手名（ダブルス）２ | doubles_player_a2 | TEXT | 20 |  |  |  |  |  |  |  |  |
| 11 | 選手名（ダブルス）３ | doubles_player_b1 | TEXT | 20 |  |  |  |  |  |  |  |  |
| 12 | 選手名（ダブルス）４ | doubles_player_b2 | TEXT | 20 |  |  |  |  |  |  |  |  |
| 13 | サーブ順（シングルス1） | serve_no_singles_player1 | TEXT |  |  |  |  |  |  |  |  |  |
| 14 | サーブ順（シングルス2） | serve_no_singles_player2 | TEXT |  |  |  |  |  |  |  |  |  |
| 15 | サーブ順（ダブルスA1） | serve_no_doubles_player_a1 | TEXT |  |  |  |  |  |  |  |  |  |
| 16 | サーブ順（ダブルスA2） | serve_no_doubles_player_a2 | TEXT |  |  |  |  |  |  |  |  |  |
| 17 | サーブ順（ダブルスB1） | serve_no_doubles_player_b1 | TEXT |  |  |  |  |  |  |  |  |  |
| 18 | サーブ順（ダブルスB2） | serve_no_doubles_player_b2 | TEXT |  |  |  |  |  |  |  |  |  |
| 19 | リターン順（ダブルスA1） | return_no_doubles_player_a1 | TEXT |  | `Brf9010CodeCourtSideEnum` |  |  |  |  |  |  |  |
| 20 | リターン順（ダブルスA2） | return_no_doubles_player_a2 | TEXT |  | `Brf9010CodeCourtSideEnum` |  |  |  |  |  |  |  |
| 21 | リターン順（ダブルスB1） | return_no_doubles_player_b1 | TEXT |  | `Brf9010CodeCourtSideEnum` |  |  |  |  |  |  |  |
| 22 | リターン順（ダブルスB2） | return_no_doubles_player_b2 | TEXT |  | `Brf9010CodeCourtSideEnum` |  |  |  |  |  |  |  |
| 23 | ゲーム設定 | match_setting | TEXT |  | `CatwCommonCodeBooleanEnum` |  |  |  |  |  |  |  |
| 24 | セット設定 | set_type | TEXT |  | `Brf9010CodeNumberOfSetsEnum` |  |  |  |  |  |  |  |
| 25 | ゲーム確定 | game_final_type | TEXT |  | `Brf9010CodeGameFinalEnum` |  |  |  |  |  |  |  |
| 26 | 状態 | match_status | TEXT |  | `Brf9010CodeMatchStatusEnum` |  |  |  |  |  |  |  |
| 27 | タイブレークモード | tie_break_mode | TEXT |  | `Brf9010CodeTieBreakEnum` |  |  |  |  |  |  |  |
| 28 | 動画種別 | video_type | TEXT |  | [CatwCommonCodeVideoTypeEnum](https://github.com/soracity/catw-document/blob/main/catw-common/03_列挙型設計書/01_code/06_列挙型設計書(動画種別).md) |  |  |  |  |  |  |  |
| 29 | 動画パス | video_path | TEXT |  |  |  |  |  |  |  |  |  |
| 30 | 作成日 | create_date_time | TEXT |  |  |  |  |  |  |  |  |  |
| 31 | 更新日 | update_date_time | TEXT |  |  |  |  |  |  |  |  |  |
| 32 | 削除日 | delete_date_time | TEXT |  |  |  |  |  |  |  |  |  |

#### 識別・採番（確定）

| 項目 | 方針 |
| --- | --- |
| match_code | ローカルDB内で一意の連番。既存の6桁ゼロ埋め文字列形式を維持する。 |
| 主キー | match_code |
| IDX1 | 既存の試合日時インデックスを維持する。 |

- 試合コードの採番先・通信要否・移行方針は[テナント・採番設計](../11_基本設計/03_テナント・採番設計.md)を参照する。
- `match_id`は廃止し、試合コードはローカルDB内で一意とする。通常更新で試合コードを変更しない。テナントIDは現段階では保持せず、テナント導入・サーバー連携時の複合主キー化と移行は後続課題とする。物理外部キー、インデックス最適化は別途確定する。

- 試合属性の項目定義はBRU1001画面設計書を正とし、動画情報は下記の確定仕様に従う。サーブ順・リターン順は選手別に保持する。サイズは画面入力仕様上の文字数であり、SQLiteのTEXT型に長さ制約を追加するものではない。

#### 動画情報

- １試合につき動画は１本までとする（確定方針）。動画未登録時は、`video_type`・`video_path`をともにNULLとする。登録時の組み合わせの入力制約は詳細設計で確定する。
- `video_type`は動画種別のコード値を保持する。`video_path`はYouTube動画のURLまたは端末内動画の参照情報を保持する。端末内動画の具体的な参照方式は未確定とする。
- 動画情報は[ポイント設計](../11_基本設計/01_ポイント設計.md)の記録・動画連携方針に従う。既存DBへの列追加方法は別途検討する。
