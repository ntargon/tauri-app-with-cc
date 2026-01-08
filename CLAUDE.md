# CLAUDE.md

このファイルは、Claude Code (claude.ai/code) がこのリポジトリで作業する際のガイダンスを提供します。

**言語設定**: ユーザーとのやり取りでは常に日本語でコミュニケーションしてください。すべてのドキュメント、コメント、コードアノテーションも日本語で記述する必要があります。

## ガイドライン

@docs/guidelines.md

## プロジェクト概要

**組み込み開発ターミナル** - シリアル通信とTCP通信をサポートする組み込みシステム開発用のデスクトップターミナルアプリケーション

### 主要機能
- **シリアル通信**: 各種ボーレートとポート設定に対応
- **TCP通信**: ネットワークベースの通信に対応
- **リアルタイムメッセージング**: 送受信メッセージのリアルタイム表示
- **メッセージフォーマット**: テキストモードとHEXモード
- **接続プロファイル管理**: 複数の接続設定を保存・管理
- **コマンド履歴**: 送信したコマンドの履歴管理
- **メッセージエクスポート**: ターミナルメッセージのエクスポート機能

## 技術スタック

### フロントエンド
- **SvelteKit** (v2.9.0) - フロントエンドフレームワーク
- **Svelte 5** - UIコンポーネント
- **TypeScript** (5.6.2) - 型安全性
- **TailwindCSS** (v4.1.11) - スタイリング（@tailwindcss/vite使用）
- **Vite** (v6.0.3) - ビルドツール
- **@sveltejs/adapter-static** - 静的サイト生成（Tauri制約のためSSR無効）

### バックエンド
- **Rust** - システムプログラミング言語
- **Tauri** (v2) - デスクトップアプリケーションフレームワーク
- **Tokio** - 非同期ランタイム
- **Serialport** (4.2) - シリアル通信
- **Serde** - シリアライゼーション
- **Chrono** - 日時処理
- **AES-GCM** (0.10) - 暗号化
- **Tracing** - ロギング

### 開発・テストツール
- **Rust テストフレームワーク**:
  - `rstest` (0.18) - パラメータ化テスト
  - `mockall` (0.13) - モック生成
  - `tokio-test` (0.4) - 非同期テスト
- **型チェック**: `svelte-check`

## プロジェクト構造

```
tauri-app-with-cc/
├── .claude/                    # Claude Code カスタム設定
│   ├── agents/                # カスタムエージェント定義
│   │   ├── backend-engineer.md
│   │   ├── frontend-engineer.md
│   │   └── system-architect.md
│   └── commands/              # カスタムスラッシュコマンド
│       ├── spec.md            # /spec - 仕様駆動開発ワークフロー
│       ├── requirements.md    # /requirements - 要件定義
│       ├── design.md          # /design - 設計仕様
│       └── tasks.md           # /tasks - タスク分解
├── .tmp/                      # 一時的な設計ドキュメント
├── docs/                      # プロジェクトドキュメント
│   └── guidelines.md
├── src/                       # SvelteKitフロントエンド
│   ├── routes/               # ルート定義
│   │   ├── +layout.svelte
│   │   ├── +layout.ts
│   │   └── +page.svelte
│   └── lib/                  # ライブラリとコンポーネント
│       ├── components/
│       │   ├── connection/   # 接続関連コンポーネント
│       │   │   ├── ConnectionPanel.svelte
│       │   │   ├── ConnectionStatus.svelte
│       │   │   └── ConnectionForm.svelte
│       │   ├── layout/       # レイアウトコンポーネント
│       │   │   ├── AppShell.svelte
│       │   │   └── Sidebar.svelte
│       │   └── terminal/     # ターミナルコンポーネント
│       │       ├── Terminal.svelte
│       │       ├── MessageList.svelte
│       │       ├── MessageItem.svelte
│       │       └── InputArea.svelte
│       ├── types.ts          # TypeScript型定義
│       ├── stores.ts         # Svelteストア（状態管理）
│       └── utils.ts          # ユーティリティ関数
├── src-tauri/                # Rustバックエンド
│   ├── src/
│   │   ├── commands/         # Tauriコマンドハンドラ
│   │   │   ├── connection.rs # 接続コマンド
│   │   │   ├── terminal.rs   # ターミナルコマンド
│   │   │   └── settings.rs   # 設定コマンド
│   │   ├── communication/    # 通信モジュール
│   │   │   ├── mod.rs        # トレイト定義・ConnectionManager
│   │   │   ├── serial.rs     # シリアル通信実装
│   │   │   ├── tcp.rs        # TCP通信実装
│   │   │   └── tests.rs      # 通信テスト
│   │   ├── models/           # データモデル
│   │   │   ├── connection.rs
│   │   │   ├── terminal.rs
│   │   │   └── settings.rs
│   │   ├── services/         # ビジネスロジック
│   │   ├── utils/            # ユーティリティ
│   │   ├── lib.rs            # メインアプリケーションロジック
│   │   └── main.rs           # エントリポイント
│   ├── icons/                # アプリケーションアイコン
│   ├── Cargo.toml            # Rust依存関係
│   └── tauri.conf.json       # Tauri設定
├── package.json              # Node.js依存関係
├── svelte.config.js          # Svelte設定
├── tsconfig.json             # TypeScript設定
├── vite.config.js            # Vite設定
├── CLAUDE.md                 # このファイル
└── README.md                 # プロジェクトREADME
```

