<p align="center">
  <a href="./README.md"><img src="https://mailwoman.post/img/badges/lang-en-active.svg" alt="English"></a>
  <a href="./README.de.md"><img src="https://mailwoman.post/img/badges/lang-de-inactive.svg" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://mailwoman.post/img/badges/lang-es-inactive.svg" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://mailwoman.post/img/badges/lang-fr-inactive.svg" alt="Français"></a>
  <a href="./README.it.md"><img src="https://mailwoman.post/img/badges/lang-it-inactive.svg" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://mailwoman.post/img/badges/lang-pt-BR-inactive.svg" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://mailwoman.post/img/badges/lang-ar-inactive.svg" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hans-inactive.svg" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hant-inactive.svg" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://mailwoman.post/img/badges/lang-ja-inactive.svg" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://mailwoman.post/img/badges/lang-ko-inactive.svg" alt="한국어"></a>
</p>

# Mailwoman Python Starter

[Copier](https://copier.readthedocs.io/) starter template for Python applications using [`mailwoman-client`](https://pypi.org/project/mailwoman-client/), [`uv`](https://docs.astral.sh/uv/), and the [`ghcr.io/sister-software/mailwoman`](https://github.com/sister-software/mailwoman) container image.

## Create a project

```sh
uvx copier copy gh:mailwoman/python-starter my-app
cd my-app
uv sync
uv run python src/example.py
```

The generated `src/example.py` runs an autocomplete query against Mailwoman's hosted Photon trial endpoint immediately with no local server setup, then calls `/parse`, `/geocode`, and `/batch` against the local Mailwoman container when `docker compose up -d` is running.

## What the template generates

- `pyproject.toml`: Python 3.10+ project configured for `uv` depending on `mailwoman-client` from PyPI.
- `docker-compose.yml`: Runs `ghcr.io/sister-software/mailwoman` (`platform: linux/amd64`, read-only `/data:ro` mount, `/health` probe, `MAILWOMAN_DATA_POLICY`).
- `src/example.py`: Typed client usage for `PhotonClient.hosted()` and `MailwomanClient` (`/parse`, `/geocode`, `/batch`).
- `.env.example`, `.gitignore`, `README.md`, and `LICENSE`.

## Template options

| Prompt | Default | Description |
| --- | --- | --- |
| `project_name` | `my-mailwoman-app` | Project name for `pyproject.toml` and `README.md` |
| `mailwoman_version` | `latest` | Container tag for `ghcr.io/sister-software/mailwoman` |
| `mailwoman_port` | `9895` | Localhost port mapped to container port `9895` |
| `data_policy` | `standard` | Default `MAILWOMAN_DATA_POLICY` value |
| `author_name` | `Mailwoman User` | Author name for `pyproject.toml` and `LICENSE` |

Pass `--defaults` to accept all defaults non-interactively:

```sh
uvx copier copy --defaults gh:mailwoman/python-starter my-app
```

## License

This template repository and the boilerplate it generates are licensed under the MIT License (see [LICENSE](./LICENSE)).

The Mailwoman server container image (`ghcr.io/sister-software/mailwoman`) and the `mailwoman-client` package are dual-licensed under `AGPL-3.0-only OR LicenseRef-Commercial`. See [`sister-software/mailwoman`](https://github.com/sister-software/mailwoman) for full licensing terms.
