<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-1d40bc?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-334155?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-334155?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-334155?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-334155?style=flat-square" alt="한국어"></a>
</p>

# Template iniziale Mailwoman per Python

Template iniziale [Copier](https://copier.readthedocs.io/) per applicazioni Python che utilizzano [`mailwoman-client`](https://pypi.org/project/mailwoman-client/), [`uv`](https://docs.astral.sh/uv/) e l'immagine container [`ghcr.io/sister-software/mailwoman`](https://github.com/sister-software/mailwoman).

## Creare un progetto

```sh
uvx copier copy gh:mailwoman/python-starter my-app
cd my-app
uv sync
uv run python src/example.py
```

Il file generato `src/example.py` esegue subito una query di completamento automatico sull'endpoint di prova ospitato Photon di Mailwoman senza configurare alcun server locale, quindi richiama `/parse`, `/geocode` e `/batch` sul container locale Mailwoman quando `docker compose up -d` è in esecuzione.

## Cosa genera il template

- `pyproject.toml`: Progetto Python 3.10+ configurato per `uv` con dipendenza da `mailwoman-client` su PyPI.
- `docker-compose.yml`: Esegue `ghcr.io/sister-software/mailwoman` (`platform: linux/amd64`, mount in sola lettura `/data:ro`, probe `/health`, `MAILWOMAN_DATA_POLICY`).
- `src/example.py`: Utilizzo tipizzato dei client `PhotonClient.hosted()` e `MailwomanClient` (`/parse`, `/geocode`, `/batch`).
- `.env.example`, `.gitignore`, `README.md` e `LICENSE`.

## Opzioni del template

| Parametro | Predefinito | Descrizione |
| --- | --- | --- |
| `project_name` | `my-mailwoman-app` | Nome del progetto per `pyproject.toml` e `README.md` |
| `mailwoman_version` | `latest` | Tag del container per `ghcr.io/sister-software/mailwoman` |
| `mailwoman_port` | `9895` | Porta localhost mappata sulla porta `9895` del container |
| `data_policy` | `standard` | Valore predefinito di `MAILWOMAN_DATA_POLICY` |
| `author_name` | `Mailwoman User` | Nome dell'autore per `pyproject.toml` e `LICENSE` |

Passa `--defaults` per accettare tutti i valori predefiniti in modalità non interattiva:

```sh
uvx copier copy --defaults gh:mailwoman/python-starter my-app
```

## Licenza

Questo repository template e il boilerplate che genera sono rilasciati sotto MIT License (vedi [LICENSE](./LICENSE)).

L'immagine container del server Mailwoman (`ghcr.io/sister-software/mailwoman`) e il pacchetto `mailwoman-client` sono concessi in doppia licenza sotto `AGPL-3.0-only OR LicenseRef-Commercial`. Consulta [`sister-software/mailwoman`](https://github.com/sister-software/mailwoman) per i termini di licenza completi.
