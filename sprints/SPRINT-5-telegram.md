# SPRINT 5 — telegram

**Maqsad:** `Do'konHisob` Telegram Mini App sifatida bot ichida qulay ochilsin va do'kon egasi Telegram bot orqali kunlik hisobot olsin.

**Savol:** Qo'lda turadimi?

## Tasklar

- [ ] Telegram bot webhook yo'li (`POST /api/telegram/webhook`, grammY): `/start` buyrug'ida Mini App'ni ochuvchi tugma va taklif kodi (`start=taklif_...`) ni qabul qilish
- [ ] Telegram WebApp SDK integratsiyasi: Telegram rang mavzusiga moslashish, orqaga tugmasi (`BackButton`) va Mini App ichida qulay navigatsiya
- [ ] Do'kon egasiga kunlik hisobot xabari yuborish (`POST /api/hisobot/kunlik` + Vercel Cron yoki qo'lda "Hisobotni Telegramga yuborish" tugmasi): kunlik naqd/karta/nasiya, xarajatlar va sof foyda xulosasi
- [ ] Telegram xatolari va bo'sh kun holati: kun davomida operatsiya bo'lmasa ham qisqa, tushunarli xabar ketishi

## Qabul mezoni

- Telefondagi Telegram ilovasida botga `/start` bosilganda `Do'konHisob` Mini App ichida ochiladi va qayta login so'ramasdan kiradi
- Taklif havolasini bosgan sotuvchi to'g'ridan-to'g'ri o'sha do'konga ulanadi
- Do'kon egasining Telegramiga kunlik tushum, xarajat, qarz va sof foyda ko'rsatilgan hisobot xabari keladi

## Hisobot

<!-- reporter to'ldiradi -->

## Handoff

<!-- reporter to'ldiradi -->

---

*Do'konHisob · projectbuilder plugin bilan yaratilgan*
