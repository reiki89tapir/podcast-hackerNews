# podcast-hackerNews

Hacker News トップ30記事（ポイント数・コメント欄の議論含む）を日本語 AI 要約・音声化して自動配信する GitHub Pages リポジトリです。

## 配信ファイル構成

- `audio/YYYY-MM-DD_DDD_HH:mm:ss.mp3` — 日次の音声要約ファイル（直近14日分を自動保持・古いファイルは自動削除）
- `podcast.xml` — Podcast アプリ登録用 RSS 2.0 フィード（iTunes Podcast 拡張準拠）
- `alexa.json` — Amazon Alexa カスタムスキル / フラッシュニュース用 JSON フィード
- `cover.png` — Podcast カバーアート（1400×1400px）

※本リポジトリの配信ファイルは Google Apps Script (`podcast-hackerNews`) により毎朝 02:30 JST に自動更新されます。
