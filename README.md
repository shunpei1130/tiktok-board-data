# TikTok 19アカウント分析データ

他のAI・ツールが読むためのデータ置き場。毎日18:00 JSTに自動更新される。

## 読む順番
1. `summary.md` — 人間・AI向けの要約（アカウント別合計、トップ/下位投稿）
2. `latest.json` — 全投稿の生データ（最新スナップショット）
3. `data/YYYY-MM-DD.json` — 日次スナップショットの履歴

## latest.json の構造
- `fetched_at_jst`: 取得日時（JST）
- `window`: 対象期間の説明
- `accounts[]`: account / owner (hasegawa|obana) / posts_7d / views_known / views_total_known / likes_total / comments_total
- `posts[]`: account / owner / video_id / url / caption / type (video|photo) / posted_at_jst / within_7d / views / likes / comments / shares / saves

## 注意
- `views: null` は再生数未取得（TikTok側の地域制限 cross_border_violation で統計が返らない投稿）。0回ではないので平均・合計の計算から除外すること。
- 合計・平均は `within_7d: true` の投稿だけを対象にすること（それ以外は比較用の古い投稿）。
- 数値は公開ページから取得した値で、TikTok Studio の管理者数値とは一致しない場合がある。
