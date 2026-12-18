<p align="center">
  <a href="./README.md"><img src="https://mailwoman.post/img/badges/lang-en-inactive.svg" alt="English"></a>
  <a href="./README.de.md"><img src="https://mailwoman.post/img/badges/lang-de-inactive.svg" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://mailwoman.post/img/badges/lang-es-inactive.svg" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://mailwoman.post/img/badges/lang-fr-inactive.svg" alt="Français"></a>
  <a href="./README.it.md"><img src="https://mailwoman.post/img/badges/lang-it-inactive.svg" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://mailwoman.post/img/badges/lang-pt-BR-active.svg" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://mailwoman.post/img/badges/lang-ar-inactive.svg" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hans-inactive.svg" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hant-inactive.svg" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://mailwoman.post/img/badges/lang-ja-inactive.svg" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://mailwoman.post/img/badges/lang-ko-inactive.svg" alt="한국어"></a>
</p>

# Mailwoman Python Starter

Modelo inicial do [Copier](https://copier.readthedocs.io/) para aplicações Python que utilizam [`mailwoman-client`](https://pypi.org/project/mailwoman-client/), [`uv`](https://docs.astral.sh/uv/) e a imagem de contêiner [`ghcr.io/sister-software/mailwoman`](https://github.com/sister-software/mailwoman).

## Criar um projeto

```sh
uvx copier copy gh:mailwoman/python-starter my-app
cd my-app
uv sync
uv run python src/example.py
```

O arquivo gerado `src/example.py` executa imediatamente uma consulta de autocompletar contra o endpoint de teste hospedado do Photon do Mailwoman sem nenhuma configuração de servidor local e, em seguida, chama `/parse`, `/geocode` e `/batch` no contêiner local do Mailwoman quando `docker compose up -d` estiver em execução.

## O que o modelo gera

- `pyproject.toml`: Projeto Python 3.10+ configurado para `uv` com dependência de `mailwoman-client` via PyPI.
- `docker-compose.yml`: Executa `ghcr.io/sister-software/mailwoman` (`platform: linux/amd64`, montagem somente leitura `/data:ro`, verificação `/health`, `MAILWOMAN_DATA_POLICY`).
- `src/example.py`: Uso tipado de `PhotonClient.hosted()` e `MailwomanClient` (`/parse`, `/geocode`, `/batch`).
- `.env.example`, `.gitignore`, `README.md` e `LICENSE`.

## Opções do modelo

| Parâmetro | Padrão | Descrição |
| --- | --- | --- |
| `project_name` | `my-mailwoman-app` | Nome do projeto para `pyproject.toml` e `README.md` |
| `mailwoman_version` | `latest` | Tag do contêiner para `ghcr.io/sister-software/mailwoman` |
| `mailwoman_port` | `9895` | Porta em localhost mapeada para a porta `9895` do contêiner |
| `data_policy` | `standard` | Valor padrão de `MAILWOMAN_DATA_POLICY` |
| `author_name` | `Mailwoman User` | Nome do autor para `pyproject.toml` e `LICENSE` |

Passe `--defaults` para aceitar todos os padrões de forma não interativa:

```sh
uvx copier copy --defaults gh:mailwoman/python-starter my-app
```

## Licença

Este repositório de modelo e o boilerplate que ele gera são licenciados sob a MIT License (veja [LICENSE](./LICENSE)).

A imagem de contêiner do servidor Mailwoman (`ghcr.io/sister-software/mailwoman`) e o pacote `mailwoman-client` têm licença dupla sob `AGPL-3.0-only OR LicenseRef-Commercial`. Veja [`sister-software/mailwoman`](https://github.com/sister-software/mailwoman) para os termos completos de licenciamento.
