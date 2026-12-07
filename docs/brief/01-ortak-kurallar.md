# Tüm araştırma görevleri için ortak kurallar

Bağlam: `docs/brief/00-fikir.md` kurucunun ilk fikri. Önce onu baştan sona oku.
Bu aşama yalnızca araştırma ve karar dokümanı. Kanal açma, içerik yayınlama, hesap oluşturma,
form doldurma, kimseye mesaj atma YOK. Git commit/push YAPMA (koordinatör yapacak).
Yalnızca sana verilen çıktı dosyasına yaz.

## Dil ve ton
- Çıktı Türkçe. Kaynak başlıkları ve alıntılar özgün dilinde kalabilir.
- Kurucunun varsayımlarını doğru kabul etme. Her bölümde "bu varsayımı destekleyen / çürüten" kanıtı ayrı yaz.
- Abartma, satış dili yok. Emin olmadığın yerde "doğrulanamadı" de.

## Kanıt kuralları (en önemli kısım)
- Her olgusal iddia için doğrudan URL ver. Erişim tarihi: 2026-12-06.
- YouTube: kanal ve video için doğrudan `https://www.youtube.com/...` bağlantısı. Abone sayısı,
  video izlenme, süre, yayın tarihi gibi sayıları **kendin ölçtüğün yöntemle** yaz
  (ör. `curl` ile sayfadaki `ytInitialData` / `ytInitialPlayerResponse` JSON'u, ya da Social Blade).
  Ölçemediğin sayıyı tahmin etme; "ölçülemedi" yaz. Bulduğun bağlantıların gerçekten açıldığını
  `curl -sI` veya sayfa içeriğiyle kontrol et; ölü/uydurma bağlantı bırakma.
- Kitap: yazar, yayınevi, yıl, ISBN (varsa) ve satıcı/yayıncı ya da katalog bağlantısı.
- Akademik iddia: makale künyesi + DOI veya kalıcı bağlantı. Mümkünse meta-analiz/derleme tercih et.
  Çalışmanın neyi gerçekten gösterdiğini (örneklem, bağlam, etki büyüklüğü) ve bu projeye ne kadar
  aktarılabileceğini ayrı yaz. Laboratuvar bulgusunu YouTube'a otomatik genelleme.
- Her bölümü iki kısma ayır: **Kanıt ne diyor** ve **Bizim önerimiz / yorumumuz**.
- Telif: Başkasının ders metnini, slaytını, kelime listesini birebir kopyalama. Nasıl *yararlanılacağını*
  (yapı fikri, doğrulama kaynağı, lisans durumu) yaz. Açık lisanslı veriyi (ör. Quranic Arabic Corpus,
  Tanzil) lisans koşuluyla birlikte belirt.

## Biçim
- Markdown. Başta 5–10 maddelik "Özet ve en önemli bulgular".
- Sonda "Açık sorular / test edilmesi gerekenler" ve tam "Kaynakça" listesi.
- Tablo kullanabilirsin. Gereksiz uzunluk yok; ama yüzeysel de olma.
