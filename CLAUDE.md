# Briefberg

Bloomberg のもじり。個人投資家向けの日本株情報基盤 + トレード日誌アプリ。
J-Quants と TDnet からデータを取得し、監視銘柄の重要開示を AI で要約して Discord に日次レポートとして配信する。あわせて SBI 証券の取引履歴を取り込んでデイトレ日誌として運用する。

## 目次

- [プロジェクト概要](#プロジェクト概要)
- [技術スタック](#技術スタック)
- [ディレクトリ構成](#ディレクトリ構成)
- [DB スキーマ方針](#db-スキーマ方針)
- [外部 API・サービス](#外部-apiサービス)
- [スケジュール](#スケジュール)
- [命名規約](#命名規約)
- [コーディング規約](#コーディング規約)
- [Git 運用](#git-運用)
- [テスト方針](#テスト方針)
- [禁止事項・注意事項](#禁止事項注意事項)
- [開発フェーズ](#開発フェーズ)

---

## プロジェクト概要

### 目的

個人投資家（プロジェクトオーナー1名）が以下を達成するための情報基盤：

1. **保有銘柄・監視銘柄の重要開示を見逃さない**
   日次レポートを Discord に配信。Bloomberg Terminal の劣化版を月3,000円で。

2. **デイトレ・スイングトレードの振り返り**
   SBI 証券の取引履歴を取り込み、スクショと併せて日誌として記録。AI による事後レビュー。

### スコープ

- ユーザーは1名（自分専用）
- 公開予定なし
- 認証は最小限（Cloudflare Access 等）
- スマホ（iPhone Safari）からの閲覧・入力が中心

### 非スコープ

- 自動売買
- 他人への提供（アカウント管理機能等）
- リアルタイムティック・板情報の取得
- 分足データの自前保管（容量都合で TradingView を併用）

---

## 技術スタック

### バックエンド

- **言語**：Go（最新安定版、現時点 1.23 以降）
- **DB**：PostgreSQL 16
- **マイグレーション**：golang-migrate
- **DB クライアント**：pgx/v5
- **クエリ**：sqlc（SQL から Go コード自動生成）
- **ロガー**：log/slog（標準ライブラリ）
- **設定**：caarlos0/env（環境変数のみ、設定ファイル不要）
- **HTTP**：標準ライブラリ net/http
- **リトライ**：cenkalti/backoff/v4
- **レート制限**：golang.org/x/time/rate

### 補助スクリプト

- **言語**：Python 3.11+
- **用途**：XBRL パース、複雑な PDF 処理など Go で扱いづらい処理のみ
- **連携**：Go から `exec.Command` でサブプロセス起動、stdout で JSON 受け取り

### フロントエンド

- **フレームワーク**：Next.js（App Router）
- **言語**：TypeScript
- **スタイル**：Tailwind CSS + shadcn/ui
- **デプロイ**：Vercel
- **DB アクセス**：Vercel から VPS の Postgres に直接接続（SSL 強制、SELECT 専用ロール）

### インフラ

- **本番 VPS**：KAGOYA CLOUD VPS 1GB プラン（月550円）
- **OS**：Ubuntu 24.04 LTS
- **スケジューラ**：systemd timer（cron ではなく）
- **バックアップ**：rclone + Google Drive（zstd 圧縮）
- **画像保存**：Cloudflare R2 or Google Drive（10GB 程度）

### AI

- **要約**：Gemini 2.0 Flash API（コスト最優先）
- **将来的な高度分析**：Claude Routines / API（任意）

### 通知

- **Discord Webhook**：日次レポート、エラー通知

---

## ディレクトリ構成

```
briefberg/
├── CLAUDE.md                   # このファイル
├── README.md                   # 人間向けセットアップ手順
├── go.mod
├── go.sum
├── docker-compose.yml          # ローカル開発用 Postgres
├── .env.example                # 環境変数テンプレート
├── .gitignore
├── Makefile                    # よく使うコマンドのショートカット
├── sqlc.yaml                   # sqlc 設定
│
├── cmd/                        # エントリポイント（各バッチ独立バイナリ）
│   ├── jquants-fetch/          # J-Quants 株価・財務取得
│   ├── tdnet-fetch/            # TDnet 開示取得
│   ├── update-watchlist/       # 監視銘柄更新（週次）
│   ├── summarize/              # 開示要約（Gemini 呼び出し）
│   ├── notify-daily/           # 日次レポート Discord 送信
│   ├── import-sbi/             # SBI CSV インポート
│   └── backup/                 # DB バックアップ
│
├── internal/                   # Go 内部パッケージ
│   ├── db/                     # sqlc 生成コード（手書き禁止）
│   ├── jquants/                # J-Quants API クライアント
│   ├── tdnet/                  # TDnet クライアント
│   ├── gemini/                 # Gemini API クライアント
│   ├── discord/                # Discord Webhook 送信
│   ├── sbi/                    # SBI CSV パーサ
│   ├── config/                 # 環境変数読み込み
│   └── logger/                 # slog セットアップ
│
├── migrations/                 # DB マイグレーション
│   ├── 000001_init.up.sql
│   ├── 000001_init.down.sql
│   └── ...
│
├── queries/                    # sqlc 用 SQL
│   ├── companies.sql
│   ├── disclosures.sql
│   └── ...
│
├── scripts/                    # Python ヘルパー（必要時のみ）
│   ├── requirements.txt
│   └── parse_xbrl.py
│
├── deploy/                     # 本番デプロイ用
│   ├── systemd/                # *.service / *.timer ファイル
│   └── install.sh              # VPS 初期セットアップスクリプト
│
└── web/                        # Next.js フロントエンド（将来）
    ├── app/
    ├── package.json
    └── ...
```

### 各ディレクトリの責務

- `cmd/*/main.go`：1 回実行して終わるシンプルなバッチ。常駐プロセスにしない。systemd timer で起動される前提。
- `internal/`：再利用可能なロジック。テスト書きやすい単位で分割。
- `migrations/`：スキーマ変更は必ずここに追加。直接 DB を変更しない。
- `queries/`：sqlc が読む SQL ファイル。手書き SQL の唯一の置き場所。
- `scripts/`：Python の出番がきたら追加。最初は空でよい。

---

## DB スキーマ方針

### マスタ系

- `companies` - 銘柄マスタ（コード、名称、業種、市場区分など）
- `daily_quotes` - 日次株価四本値（J-Quants API から取得）
- `financial_statements` - 財務情報（J-Quants API から取得）

### 開示系

- `tdnet_disclosures` - TDnet 開示（タイトル・URL・カテゴリ・要約）
- `disclosure_categories` - 開示種別マスタ（業績修正・M&A・配当など）

### 監視系

- `watchlist` - 監視銘柄（時価総額上位200社、週次更新）
- `holdings` - 保有銘柄（手動メンテ、3〜5銘柄想定）

### トレード系

- `trades` - 取引記録（SBI CSV インポート + 手動補完）
- `positions` - ポジション（buy/sell ペアで自動構成）
- `position_screenshots` - スクショ（R2/Drive の URL を保持）
- `journal_entries` - 自由記述の日誌
- `import_batches` - CSV インポート履歴

### 運用系

- `notification_logs` - Discord 送信履歴（重複送信防止）
- `job_runs` - バッチ実行履歴（成功/失敗、所要時間）

### 設計原則

- 主キーは `BIGSERIAL`（`UUID` は使わない、必要性が出たら検討）
- タイムスタンプは `TIMESTAMPTZ`、すべて `created_at` `updated_at` を持たせる
- 銘柄コードは `VARCHAR(10)`（4桁の数字 + 末尾0想定）
- 金額は `DECIMAL(12,2)` 以上の精度で（`FLOAT` 禁止）
- 削除は基本論理削除（`deleted_at`）、開示データなど消す必要のないものは物理保持
- インデックスは検索用途に応じて明示的に張る（よく使うのは `(company_code, disclosed_at DESC)` など）

### マイグレーション運用

- 新しいテーブル・カラム追加は必ず `migrations/` に新ファイルを追加
- `up.sql` と `down.sql` を必ずペアで作る
- 既存マイグレーションファイルの編集は禁止
- 命名：`{連番6桁}_{snake_case説明}.up.sql`
- ローカルでは `make migrate-up` / `make migrate-down`

---

## 外部 API・サービス

### J-Quants

- プラン：**Light**（月1,650円、過去2年分）
- 認証：リフレッシュトークン → ID トークン取得 → API 呼び出し
- レート制限：プランごとに 1日 / 1分 の制限あり、必ず守る
- リトライ：5xx と 429 は exponential backoff で再試行
- ID トークンは有効期限24時間、キャッシュして使い回す

### TDnet

- 公式 API なし、本家サイト or release.tdnet.info を参照
- 過去データは **31日間しか公開されない**ので、初回取得後は自前で蓄積
- スクレイピング時は適切な間隔（最低1秒）を空ける
- 種別コード（業績修正・M&A 等）でフィルタしてから保存

### Gemini API

- モデル：`gemini-2.0-flash`（速度・コスト優先）
- File API：PDF 直接アップロード可、24時間で自動削除
- レート制限：無料枠（1日1500回、開発・検証用）/ 有料従量
- プロンプトは `internal/gemini/prompts.go` に集約

### Discord

- Webhook URL は環境変数で管理（コミット禁止）
- embed 形式で送信（タイトル・色・フィールド・タイムスタンプ）
- 1メッセージ最大2000文字、2000超は分割送信
- レート制限（30回/60秒）に注意

### SBI 証券 CSV

- 文字コード：**Shift-JIS**（UTF-8 ではない）
- 国内株式・現物のみ対応（信用取引・米国株は将来対応）
- 列名は日本語（"約定日", "銘柄コード", "売買区分" など）
- 同一日同一銘柄で複数行に分かれる場合あり、合算注意

---

## スケジュール

systemd timer で以下を実行：

| ジョブ | 頻度 | 実行時刻 | 備考 |
|---|---|---|---|
| `jquants-fetch` | 平日のみ | 19:00 JST | 当日株価・財務 |
| `tdnet-fetch` | 平日のみ | 9:00〜18:00 / 15分毎 | 開示の差分取得 |
| `update-watchlist` | 週次 | 月曜 06:00 JST | 時価総額上位200社 |
| `summarize` | 平日のみ | 06:30 JST | 前日の重要開示を要約 |
| `notify-daily` | 平日のみ | 07:00 JST | Discord にレポート送信 |
| `backup` | 日次 | 03:00 JST | pg_dump → Google Drive |

### 重要な原則

- **冪等性**：同じバッチを2回走らせても結果が変わらないこと（INSERT は ON CONFLICT、UPDATE は冪等な条件）
- **失敗時はロールバック可能に**：トランザクション境界を意識
- **ログを十分に**：成功時も件数等を slog で出力、journalctl で追える状態に
- **失敗時は Discord 通知**：別チャンネル（`#briefberg-errors` 等）に送る

---

## 命名規約

### Go

- パッケージ名：小文字、短く（`jquants`, `tdnet`, `gemini`）
- ファイル名：snake_case（`fetch_quotes.go`, `parse_csv.go`）
- 関数・型：CamelCase（公開）/ camelCase（非公開）
- 定数：CamelCase または ALL_CAPS（一貫していれば可、慣習に従う）
- 環境変数：UPPER_SNAKE_CASE、prefix なし（`GEMINI_API_KEY` など）
  - prefix `BRIEFBERG_` や `BB_` は付けない
  - ただし汎用名（`API_KEY` 等）は避け、サービス名を含める

### DB

- テーブル名：snake_case、複数形（`disclosures`, `trades`）
- カラム名：snake_case（`company_code`, `disclosed_at`）
- インデックス名：`idx_{table}_{columns}`（`idx_disclosures_company`）
- 外部キー名：`fk_{table}_{ref_table}`

### Git

- ブランチ名：`feature/{snake_case}` `fix/{snake_case}` `chore/{snake_case}`
- 例：`feature/jquants-client`、`fix/tdnet-parse-error`

### ファイル名（その他）

- ドキュメント：`UPPER_CASE.md`（README, CLAUDE 等）
- 設定：`kebab-case.yaml` or 慣習に従う

---

## コーディング規約

### Go 全般

- `gofmt` / `goimports` でフォーマット必須
- `go vet` 通すこと
- `golangci-lint` 推奨（CI ではなくローカルで）
- パッケージ間循環依存は禁止
- インターフェースは利用側で定義（プロバイダ側で巨大インターフェース作らない）

### エラーハンドリング

- `if err != nil` を省略しない
- エラーは context を付けて返す：`fmt.Errorf("fetch quotes: %w", err)`
- 無視してよいエラーは `_ = closer.Close()` のように明示
- `panic` は使わない（init 内のプログラミングエラー除く）
- 業務ロジック上のエラーは型として定義（`ErrTokenExpired` 等）

### ロギング

- `log/slog` を使用、JSON ハンドラ設定
- ログレベル：DEBUG / INFO / WARN / ERROR
- バッチ開始・終了は INFO で件数等を出す
- リトライ発生時は WARN
- 致命的エラーは ERROR（ただし `os.Exit(1)` で終了）
- センシティブ情報（API キー、トークン）はログに出さない

### コンテキスト

- HTTP / DB / 外部 API 呼び出しは必ず `context.Context` を引数に取る
- `context.Background()` は `main()` でのみ使う
- タイムアウトは外部 API 呼び出しごとに必ず設定

### DB アクセス

- **生 SQL は `queries/` の sqlc ファイルにのみ書く**
- アプリケーションコードに SQL 文字列を埋め込まない
- トランザクションは `pgx.BeginTx` でラップ、`defer tx.Rollback(ctx)` 必須
- N+1 を避ける（バルク取得を優先）

### HTTP クライアント

- グローバル `http.Client` を使い回す（コネクション再利用）
- タイムアウトは必ず設定（30秒〜60秒目安）
- リトライは backoff/v4 で exponential、最大3回まで
- 5xx と 429 のみリトライ、4xx は即エラー

### 設定

- 環境変数は `internal/config/config.go` で一元管理
- `caarlos0/env` で構造体にロード
- 起動時にバリデーション、必須項目欠落で即終了
- ローカルは `.env` ファイル（godotenv で読み込み）、本番は systemd Environment

### ディレクトリ越境

- `cmd/*` は `internal/*` を呼ぶ
- `internal/*` は他の `internal/*` を呼ぶ（循環NG）
- `internal/db` は手書き禁止（sqlc 生成のみ）

---

## Git 運用

### ブランチ戦略

- `main`：常にデプロイ可能な状態
- `feature/*`、`fix/*`、`chore/*`：作業ブランチ
- main への直接 push 禁止、必ず PR 経由
- PR は自分でレビュー（self-review）してマージ

### コミットメッセージ

**Conventional Commits** に従う：

```
<type>(<scope>): <subject>

<body>

<footer>
```

- type：`feat` / `fix` / `docs` / `style` / `refactor` / `test` / `chore` / `perf`
- scope：影響範囲（`jquants`, `tdnet`, `db` など、任意）
- subject：50字以内、現在形、語尾なし
- body：必要なら理由・背景（72字で改行）
- footer：Breaking Change や Issue 番号

例：
```
feat(jquants): add daily quotes fetcher

Implements paginated fetch from /prices/daily_quotes endpoint.
Caches ID token in memory with 24h TTL.
```

### マージ戦略

- Squash merge を基本とする（履歴をきれいに保つ）
- マージ後はブランチ削除

---

## テスト方針

- **すべての `internal/` パッケージに unit test を書く**
- ファイル名：`*_test.go`、同一パッケージ内に配置
- テストランナー：標準の `go test`
- テーブル駆動テストを推奨
- 外部依存（HTTP、DB）はインターフェースでモック可能に
- カバレッジ目標は明示しないが、主要ロジックは必ずテスト
- E2E テストは Phase 後半まで保留、まずは unit test 重視
- DB を使うテストは Docker の Postgres を使う（テスト前に migration 適用）

### モック方針

- インターフェースは利用側パッケージで定義
- モックは手書き（gomock 等は使わない、規模が小さいので）
- HTTP モックは `httptest.NewServer` を活用

---

## 禁止事項・注意事項

### 絶対にやらないこと

- **API キー・トークンを git にコミットする**
  `.env` は `.gitignore` 必須、`.env.example` のみコミット
- **`internal/db/` を手書きで編集する**
  必ず `sqlc generate` で再生成
- **既存の migration ファイルを編集する**
  変更が必要なら新しい migration を追加
- **本番 DB に直接 SQL を流す**
  必ず migration 経由で
- **TDnet を高頻度でスクレイピングする**
  最低1秒間隔、1日数千リクエストを超えない
- **Gemini に PII やトークンを送る**
  プロンプトレビューを習慣化
- **panic を使う**
  プログラミングエラー以外でクラッシュさせない

### 注意してほしいこと

- 銘柄コードは「7203」「7203 0」のような揺れがある、4桁正規化を徹底
- TDnet の時刻は JST、J-Quants も JST、混乱しないよう全部 JST で統一
- 浮動小数点で金額計算しない（`DECIMAL` / `decimal.Decimal` を使う）
- ループ内で goroutine 起動するときは並列度を制限（`semaphore` 推奨）
- 過去データの一括投入は `ON CONFLICT DO UPDATE` で冪等に

### Claude Code への指示

- **コードは小さく、関数は短く**
- **不要な抽象化をしない**（YAGNI）
- **ライブラリ追加は必要最小限**、目的を `go.mod` のコメントで残せるとよい
- **テストを先に書くか、コードと同時に書く**
- **質問があれば PR 着手前に確認**

---

## 開発フェーズ

進行順の目安。Phase 1 まではローカル開発、Phase 2 以降で VPS デプロイ。

### Phase 0：基盤

- [ ] リポジトリ作成、Go モジュール初期化
- [ ] `docker-compose.yml` でローカル Postgres 起動
- [ ] golang-migrate 導入、初回 migration 作成
- [ ] sqlc 導入、雛形動作確認
- [ ] `.env.example` と `internal/config` 作成
- [ ] slog セットアップ
- [ ] Makefile に `migrate-up` `migrate-down` `sqlc` `test` `lint` を整備
- [ ] J-Quants Light 契約、Gemini API キー取得、Discord Webhook 作成

### Phase 1：データ基盤と通知（GW 中目標）

- [ ] J-Quants 認証フロー（リフレッシュトークン管理）
- [ ] 上場銘柄一覧取得 → `companies` テーブル
- [ ] 日次株価取得 → `daily_quotes`
- [ ] 財務情報取得 → `financial_statements`
- [ ] 過去2年分の初期投入スクリプト
- [ ] 時価総額計算 → `watchlist` 上位200社
- [ ] TDnet 取得 → `tdnet_disclosures`
- [ ] Gemini 要約パイプライン
- [ ] Discord 日次レポート送信
- [ ] バックアップ（rclone + Google Drive）

### Phase 2：VPS デプロイ

- [ ] VPS 初期セットアップ（Postgres、ufw、fail2ban、SSL 証明書）
- [ ] systemd timer / service ファイル作成
- [ ] 本番用 `.env` 配置
- [ ] ローカル DB → 本番 DB へデータ移送
- [ ] 動作確認（数日間 Discord 通知の品質確認）

### Phase 3：閲覧 UI（Vercel + Next.js）

- [ ] Next.js プロジェクト初期化
- [ ] DB 接続（VPS の Postgres へ SELECT 専用ロールで）
- [ ] 開示一覧画面（保有・監視銘柄）
- [ ] 銘柄詳細画面（過去開示、TradingView Widget）
- [ ] Cloudflare Access 認証

### Phase 4：日誌機能

- [ ] `trades` `positions` `position_screenshots` 実装
- [ ] スマホからのスクショアップロード（R2 連携）
- [ ] スクショへのマーカー描画 UI（タップで位置指定）
- [ ] 日誌一覧・詳細画面

### Phase 5：SBI CSV インポート

- [ ] PC ブラウザからの CSV アップロード UI
- [ ] Shift-JIS パーサ
- [ ] スクショとの自動マッチング（銘柄 + 時刻近傍）
- [ ] AI thesis 推測（Gemini に投げて売買理由候補を提示）

### Phase 6：振り返り強化

- [ ] 月次自動レビュー（Gemini）
- [ ] タグ別パフォーマンス集計
- [ ] 認知バイアス指摘機能

---

## 補足：開発環境の前提

ローカル開発時は以下を想定：

- macOS / Linux（Windows は WSL2 推奨）
- Go 最新安定版
- Docker Desktop or Colima
- Node.js LTS（フロント開発時）
- Python 3.11+（XBRL 等が必要になったら）
- VS Code または Cursor + Go 拡張
- Claude Code

ローカルの Postgres は Docker で起動：

```bash
docker compose up -d
```

接続先は `.env` の `DATABASE_URL` で指定。例：

```
DATABASE_URL=postgres://postgres:dev@localhost:5432/briefberg?sslmode=disable
```

---

## 質問・不明点

実装中に判断に迷ったら以下を優先：

1. このドキュメントを最優先
2. Go 公式の慣習（Effective Go、Code Review Comments）
3. プロジェクトオーナーに質問

「とりあえず動くもの」より「**シンプルで読みやすく、後から変更しやすい**」を重視。

---

最終更新：2026-05-01