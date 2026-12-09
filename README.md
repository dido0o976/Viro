# Viro — World Anime Bot

## Render sozlamalari
Build command: `pip install -r requirements.txt`
Start command: `python bot.py`

## ENV
- `BOT_TOKEN` — yangi Viro bot tokeni.
- `OLD_BOT_TOKEN` — eski bot tokeni, faqat migratsiya tugaguncha.
- `ADMIN_IDS` — bot egasining Telegram ID raqami.
- `DB_PATH` — `bot.db`.
- `MIGRATION_DB_PATH` — `migration_backup.db`.
- `TIMEZONE` — `Asia/Tashkent`.

## Anime va media ko'chirish
ZIP ichidagi `migration_backup.db` eski botning SQLite nusxasi. Unda 22 ta anime va 494 ta qismning ma'lumotlari hamda eski Telegram file_id'lari bor.

1. ZIPni yangi GitHub repoga yuklang va Render Web Service qilib deploy qiling.
2. Render ENV'ga yangi `BOT_TOKEN`, eski `OLD_BOT_TOKEN` va `ADMIN_IDS` ni kiriting. Tokenlarni hech kimga yubormang.
3. Yangi botga shaxsiy akkauntingizdan `/start` yuboring.
4. Admin paneldan `📥 Eski botdan ma’lumotlarni ko‘chirish` tugmasini bosing.
5. Jarayon tugagach, anime posterlari va videolarni tekshiring.
6. Hammasi tekshirilgach, Render ENV'dan `OLD_BOT_TOKEN`ni olib tashlang.

## Muhim
- Admin panelda backup yaratish yoki backup tiklash tugmalari yo'q.
- ZIP ichidagi `migration_backup.db` faqat bir martalik migratsiya manbasi sifatida ishlatiladi.
- Telegram Bot API orqali yuklab olishda fayl hajmi cheklovi mavjud; katta videolar yoki eski botdan olinmaydigan fayllar xato sifatida ko'rsatiladi.
- Migratsiya paytida yangi bot videolarni vaqtincha egasining chatiga yuborib, yangi file_id oladi va yuborilgan xabarni o'chiradi. Shu sabab egasi yangi botga avval `/start` yuborgan bo'lishi shart.
- Migratsiya qayta ishga tushirilsa, avval ko'chirilgan media ID xaritasi saqlanadi.
