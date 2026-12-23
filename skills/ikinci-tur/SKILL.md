---
name: ikinci-tur
description: Bitmiş bir çıktıyı ikinci turda iyileştirir. Can belirsiz bir geri bildirim verdiğinde ("olmamış", "daha iyi yap", "bilemedim", "çok boşluk var", "güzelleştir", "AI kokuyor") ya da ikinci tur istediğinde kullan.
argument-hint: "[varsa takıldığın yer]"
---

Geri bildirim: $ARGUMENTS

Belirsiz geri bildirimi Can'a geri sorma; somutlaştırmak senin işin.

1. Son çıktıyı hedef kitlenin göreceği haliyle aç ve bak (ekran görüntüsü, render, yazdırılmış hali). İlk istekteki hedefi yeniden oku.
2. `elestirmen` alt ajanına yalnızca hedefi, hedef kitleyi, çıktının yolunu ve Can'ın sözünü aynen ver. Kendi gerekçeni verme.
3. Geri bildirimi en fazla 5 somut değişikliğe çevir. Her biri "nerede, ne, neden" olsun. Can'ın sözüyle ilgisi olmayanı yapma, sonda listele.
4. Uygula. **İşaretlenmeyen her şey olduğu gibi kalır.** Görsel ya da metinse önceki sürümü sakla (commit ya da `_v1` kopya) ki karşılaştırılabilsin.
5. Eski ve yeniyi yan yana değerlendir. Yeni sürümün daha kötü olduğu yer varsa eskisine dön.
6. Rapor: değişen 5 şey, hâlâ zayıf olan tek şey. Tur sınırı 2; üçüncüsünü ancak Can isterse yap.

Türe göre bakılacaklar:
- **Ekran/dashboard:** asıl rakam ilk bakışta okunuyor mu, boş alan içerik sayısına göre ölçekleniyor mu, gerçek çözünürlükte (TV, telefon, kiosk) taşma var mı, birim insanın konuştuğu birim mi (2880 dakika değil 48 saat).
- **Mail/teklif/metin:** istek ilk iki cümlede mi, silinebilecek cümle var mı, doğrulanmamış iddia ya da istenmemiş taviz var mı.
- **Excel/rapor:** toplamlar kaynağı tutuyor mu, formül mü sabit değer mi, okuyan hangi kararı verecek.
