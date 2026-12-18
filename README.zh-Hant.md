<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-334155?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-334155?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-1d40bc?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-334155?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-334155?style=flat-square" alt="한국어"></a>
</p>

# Mailwoman Python 啟動範本

適用於使用 [`mailwoman-client`](https://pypi.org/project/mailwoman-client/)、[`uv`](https://docs.astral.sh/uv/) 與 [`ghcr.io/sister-software/mailwoman`](https://github.com/sister-software/mailwoman) 容器映像的 Python 應用程式之 [Copier](https://copier.readthedocs.io/) 啟動範本。

## 建立專案

```sh
uvx copier copy gh:mailwoman/python-starter my-app
cd my-app
uv sync
uv run python src/example.py
```

產生的 `src/example.py` 無須設定本機伺服器，即可立即對 Mailwoman 託管的 Photon 試用端點執行自動完成查詢；當 `docker compose up -d` 正在執行時，還會對本機 Mailwoman 容器呼叫 `/parse`、`/geocode` 與 `/batch`。

## 範本會產生哪些內容

- `pyproject.toml`：為 `uv` 設定的 Python 3.10+ 專案，相依於來自 PyPI 的 `mailwoman-client`。
- `docker-compose.yml`：執行 `ghcr.io/sister-software/mailwoman`（`platform: linux/amd64`、唯讀 `/data:ro` 掛載、`/health` 探針、`MAILWOMAN_DATA_POLICY`）。
- `src/example.py`：`PhotonClient.hosted()` 與 `MailwomanClient`（`/parse`、`/geocode`、`/batch`）的具型別用戶端範例。
- `.env.example`、`.gitignore`、`README.md` 與 `LICENSE`。

## 範本選項

| 提示項目 | 預設值 | 說明 |
| --- | --- | --- |
| `project_name` | `my-mailwoman-app` | 用於 `pyproject.toml` 與 `README.md` 的專案名稱 |
| `mailwoman_version` | `latest` | `ghcr.io/sister-software/mailwoman` 的容器標籤 |
| `mailwoman_port` | `9895` | 對應至容器連接埠 `9895` 的本機連接埠 |
| `data_policy` | `standard` | `MAILWOMAN_DATA_POLICY` 的預設值 |
| `author_name` | `Mailwoman User` | 用於 `pyproject.toml` 與 `LICENSE` 的作者名稱 |

傳入 `--defaults` 即可在非互動模式下接受所有預設值：

```sh
uvx copier copy --defaults gh:mailwoman/python-starter my-app
```

## 授權

本範本儲存庫與其產生的樣板程式碼採用 MIT License 授權（詳見 [LICENSE](./LICENSE)）。

Mailwoman 伺服器容器映像（`ghcr.io/sister-software/mailwoman`）與 `mailwoman-client` 套件採用 `AGPL-3.0-only OR LicenseRef-Commercial` 雙重授權。完整授權條款請參閱 [`sister-software/mailwoman`](https://github.com/sister-software/mailwoman)。
