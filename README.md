# Mailwoman Python Starter

[Copier](https://copier.readthedocs.io/) starter template for Python applications using [`mailwoman-client`](https://pypi.org/project/mailwoman-client/), [`uv`](https://docs.astral.sh/uv/), and the [`ghcr.io/sister-software/mailwoman`](https://github.com/sister-software/mailwoman) container image.

## Create a project

```sh
uvx copier copy gh:mailwoman/python-starter my-app
cd my-app
uv sync
uv run python src/example.py
```

The generated `src/example.py` runs an autocomplete query against Mailwoman's hosted Photon trial endpoint immediately with no local server setup, then calls `/v1/parse`, `/v1/geocode`, and `/v1/batch` against the local Mailwoman container when `docker compose up -d` is running.

## What the template generates

- `pyproject.toml`: Python 3.10+ project configured for `uv` depending on `mailwoman-client` from PyPI.
- `docker-compose.yml`: Runs `ghcr.io/sister-software/mailwoman` (`platform: linux/amd64`, read-only `/data:ro` mount, `/health` probe, `MAILWOMAN_REFUSE_OBLIGATIONS`).
- `src/example.py`: Typed client usage for `PhotonClient.hosted()` and `MailwomanClient` (`/v1/parse`, `/v1/geocode`, `/v1/batch`).
- `.env.example`, `.gitignore`, `README.md`, and `LICENSE`.

## Template options

| Prompt | Default | Description |
| --- | --- | --- |
| `project_name` | `my-mailwoman-app` | Project name for `pyproject.toml` and `README.md` |
| `mailwoman_version` | `12.6.0` | Container tag for `ghcr.io/sister-software/mailwoman` |
| `mailwoman_port` | `3000` | Localhost port mapped to container port `3000` |
| `refuse_obligations` | `share-alike` | Default `MAILWOMAN_REFUSE_OBLIGATIONS` value |
| `author_name` | `Mailwoman User` | Author name for `pyproject.toml` and `LICENSE` |

Pass `--defaults` to accept all defaults non-interactively:

```sh
uvx copier copy --defaults gh:mailwoman/python-starter my-app
```

## License

This template repository and the boilerplate it generates are licensed under the MIT License (see [LICENSE](./LICENSE)).

The Mailwoman server container image (`ghcr.io/sister-software/mailwoman`) and the `mailwoman-client` package are dual-licensed under `AGPL-3.0-only OR LicenseRef-Commercial`. See [`sister-software/mailwoman`](https://github.com/sister-software/mailwoman) for full licensing terms.
