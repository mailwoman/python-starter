<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-334155?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-334155?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-1d40bc?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-334155?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-334155?style=flat-square" alt="한국어"></a>
</p>

# Mailwoman Python 启动模板

适用于使用 [`mailwoman-client`](https://pypi.org/project/mailwoman-client/)、[`uv`](https://docs.astral.sh/uv/) 和 [`ghcr.io/sister-software/mailwoman`](https://github.com/sister-software/mailwoman) 容器镜像的 Python 应用的 [Copier](https://copier.readthedocs.io/) 启动模板。

## 创建项目

```sh
uvx copier copy gh:mailwoman/python-starter my-app
cd my-app
uv sync
uv run python src/example.py
```

生成的 `src/example.py` 无需搭建本地服务器，即可立即向 Mailwoman 托管的 Photon 试用端点发起自动补全查询；当 `docker compose up -d` 运行时，还会调用本地 Mailwoman 容器的 `/parse`、`/geocode` 和 `/batch` 端点。

## 模板生成的内容

- `pyproject.toml`：为 `uv` 配置的 Python 3.10+ 项目，依赖来自 PyPI 的 `mailwoman-client`。
- `docker-compose.yml`：运行 `ghcr.io/sister-software/mailwoman`（`platform: linux/amd64`、只读 `/data:ro` 挂载、`/health` 探针、`MAILWOMAN_DATA_POLICY`）。
- `src/example.py`：`PhotonClient.hosted()` 和 `MailwomanClient`（`/parse`、`/geocode`、`/batch`）的强类型客户端示例。
- `.env.example`、`.gitignore`、`README.md` 和 `LICENSE`。

## 模板选项

| 提示项 | 默认值 | 说明 |
| --- | --- | --- |
| `project_name` | `my-mailwoman-app` | 用于 `pyproject.toml` 和 `README.md` 的项目名称 |
| `mailwoman_version` | `latest` | `ghcr.io/sister-software/mailwoman` 的容器标签 |
| `mailwoman_port` | `9895` | 映射到容器端口 `9895` 的本机端口 |
| `data_policy` | `standard` | `MAILWOMAN_DATA_POLICY` 的默认值 |
| `author_name` | `Mailwoman User` | 用于 `pyproject.toml` 和 `LICENSE` 的作者名称 |

传入 `--defaults` 即可非交互式地接受所有默认配置：

```sh
uvx copier copy --defaults gh:mailwoman/python-starter my-app
```

## 许可证

本模板仓库及其生成的样板代码采用 MIT License 许可（参见 [LICENSE](./LICENSE)）。

Mailwoman 服务器容器镜像（`ghcr.io/sister-software/mailwoman`）和 `mailwoman-client` 包采用 `AGPL-3.0-only OR LicenseRef-Commercial` 双重许可。完整许可条款请参见 [`sister-software/mailwoman`](https://github.com/sister-software/mailwoman)。
