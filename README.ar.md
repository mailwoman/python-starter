<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-334155?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-1d40bc?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-334155?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-334155?style=flat-square" alt="한국어"></a>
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
