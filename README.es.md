<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-1d40bc?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-334155?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-334155?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-334155?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-334155?style=flat-square" alt="한국어"></a>
</p>

# Plantilla inicial de Mailwoman para Python

Plantilla inicial de [Copier](https://copier.readthedocs.io/) para aplicaciones en Python que utilizan [`mailwoman-client`](https://pypi.org/project/mailwoman-client/), [`uv`](https://docs.astral.sh/uv/) y la imagen de contenedor [`ghcr.io/sister-software/mailwoman`](https://github.com/sister-software/mailwoman).

## Crear un proyecto

```sh
uvx copier copy gh:mailwoman/python-starter my-app
cd my-app
uv sync
uv run python src/example.py
```

El archivo generado `src/example.py` ejecuta de inmediato una consulta de autocompletado contra el endpoint de prueba alojado de Photon de Mailwoman sin necesidad de configurar un servidor local y luego llama a `/parse`, `/geocode` y `/batch` en el contenedor local de Mailwoman cuando `docker compose up -d` está en ejecución.

## Qué genera la plantilla

- `pyproject.toml`: Proyecto de Python 3.10+ configurado para `uv` con dependencia de `mailwoman-client` desde PyPI.
- `docker-compose.yml`: Ejecuta `ghcr.io/sister-software/mailwoman` (`platform: linux/amd64`, montaje de solo lectura `/data:ro`, comprobación `/health`, `MAILWOMAN_DATA_POLICY`).
- `src/example.py`: Uso tipado de los clientes `PhotonClient.hosted()` y `MailwomanClient` (`/parse`, `/geocode`, `/batch`).
- `.env.example`, `.gitignore`, `README.md` y `LICENSE`.

## Opciones de la plantilla

| Parámetro | Valor predeterminado | Descripción |
| --- | --- | --- |
| `project_name` | `my-mailwoman-app` | Nombre del proyecto para `pyproject.toml` y `README.md` |
| `mailwoman_version` | `latest` | Etiqueta de contenedor para `ghcr.io/sister-software/mailwoman` |
| `mailwoman_port` | `9895` | Puerto en localhost asignado al puerto `9895` del contenedor |
| `data_policy` | `standard` | Valor predeterminado de `MAILWOMAN_DATA_POLICY` |
| `author_name` | `Mailwoman User` | Nombre del autor para `pyproject.toml` y `LICENSE` |

Pasa `--defaults` para aceptar todos los valores predeterminados de forma no interactiva:

```sh
uvx copier copy --defaults gh:mailwoman/python-starter my-app
```

## Licencia

Este repositorio de plantilla y el código inicial que genera están licenciados bajo la MIT License (consulta [LICENSE](./LICENSE)).

La imagen de contenedor del servidor Mailwoman (`ghcr.io/sister-software/mailwoman`) y el paquete `mailwoman-client` tienen licencia dual bajo `AGPL-3.0-only OR LicenseRef-Commercial`. Consulta [`sister-software/mailwoman`](https://github.com/sister-software/mailwoman) para conocer los términos completos de la licencia.
