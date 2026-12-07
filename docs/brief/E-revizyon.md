# Görev E: PLAN.md revizyonu (koordinatör denetimi sonrası)

Denetim sonucu (2026-12-06): PLAN.md'deki sıklık sayıları QAC verisinden birebir yeniden hesaplandı (24→%37,07,
60→%50,15, 100→%57,53, 180→%65,98, 300→%73,65). Dört Arapça alıntı Tanzil Uthmani ile Unicode NFC
normalizasyonundan sonra eşleşiyor. İçerik doğru; sorun okunabilirlik ve birkaç eksik.

Yalnızca `docs/PLAN.md` dosyasını düzenle. Doğrulanmış sayıları, kaynakları ve bağlantıları koru; yeni iddia
eklersen aynı kanıt kurallarına uy (`docs/brief/01-ortak-kurallar.md`). Git commit yapma.

## Yapılacaklar
1. **Okunabilirlik.** Kurucu bu dokümanı okuyup karar verecek. Cümleler şu an çok sıkışık ve telgraf üslubunda
   (ör. "Ok ve karşılık sırayla kaybolur."). Bütün dokümanı akıcı, sıcak ama net Türkçeyle yeniden yaz. Her
   tablo hücresi kendi başına anlaşılsın. Uzunluk %30'dan fazla artmasın.
2. **Bölüm 1'i yeniden kur.** Kurucunun ilk sorusu buydu. Üç açık alt başlık:
   - **Neden tutabilir** (3–5 madde, her biri kanıt bağlantısıyla),
   - **Neden tutmayabilir** (3–5 madde; rakip yoğunluğu, ödev yapmayan YouTube izleyicisi, uzman denetimi
     maliyeti/bulunabilirliği, ezber–anlama karışması, algoritmanın kısa izleme süresini cezalandırma *hipotezi* vb.),
   - **İlk olarak neyi denemeye değer** (tek paragraf + 3 maddelik somut ilk adım).
   Ardından kurucunun varsayımlarını tek tabloda değerlendir: varsayım | durum (destekleniyor / kısmen /
   çürütüldü / doğrulanamadı) | kanıt bağlantısı. Varsayımlar: hedef kitle tanımı, "benzer kanal çok az",
   20–30 dk ders, yüzü görünmeyen slayt+ses formatı, ElevenLabs, Math Academy benzeri ilerleme YouTube'da
   mümkün, önce Türkçe sonra İngilizce.
3. **Ders akışı tablosu.** Bölüm 3'teki dakika tablosunu kurucunun istediği sütunlara ayır: Dakika | Ekranda ne
   var | Ne duyuluyor | İzleyici ne yapıyor | Cevabını nasıl kontrol ediyor | Ne zaman tekrar edecek.
4. **Kurucuya açık kararlar** bölümü ekle (Yol haritasından önce): kurucunun vermesi gereken kararlar, her biri
   için önerin. En az: Arapça/ilahiyat uzmanı kim olacak ve saat bütçesi; pilot gönüllülerine nasıl ulaşılacak;
   haftalık çalışma süresi vaadi (2 saat mı); tilavet için kâri kaydı mı izinli harici kayıt mı; kanal adı/anlatıcı
   karakteri gerekip gerekmediği; repo herkese açık (public) — pilot test maddeleri ve cevap anahtarları public
   repoya konmamalı, bunların nerede tutulacağı.
5. **Üretim akışına teknik notlar** (Bölüm 7, Metin ve anlam satırı ve altındaki notlar):
   - Tanzil Uthmani metni Unicode NFC değil (ör. şedde U+0651 kesreden U+0650 önce). Kontrol betiği karşılaştırmayı
     NFC normalize ederek yapsın, ama slayta ve altyazıya Tanzil'in özgün dizisi aynen gitsin (lisans metnin
     değiştirilmemesini istiyor).
   - Tanzil `txt-2` çıktısında Fâtiha ve Tevbe dışındaki surelerin 1. ayet satırının başında besmele var
     (ör. 114:1). Ayet/kelime aralığı çıkarırken bunu ayıkla ve test et.
   - Test maddeleri ve cevap anahtarları `assessment/` altında olmamalı, public repoya girmemeli; özel bir
     depoda/klasörde tutulmalı.
6. TL;DR kutusunu yeni Bölüm 1 ile uyumlu, 6 maddeyi aşmayacak şekilde güncelle.

Bitince 5 satırlık özet ver.
