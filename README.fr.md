<p align="center">
  <a href="./README.md"><img src="https://mailwoman.post/img/badges/lang-en-inactive.svg" alt="English"></a>
  <a href="./README.de.md"><img src="https://mailwoman.post/img/badges/lang-de-inactive.svg" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://mailwoman.post/img/badges/lang-es-inactive.svg" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://mailwoman.post/img/badges/lang-fr-active.svg" alt="Français"></a>
  <a href="./README.it.md"><img src="https://mailwoman.post/img/badges/lang-it-inactive.svg" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://mailwoman.post/img/badges/lang-pt-BR-inactive.svg" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://mailwoman.post/img/badges/lang-ar-inactive.svg" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hans-inactive.svg" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hant-inactive.svg" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://mailwoman.post/img/badges/lang-ja-inactive.svg" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://mailwoman.post/img/badges/lang-ko-inactive.svg" alt="한국어"></a>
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
