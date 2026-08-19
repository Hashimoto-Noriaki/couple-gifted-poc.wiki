## 概要

Rails APIにSentryを導入した際、CI上で以下のRequest Specがまれに失敗するという現象が発生しました。

```ruby
it "未処理例外が発生した際にSentryへイベントを送信する" do
  raising_app = ->(_env) { raise "boom" }
  middleware = Sentry::Rails::CaptureExceptions.new(raising_app)

  expect do
    middleware.call(Rack::MockRequest.env_for("/"))
  end.to raise_error("boom")

  expect(sentry_events.size).to eq(1) # ← ここがたまに 2 になって落ちる
  expect(sentry_events.first.exception.values.first.type).to eq("RuntimeError")
end
```

ローカルでは何度実行しても通るのに、CIだと10回に1回くらいの頻度で `expected: 1, got: 2` で落ちる。典型的なflaky testです。本記事ではその原因調査と修正のプロセスをまとめます。

## 環境

- Ruby 3.3 / Rails 8.0（API mode）
- `sentry-ruby` / `sentry-rails`
- `Sentry::TestHelper`（Sentry公式が提供するテスト用モジュール）

## 使っていたテストヘルパー

Sentryは公式にテスト用の仕組み（`Sentry::TestHelper`）を提供しています。これを使うと、Sentryに送られるイベントを実際には送信せず、メモリ上の配列（`sentry_events`）に溜め込んで検証できます。

```ruby
require "sentry/test_helper"

RSpec.configure do |config|
  config.include Sentry::TestHelper, :sentry
  config.before(:each, :sentry) { setup_sentry_test }
  config.after(:each, :sentry) { teardown_sentry_test }
end
```

`setup_sentry_test` を呼ぶと、内部で `Sentry.get_current_client.transport` が `Sentry::DummyTransport` に差し替わります。このダミートランスポートは、Sentryに送られる**あらゆる種類のイベント**を、種別を問わず `events` 配列に積んでいきます。

## 原因

Sentryの初期化設定はこうなっていました。

```ruby
# config/initializers/sentry.rb
Sentry.init do |config|
  config.dsn = ENV["SENTRY_DSN"]
  config.breadcrumbs_logger = [ :active_support_logger, :http_logger ]

  # パフォーマンスモニタリング用にトランザクションを10%サンプリング
  config.traces_sample_rate = 0.1

  config.enabled_environments = %w[production]
end
```

ポイントは `traces_sample_rate = 0.1` です。これは「リクエストをパフォーマンストランザクションとして10%の確率でサンプリングし、Sentryに送る」という設定です。

`Sentry::Rails::CaptureExceptions` ミドルウェアを直接呼び出してリクエストを模擬すると、

1. 例外が発生 → **エラーイベント**が1件記録される
2. リクエスト自体も計測対象になる → 10%の確率で**トランザクションイベント**も記録される

という2種類のイベントが発生しうる状態になっていました。そして `DummyTransport` はイベント種別を区別せず全部 `events` に積むため、運悪くサンプリングに引っかかった実行だけ `sentry_events.size` が `2` になっていたわけです。

`enabled_environments = %w[production]` を設定していたので「テスト環境では送信されないはず」と思い込んでいたのですが、これはSentryへの**実送信**を止める設定であり、`Sentry::TestHelper` が差し込む `DummyTransport` 経由でのイベント記録（テスト用の記録）はこの制御の対象外でした。ここが見落としポイントです。

## 修正

テスト実行中だけ `traces_sample_rate` を `0` にして、トランザクションイベントが一切発生しないようにしました。`setup_sentry_test` はブロックを渡すことでSentryの設定を上書きできます。

```ruby
# spec/support/sentry_test_helper.rb
require "sentry/test_helper"

RSpec.configure do |config|
  config.include Sentry::TestHelper, :sentry
  config.before(:each, :sentry) do
    # traces_sample_rate > 0 だとトランザクションイベントがランダムに events へ
    # 混ざり込みテストが確率的に落ちるため、テスト中は無効化して決定的にする。
    setup_sentry_test { |sentry_config| sentry_config.traces_sample_rate = 0.0 }
  end
  config.after(:each, :sentry) { teardown_sentry_test }
end
```

これでテスト中はトランザクションのサンプリングが完全に無効化され、`sentry_events` にはエラーイベントしか積まれなくなります。

## 動作確認

`--seed` を変えて何度も実行し、確率的な失敗が再現しなくなったことを確認しました。

```bash
for i in $(seq 1 15); do
  bundle exec rspec spec/requests/sentry_error_tracking_spec.rb --seed $i
done
```

修正前は数回に1回失敗していましたが、修正後は15回連続で `2 examples, 0 failures` となりました。

## まとめ

- Sentryの `traces_sample_rate` は「エラー通知」だけでなく「パフォーマンストランザクション」もサンプリング送信する設定
- `Sentry::TestHelper` の `DummyTransport` はイベントの種別を問わず記録するため、両者が混在するテストではカウントがブレる
- `enabled_environments` は実送信の制御であり、`Sentry::TestHelper` によるテスト内記録には影響しない
- flakyなテストを見つけたら「本当にテストが不安定なのか」「アプリ側の非決定的な挙動を拾っているのか」を切り分けることが大事。今回は後者で、原因はパフォーマンスモニタリングのサンプリングだった

同じように `sentry-ruby` を導入していて、CIがたまに落ちるという方の参考になれば幸いです。