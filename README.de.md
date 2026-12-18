<p align="center">
  <a href="./README.md"><img src="https://mailwoman.post/img/badges/lang-en-inactive.svg" alt="English"></a>
  <a href="./README.de.md"><img src="https://mailwoman.post/img/badges/lang-de-active.svg" alt="Deutsch"></a>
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

# Mailwoman Python-Starter

[Copier](https://copier.readthedocs.io/)-Starter-Vorlage für Python-Anwendungen mit [`mailwoman-client`](https://pypi.org/project/mailwoman-client/), [`uv`](https://docs.astral.sh/uv/) und dem Container-Image [`ghcr.io/sister-software/mailwoman`](https://github.com/sister-software/mailwoman).

## Projekt erstellen

```sh
uvx copier copy gh:mailwoman/python-starter my-app
cd my-app
uv sync
uv run python src/example.py
```

Die erzeugte Datei `src/example.py` führt ohne lokale Server-Einrichtung sofort eine Autocomplete-Abfrage gegen Mailwomans gehosteten Photon-Testendpunkt aus und ruft anschließend `/parse`, `/geocode` und `/batch` gegen den lokalen Mailwoman-Container auf, sobald `docker compose up -d` läuft.

## Was die Vorlage erzeugt

- `pyproject.toml`: Für `uv` konfiguriertes Python-3.10+-Projekt mit Abhängigkeit zu `mailwoman-client` von PyPI.
- `docker-compose.yml`: Startet `ghcr.io/sister-software/mailwoman` (`platform: linux/amd64`, schreibgeschützter `/data:ro`-Mount, `/health`-Prüfung, `MAILWOMAN_DATA_POLICY`).
- `src/example.py`: Typisierte Client-Nutzung für `PhotonClient.hosted()` und `MailwomanClient` (`/parse`, `/geocode`, `/batch`).
- `.env.example`, `.gitignore`, `README.md` und `LICENSE`.

## Vorlagenoptionen

| Eingabe | Standard | Beschreibung |
| --- | --- | --- |
| `project_name` | `my-mailwoman-app` | Projektname für `pyproject.toml` und `README.md` |
| `mailwoman_version` | `latest` | Container-Tag für `ghcr.io/sister-software/mailwoman` |
| `mailwoman_port` | `9895` | Localhost-Port, der auf Container-Port `9895` abgebildet wird |
| `data_policy` | `standard` | Standardwert für `MAILWOMAN_DATA_POLICY` |
| `author_name` | `Mailwoman User` | Autorenname für `pyproject.toml` und `LICENSE` |

Übergeben Sie `--defaults`, um alle Standardwerte nicht-interaktiv zu übernehmen:

```sh
uvx copier copy --defaults gh:mailwoman/python-starter my-app
```

## Lizenz

Dieses Vorlagen-Repository und der daraus erzeugte Boilerplate stehen unter der MIT License (siehe [LICENSE](./LICENSE)).

Das Mailwoman-Server-Container-Image (`ghcr.io/sister-software/mailwoman`) und das Paket `mailwoman-client` sind doppelt unter `AGPL-3.0-only OR LicenseRef-Commercial` lizenziert. Vollständige Lizenzbedingungen finden Sie unter [`sister-software/mailwoman`](https://github.com/sister-software/mailwoman).
