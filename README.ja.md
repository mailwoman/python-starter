<p align="center">
  <a href="./README.md"><img src="https://mailwoman.post/img/badges/lang-en-inactive.svg" alt="English"></a>
  <a href="./README.de.md"><img src="https://mailwoman.post/img/badges/lang-de-inactive.svg" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://mailwoman.post/img/badges/lang-es-inactive.svg" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://mailwoman.post/img/badges/lang-fr-inactive.svg" alt="Français"></a>
  <a href="./README.it.md"><img src="https://mailwoman.post/img/badges/lang-it-inactive.svg" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://mailwoman.post/img/badges/lang-pt-BR-inactive.svg" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://mailwoman.post/img/badges/lang-ar-inactive.svg" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hans-inactive.svg" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hant-inactive.svg" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://mailwoman.post/img/badges/lang-ja-active.svg" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://mailwoman.post/img/badges/lang-ko-inactive.svg" alt="한국어"></a>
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
