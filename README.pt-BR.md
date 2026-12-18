<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-1d40bc?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-334155?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-334155?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-334155?style=flat-square" alt="한국어"></a>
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
