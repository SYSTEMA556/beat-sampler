# Beat Sampler

スマホで使うビートメイク用サンプラー（Android アプリ）。

- 8パッド × 16ステップのシーケンサー（キック・スネアなどは内蔵シンセで発音）
- 曲を読み込み、波形上で区間を選んでテンポに同期ループ
- 区間を8つに刻んでパッドに割り当て（チョップ）

## 中身

- `www/index.html` … アプリ本体（HTML + Web Audio、1ファイル）
- `android/` … Capacitor が生成した Android プロジェクト
- `.github/workflows/build-apk.yml` … main に push すると APK をビルド

## APK の入手

main に push すると GitHub Actions がビルドし、Releases の「最新ビルド（latest）」に `beat-sampler.apk` を置きます。

## ローカルで試す

`www/index.html` をブラウザで開くだけで動きます。
