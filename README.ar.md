<p align="center">
  <a href="./README.md"><img src="https://mailwoman.post/img/badges/lang-en-inactive.svg" alt="English"></a>
  <a href="./README.de.md"><img src="https://mailwoman.post/img/badges/lang-de-inactive.svg" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://mailwoman.post/img/badges/lang-es-inactive.svg" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://mailwoman.post/img/badges/lang-fr-inactive.svg" alt="Français"></a>
  <a href="./README.it.md"><img src="https://mailwoman.post/img/badges/lang-it-inactive.svg" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://mailwoman.post/img/badges/lang-pt-BR-inactive.svg" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://mailwoman.post/img/badges/lang-ar-active.svg" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hans-inactive.svg" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hant-inactive.svg" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://mailwoman.post/img/badges/lang-ja-inactive.svg" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://mailwoman.post/img/badges/lang-ko-inactive.svg" alt="한국어"></a>
</p>

<div dir="rtl">

# قالب البداية لـ Mailwoman بلغة Python

قالب بداية لـ [Copier](https://copier.readthedocs.io/) لتطبيقات Python التي تستخدم [`mailwoman-client`](https://pypi.org/project/mailwoman-client/) و[`uv`](https://docs.astral.sh/uv/) وصورة الحاوية [`ghcr.io/sister-software/mailwoman`](https://github.com/sister-software/mailwoman).

## إنشاء مشروع

```sh
uvx copier copy gh:mailwoman/python-starter my-app
cd my-app
uv sync
uv run python src/example.py
```

ينفّذ الملف المُولَّد `src/example.py` فورًا استعلام إكمال تلقائي مقابل نقطة نهاية Photon التجريبية المستضافة لدى Mailwoman دون الحاجة إلى إعداد خادم محلي، ثم يستدعي `/parse` و`/geocode` و`/batch` على حاوية Mailwoman المحلية عندما يكون `docker compose up -d` قيد التشغيل.

## ما يُنشئه القالب

- `pyproject.toml`: مشروع Python 3.10+ مهيأ لاستخدام `uv` مع الاعتماد على `mailwoman-client` من PyPI.
- `docker-compose.yml`: يشغّل `ghcr.io/sister-software/mailwoman` (`platform: linux/amd64`، ربط `/data:ro` للقراءة فقط، فحص `/health`، ومتغير `MAILWOMAN_DATA_POLICY`).
- `src/example.py`: استخدام ذو أنواع صارمة لعميلي `PhotonClient.hosted()` و`MailwomanClient` (`/parse` و`/geocode` و`/batch`).
- `.env.example` و`.gitignore` و`README.md` و`LICENSE`.

## خيارات القالب

| المُدخل | الافتراضي | الوصف |
| --- | --- | --- |
| `project_name` | `my-mailwoman-app` | اسم المشروع لملفي `pyproject.toml` و`README.md` |
| `mailwoman_version` | `latest` | وسم الحاوية للصورة `ghcr.io/sister-software/mailwoman` |
| `mailwoman_port` | `9895` | منفذ localhost المرتبط بمنفذ الحاوية `9895` |
| `data_policy` | `standard` | القيمة الافتراضية للمتغير `MAILWOMAN_DATA_POLICY` |
| `author_name` | `Mailwoman User` | اسم المؤلف لملفي `pyproject.toml` و`LICENSE` |

مرّر `--defaults` لقبول جميع القيم الافتراضية دون تفاعل:

```sh
uvx copier copy --defaults gh:mailwoman/python-starter my-app
```

## الترخيص

هذا المستودع القالبي والشيفرة الأساسية التي يولّدها مرخّصان بموجب MIT License (راجع [LICENSE](./LICENSE)).

صورة حاوية خادم Mailwoman (`ghcr.io/sister-software/mailwoman`) وحزمة `mailwoman-client` مرخّصتان بترخيص مزدوج بموجب `AGPL-3.0-only OR LicenseRef-Commercial`. راجع [`sister-software/mailwoman`](https://github.com/sister-software/mailwoman) للاطلاع على شروط الترخيص الكاملة.

</div>
