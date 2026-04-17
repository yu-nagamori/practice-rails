# Rails

## 起動
```
docker compose up -d --build
docker compose run --rm web bin/rails db:create db:migrate
```

(http://localhost:3000/)

##  CQRSアーキテクチャ学習用
```
├── app
│   ├── assets         # CSS/JS/画像などのフロントエンドアセット（Propshaft/Sprocketsで配信）
│   ├── commands       # 書き込み系のビジネス処理（作成・更新・削除）をまとめるCommandオブジェクト（CQRS）
│   ├── controllers    # HTTPリクエストを受け、適切なusecase/commandへ委譲しレスポンスを返す
│   ├── helpers        # View専用のヘルパーメソッド（整形・表示ロジック）
│   ├── jobs           # Active Job経由で非同期実行されるバックグラウンド処理（solid_queue等）
│   ├── mailers        # Action Mailerによるメール送信ロジックとテンプレート呼び出し
│   ├── models         # Active Recordモデル。DBスキーマとの対応・基本的なバリデーション・関連定義
│   ├── queries        # 読み取り専用のクエリロジック（複雑な検索・集計）をカプセル化するQueryオブジェクト（CQRS）
│   ├── usecases       # アプリケーションのユースケース（業務ユニット）。複数モデルやcommand/queryを束ねる
│   └── views          # ERB/Turboテンプレート。HTML/Turbo Streamのレンダリング
```
