# SPRINT 1 — kesim

**Maqsad:** Motor amalni (kirim-chiqim va sotuv yozish) boshidan oxirigacha bitta vertikal kesimda ishlatib ko'rish — ekran -> mantiq -> bazaga saqlash -> kassa va sof foyda yangilanishi.

**Savol:** Ishlaydimi?

## Tasklar

- [ ] Next.js (App Router, TypeScript) + Tailwind CSS + Prisma skeletini yaratish va Neon PostgreSQL bazasiga lokal ulash
- [ ] Minimal Prisma modellari (`Tovar` va `Operatsiya`) + 4 ta seed tovar (non, sut, suv, choy — kelish/sotish narxi va birliklari bilan) va tovarlar ro'yxati ekrani (`dizayn-tz.md` va `DESIGN.md` bo'lsa shularga mos)
- [ ] Tezkor sotuv va xarajat kiritish formasi (tovar, miqdor, to'lov turi: naqd/karta/nasiya) — tekshiruvsiz minimal oqim
- [ ] Operatsiya yaratish API yo'li (`POST /api/operatsiyalar`) va kunlik kassa hamda sof foydani ko'rsatuvchi bosh ekran (`GET /api/kassa`)

## Qabul mezoni

- Lokal serverda (`npm run dev`) bosh ekranda 4 ta seed tovar ko'rinadi
- Tovardan bitta sotuv kiritib "Saqlash" bosilganda yozuv PostgreSQL bazaga tushadi va sahifa yangilanganda ham saqlanib qoladi
- Bosh ekranda kunlik tushum va `(sotish - kelish) * miqdor` bo'yicha sof foyda darhol ko'rinadi

## Hisobot

- 2026-12-29: boshlang'ich hujjatlar paketi va critic raundi yakunlandi (PRD.md, STACK.md, ROADMAP.md, DECISIONS.md, CRITIC.md, sprints/)

## Handoff

Keyingi: S1 kesimni boshlash — Next.js + Tailwind + Prisma skeleti va Neon bazasiga lokal ulanish.
Keyin: Tovar va Operatsiya modellari, 4 ta seed tovar va kunlik kassa bosh ekrani.

---

*Do'konHisob · projectbuilder plugin bilan yaratilgan*
