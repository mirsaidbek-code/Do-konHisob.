# PRD — Do'konHisob

## 1. G'oya bir jumlada

O'zbekistondagi oddiy minimarket egalari va sotuvchilari uchun daftarda yuritish sababli kun oxirida kassa, kirim-chiqim va sof foyda chalkashib ketish muammosini hal qiladigan, tovarlar kelish va sotish narxi asosida har sotuv hamda xarajatni bir necha bosishda yozib, kassa va sof foydani avtomatik hisoblaydigan bepul hisob-kitob dasturi.

## 2. Muammo va auditoriya

- **Auditoriya:** O'zbekistondagi oddiy minimarket egalari (nazoratchi) va ularning sotuvchilari/kassirlari (kundalik operatsiya kirituvchi).
- **Muammo:** Hisob-kitob qog'oz daftarda yuritilgani uchun kun oxirida kassa qoldig'i (naqd/karta), kirim-chiqim, nasiya qarzlar va haqiqiy sof foyda chalkashib ketadi; aniq hisoblash ko'p vaqt oladi va xatolarga olib keladi.
- **Asosiy ustunlik:** O'qitmasdan 5 daqiqada tushuniladigan soddalik va tashqi pullik servislarsiz mutlaqo bepul ishlash.
- **Muvaffaqiyat mezoni (3 oy):** Kamida 5-10 ta minimarket har kuni qog'oz daftarsiz `Do'konHisob`da hisob yuritishi.

## 3. Motor amal

> **Kirim-chiqim yozish** — sotuvchi har bir sotuv, xarajat yoki qarzni bir necha bosishda qayd qiladi va tizim kunlik kassa hamda sof foydani avtomatik yangilaydi.

## 4. Rollar va huquqlar

| Rol | Ko'radi | Qila oladi |
|-----|---------|------------|
| **Do'kon egasi** | Do'konning barcha kassa, kirim-chiqim, qarz, sof foyda hisobotlari va yozuv tahrirlash tarixini | Do'kon ochish, sotuvchiga taklif havolasi/kodi berish, tovarlarning kelish narxini o'zgartirish, kunlik Telegram hisobotini olish (sotuv kiritmaydi) |
| **Sotuvchi (kassir)** | Tovarlar ro'yxati, kassa, sotuvlar, xarajatlar, qarzlar va kunlik hisobni | Tovar qo'shish, sotish narxini o'zgartirish, sotuv/xarajat/qarz/vozvrat kiritish, noto'g'ri yozuvni tahrirlash (tagida "tahrirlangan" belgisi chiqadi; eski yozuvni o'chira olmaydi) |

## 5. Asosiy oqim

1. Sotuvchi Telegram orqali `Do'konHisob` Mini App'iga kiradi va joriy kunlik kassani ko'radi.
2. "Sotuv", "Xarajat" yoki "Qarz" tugmasini bosadi.
3. Tovar (nomi bo'yicha qidirib) va miqdorni yoki xarajat/qarz ma'lumotlarini kiritib, to'lov turini (naqd / karta / nasiya) tanlaydi.
4. "Saqlash" bosilgach, operatsiya tasdiq kutmasdan darhol bazaga yoziladi — kassa qoldig'i (naqd, karta, nasiya) va kunlik sof foyda avtomatik yangilanadi.
5. Do'kon egasi o'z ekranida real vaqtda kunlik tushum, xarajat, qarzlar, sof foyda va tahrirlangan yozuvlar izini nazorat qiladi hamda Telegram botdan kunlik hisobot oladi.

## 6. Funksiyalar (v1)

1. **Kirim-chiqim va tezkor sotuv yozish** — tovarlarni kelish/sotish narxi va o'lchov birligi (`dona`, `kg`, `litr`, `pachka`, `blok`) bilan kiritish, nom bo'yicha qidirib sotuv, xarajat (turi va izohi bilan) hamda qaytarish (vozvrat) qayd etish.
2. **Nasiya (qarz) va shaffof tahrirlash tarixi** — mijoz ismi, telefoni va summasi bilan qarz yozish, qisman yoki to'liq to'langanda kassaga kirim qilish; xato yozuvni o'chirmasdan tahrirlash ("tahrirlangan" belgisi bilan).
3. **Real vaqtda kassa va sof foyda hisoboti** — naqd, karta va nasiya jamilari, kunlik xarajatlar va sof foydani avtomatik hisoblash hamda do'kon egasiga Telegram orqali kunlik hisobot yuborish.

## 7. Ma'lumot modeli

- `foydalanuvchilar` — Telegram orqali kirgan do'kon egalari va sotuvchilar (ism va Telegram raqami)
- `dokonlar` — ro'yxatdan o'tgan minimarketlar va ularning egalari hamda taklif kodlari
- `dokon_azolari` — qaysi foydalanuvchi qaysi do'konda qaysi rolda (ega/sotuvchi) ishlashi
- `tovarlar` — do'kon mahsulotlari, kelish va sotish narxlari hamda o'lchov birliklari
- `operatsiyalar` — sotuv, xarajat va qaytarish (vozvrat) yozuvlari, to'lov turi va "tahrirlangan" holati
- `qarzlar` — nasiyaga berilgan qarzlar, mijoz ma'lumotlari, holati va qarz to'lovlari tarixi

## 8. Qoidalar

- **Valyuta va birliklar:** Faqat so'm (UZS). Birliklar: `dona`, `kg`, `litr`, `pachka`, `blok`.
- **Sof foyda formulasi:** Har bir sotilgan tovar bo'yicha `(sotish narxi - kelish narxi) * miqdor` yig'indisidan kunlik xarajatlar ayiriladi.
- **Narx o'zgarishi:** Sotish narxini sotuvchi, kelish narxini faqat do'kon egasi o'zgartira oladi; eski operatsiyalar o'sha paytdagi narxda saqlanadi.
- **To'lov turlari:** Naqd, Karta (terminal/Click/Payme) va Nasiya — kassada har biri alohida ko'rinadi (ilova ichida onlayn to'lov qabul qilinmaydi).
- **Xarajatlar:** Summa, izoh va tur (`tovar xaridi`, `ijara/kommunal`, `oylik`, `boshqa`) bilan naqd yoki kartadan ayiriladi.
- **Qarz (nasiya):** Mijoz ismi, telefoni va summa bilan yoziladi; puli to'langanda kassaga kirim bo'ladi.
- **Bekor qilish va vozvrat:** Eski yozuv o'chirilmaydi — xato bo'lsa tahrirlanadi (`tahrirlangan` belgisi bilan); mijoz tovarni qaytarsa alohida `Qaytarish (vozvrat)` yozuvi kiritiladi.
- **Holatlar zanjiri:**
  - Yozuv: `faol` -> `tahrirlangan`
  - Qarz: `ochiq` -> `qisman to'landi` -> `yopildi`
  - Kunlik hisob: sanaga qarab avtomatik ajraladi
- **To'qnashuv:** Har operatsiya alohida yoziladi va kassa jami avtomatik yig'iladi — ikki kishi bir vaqtda kiritsa ham to'qnashmaydi.
- **Maxfiylik va nizo:** Barcha moliyaviy raqamlar va qarz ro'yxati faqat shu do'konga ko'rinadi; do'kon ma'lumotlari bo'yicha maxfiylik kelishuvi (oferta) taqdim etiladi. Nizoni do'kon egasi yozuv tarixi va "tahrirlangan" iziga qarab o'zi hal qiladi.

## 9. Platforma va sharoit

- **Platforma:** Telegram ichida (Telegram Mini App) — alohida ilova o'rnatmasdan, kirish va kunlik hisobot ham Telegram orqali.
- **Quruvchi:** Foydalanuvchi Antigravity bilan birgalikda.
- **Byudjet:** Mutlaqo bepul ($0), tashqi pullik servislarga pul to'lanmaydi.
- **Tashqi integratsiyalar:** Faqat Telegram (kirish + kunlik hisobot/bildirishnoma xabari).
- **Zaxira kanal:** Internet/server vaqtincha o'chsa, vaqtincha qog'oz/Telegramga yozib turib, tizim ishlagach kiritiladi.

## 10. Ochiq savollar

- Birinchi yilda kutilayotgan minimarketlar va foydalanuvchilar soni — *mo'ljal: S6 (ishga tushirish) sprintida bepul hosting limitlarini tekshirishda*.

## 11. V1'ga kirmaydiganlar

- Soliq / onlayn-KKM (OFD) va chek printeri integratsiyasi
- To'liq ombor qoldig'i, reviziya va yetkazib beruvchilar boshqaruvi
- Shtrix-kod skaneri
- Ko'p filialli tarmoq boshqaruvi
- Murakkab grafik-analitika
- Ilova ichida onlayn to'lov qabul qilish
- Offline (internetsiz) rejim

---

*Do'konHisob · projectbuilder plugin bilan yaratilgan*
