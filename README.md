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

# pgTAP — Windows x64

[日本語](README_ja.md) | English

pgextwin provides **unofficial Windows x64 binaries** for [pgTAP](https://github.com/theory/pgtap). pgTAP provides TAP-compatible database unit tests.

## Download and compatibility

Use the [latest published Release](https://github.com/pgextwin/pgtap/releases/latest) or [all Releases](https://github.com/pgextwin/pgtap/releases). Packages for PostgreSQL **14–18** are listed in the [pgextwin catalog](https://pgextwin.github.io/website/en/). Use only the ZIP matching your PostgreSQL major. PostgreSQL 14 community support ends November 12, 2026; older downloads may remain available.

## Installation

1. Back up the relevant PostgreSQL installation and check the [upstream documentation](https://github.com/theory/pgtap).
2. Stop PostgreSQL before replacing installed files, then extract the ZIP for the matching major.
3. Copy the files under lib/ and share/extension/ (if included) into the corresponding directories of your PostgreSQL installation.
4. Start PostgreSQL and run CREATE EXTENSION pgtap; in the database that needs it.

Verify the ZIP using the Release's SHA256SUMS.txt. Check the Release page for any attached SPDX SBOM, vulnerability report, and signed attestations. Test before production use.

## License and help

Refer to [upstream pgTAP](https://github.com/theory/pgtap) for functionality and limitations. This is an independent community-built package, not an upstream-endorsed Windows distribution. Check the package's license notices.
