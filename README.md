# app-tategaki

ウェブ小説を縦書きで読むための自宅運用型リーダーです。
小説データ、しおり、履歴、ログを指定した保存先へ置けます。

## Node.jsのセキュリティ更新

2026年10月21日の脆弱性修正に対応し、Docker内のNode.jsを24.22.1に固定しています。
Playwrightのブラウザ環境を維持し、同梱されている旧Node.jsは使用しません。
既存環境への反映は `docker compose --env-file .env.local up -d --build app` で行います。
起動後は `docker compose --env-file .env.local exec app node --version` と `/health` を確認してください。

## 使い方

```bash
cp .env.example .env.local
./scripts/init-data-dirs.sh
docker compose --env-file .env.local up -d --build
```

ブラウザで開く画面:

- `http://localhost:3000`

### LAN 内の予備アドレスを用意する

通常は Traefik がホスト内の `127.0.0.1:3000` に転送します。
LAN から直接開く予備経路が必要な場合は、サービス配下の
`compose.override.yaml` でホストのLANアドレスにもポートを追加します。
例のアドレスを実際の LAN アドレスに置き換えてください。

```yaml
services:
  app:
    ports:
      - "192.0.2.10:3000:3000"
```

この追加設定は `.git/info/exclude` に登録し、ホスト側で管理します。
起動前に `docker compose --env-file .env.local config --quiet` で確認できます。

## 変更する値

`.env.example` は公開用の見本です。実際の値は `.env.local` に書きます。

- `HOST_DATA_DIR`: 小説データや履歴を保存する場所です。
- `APP_BIND_ADDRESS`: 既定の `127.0.0.1` のまま使い、アプリをホスト外部へ
  直接公開しません。
- `APP_PORT`: ブラウザから開くポートです。他サービスと重なるときだけ変えます。
- `CRAWL_INTERVAL_MS`: 定期巡回の間隔です。短くしすぎないようにします。
- `REQUEST_DELAY_MS`: 外部サイトへアクセスする間隔です。短くしすぎないようにします。
- `APP_TATEGAKI__...`: 親リポジトリからまとめて設定するときに使います。

## 機能

- 小説家になろう、カクヨム、ノクターンノベルズの作品をローカル保存
- ノクターンは18歳以上向け。`https://novel18.syosetu.com/n1234ab/` 形式の作品URL（各話URLも可）を登録する。取得時に年齢確認が表示された場合は公式の入場ボタンで進み、同じブラウザセッション内でCookieを保持する。
- ノクターンの更新確認には[なろうR18小説API](https://dev.syosetu.com/xman/api/)を使用し、目次・本文は作品ページから取得する。APIが利用できない場合はページ取得に切り替える。
- ブラウザで縦書き読書
- お気に入りリスト
- しおりと読書位置の同期。別端末から栞または履歴を選んで再開
- 読書画面の文字サイズと行間をそれぞれ4段階で変更
- 定期巡回

## データ

公開リポジトリに上げるもの:

- `compose.yaml`
- `.env.example`
- `scripts/`
- `public/`
- `src/`
- `README.md`

公開リポジトリに上げないもの:

- `.env.local`、ホスト固有の `compose.override.yaml`
- `data/favs/`
- `data/novels/`
- `data/logs/`
- `data/users/`

## ローカル開発

```bash
npm ci
npx playwright install chromium
npm run dev
npm test
```

## 補助スクリプト

孤立データを確認します。

```bash
DATA_DIR=./data node check_orphans.js
```

テスト用リストを掃除します。

```bash
LIST_ID=list_123 DATA_DIR=./data node cleanup_test_list.js
```

## 補足

- リバースプロキシ連携は親リポジトリ側の設定で扱います。
- 旧環境のデータが残っている場合は、`HOST_DATA_DIR` に指定する保存先へ移してから起動します。
