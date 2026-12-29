# SPRINT 2 — xotira

**Maqsad:** Ma'lumot modeli to'liq shakllansin va do'konning barcha asosiy yozuvlari (tovarlar, sotuvlar, xarajatlar, qarzlar) bazada ishonchli saqlansin.

**Savol:** Eslab qoladimi?

## Tasklar

- [ ] Prisma sxemasini PRD'dagi to'liq 6 ta jadvalga kengaytirish (`foydalanuvchilar`, `dokonlar`, `dokon_azolari`, `tovarlar`, `operatsiyalar`, `qarzlar`) va S1 ma'lumotlarini saqlab qoluvchi migratsiya
- [ ] Tovar qo'shish formasi va `POST /api/tovarlar` (nomi, kelish narxi, sotish narxi, birlik: `dona`, `kg`, `litr`, `pachka`, `blok`)
- [ ] Tovarlar ro'yxatida nom bo'yicha tezkor qidiruv (`GET /api/tovarlar?q=...`)
- [ ] Xarajat kiritish oqimi (`POST /api/xarajatlar`): summa, izoh, tur (`tovar xaridi`, `ijara/kommunal`, `oylik`, `boshqa`) va manba (naqd/karta)
- [ ] Nasiya (qarz) yaratish va ro'yxat ekrani (`POST /api/qarzlar`, `GET /api/qarzlar`): mijoz ismi, telefoni, summa

## Qabul mezoni

- Yangi tovar qo'shib, nomi bo'yicha qidirganda ro'yxatdan darhol topiladi
- Xarajat kiritilganda naqd yoki karta kassasidan ayiriladi va bazada saqlanadi
- Nasiya yozuvi qo'shilganda qarzlar ro'yxatida mijoz ismi, telefoni va summasi bilan ko'rinadi

## Hisobot

<!-- reporter to'ldiradi -->

## Handoff

<!-- reporter to'ldiradi -->

---

*Do'konHisob · projectbuilder plugin bilan yaratilgan*
