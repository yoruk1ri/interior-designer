# I DESIGNER — Interyer dizayn portfolio sayti

3D Max interyer dizaynerlari uchun ko'p tilli portfolio sayti: ishlar galereyasi, xizmat narxlari va mijoz murojaatlarini to'g'ridan-to'g'ri Telegram'ga yuboruvchi kontakt forma.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-5.0-092E20?logo=django&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?logo=bootstrap&logoColor=white)
![Railway](https://img.shields.io/badge/Deploy-Railway-0B0D0E?logo=railway&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

## Imkoniyatlar

- **Hero karusel** — bosh sahifadagi slaydlar admin paneldan boshqariladi
- **Portfolio galereya** — loyihalar kategoriyalar bo'yicha filtrlanadi, har birida bir nechta rasm
- **Narxlar va paketlar** — xizmatlar va tariflar sahifasi
- **Mijozlar fikrlari** — testimonial bo'limi
- **Kontakt forma** — har bir murojaat Telegram botga darhol yuboriladi
- **3 til** — o'zbek, rus va ingliz tillari
- **Admin panel** — CKEditor bilan kontentni qulay tahrirlash

## Texnologiyalar

| Qism | Texnologiya |
|---|---|
| Backend | Django 5.0, Python |
| Frontend | Django templates, Bootstrap 5, crispy-forms |
| Matn muharriri | django-ckeditor |
| Bildirishnomalar | Telegram Bot API |
| Statik fayllar | WhiteNoise |
| Deploy | Railway, Gunicorn |

## Loyiha tuzilmasi

```
config/          Sozlamalar va asosiy URL'lar
core/            Bosh sahifa, karusel, kontakt forma, Telegram integratsiyasi
portfolio/       Kategoriyalar, loyihalar va ularning rasmlari
authentication/  Kirish va ro'yxatdan o'tish
templates/       HTML shablonlar
static/          CSS va JavaScript
populate.py      Namuna ma'lumotlar bilan to'ldirish skripti
```

## O'rnatish

```bash
git clone https://github.com/yoruk1ri/interior-designer.git
cd interior-designer

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env            # qiymatlarni to'ldiring
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

- Sayt: http://127.0.0.1:8000
- Admin panel: http://127.0.0.1:8000/admin

Namuna ma'lumotlar bilan to'ldirish uchun: `python populate.py`

## Muhit o'zgaruvchilari

| O'zgaruvchi | Vazifasi |
|---|---|
| `DEBUG` | Ishlab chiqish rejimi (`True` / `False`, standart: `False`) |
| `SECRET_KEY` | Django maxfiy kaliti — productionda albatta o'rnating |
| `ALLOWED_HOSTS` | Ruxsat etilgan domenlar, vergul bilan |
| `CSRF_TRUSTED_ORIGINS` | Qo'shimcha ishonchli manzillar, vergul bilan |
| `TELEGRAM_BOT_TOKEN` | Murojaatlarni yuboradigan bot tokeni |
| `TELEGRAM_CHAT_ID` | Murojaatlar boradigan chat ID'lar, vergul bilan |

## Deploy (Railway)

1. Repozitoriyni Railway'ga ulang — `Procfile` avtomatik aniqlanadi.
2. **Variables** bo'limida `SECRET_KEY`, `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` ni kiriting.
3. Har bir deployda migratsiyalar va `collectstatic` avtomatik bajariladi.

## Litsenziya

[MIT](LICENSE) © Yorukiri
