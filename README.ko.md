<p align="center">
  <a href="./README.md"><img src="https://mailwoman.post/img/badges/lang-en-inactive.svg" alt="English"></a>
  <a href="./README.de.md"><img src="https://mailwoman.post/img/badges/lang-de-inactive.svg" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://mailwoman.post/img/badges/lang-es-inactive.svg" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://mailwoman.post/img/badges/lang-fr-inactive.svg" alt="Français"></a>
  <a href="./README.it.md"><img src="https://mailwoman.post/img/badges/lang-it-inactive.svg" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://mailwoman.post/img/badges/lang-pt-BR-inactive.svg" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://mailwoman.post/img/badges/lang-ar-inactive.svg" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hans-inactive.svg" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hant-inactive.svg" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://mailwoman.post/img/badges/lang-ja-inactive.svg" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://mailwoman.post/img/badges/lang-ko-active.svg" alt="한국어"></a>
</p>

# Mailwoman Python 스타터

[`mailwoman-client`](https://pypi.org/project/mailwoman-client/), [`uv`](https://docs.astral.sh/uv/), 그리고 [`ghcr.io/sister-software/mailwoman`](https://github.com/sister-software/mailwoman) 컨테이너 이미지를 사용하는 Python 애플리케이션용 [Copier](https://copier.readthedocs.io/) 스타터 템플릿입니다.

## 프로젝트 생성

```sh
uvx copier copy gh:mailwoman/python-starter my-app
cd my-app
uv sync
uv run python src/example.py
```

생성된 `src/example.py`는 로컬 서버를 설정하지 않고도 Mailwoman의 호스팅 Photon 체험 엔드포인트에 즉시 자동 완성 질의를 실행하며, `docker compose up -d`가 실행 중일 때는 로컬 Mailwoman 컨테이너의 `/parse`, `/geocode`, `/batch`를 호출합니다.

## 템플릿이 생성하는 항목

- `pyproject.toml`: PyPI의 `mailwoman-client`에 의존하도록 `uv`용으로 구성된 Python 3.10+ 프로젝트.
- `docker-compose.yml`: `ghcr.io/sister-software/mailwoman` 실행 (`platform: linux/amd64`, 읽기 전용 `/data:ro` 마운트, `/health` 프로브, `MAILWOMAN_DATA_POLICY`).
- `src/example.py`: `PhotonClient.hosted()` 및 `MailwomanClient` (`/parse`, `/geocode`, `/batch`)의 타입 안전 클라이언트 사용 예제.
- `.env.example`, `.gitignore`, `README.md`, `LICENSE`.

## 템플릿 옵션

| 프롬프트 | 기본값 | 설명 |
| --- | --- | --- |
| `project_name` | `my-mailwoman-app` | `pyproject.toml` 및 `README.md`에 사용되는 프로젝트 이름 |
| `mailwoman_version` | `latest` | `ghcr.io/sister-software/mailwoman`의 컨테이너 태그 |
| `mailwoman_port` | `9895` | 컨테이너 포트 `9895`에 매핑되는 localhost 포트 |
| `data_policy` | `standard` | `MAILWOMAN_DATA_POLICY` 기본값 |
| `author_name` | `Mailwoman User` | `pyproject.toml` 및 `LICENSE`에 사용되는 작성자 이름 |

`--defaults`를 전달하면 대화형 프롬프트 없이 모든 기본값을 수락할 수 있습니다.

```sh
uvx copier copy --defaults gh:mailwoman/python-starter my-app
```

## 라이선스

이 템플릿 저장소와 생성되는 보일러플레이트는 MIT License 하에 배포됩니다([LICENSE](./LICENSE) 참조).

Mailwoman 서버 컨테이너 이미지(`ghcr.io/sister-software/mailwoman`)와 `mailwoman-client` 패키지는 `AGPL-3.0-only OR LicenseRef-Commercial`로 이중 라이선스됩니다. 전체 라이선스 조건은 [`sister-software/mailwoman`](https://github.com/sister-software/mailwoman)을 참조하세요.
