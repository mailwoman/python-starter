<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-1d40bc?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-334155?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-334155?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-334155?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-334155?style=flat-square" alt="한국어"></a>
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
