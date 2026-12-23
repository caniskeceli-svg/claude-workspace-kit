---
name: gorev
description: Bir işi baştan sona, faz onayı beklemeden bitirir. Can kısa bir cümleyle iş verdiğinde (yeni özellik, araç, analiz, dashboard, "şunu yap", "sıradaki faza geç") kullan. Tek dosyalık küçük düzeltmede kullanma.
argument-hint: "[ne istiyorsun, bir cümle yeter]"
---

İstek: $ARGUMENTS

Can'dan uzun prompt bekleme. Eksikleri repodan, CLAUDE.md'den ve kayıtlı kararlardan sen tamamla.

1. **İş tanımını kendin yaz** (cevabında en fazla 8 satır, onay beklemeden):
   - Sonuç: iş bitince kim neyi yapabilecek?
   - Kapsam dışı: neye dokunmayacaksın?
   - Neye göre değerlendirilecek: 3-5 ölçülebilir kabul ölçütü. Varsa tutturulacak sayı, geçecek test ya da benzemesi gereken görsel.
   - Kendini nasıl kontrol edeceksin: çalıştıracağın komut, karşılaştıracağın toplam ya da bakacağın ekran.
2. **Soru:** Yalnızca cevabı sonucu değiştiren ve repoda bulunamayan bir şey varsa, hepsini tek mesajda sor. Yoksa makul olanı seç, "Kararlar" olarak raporla.
3. **Uçtan uca kaba sürüm**, sonra iyileştir. Fazlara bölsen bile aralarında durma, onay isteme, "devam edeyim mi" diye sorma. Durma sebepleri yalnızca CLAUDE.md'deki "Ne zaman durup sorarsın" listesidir.
4. **Kontrol:** Kabul ölçütlerini tek tek çalıştırarak doğrula. Test kapsamı CLAUDE.md'deki test kuralına göre.
5. **İnsan görecekse** `elestirmen` alt ajanını kullan, bulguları düzelt (en fazla 2 tur).
6. **Rapor:** ölçüt başına geçti/kaldı, verdiğin kararlar, zayıf kalan ya da kontrol edemediğin yerler. En fazla 15 satır.
