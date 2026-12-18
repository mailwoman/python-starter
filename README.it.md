<p align="center">
  <a href="./README.md"><img src="https://mailwoman.post/img/badges/lang-en-inactive.svg" alt="English"></a>
  <a href="./README.de.md"><img src="https://mailwoman.post/img/badges/lang-de-inactive.svg" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://mailwoman.post/img/badges/lang-es-inactive.svg" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://mailwoman.post/img/badges/lang-fr-inactive.svg" alt="Français"></a>
  <a href="./README.it.md"><img src="https://mailwoman.post/img/badges/lang-it-active.svg" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://mailwoman.post/img/badges/lang-pt-BR-inactive.svg" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://mailwoman.post/img/badges/lang-ar-inactive.svg" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hans-inactive.svg" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hant-inactive.svg" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://mailwoman.post/img/badges/lang-ja-inactive.svg" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://mailwoman.post/img/badges/lang-ko-inactive.svg" alt="한국어"></a>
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
