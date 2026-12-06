> [!IMPORTANT]
> **このリポジトリはアーカイブ（読み取り専用）されています。**
>
> `pgextwin` における `odbc_fdw` の Windows x64 向け最新バイナリ配布およびビルド管理は、中央リポジトリへ移行しました。今後の最新版取得・お問い合わせは以下の移行先をご利用ください。
>
> - **カタログサイト（日本語）**: https://pgextwin.github.io/catalog/ja/
> - **カタログサイト（English）**: https://pgextwin.github.io/catalog/en/
> - **中央リポジトリ**: https://github.com/pgextwin/build
> - **最新バイナリ（中央 Releases）**: https://github.com/pgextwin/build/releases （タグ形式: `odbc_fdw/v<ver>-windows.<n>`）
> - **Windows CLI 配布元**: https://github.com/pgextwin/catalog/releases
> - **不具合報告・お問い合わせ窓口**: https://github.com/pgextwin/build/issues
>
> ※本リポジトリの過去の Release 資産・タグ・ソース履歴は、履歴参照およびライセンス・署名監査証跡の保全のため読み取り専用で残存しています。新規インストール・更新には上記の中央 Releases またはカタログサイトをご利用ください。

# odbc_fdw on Windows

This repository builds [CARTO's odbc_fdw](https://github.com/CartoDB/odbc_fdw)
with MSVC for PostgreSQL 15, 16, 17, and 18 on Windows x64. It pins
[PR #143](https://github.com/CartoDB/odbc_fdw/pull/143) at
`dfb157dbf75c41381687608caf8fd35e2f973493`, based on upstream tag
`0.5.2.3` with the PostgreSQL 17 planner change. The version reported by
`CREATE EXTENSION odbc_fdw` is `0.5.2`.

The Windows build applies a [pgextwin downstream patch](windows/patches/pg18-compat.patch)
for PostgreSQL 18 and later. It passes `disabled_nodes = 0` to
`create_foreignscan_path`, includes the split EXPLAIN headers, and uses
PostgreSQL's inline `TupleDescAttr` function.

The package contains the DLL, control file, install and upgrade SQL, and the
full [PostgreSQL License](LICENSE). The DLL uses the Windows ODBC Driver
Manager. Install a 64-bit ODBC driver for your target database on the
PostgreSQL host. The CI smoke test uses the runner's Microsoft ODBC driver
and SQL Server LocalDB to read rows through a foreign table.

License evidence for the pinned revision is the [upstream LICENSE](https://github.com/CartoDB/odbc_fdw/blob/dfb157dbf75c41381687608caf8fd35e2f973493/LICENSE),
1,126 bytes with SHA-256 `faf8bd06943733f181eb43eed094b3717470c8a6b2fb8c378628e26a7ef2a2c4`
and Git blob `c56e1e8ea8cbce7630eb88f9515b19c4a38b6b7b`.
