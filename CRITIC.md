# CRITIC — Do'konHisob

## Raund: 2026-12-29

**Panel:** 6 doimiy + 🎭 UX advokati (`Do'konHisob`ning asosiy va'dasi 5 daqiqada tushuniladigan soddalik va eng katta xavfi sotuvchining sekinlikdan daftarga qaytishi bo'lgani uchun chaqirildi)

### Yopilgan e'tirozlar
- Daftardan o'tish nuqtasi (Bozor tahlilchisi) -> Do'kon egasi vaqt tejash emas, ko'rinmas yo'qotishlarni (pul, qarz) to'xtatish va do'konda bo'lmaganda Telegramda nazorat qilish uchun o'tadi.
- Shtrix-kodsiz navbatdagi tezlik (Advokat dyavola) -> Eng ko'p sotiladigan TOP-15-20 tovar 1-2 bosishda tezkor tugmalarda turadi, navbatda tez yozib keyin tekshirish mumkin.
- 2-haftada tashlab ketmaslik (O'sish marketologi) -> Ega kechqurun Telegram hisobotidan so'rab turadi, sotuvchi esa kunni qo'lda qo'shmasdan tezroq yopadi.
- 1-kuni yuzlab tovarlarni kiritish yuki (Operatsion direktor) -> Hamma tovarni bir kunda emas, eng faol TOP tovarlar va qarz/kassadan bosqichma-bosqich boshlanadi.
- Tahrirlangan yozuvda shaffoflik (UX advokati) -> Har bir tahrirlangan yozuvda eski va yangi qiymat (`100 000 -> 10 000`) ochiq ko'rsatiladi va ma'lumotlar zaxira nusxalanadi (backup).

### Ochiq xavflar
- Ofertada javobgarlik chegarasi (server uzilishi yoki xato hisob tufayli zarar talab qilinishi) va xorijiy serverda (Vercel/Neon) saqlash bo'yicha huquqiy aniqlik — *S6 (ishga tushirish) sprintida oferta matnini yozishda hal qilinadi*.
- Validatsiyadan keyingi aniq monetizatsiya narxi va to'lovga tayyorlik (10+ do'kondan keyin bepul tarif limitlari tugaganda) — *S6'dan keyin birinchi 5-10 ta do'kon bilan suhbatda sinab ko'riladi*.

### Ovozlar
| Ekspert | Ovoz | Sabab |
|---|---|---|
| 🔍 Bozor tahlilchisi | ✅ GO | Ko'rinmas yo'qotishlarni to'xtatish va uzoqdan Telegramda nazorat qilish — real o'tish nuqtasi |
| 💰 VC tanqidchi | ⚠️ SHARTLI | Validatsiya uchun $0 mantiqli, lekin 10+ do'kondan keyin pullik v2+ gipotezasini sinash shart |
| 😈 Advokat dyavola | ⚠️ SHARTLI | TOP-15-20 tezkor kirish va eski->yangi qiymat izi dizayn hamda S1/S4 tasklariga kirishi shart |
| 📣 O'sish marketologi | ✅ GO | Eganing kechki tekshiruv odati va sotuvchining kunni tez yopishi 2-hafta ushlab qoladi |
| ⚙️ Operatsion direktor | ✅ GO | TOP tovarlar va qarz/kassadan bosqichma-bosqich boshlash 1-kun yukini yechadi |
| ⚖️ Yurist-riskchi | ⚠️ SHARTLI | Ofertada javobgarlik chegarasi va xorijiy serverda saqlash bandi S6 oldidan aniqlanishi shart |
| 🎭 UX advokati | ✅ GO | Eski -> yangi qiymat ko'rinishi va TOP tezkor tugmalar kassir hamda ega ishonchini yopadi |

### Qaror
**GO** (GO 4 · SHARTLI 3 · NO-GO 0) — 3 ta shartni (TOP-15-20 tezkor kirish, eski->yangi tahrirlash tarixi, ofertada javobgarlik chegarasi) dizayn va sprintlar davomida yopib borish bilan yo'lga chiqiladi.

### Keyingi qadamlar
1. `design` bosqichida sotuv ekraniga `TOP-15-20` tezkor tugmalarini va yozuv kartasiga `eski -> yangi` tahrirlash izini kiritish.
2. S4 (chuqurlik) sprintida tahrirlash tarixini (eski va yangi qiymat bilan) saqlash va ko'rsatishni amalga oshirish.
3. S6 (ishga tushirish) sprintida maxfiylik ofertasiga "faqat ichki yordamchi daftar, moliyaviy zarar uchun javobgarlik chegarasi" va server joylashuvi bandini qo'shish.
4. Kod yozishdan oldin (jonli tekshiruv): mahalladagi 2-3 ta tanish do'kon egasidan kechqurun Telegramda kassa + qarz + tahrirlash izini ko'rish ular uchun yetarlimi, so'rab ko'rish.

---

*Do'konHisob · projectbuilder plugin bilan yaratilgan*
