# SPRINT 3 — auth

**Maqsad:** Foydalanuvchi Telegram orqali bepul kirsin va har bir rol (Do'kon egasi, Sotuvchi) faqat o'z huquqi doirasidagi amallarni bajara olsin.

**Savol:** Kim kirdi?

## Tasklar

- [ ] Telegram Mini App `initData` HMAC imzosini serverda tekshirish (`POST /api/auth/telegram`) va HTTP-only sessiya cookie o'rnatish (ism va Telegram raqami saqlanadi)
- [ ] Do'kon ochish va sotuvchi uchun bir martalik/maxsus taklif kodi yaratish API'si (`POST /api/dokonlar`, `POST /api/dokonlar/taklif`)
- [ ] Sotuvchining taklif havolasi/kodi orqali do'konga qo'shilish oqimi (`POST /api/dokonlar/qoshilish`)
- [ ] Rollar va huquqlar tekshiruvi (middleware/guard): do'kon egasi faqat nazorat/hisobot ko'radi va kelish narxini o'zgartira oladi; sotuvchi sotuv/xarajat/qarz kiritadi, sotish narxini o'zgartiradi, eski yozuvni o'chira olmaydi
- [ ] Ma'lumotlar izolyatsiyasi: barcha API so'rovlari faqat foydalanuvchi a'zo bo'lgan do'kon ma'lumotlarini qaytarishi

## Qabul mezoni

- Do'kon egasi Telegram orqali kirib yangi do'kon ochadi va taklif havolasi/kodi oladi
- Sotuvchi shu havola bilan kirib do'konga qo'shiladi; sotuvchi kelish narxini o'zgartirishga yoki yozuvni o'chirishga urinsa tizim ruxsat bermaydi
- Boshqa do'konning ma'lumotlari API orqali ham, ekranda ham ko'rinmaydi

## Hisobot

<!-- reporter to'ldiradi -->

## Handoff

<!-- reporter to'ldiradi -->

---

*Do'konHisob · projectbuilder plugin bilan yaratilgan*
