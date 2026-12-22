# Sarfxarajat — Shaxsiy moliya nazorati (PWA)

Telefon (Android / iPhone) va noutbukka (Windows / macOS, Chrome / Edge) ilova sifatida o'rnatiladigan, **internetga bog'liq bo'lmagan** shaxsiy daromad va xarajat nazorati ilovasi.

## Imkoniyatlari
- Daromad va xarajatlarni qo'shish, **tahrirlash** va o'chirish
- Oylik balans, xarajat limiti va ogohlantirishlar
- Kategoriyalar bo'yicha grafik tahlil (donut diagramma va ustunlar)
- Qidiruv va filtrlar (oy, tur, kategoriya, izoh)
- Yorug' / Qorong'i (Light / Dark) mavzu
- CSV (Excel / Google Sheets) eksport va JSON zaxira/tiklash
- **To'liq oflayn ishlash** (lokal `styles.css` va Service Worker `sw.js`)
- **PWA o'rnatish** — telefon va kompyuterga alohida ilova sifatida o'rnatiladi

## O'rnatish
- **Android (Chrome):** Saytni oching → `⋮` menyu → **Ilovani o'rnatish** (yoki ilova ichidagi **"O'rnatish"** tugmasi).
- **iPhone / iPad (Safari):** Saytni oching → **Ulashish (Share)** → **Bosh ekranga qo'shish**.
- **Noutbuk (Chrome / Edge):** Manzil satrining o'ng chetidagi **o'rnatish** belgisini bosing.

## Ma'lumotlar saqlanishi
Barcha ma'lumotlar faqat qurilmangiz brauzerida (`localStorage`) saqlanadi. Telefon va noutbuk o'rtasida ma'lumot ko'chirish uchun **Zaxira (JSON)** va **Tiklash (JSON)** tugmalaridan foydalaning.
