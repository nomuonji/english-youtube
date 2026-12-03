# Lyric Story — 制作方法論
2026-12-03
## 実証済み（技術）
- video-publisher の既存 Facebook Login/ページトークンで Meta 楽曲APIに接続。トレンド25曲中ダウンロードURL2曲、検索はSound Collection中心。メジャー曲の自由取得は実証されていない。https://github.com/nomuonji/video-publisher/actions/runs/47031471043
- Feel Me Now / Julia Gartha、audio_id 634264354692567、AAC原曲の取得・デコードと音楽付き試作が成立。https://github.com/nomuonji/video-publisher/actions/runs/47033799564
- Whisperで対象6語の時刻15.94–18.02秒を推定。PyAVのmetadata_errors互換不具合を修正。https://github.com/nomuonji/video-publisher/actions/runs/47034096493
- 音源・認証情報はGitへ置かない。利用条件と公開承認を確認。
## 失敗から得た制約
Pilot 01 自評42点。静止画6カット＋パン/ズーム、夜景とスマホの既視感、別画面の歌詞カード、後半の情報密度不足。レンダリング成功は作品合格ではない。
## 未検証の仮説
- 行動の矛盾を事件化し、歌詞をその回収として使う。
- 人物・道具・背景の個別動作を作り、同じ映像世界に文字を出現させる。
- 音楽上の意味イベントにカット・動作・文字強調を同期。実際のサビは個別に確認する。
## 更新規則
候補ごとに仮説・実物・比較条件・失敗・観測・本人評価を記録。実証と主観評価を区別し、未検証の演出を合格済み手法にしない。確立手法は制作工程へ反映し、無益な重複は削る。
