# ラベル多言語マスタ初期データ（BRU1102：ポイント管理）

- 対象テーブル：`t_m_label_text`。テーブル構造・連結主キーは[catw-i18nのDB設計書](https://github.com/soracity/catw-document/blob/main/catw-i18n/07_DB%E8%A8%AD%E8%A8%88%E6%9B%B8/07_DB%E8%A8%AD%E8%A8%88%E6%9B%B8%28t_m_label_text%EF%BC%9A%E3%83%A9%E3%83%99%E3%83%AB%E5%A4%9A%E8%A8%80%E8%AA%9E%E3%83%9E%E3%82%B9%E3%82%BF%29.md)を正本とする。
- [ラベルキー初期データ](初期データ(t_m_label_key：BRU1102ポイント入力).md)の承認済み新規22キーを対象とする。翻訳286件は開発担当者確認待ち。既存18キー×13言語の234件は現行Bruce初期データと一致しており、変更しない。
- 13言語はCATWの言語マスタ初期データに定義されている言語コードと同一にする。
- 作成日時・更新日時はCURRENT_TIMESTAMP、削除日時はDBのNULL値とする。実装・DB投入・migrationは別工程とする。

## 1. 対象言語

| 言語コード | 言語 |
|---|---|
| ja | 日本語 |
| en | 英語 |
| zh-CN | 中国語（簡体字） |
| zh-TW | 中国語（繁体字） |
| ko | 韓国語 |
| es | スペイン語 |
| fr | フランス語 |
| de | ドイツ語 |
| pt | ポルトガル語 |
| it | イタリア語 |
| nl | オランダ語 |
| hi | ヒンディー語 |
| ru | ロシア語 |

## 2. 翻訳・表示方針

- 英語の固定見出しは承認済み画面設計書・現行表示に従い、その他の言語については自然で簡潔なテニス用語を使用する。ポルトガル語は既存の「Saque」「Devolução」と整合するブラジルで一般的な表現を候補とする。
- 指標の数値・選手名・セット番号・ゲーム番号は翻訳マスタに登録しない。ポイントのエラー数はアンフォーストエラーを指す。Errors / WinnersやServe Points Wonなど、複数数値を表示する指標の見出しは各1キーとする。
- Score／Serve等の列見出し、RESULT／SHOT／DETAIL／LOCATIONの階層見出し、中央のスタッツ指標名は表示幅が限られる。簡潔な表現を採用するが、実機での文字収まり・ネイティブ話者による翻訳確認は未実施。
- Momentumのキー定義は承認済み。正式なグラフ名称・アクセシビリティ名としての適用はグラフ表示設計書の未確定事項とする。

### セット・ゲーム列の番号表示（確認案）

- `lbl.brf1102.set`、`lbl.brf1102.game`は単独の表示語を保持し、番号は画面側で生成・結合する。番号ごとのラベルキーを追加しない。
- 言語ごとの自然な掲載順を以下に示す。画面コンポーネントの実装や表示確認は後続工程とする。

| 言語 | セット列の例 | ゲーム列の例 | 連結方法 |
|---|---|---|---|
| ja | セット1 | G1 | 表示語＋番号 |
| en、es、fr、pt、it、nl | Set 1 | G1 | セットは空白区切り、Gは空白なし |
| de | Satz 1 | G1 | 同上 |
| zh-CN | 1盘 | 1局 | 番号＋表示語 |
| zh-TW | 1盤 | 1局 | 番号＋表示語 |
| ko | 1세트 | 1게임 | 番号＋表示語 |
| hi | सेट 1 | गेम 1 | 表示語＋空白＋番号 |
| ru | Сет 1 | Гейм 1 | 表示語＋空白＋番号 |

## 3. 既存データ（18キー×13言語＝234件・変更対象外）

| label_key | language_code | label_text |
|---|---|---|
| lbl.brf1102.point.service.ace | ja | サービスエース |
| lbl.brf1102.point.service.ace | en | Service ace |
| lbl.brf1102.point.service.ace | zh-CN | 发球直接得分 |
| lbl.brf1102.point.service.ace | zh-TW | 發球直接得分 |
| lbl.brf1102.point.service.ace | ko | 서브 에이스 |
| lbl.brf1102.point.service.ace | es | Ace de saque |
| lbl.brf1102.point.service.ace | fr | Ace au service |
| lbl.brf1102.point.service.ace | de | Aufschlagass |
| lbl.brf1102.point.service.ace | pt | Ace de saque |
| lbl.brf1102.point.service.ace | it | Ace al servizio |
| lbl.brf1102.point.service.ace | nl | Serviceace |
| lbl.brf1102.point.service.ace | hi | सर्विस ऐस |
| lbl.brf1102.point.service.ace | ru | Эйс |
| lbl.brf1102.return.error | ja | リターンエラー |
| lbl.brf1102.return.error | en | Return error |
| lbl.brf1102.return.error | zh-CN | 接发球失误 |
| lbl.brf1102.return.error | zh-TW | 接發球失誤 |
| lbl.brf1102.return.error | ko | 리턴 실수 |
| lbl.brf1102.return.error | es | Error de devolución |
| lbl.brf1102.return.error | fr | Faute de retour |
| lbl.brf1102.return.error | de | Returnfehler |
| lbl.brf1102.return.error | pt | Erro de devolução |
| lbl.brf1102.return.error | it | Errore in risposta |
| lbl.brf1102.return.error | nl | Returnfout |
| lbl.brf1102.return.error | hi | रिटर्न त्रुटि |
| lbl.brf1102.return.error | ru | Ошибка на приёме |
| lbl.brf1102.double.fault | ja | ダブルフォルト |
| lbl.brf1102.double.fault | en | Double fault |
| lbl.brf1102.double.fault | zh-CN | 双误 |
| lbl.brf1102.double.fault | zh-TW | 雙誤 |
| lbl.brf1102.double.fault | ko | 더블 폴트 |
| lbl.brf1102.double.fault | es | Doble falta |
| lbl.brf1102.double.fault | fr | Double faute |
| lbl.brf1102.double.fault | de | Doppelfehler |
| lbl.brf1102.double.fault | pt | Dupla falta |
| lbl.brf1102.double.fault | it | Doppio fallo |
| lbl.brf1102.double.fault | nl | Dubbele fout |
| lbl.brf1102.double.fault | hi | डबल फॉल्ट |
| lbl.brf1102.double.fault | ru | Двойная ошибка |
| lbl.brf1102.return.ace | ja | リターンエース |
| lbl.brf1102.return.ace | en | Return ace |
| lbl.brf1102.return.ace | zh-CN | 接发球直接得分 |
| lbl.brf1102.return.ace | zh-TW | 接發球直接得分 |
| lbl.brf1102.return.ace | ko | 리턴 에이스 |
| lbl.brf1102.return.ace | es | Resto ganador directo |
| lbl.brf1102.return.ace | fr | Retour gagnant direct |
| lbl.brf1102.return.ace | de | Returnwinner |
| lbl.brf1102.return.ace | pt | Devolução vencedora direta |
| lbl.brf1102.return.ace | it | Risposta vincente diretta |
| lbl.brf1102.return.ace | nl | Returnwinner |
| lbl.brf1102.return.ace | hi | रिटर्न ऐस |
| lbl.brf1102.return.ace | ru | Приём навылет |
| lbl.brf1102.unforced.error | ja | アンフォーストエラー |
| lbl.brf1102.unforced.error | en | Unforced error |
| lbl.brf1102.unforced.error | zh-CN | 非受迫性失误 |
| lbl.brf1102.unforced.error | zh-TW | 非受迫性失誤 |
| lbl.brf1102.unforced.error | ko | 언포스드 에러 |
| lbl.brf1102.unforced.error | es | Error no forzado |
| lbl.brf1102.unforced.error | fr | Faute directe |
| lbl.brf1102.unforced.error | de | Unforced Error |
| lbl.brf1102.unforced.error | pt | Erro não forçado |
| lbl.brf1102.unforced.error | it | Errore non forzato |
| lbl.brf1102.unforced.error | nl | Ongeforceerde fout |
| lbl.brf1102.unforced.error | hi | अनफोर्स्ड एरर |
| lbl.brf1102.unforced.error | ru | Невынужденная ошибка |
| lbl.brf1102.forced.error | ja | フォーストエラー |
| lbl.brf1102.forced.error | en | Forced error |
| lbl.brf1102.forced.error | zh-CN | 受迫性失误 |
| lbl.brf1102.forced.error | zh-TW | 受迫性失誤 |
| lbl.brf1102.forced.error | ko | 포스드 에러 |
| lbl.brf1102.forced.error | es | Error forzado |
| lbl.brf1102.forced.error | fr | Faute provoquée |
| lbl.brf1102.forced.error | de | Erzwungener Fehler |
| lbl.brf1102.forced.error | pt | Erro forçado |
| lbl.brf1102.forced.error | it | Errore forzato |
| lbl.brf1102.forced.error | nl | Geforceerde fout |
| lbl.brf1102.forced.error | hi | फोर्स्ड एरर |
| lbl.brf1102.forced.error | ru | Вынужденная ошибка |
| lbl.brf1102.winner | ja | ウィナー |
| lbl.brf1102.winner | en | Winner |
| lbl.brf1102.winner | zh-CN | 制胜分 |
| lbl.brf1102.winner | zh-TW | 致勝球 |
| lbl.brf1102.winner | ko | 위너 |
| lbl.brf1102.winner | es | Golpe ganador |
| lbl.brf1102.winner | fr | Coup gagnant |
| lbl.brf1102.winner | de | Winner |
| lbl.brf1102.winner | pt | Golpe vencedor |
| lbl.brf1102.winner | it | Colpo vincente |
| lbl.brf1102.winner | nl | Winner |
| lbl.brf1102.winner | hi | विनर |
| lbl.brf1102.winner | ru | Виннер |
| lbl.brf1102.service | ja | サーブ |
| lbl.brf1102.service | en | Serve |
| lbl.brf1102.service | zh-CN | 发球 |
| lbl.brf1102.service | zh-TW | 發球 |
| lbl.brf1102.service | ko | 서브 |
| lbl.brf1102.service | es | Saque |
| lbl.brf1102.service | fr | Service |
| lbl.brf1102.service | de | Aufschlag |
| lbl.brf1102.service | pt | Saque |
| lbl.brf1102.service | it | Servizio |
| lbl.brf1102.service | nl | Service |
| lbl.brf1102.service | hi | सर्व |
| lbl.brf1102.service | ru | Подача |
| lbl.brf1102.return | ja | リターン |
| lbl.brf1102.return | en | Return |
| lbl.brf1102.return | zh-CN | 接发球 |
| lbl.brf1102.return | zh-TW | 接發球 |
| lbl.brf1102.return | ko | 리턴 |
| lbl.brf1102.return | es | Devolución |
| lbl.brf1102.return | fr | Retour |
| lbl.brf1102.return | de | Return |
| lbl.brf1102.return | pt | Devolução |
| lbl.brf1102.return | it | Risposta |
| lbl.brf1102.return | nl | Return |
| lbl.brf1102.return | hi | रिटर्न |
| lbl.brf1102.return | ru | Приём |
| lbl.brf1102.ground.stroke | ja | ストローク |
| lbl.brf1102.ground.stroke | en | Groundstroke |
| lbl.brf1102.ground.stroke | zh-CN | 底线击球 |
| lbl.brf1102.ground.stroke | zh-TW | 底線擊球 |
| lbl.brf1102.ground.stroke | ko | 그라운드 스트로크 |
| lbl.brf1102.ground.stroke | es | Golpe de fondo |
| lbl.brf1102.ground.stroke | fr | Coup de fond |
| lbl.brf1102.ground.stroke | de | Grundschlag |
| lbl.brf1102.ground.stroke | pt | Golpe de fundo |
| lbl.brf1102.ground.stroke | it | Colpo da fondo |
| lbl.brf1102.ground.stroke | nl | Groundstroke |
| lbl.brf1102.ground.stroke | hi | ग्राउंडस्ट्रोक |
| lbl.brf1102.ground.stroke | ru | Удар с отскока |
| lbl.brf1102.volley | ja | ボレー |
| lbl.brf1102.volley | en | Volley |
| lbl.brf1102.volley | zh-CN | 截击 |
| lbl.brf1102.volley | zh-TW | 截擊 |
| lbl.brf1102.volley | ko | 발리 |
| lbl.brf1102.volley | es | Volea |
| lbl.brf1102.volley | fr | Volée |
| lbl.brf1102.volley | de | Volley |
| lbl.brf1102.volley | pt | Voleio |
| lbl.brf1102.volley | it | Volée |
| lbl.brf1102.volley | nl | Volley |
| lbl.brf1102.volley | hi | वॉली |
| lbl.brf1102.volley | ru | Удар с лёта |
| lbl.brf1102.net | ja | ネット |
| lbl.brf1102.net | en | Net |
| lbl.brf1102.net | zh-CN | 下网 |
| lbl.brf1102.net | zh-TW | 掛網 |
| lbl.brf1102.net | ko | 네트 |
| lbl.brf1102.net | es | Red |
| lbl.brf1102.net | fr | Filet |
| lbl.brf1102.net | de | Netz |
| lbl.brf1102.net | pt | Rede |
| lbl.brf1102.net | it | Rete |
| lbl.brf1102.net | nl | Net |
| lbl.brf1102.net | hi | नेट |
| lbl.brf1102.net | ru | Сетка |
| lbl.brf1102.out | ja | アウト |
| lbl.brf1102.out | en | Out |
| lbl.brf1102.out | zh-CN | 出界 |
| lbl.brf1102.out | zh-TW | 出界 |
| lbl.brf1102.out | ko | 아웃 |
| lbl.brf1102.out | es | Fuera |
| lbl.brf1102.out | fr | Dehors |
| lbl.brf1102.out | de | Aus |
| lbl.brf1102.out | pt | Fora |
| lbl.brf1102.out | it | Fuori |
| lbl.brf1102.out | nl | Uit |
| lbl.brf1102.out | hi | आउट |
| lbl.brf1102.out | ru | Аут |
| lbl.brf1102.passing | ja | パッシング |
| lbl.brf1102.passing | en | Passing shot |
| lbl.brf1102.passing | zh-CN | 穿越球 |
| lbl.brf1102.passing | zh-TW | 穿越球 |
| lbl.brf1102.passing | ko | 패싱샷 |
| lbl.brf1102.passing | es | Passing shot |
| lbl.brf1102.passing | fr | Passing-shot |
| lbl.brf1102.passing | de | Passierball |
| lbl.brf1102.passing | pt | Passada |
| lbl.brf1102.passing | it | Passante |
| lbl.brf1102.passing | nl | Passeerslag |
| lbl.brf1102.passing | hi | पासिंग शॉट |
| lbl.brf1102.passing | ru | Обводящий удар |
| lbl.brf1102.lob | ja | ロブ |
| lbl.brf1102.lob | en | Lob |
| lbl.brf1102.lob | zh-CN | 挑高球 |
| lbl.brf1102.lob | zh-TW | 挑高球 |
| lbl.brf1102.lob | ko | 로브 |
| lbl.brf1102.lob | es | Globo |
| lbl.brf1102.lob | fr | Lob |
| lbl.brf1102.lob | de | Lob |
| lbl.brf1102.lob | pt | Lob |
| lbl.brf1102.lob | it | Pallonetto |
| lbl.brf1102.lob | nl | Lob |
| lbl.brf1102.lob | hi | लॉब |
| lbl.brf1102.lob | ru | Свеча |
| lbl.brf1102.drop | ja | ドロップ |
| lbl.brf1102.drop | en | Drop shot |
| lbl.brf1102.drop | zh-CN | 放小球 |
| lbl.brf1102.drop | zh-TW | 放小球 |
| lbl.brf1102.drop | ko | 드롭샷 |
| lbl.brf1102.drop | es | Dejada |
| lbl.brf1102.drop | fr | Amortie |
| lbl.brf1102.drop | de | Stoppball |
| lbl.brf1102.drop | pt | Deixadinha |
| lbl.brf1102.drop | it | Palla corta |
| lbl.brf1102.drop | nl | Dropshot |
| lbl.brf1102.drop | hi | ड्रॉप शॉट |
| lbl.brf1102.drop | ru | Укороченный удар |
| lbl.brf1102.smash | ja | スマッシュ |
| lbl.brf1102.smash | en | Smash |
| lbl.brf1102.smash | zh-CN | 高压球 |
| lbl.brf1102.smash | zh-TW | 高壓球 |
| lbl.brf1102.smash | ko | 스매시 |
| lbl.brf1102.smash | es | Remate |
| lbl.brf1102.smash | fr | Smash |
| lbl.brf1102.smash | de | Schmetterball |
| lbl.brf1102.smash | pt | Smash |
| lbl.brf1102.smash | it | Smash |
| lbl.brf1102.smash | nl | Smash |
| lbl.brf1102.smash | hi | स्मैश |
| lbl.brf1102.smash | ru | Смэш |
| lbl.brf1102.etc | ja | その他 |
| lbl.brf1102.etc | en | Other |
| lbl.brf1102.etc | zh-CN | 其他 |
| lbl.brf1102.etc | zh-TW | 其他 |
| lbl.brf1102.etc | ko | 기타 |
| lbl.brf1102.etc | es | Otro |
| lbl.brf1102.etc | fr | Autre |
| lbl.brf1102.etc | de | Sonstiges |
| lbl.brf1102.etc | pt | Outro |
| lbl.brf1102.etc | it | Altro |
| lbl.brf1102.etc | nl | Overig |
| lbl.brf1102.etc | hi | अन्य |
| lbl.brf1102.etc | ru | Другое |

## 4. 新規データ（22キー×13言語＝286件・開発担当者確認待ち）

| label_key | language_code | label_text |
|---|---|---|
| lbl.brf1102.score | ja | スコア |
| lbl.brf1102.score | en | Score |
| lbl.brf1102.score | zh-CN | 比分 |
| lbl.brf1102.score | zh-TW | 比分 |
| lbl.brf1102.score | ko | 스코어 |
| lbl.brf1102.score | es | Marcador |
| lbl.brf1102.score | fr | Score |
| lbl.brf1102.score | de | Spielstand |
| lbl.brf1102.score | pt | Placar |
| lbl.brf1102.score | it | Punteggio |
| lbl.brf1102.score | nl | Score |
| lbl.brf1102.score | hi | स्कोर |
| lbl.brf1102.score | ru | Счёт |
| lbl.brf1102.serve.right | ja | サーブ権 |
| lbl.brf1102.serve.right | en | Serve |
| lbl.brf1102.serve.right | zh-CN | 发球方 |
| lbl.brf1102.serve.right | zh-TW | 發球方 |
| lbl.brf1102.serve.right | ko | 서브권 |
| lbl.brf1102.serve.right | es | Saque |
| lbl.brf1102.serve.right | fr | Service |
| lbl.brf1102.serve.right | de | Aufschlag |
| lbl.brf1102.serve.right | pt | Saque |
| lbl.brf1102.serve.right | it | Servizio |
| lbl.brf1102.serve.right | nl | Service |
| lbl.brf1102.serve.right | hi | सर्विस |
| lbl.brf1102.serve.right | ru | Подача |
| lbl.brf1102.point | ja | ポイント |
| lbl.brf1102.point | en | Point |
| lbl.brf1102.point | zh-CN | 分 |
| lbl.brf1102.point | zh-TW | 分 |
| lbl.brf1102.point | ko | 포인트 |
| lbl.brf1102.point | es | Punto |
| lbl.brf1102.point | fr | Point |
| lbl.brf1102.point | de | Punkt |
| lbl.brf1102.point | pt | Ponto |
| lbl.brf1102.point | it | Punto |
| lbl.brf1102.point | nl | Punt |
| lbl.brf1102.point | hi | पॉइंट |
| lbl.brf1102.point | ru | Очко |
| lbl.brf1102.set | ja | セット |
| lbl.brf1102.set | en | Set |
| lbl.brf1102.set | zh-CN | 盘 |
| lbl.brf1102.set | zh-TW | 盤 |
| lbl.brf1102.set | ko | 세트 |
| lbl.brf1102.set | es | Set |
| lbl.brf1102.set | fr | Set |
| lbl.brf1102.set | de | Satz |
| lbl.brf1102.set | pt | Set |
| lbl.brf1102.set | it | Set |
| lbl.brf1102.set | nl | Set |
| lbl.brf1102.set | hi | सेट |
| lbl.brf1102.set | ru | Сет |
| lbl.brf1102.game | ja | G |
| lbl.brf1102.game | en | G |
| lbl.brf1102.game | zh-CN | 局 |
| lbl.brf1102.game | zh-TW | 局 |
| lbl.brf1102.game | ko | 게임 |
| lbl.brf1102.game | es | G |
| lbl.brf1102.game | fr | G |
| lbl.brf1102.game | de | G |
| lbl.brf1102.game | pt | G |
| lbl.brf1102.game | it | G |
| lbl.brf1102.game | nl | G |
| lbl.brf1102.game | hi | गेम |
| lbl.brf1102.game | ru | Гейм |
| lbl.brf1102.input | ja | 入力 |
| lbl.brf1102.input | en | Input |
| lbl.brf1102.input | zh-CN | 录入 |
| lbl.brf1102.input | zh-TW | 輸入 |
| lbl.brf1102.input | ko | 입력 |
| lbl.brf1102.input | es | Registro |
| lbl.brf1102.input | fr | Saisie |
| lbl.brf1102.input | de | Eingabe |
| lbl.brf1102.input | pt | Registro |
| lbl.brf1102.input | it | Inserimento |
| lbl.brf1102.input | nl | Invoer |
| lbl.brf1102.input | hi | इनपुट |
| lbl.brf1102.input | ru | Ввод |
| lbl.brf1102.stats | ja | スタッツ |
| lbl.brf1102.stats | en | Stats |
| lbl.brf1102.stats | zh-CN | 统计 |
| lbl.brf1102.stats | zh-TW | 統計 |
| lbl.brf1102.stats | ko | 통계 |
| lbl.brf1102.stats | es | Estadísticas |
| lbl.brf1102.stats | fr | Stats |
| lbl.brf1102.stats | de | Statistik |
| lbl.brf1102.stats | pt | Estatísticas |
| lbl.brf1102.stats | it | Statistiche |
| lbl.brf1102.stats | nl | Statistiek |
| lbl.brf1102.stats | hi | आँकड़े |
| lbl.brf1102.stats | ru | Статистика |
| lbl.brf1102.result | ja | 結果 |
| lbl.brf1102.result | en | RESULT |
| lbl.brf1102.result | zh-CN | 结果 |
| lbl.brf1102.result | zh-TW | 結果 |
| lbl.brf1102.result | ko | 결과 |
| lbl.brf1102.result | es | RESULTADO |
| lbl.brf1102.result | fr | RÉSULTAT |
| lbl.brf1102.result | de | ERGEBNIS |
| lbl.brf1102.result | pt | RESULTADO |
| lbl.brf1102.result | it | ESITO |
| lbl.brf1102.result | nl | RESULTAAT |
| lbl.brf1102.result | hi | नतीजा |
| lbl.brf1102.result | ru | ИТОГ |
| lbl.brf1102.shot | ja | ショット |
| lbl.brf1102.shot | en | SHOT |
| lbl.brf1102.shot | zh-CN | 击球 |
| lbl.brf1102.shot | zh-TW | 擊球 |
| lbl.brf1102.shot | ko | 샷 |
| lbl.brf1102.shot | es | GOLPE |
| lbl.brf1102.shot | fr | COUP |
| lbl.brf1102.shot | de | SCHLAG |
| lbl.brf1102.shot | pt | GOLPE |
| lbl.brf1102.shot | it | COLPO |
| lbl.brf1102.shot | nl | SLAG |
| lbl.brf1102.shot | hi | शॉट |
| lbl.brf1102.shot | ru | УДАР |
| lbl.brf1102.detail | ja | 詳細 |
| lbl.brf1102.detail | en | DETAIL |
| lbl.brf1102.detail | zh-CN | 细节 |
| lbl.brf1102.detail | zh-TW | 細節 |
| lbl.brf1102.detail | ko | 상세 |
| lbl.brf1102.detail | es | DETALLE |
| lbl.brf1102.detail | fr | DÉTAIL |
| lbl.brf1102.detail | de | DETAIL |
| lbl.brf1102.detail | pt | DETALHE |
| lbl.brf1102.detail | it | DETTAGLIO |
| lbl.brf1102.detail | nl | DETAIL |
| lbl.brf1102.detail | hi | विवरण |
| lbl.brf1102.detail | ru | ДЕТАЛИ |
| lbl.brf1102.location | ja | 位置 |
| lbl.brf1102.location | en | LOCATION |
| lbl.brf1102.location | zh-CN | 落点 |
| lbl.brf1102.location | zh-TW | 落點 |
| lbl.brf1102.location | ko | 위치 |
| lbl.brf1102.location | es | UBICACIÓN |
| lbl.brf1102.location | fr | ZONE |
| lbl.brf1102.location | de | ORT |
| lbl.brf1102.location | pt | LOCAL |
| lbl.brf1102.location | it | POSIZIONE |
| lbl.brf1102.location | nl | LOCATIE |
| lbl.brf1102.location | hi | स्थान |
| lbl.brf1102.location | ru | ЗОНА |
| lbl.brf1102.aces | ja | エース |
| lbl.brf1102.aces | en | Aces |
| lbl.brf1102.aces | zh-CN | ACE球 |
| lbl.brf1102.aces | zh-TW | ACE球 |
| lbl.brf1102.aces | ko | 에이스 |
| lbl.brf1102.aces | es | Aces |
| lbl.brf1102.aces | fr | Aces |
| lbl.brf1102.aces | de | Asse |
| lbl.brf1102.aces | pt | Aces |
| lbl.brf1102.aces | it | Ace |
| lbl.brf1102.aces | nl | Aces |
| lbl.brf1102.aces | hi | ऐस |
| lbl.brf1102.aces | ru | Эйсы |
| lbl.brf1102.double.faults | ja | ダブルフォルト |
| lbl.brf1102.double.faults | en | Double Faults |
| lbl.brf1102.double.faults | zh-CN | 双误 |
| lbl.brf1102.double.faults | zh-TW | 雙誤 |
| lbl.brf1102.double.faults | ko | 더블 폴트 |
| lbl.brf1102.double.faults | es | Dobles faltas |
| lbl.brf1102.double.faults | fr | Doubles fautes |
| lbl.brf1102.double.faults | de | Doppelfehler |
| lbl.brf1102.double.faults | pt | Duplas faltas |
| lbl.brf1102.double.faults | it | Doppi falli |
| lbl.brf1102.double.faults | nl | Dubbele fouten |
| lbl.brf1102.double.faults | hi | डबल फॉल्ट |
| lbl.brf1102.double.faults | ru | Двойные ошибки |
| lbl.brf1102.first.serve.in.rate | ja | 1stサーブ成功率 |
| lbl.brf1102.first.serve.in.rate | en | 1st Serve IN |
| lbl.brf1102.first.serve.in.rate | zh-CN | 一发成功率 |
| lbl.brf1102.first.serve.in.rate | zh-TW | 一發成功率 |
| lbl.brf1102.first.serve.in.rate | ko | 첫 서브 성공률 |
| lbl.brf1102.first.serve.in.rate | es | 1.er saque dentro |
| lbl.brf1102.first.serve.in.rate | fr | 1res balles réussies |
| lbl.brf1102.first.serve.in.rate | de | 1. Aufschlag drin |
| lbl.brf1102.first.serve.in.rate | pt | 1º saque dentro |
| lbl.brf1102.first.serve.in.rate | it | Prime in campo |
| lbl.brf1102.first.serve.in.rate | nl | 1e service in |
| lbl.brf1102.first.serve.in.rate | hi | पहली सर्विस इन |
| lbl.brf1102.first.serve.in.rate | ru | Попадание 1-й подачи |
| lbl.brf1102.serve.points.won | ja | サーブ得点率 |
| lbl.brf1102.serve.points.won | en | Serve Points Won |
| lbl.brf1102.serve.points.won | zh-CN | 发球得分率 |
| lbl.brf1102.serve.points.won | zh-TW | 發球得分率 |
| lbl.brf1102.serve.points.won | ko | 서브 득점률 |
| lbl.brf1102.serve.points.won | es | Pts ganados al saque |
| lbl.brf1102.serve.points.won | fr | Pts gagnés au service |
| lbl.brf1102.serve.points.won | de | Aufschlagpunkte gewonnen |
| lbl.brf1102.serve.points.won | pt | Pts ganhos no saque |
| lbl.brf1102.serve.points.won | it | Punti vinti al servizio |
| lbl.brf1102.serve.points.won | nl | Gewonnen servicepunten |
| lbl.brf1102.serve.points.won | hi | सर्विस पर जीते अंक |
| lbl.brf1102.serve.points.won | ru | Очки на подаче |
| lbl.brf1102.returns.in.rate | ja | リターン成功率 |
| lbl.brf1102.returns.in.rate | en | Returns IN |
| lbl.brf1102.returns.in.rate | zh-CN | 接发成功率 |
| lbl.brf1102.returns.in.rate | zh-TW | 接發成功率 |
| lbl.brf1102.returns.in.rate | ko | 리턴 성공률 |
| lbl.brf1102.returns.in.rate | es | Devoluciones dentro |
| lbl.brf1102.returns.in.rate | fr | Retours réussis |
| lbl.brf1102.returns.in.rate | de | Returns im Feld |
| lbl.brf1102.returns.in.rate | pt | Devoluções dentro |
| lbl.brf1102.returns.in.rate | it | Risposte in campo |
| lbl.brf1102.returns.in.rate | nl | Returns in |
| lbl.brf1102.returns.in.rate | hi | रिटर्न इन |
| lbl.brf1102.returns.in.rate | ru | Приём в корт |
| lbl.brf1102.break.points.won | ja | ブレークポイント獲得 |
| lbl.brf1102.break.points.won | en | Break Points Won |
| lbl.brf1102.break.points.won | zh-CN | 破发点兑现 |
| lbl.brf1102.break.points.won | zh-TW | 破發點兌現 |
| lbl.brf1102.break.points.won | ko | 브레이크 포인트 성공 |
| lbl.brf1102.break.points.won | es | Bolas de break ganadas |
| lbl.brf1102.break.points.won | fr | Balles de break gagnées |
| lbl.brf1102.break.points.won | de | Breakbälle genutzt |
| lbl.brf1102.break.points.won | pt | Break points convertidos |
| lbl.brf1102.break.points.won | it | Palle break convertite |
| lbl.brf1102.break.points.won | nl | Benutte breakpoints |
| lbl.brf1102.break.points.won | hi | जीते ब्रेक पॉइंट |
| lbl.brf1102.break.points.won | ru | Реализ. брейк-пойнты |
| lbl.brf1102.net.points.won | ja | ネット得点 |
| lbl.brf1102.net.points.won | en | Net Points Won |
| lbl.brf1102.net.points.won | zh-CN | 网前得分 |
| lbl.brf1102.net.points.won | zh-TW | 網前得分 |
| lbl.brf1102.net.points.won | ko | 네트 득점 |
| lbl.brf1102.net.points.won | es | Pts ganados en red |
| lbl.brf1102.net.points.won | fr | Pts gagnés au filet |
| lbl.brf1102.net.points.won | de | Netzpunkte gewonnen |
| lbl.brf1102.net.points.won | pt | Pts ganhos na rede |
| lbl.brf1102.net.points.won | it | Punti vinti a rete |
| lbl.brf1102.net.points.won | nl | Gewonnen netpunten |
| lbl.brf1102.net.points.won | hi | नेट पर जीते अंक |
| lbl.brf1102.net.points.won | ru | Очки у сетки |
| lbl.brf1102.errors.winners | ja | エラー / ウィナー |
| lbl.brf1102.errors.winners | en | Errors / Winners |
| lbl.brf1102.errors.winners | zh-CN | 失误 / 制胜分 |
| lbl.brf1102.errors.winners | zh-TW | 失誤 / 致勝球 |
| lbl.brf1102.errors.winners | ko | 실책 / 위너 |
| lbl.brf1102.errors.winners | es | Errores / Ganadores |
| lbl.brf1102.errors.winners | fr | Fautes / Gagnants |
| lbl.brf1102.errors.winners | de | Fehler / Winner |
| lbl.brf1102.errors.winners | pt | Erros / Winners |
| lbl.brf1102.errors.winners | it | Errori / Vincenti |
| lbl.brf1102.errors.winners | nl | Fouten / Winners |
| lbl.brf1102.errors.winners | hi | त्रुटियाँ / विनर |
| lbl.brf1102.errors.winners | ru | Ошибки / Виннеры |
| lbl.brf1102.graph | ja | グラフ |
| lbl.brf1102.graph | en | Graph |
| lbl.brf1102.graph | zh-CN | 图表 |
| lbl.brf1102.graph | zh-TW | 圖表 |
| lbl.brf1102.graph | ko | 그래프 |
| lbl.brf1102.graph | es | Gráfico |
| lbl.brf1102.graph | fr | Graphique |
| lbl.brf1102.graph | de | Diagramm |
| lbl.brf1102.graph | pt | Gráfico |
| lbl.brf1102.graph | it | Grafico |
| lbl.brf1102.graph | nl | Grafiek |
| lbl.brf1102.graph | hi | ग्राफ |
| lbl.brf1102.graph | ru | График |
| lbl.brf1102.momentum | ja | 勢い |
| lbl.brf1102.momentum | en | Momentum |
| lbl.brf1102.momentum | zh-CN | 势头 |
| lbl.brf1102.momentum | zh-TW | 氣勢 |
| lbl.brf1102.momentum | ko | 흐름 |
| lbl.brf1102.momentum | es | Dinámica |
| lbl.brf1102.momentum | fr | Dynamique |
| lbl.brf1102.momentum | de | Momentum |
| lbl.brf1102.momentum | pt | Embalo |
| lbl.brf1102.momentum | it | Inerzia |
| lbl.brf1102.momentum | nl | Momentum |
| lbl.brf1102.momentum | hi | लय |
| lbl.brf1102.momentum | ru | Динамика |
| lbl.brf1102.skip | ja | スキップ |
| lbl.brf1102.skip | en | Skip |
| lbl.brf1102.skip | zh-CN | 跳过 |
| lbl.brf1102.skip | zh-TW | 略過 |
| lbl.brf1102.skip | ko | 건너뛰기 |
| lbl.brf1102.skip | es | Omitir |
| lbl.brf1102.skip | fr | Passer |
| lbl.brf1102.skip | de | Überspringen |
| lbl.brf1102.skip | pt | Pular |
| lbl.brf1102.skip | it | Salta |
| lbl.brf1102.skip | nl | Overslaan |
| lbl.brf1102.skip | hi | छोड़ें |
| lbl.brf1102.skip | ru | Пропустить |

## 5. 確認結果

| 検査 | 結果 |
|---|---|
| 新規キーの網羅性 | 22件すべて |
| 対象言語の網羅性 | 13言語すべて、各22件 |
| 新規キー×言語の重複・空欄 | 0件 |
| 既存選択肢翻訳との照合 | 234件一致・変更なし |
| 現行Bruce初期ラベルテキストとの新規キー重複 | 0件（既存1,729件と照合） |
| 本書の合計 | 520件 |
| 翻訳の実機表示・ネイティブ話者レビュー・DB投入・ACG生成 | 未実施 |
