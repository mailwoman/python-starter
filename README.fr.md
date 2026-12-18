<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-1d40bc?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-334155?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-334155?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-334155?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-334155?style=flat-square" alt="한국어"></a>
</p>

# Modèle de démarrage Mailwoman pour Python

Modèle de démarrage [Copier](https://copier.readthedocs.io/) pour les applications Python utilisant [`mailwoman-client`](https://pypi.org/project/mailwoman-client/), [`uv`](https://docs.astral.sh/uv/) et l'image de conteneur [`ghcr.io/sister-software/mailwoman`](https://github.com/sister-software/mailwoman).

## Créer un projet

```sh
uvx copier copy gh:mailwoman/python-starter my-app
cd my-app
uv sync
uv run python src/example.py
```

Le fichier généré `src/example.py` exécute immédiatement une requête d'autocomplétion contre le point de terminaison d'essai Photon hébergé par Mailwoman sans aucune configuration de serveur local, puis appelle `/parse`, `/geocode` et `/batch` sur le conteneur Mailwoman local lorsque `docker compose up -d` est lancé.

## Ce que le modèle génère

- `pyproject.toml` : Projet Python 3.10+ configuré pour `uv` avec dépendance à `mailwoman-client` depuis PyPI.
- `docker-compose.yml` : Exécute `ghcr.io/sister-software/mailwoman` (`platform: linux/amd64`, montage en lecture seule `/data:ro`, sonde `/health`, `MAILWOMAN_DATA_POLICY`).
- `src/example.py` : Utilisation typée des clients `PhotonClient.hosted()` et `MailwomanClient` (`/parse`, `/geocode`, `/batch`).
- `.env.example`, `.gitignore`, `README.md` et `LICENSE`.

## Options du modèle

| Paramètre | Valeur par défaut | Description |
| --- | --- | --- |
| `project_name` | `my-mailwoman-app` | Nom du projet pour `pyproject.toml` et `README.md` |
| `mailwoman_version` | `latest` | Étiquette de conteneur pour `ghcr.io/sister-software/mailwoman` |
| `mailwoman_port` | `9895` | Port localhost mappé sur le port `9895` du conteneur |
| `data_policy` | `standard` | Valeur par défaut de `MAILWOMAN_DATA_POLICY` |
| `author_name` | `Mailwoman User` | Nom de l'auteur pour `pyproject.toml` et `LICENSE` |

Passez `--defaults` pour accepter toutes les valeurs par défaut sans interaction :

```sh
uvx copier copy --defaults gh:mailwoman/python-starter my-app
```

## Licence

Ce dépôt de modèle et le code de démarrage qu'il génère sont distribués sous MIT License (voir [LICENSE](./LICENSE)).

L'image de conteneur du serveur Mailwoman (`ghcr.io/sister-software/mailwoman`) et le paquet `mailwoman-client` sont sous double licence `AGPL-3.0-only OR LicenseRef-Commercial`. Consultez [`sister-software/mailwoman`](https://github.com/sister-software/mailwoman) pour l'intégralité des conditions de licence.
