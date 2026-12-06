> [!IMPORTANT]
> **このリポジトリはアーカイブ（読み取り専用）されています。**
>
> `pgextwin` における `pgtap` の Windows x64 向け最新バイナリ配布およびビルド管理は、中央リポジトリへ移行しました。今後の最新版取得・お問い合わせは以下の移行先をご利用ください。
>
> - **カタログサイト（日本語）**: https://pgextwin.github.io/catalog/ja/
> - **カタログサイト（English）**: https://pgextwin.github.io/catalog/en/
> - **中央リポジトリ**: https://github.com/pgextwin/build
> - **最新バイナリ（中央 Releases）**: https://github.com/pgextwin/build/releases （タグ形式: `pgtap/v<ver>-windows.<n>`）
> - **Windows CLI 配布元**: https://github.com/pgextwin/catalog/releases
> - **不具合報告・お問い合わせ窓口**: https://github.com/pgextwin/build/issues
>
> ※本リポジトリの過去の Release 資産・タグ・ソース履歴は、履歴参照およびライセンス・署名監査証跡の保全のため読み取り専用で残存しています。新規インストール・更新には上記の中央 Releases またはカタログサイトをご利用ください。

# pgTAP — Windows x64 バイナリ

[English](README.md) | 日本語

[pgTAP](https://github.com/theory/pgtap)の**非公式Windows x64バイナリ**です。pgTAPはPostgreSQL内でTAP形式の単体テストを行う拡張機能です。

## ダウンロードと対応環境

[最新の公開Release](https://github.com/pgextwin/pgtap/releases/latest)からダウンロードできます。[過去のReleases](https://github.com/pgextwin/pgtap/releases)も確認できます。PostgreSQL **14〜18**向けの配布状況は[pgextwinカタログ](https://pgextwin.github.io/website/ja/)を参照してください。利用中のPostgreSQLメジャーバージョンに一致するZIPを使用します。PostgreSQL 14のコミュニティサポートは2026年11月12日までです。

## インストール

1. PostgreSQL環境のバックアップを取得し、[上流ドキュメント](https://github.com/theory/pgtap)で必要条件を確認します。
2. 既存ファイルを置き換える前にPostgreSQLを停止し、対応するZIPを展開します。
3. ZIPに含まれるlib/とshare/extension/以下のファイルを、PostgreSQLの同名ディレクトリに配置します。
4. PostgreSQLを起動し、利用するデータベースで`CREATE EXTENSION pgtap;`を実行します。

ダウンロードしたZIPを、Releaseに掲載された`SHA256SUMS.txt`と照合してください。SPDX形式のSBOM、脆弱性レポート、署名付き証明の有無もReleaseで確認できます。本番環境に導入する前に、動作を確認してください。

## 上流プロジェクトとライセンス

使い方と制限事項は[上流のpgTAP](https://github.com/theory/pgtap)を参照してください。pgextwinは独立した非公式配布であり、上流開発元の承認を示すものではありません。ライセンスは配布物に含まれる表記に従います。
