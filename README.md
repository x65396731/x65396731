## Portfolio

### 個人開発プロジェクト

#### 📱 AnyPortal — iOS アプリ（App Store 公開中）
[**App Store で見る**](https://apps.apple.com/jp/app/anyportal/id6792714387)

サイトの一覧ページ URL を貼るだけで、サーバーがページ構造を解析して閲覧ルールを自動生成し、小説・マンガ・動画・オーディオブックをネイティブ UI で読めるリーダーアプリ。2026 年 11 月に v1.0.1 をリリース。

- **iOS**：SwiftUI + Observation、Clean Architecture、Swift Package 5 つへのマルチモジュール化（依存方向をスクリプトで自動検証）
- **データ**：GRDB（マイグレーション管理）、CloudKit 同期
- **プラットフォーム機能**：Sign in with Apple、StoreKit 2 課金、APNs、AdMob、大画面（iPhone Duo）レイアウト
- **CI/CD**：XcodeGen + Xcode Cloud、TestFlight、App Store 審査対応
- **バックエンド**：FastAPI（認証・課金検証・ジョブキュー・プッシュ通知）、Python 製ルール生成エンジン、Docker + nginx で運用

#### 🐼 Panda Mandarin with Teacher Chen — Web サイト
[**chenzest.online**](https://chenzest.online/)

海外の学習者向けオンライン中国語教室のブランドサイト。Django / Wagtail CMS で構築し、デザイン・サーバー構築（nginx・systemd）・運用まで担当。

> ソースコードは非公開リポジトリで管理しています。コードの閲覧をご希望の場合はご連絡ください。