## アーキテクチャパターン

### フロントエンド
- **状態管理**: Svelteストアを使用したリアクティブ状態管理
  - `appState`: メインアプリケーション状態
  - `connectionForm`: 接続フォーム状態
  - `sidebarCollapsed`: UI状態
- **コンポーネント設計**: 関心の分離（connection/layout/terminal）
- **型安全性**: TypeScriptで完全な型定義
- **イベント駆動**: Tauriイベントシステムでバックエンドと通信

### バックエンド
- **非同期アーキテクチャ**: Tokioベースの非同期処理
- **トレイトベース設計**: `ConnectionHandler` トレイトで抽象化
- **状態管理**: `AppState`, `TerminalState`, `SettingsState`
- **エラーハンドリング**: `thiserror` と `anyhow` を使用
- **テスト可能性**: `mockall` によるモック対応

### 通信層
- **抽象化**: `ConnectionHandler` トレイトで統一インターフェース
- **実装**: `SerialHandler` と `TcpHandler`
- **メッセージング**: `mpsc::UnboundedSender` でメッセージ配信
- **接続管理**: `ConnectionManager` で接続ライフサイクル管理

## 開発コマンド

### フロントエンド開発
```bash
yarn dev          # 開発サーバー起動（localhost:1420）
yarn build        # 本番ビルド
yarn preview      # 本番ビルドのプレビュー
```

### 型チェック
```bash
yarn check         # Svelte型チェック実行
yarn check:watch   # 型チェックをwatch mode で実行
```

### Tauri開発
```bash
yarn tauri dev     # Tauri開発モード起動（デスクトップアプリ）
yarn tauri build   # 本番デスクトップアプリケーションビルド
```

### Rustテスト
```bash
cd src-tauri
cargo test         # 全テスト実行
cargo test --lib   # ライブラリテストのみ
```

## カスタムClaude Code設定

### カスタムエージェント
このプロジェクトには3つの専門エージェントが設定されています：
- **backend-engineer**: Rust/Tauriバックエンド開発専門
- **frontend-engineer**: SvelteKit/TypeScriptフロントエンド開発専門
- **system-architect**: システムアーキテクチャ設計専門

### カスタムスラッシュコマンド
仕様駆動開発をサポートする4つのコマンド：
- `/spec` - 完全な仕様駆動開発ワークフロー開始
- `/requirements` - 要件定義（ステージ1）
- `/design` - 設計仕様作成（ステージ2）
- `/tasks` - タスク分解（ステージ3）

詳細は `@docs/guidelines.md` を参照してください。

## 重要な注意事項

### Tauri制約
- SSR（サーバーサイドレンダリング）は使用不可
- `@sveltejs/adapter-static` で静的サイト生成（SSG）を使用
- 開発サーバーはポート1420で固定（`tauri.conf.json`で設定）
- フロントエンドビルド出力は `build/` ディレクトリ

### Rust設定
- ライブラリクレートパターン使用: `tauri_app_with_cc_lib`
- `cdylib`, `staticlib`, `rlib` の3つのクレートタイプ
- Windows互換性のため `_lib` サフィックスが必要

### TailwindCSS v4
- `@tailwindcss/vite` プラグイン使用
- 設定ファイル不要（Viteプラグインで自動設定）
- CSSファイルで直接Tailwindディレクティブ使用

### 型安全性
- TypeScriptの `strict` モード有効
- `any` や `unknown` 型の使用は避ける
- Svelteコンポーネントには型付きプロパティ

### セキュリティ
- CSPは `null` に設定（`tauri.conf.json`）
- 入力バリデーション必須
- エラーハンドリングの徹底

### 開発ワークフロー
- 仕様駆動開発（Specification-Driven Development）を推奨
- 複雑なタスクは4ステージワークフロー（要件→設計→タスク→実装）
- TodoWriteツールでタスク管理を徹底

## デバッグとログ

- **フロントエンド**: ブラウザDevTools（開発モードで自動的に開く）
- **バックエンド**: `tracing` クレートでログ出力
- **Tauri開発**: `tauri dev` で両方のログが表示される

## アプリケーション情報

- **製品名**: 組み込み開発ターミナル
- **識別子**: `com.embedded-dev.terminal`
- **バージョン**: 0.1.0
- **ウィンドウ設定**:
  - デフォルトサイズ: 1200x800
  - 最小サイズ: 800x600
  - リサイズ可能、装飾あり