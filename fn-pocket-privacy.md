# Privacy Policy — FN Pocket (Chrome Extension)

**Effective Date:** December 26, 2026  
**Developer:** kiwamig

---

## English

### 1. Overview
**FN Pocket** is an unofficial companion Chrome extension for Fortnite players. We respect your privacy and designed FN Pocket to operate with minimal permissions and **no personal data collection, tracking, or analytics**.

### 2. Information We Do Not Collect
FN Pocket does **not** collect, store on external servers, sell, or share:
- Personally identifiable information (name, email address, address, etc.)
- Web browsing history, tab URLs, or page contents from websites you visit
- Authentication credentials, cookies, or payment information
- Telemetry, analytics, or advertising identifiers

### 3. Local Data Stored in Your Browser
FN Pocket stores your preferences and gameplay companion data locally in your Chrome browser using `chrome.storage.local` and `chrome.storage.sync` (synced only through your own Google Chrome profile if Chrome Sync is enabled):
- Display settings (language, timezone, UI theme, popup size, visible modules, notification toggles)
- Sprite Dex ownership and mastery progress
- Companion Sprite level, name, and unlocked/equipped outfits
- Custom map drop pins and drop zones
- Bookmarked Sprite and Competitive event reminders
- Fortnite Player Resume fields (including any optional avatar image you select locally, which stays in your browser and is never uploaded to our servers)
- Short-lived caches of public Fortnite API responses

You can reset your progress at any time in the extension's Settings page, or remove all stored data by uninstalling the extension.

### 4. External Network Requests
To provide live game information, FN Pocket makes read-only HTTPS requests to the following endpoints:
- `https://fortnite-api.com/*` — Battle Royale live map images, POIs, and official in-game news
- `https://fortnitecontent-website-prod07.ol.epicgames.com/*` — Official seasonal tournament metadata
- `https://status.epicgames.com/*` — Live Epic Games / Fortnite server status and downtime schedules
- `https://fn-sprite-hub-stats-proxy.aitg.workers.dev/*` — Developer-operated read-only Cloudflare Worker that aggregates public competitive schedules and localized Fortnite YouTube feeds (no personal user data is logged or stored)

When you explicitly click to play a video in the Videos tab, open a Google Calendar reminder link, or share an image on X (Twitter), your browser connects directly to YouTube, Google Calendar, or X under their respective privacy policies.

### 5. Permissions Used
- `storage` — Saves your settings, progress, bookmarks, and local caches in Chrome storage.
- `alarms` — Runs periodic background checks (user-configurable interval) for server status changes and bookmarked event reminders.
- `notifications` — Displays optional desktop notifications for bookmarked events, server downtime/outages, and extension updates.
- `offscreen` — Used strictly with `AUDIO_PLAYBACK` to play the bundled local notification chime when a desktop notification fires from the Manifest V3 service worker.

### 6. Data Sharing & Third Parties
FN Pocket does not sell, rent, or transfer user data to any third parties.

### 7. Disclaimer
FN Pocket is an unofficial fan-made companion tool and is not affiliated with, endorsed by, or sponsored by Epic Games, Inc. Fortnite and all related trademarks are the property of Epic Games, Inc.

### 8. Contact
If you have questions about this Privacy Policy, please contact the developer:
- GitHub: https://github.com/kiwamig
- X (Twitter): https://x.com/kiwami_gg

---

## 日本語（Japanese）

### 1. 概要
**FN Pocket** は、フォートナイト（Fortnite）プレイヤー向けの非公式コンパニオン Chrome 拡張機能です。本拡張機能はユーザーのプライバシーを尊重し、**個人データの収集・トラッキング・解析を行わない設計**になっています。

### 2. 収集しない情報
FN Pocket は、以下の情報を外部サーバーへ収集・保存・販売・共有することは一切ありません。
- 個人を特定できる情報（氏名、メールアドレス、住所など）
- ユーザーのWeb閲覧履歴、開いているタブのURL、訪問サイトのページ内容
- 認証情報、Cookie、決済情報
- 行動解析（アナリティクス）、広告識別子

### 3. ブラウザ内に保存されるローカルデータ
設定や進捗を保持するため、Chrome 標準の `chrome.storage.local` および `chrome.storage.sync`（Chrome同期が有効な場合のみユーザー自身のGoogleアカウント間で同期）に以下を保存します。
- 表示設定（言語、タイムゾーン、テーマ、ポップアップサイズ、表示タブ、通知設定）
- 精霊図鑑の所持・マスター進捗
- 相棒精霊のレベル・名前・解放済み／装備中の着せ替え
- マップ上の降下ピン・ドロップゾーン
- ユーザーが予約した精霊・競技イベントのリマインダー
- フォートナイト履歴書の入力内容（ローカルで選択したアバター画像もブラウザ内のみに保存され、外部サーバーへ送信されません）
- 公開APIレスポンスの短期キャッシュ

保存データは設定画面のリセット機能、または拡張機能のアンインストールによりいつでも削除できます。

### 4. 外部通信先
最新のゲーム情報を表示するため、以下の公開エンドポイントに対して読み取り専用の HTTPS 通信を行います。
- `https://fortnite-api.com/*` — バトルロイヤル最新マップ、POI、ゲーム内公式ニュースの取得
- `https://fortnitecontent-website-prod07.ol.epicgames.com/*` — 公式シーズン大会メタデータの取得
- `https://status.epicgames.com/*` — Epic Games / Fortnite サーバー稼働状況・ダウンタイム情報の取得
- `https://fn-sprite-hub-stats-proxy.aitg.workers.dev/*` — 公開大会スケジュールおよび言語別 Fortnite YouTube フィードを集約する開発者運営の読み取り専用 Cloudflare Worker（個人データの記録・保存は行いません）

また、ユーザーが明示的に動画再生・Googleカレンダー登録・X（Twitter）シェアを押した場合に限り、YouTube・Googleカレンダー・X へ直接接続します。

### 5. 使用する権限
- `storage` — 設定・進捗・ブックマーク・キャッシュのブラウザ内保存
- `alarms` — サーバー状況変化および予約済みイベント通知の定期チェック
- `notifications` — 予約イベントの30分前通知、ダウンタイム／障害通知、機能更新通知の表示
- `offscreen` — MV3 Service Worker から同梱のローカル通知音を再生する目的（`AUDIO_PLAYBACK`）のみに使用

### 6. 第三者提供
本拡張機能は、ユーザーデータを第三者に販売・貸与・提供しません。

### 7. 免責事項
FN Pocket は非公式のファンメイドツールであり、Epic Games, Inc. とは一切関係ありません。Fortnite および関連商標は Epic Games, Inc. に帰属します。

### 8. お問い合わせ
本プライバシーポリシーに関するお問い合わせは、以下より開発者までご連絡ください。
- GitHub: https://github.com/kiwamig
- X (Twitter): https://x.com/kiwami_gg
