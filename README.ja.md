<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-334155?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-334155?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-1d40bc?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-334155?style=flat-square" alt="한국어"></a>
</p>

# Mailwoman Python スターター

[`mailwoman-client`](https://pypi.org/project/mailwoman-client/)、[`uv`](https://docs.astral.sh/uv/)、および [`ghcr.io/sister-software/mailwoman`](https://github.com/sister-software/mailwoman) コンテナイメージを使用する Python アプリケーション向けの [Copier](https://copier.readthedocs.io/) スターターテンプレートです。

## プロジェクトの作成

```sh
uvx copier copy gh:mailwoman/python-starter my-app
cd my-app
uv sync
uv run python src/example.py
```

生成された `src/example.py` は、ローカルサーバーの構築なしで Mailwoman がホストする Photon トライアルエンドポイントに対してオートコンプリートクエリを即座に実行し、`docker compose up -d` が起動している場合はローカルの Mailwoman コンテナに対して `/parse`、`/geocode`、および `/batch` を呼び出します。

## テンプレートが生成するファイル

- `pyproject.toml`: PyPI の `mailwoman-client` に依存し、`uv` 向けに構成された Python 3.10+ プロジェクト。
- `docker-compose.yml`: `ghcr.io/sister-software/mailwoman` を実行（`platform: linux/amd64`、読み取り専用の `/data:ro` マウント、`/health` プローブ、`MAILWOMAN_DATA_POLICY`）。
- `src/example.py`: `PhotonClient.hosted()` と `MailwomanClient`（`/parse`、`/geocode`、`/batch`）の型付きクライアント使用例。
- `.env.example`、`.gitignore`、`README.md`、および `LICENSE`。

## テンプレートオプション

| プロンプト | デフォルト | 説明 |
| --- | --- | --- |
| `project_name` | `my-mailwoman-app` | `pyproject.toml` と `README.md` に使用するプロジェクト名 |
| `mailwoman_version` | `latest` | `ghcr.io/sister-software/mailwoman` のコンテナタグ |
| `mailwoman_port` | `9895` | コンテナポート `9895` にマッピングされる localhost ポート |
| `data_policy` | `standard` | `MAILWOMAN_DATA_POLICY` のデフォルト値 |
| `author_name` | `Mailwoman User` | `pyproject.toml` と `LICENSE` に使用する作成者名 |

`--defaults` を指定すると、すべてのデフォルト値を非対話的に受け入れられます。

```sh
uvx copier copy --defaults gh:mailwoman/python-starter my-app
```

## ライセンス

このテンプレートリポジトリおよび生成されるボイラープレートは MIT License の下でライセンスされています（[LICENSE](./LICENSE) を参照）。

Mailwoman サーバーのコンテナイメージ（`ghcr.io/sister-software/mailwoman`）および `mailwoman-client` パッケージは、`AGPL-3.0-only OR LicenseRef-Commercial` のデュアルライセンスで提供されています。ライセンス条項の詳細は [`sister-software/mailwoman`](https://github.com/sister-software/mailwoman) を参照してください。
