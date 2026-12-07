# Kur’an Arapçası kursu için karar planı
6 Aralık 2026 · Kurucuya öneri

> **TL;DR — Özet ve en önemli bulgular**
> - Üç derslik kapalı bir pilot öneriyoruz. Asıl soru, öğrencinin bir hafta sonra yeni bir ayette iki adın ilişkisini kendi başına kurup kuramadığı.
> - Türkçede benzer dersler var. Kursun farkı, öğrenciye yanlışını bulma ve başka bir ayette yeniden deneme fırsatı vermesi olabilir. [Rakip örnekleri][ilim] · [Kelime kursu][elli]
> - Tanıdık bir ayetle başlayalım. İlerlemeyi ölçerken öğrencinin mealini zaten bildiği örnekleri ayıralım.
> - İlk denemede dokuz dakika video ve on beş dakika bireysel çalışma öneriyoruz. Bu sürelerin hedef kitleye uygunluğu henüz doğrulanamadı. [Video araştırması][guo]
> - En sık 100 lemma, etiketli gövde geçişlerinin %57,53’ünü kapsıyor. Cümleyi anlama becerisini ayrıca ölçelim. [QAC v0.4][raw]
> - İlk bütçeyi alıştırmalara ve bağımsız uzman denetimine ayıralım. Yıllık seri ve İngilizce sürüm için pilot sonucunu bekleyelim.

## 1. Dürüst değerlendirme

**Kanıt ne diyor**

### Neden tutabilir

- Fâtiha’yı kelime kelime açıklayan Türkçe bir derste izleyicilerin devamını istemesi, bildiği bir ayeti anlamak isteyen bir kitleye işaret ediyor. [İlim Halkası][ilim]
- İkinci dil araştırmalarında çalışmayı günlere yaymak öğrenmeyi destekliyor. Bu bulgu, aynı yapıya birkaç gün sonra dönmeyi denemek için gerekçe sunuyor. [Kim ve Webb][kim]
- Üniversite derslerinde anlatım arasına hatırlama soruları eklemek öğrenmeye yardımcı olmuş. İzleyiciye cevabı göstermeden önce söz vermek bu yaklaşımın denenebilir bir karşılığı. [Szpunar ve arkadaşları][szp]

### Neden tutmayabilir

- İzleyicinin zaten kelime, gramer ve hafıza odaklı Türkçe seçenekleri var. Yalnızca daha güzel slaytlar hazırlamak kursu seçmesi için yeterli olmayabilir. [İlim Halkası][ilim] · [MUHKEM][muhkem]
- Videoyu isteyerek izleyen kişi kâğıdı açmayabilir. Kısa izleme süresinin YouTube önerilerinde dezavantaj yaratması da bir hipotez. Video araştırması bu kanalın keşfedilme olasılığını ölçmüyor. [Guo ve arkadaşları][guo]
- Bir ayetin mealini ezberden söylemek, iki kelime arasındaki bağı anlamış gibi görünebilir. Özellikle hafızlarda kaç yeni örnek gerekeceği doğrulanamadı. [Ölçme tasarımı](arastirma/C-ogrenme-bilimi.md)
- Metni ve anlamı bağımsız denetleyecek uzmanın bulunabilirliği ve ders başına maliyeti henüz bilinmiyor. İki derslik haftalık tempo, uzman süresini aşıyorsa yayın seyrelmeli.

**Bizim önerimiz / yorumumuz**

### İlk olarak neyi denemeye değer

“Kimin Rabbi?” sorusunu üç ders boyunca farklı ayetlerde izleyelim. Tanıdık pasaj ilk derse anlam kazandırır. Yatırım kararını ise yedi gün sonra, öğrenci açıklama olmadan yeni bir parçada aynı ilişkiyi kurduğunda verebiliriz.

1. Uzmanla üç dersin örneklerini seçelim ve gizli ölçüm formlarını ayrı hazırlayalım.
2. Üç gruptan sekizer gönüllüyle başlayıp ilk yazılı cevapları ve tekrara dönüşleri kaydedelim.
3. Son dersten yedi gün sonra cevapları iki değerlendiriciye bağımsız puanlatalım ve Bölüm 5’teki karar kuralını uygulayalım.

| Kurucunun varsayımı | Durum | Kanıt bağlantısı ve sınırı |
|---|---|---|
| Harekeli metni okuyup anlam için meale dönenlere ulaşabiliriz. | Kısmen | Türkçe örnekte ilgi görülüyor. Düzenli çalışacak kitlenin büyüklüğü bilinmiyor. [Örnek ders][ilim] |
| Benzer kanal çok az. | Çürütüldü | Birden fazla yakın seçenek farklı yöntemlerle aynı ihtiyaca sesleniyor. [İlim Halkası][ilim] · [Şadi Eren][sadi] · [Necla Yasdıman][necla] |
| Bir ders için 20–30 dakika uygun. | Doğrulanamadı | MOOC izleme verileri bu kitle için ideal toplam çalışma süresini vermiyor. [Guo ve arkadaşları][guo] |
| Eğitmenin görünmediği slayt ve ses biçimi yeterli. | Doğrulanamadı | Görsel öğretim örnekleri var. Bu biçimde bağımsız çözüm başarısı gösterilmedi. [Rakip incelemesi](arastirma/A-rakipler.md) |
| ElevenLabs Türkçe anlatıma uygun. | Doğrulanamadı | Erişim var. Dinleyicinin anlaşılırlık ve güven değerlendirmesi eksik. [Kurucunun başlangıç fikri](brief/00-fikir.md) · [Ses araştırması](arastirma/C-ogrenme-bilimi.md) |
| Math Academy benzeri ilerleme YouTube’da kurulabilir. | Kısmen | Aralıklı tekrarın dayanağı var. Öğrencinin kendi yanlışını ve takvimini takip edebilmesi pilotta sınanacak. [Kim ve Webb][kim] · [Yöntem incelemesi](arastirma/C-ogrenme-bilimi.md) |
| Önce Türkçe, ardından İngilizce sürüm hazırlamak uygun. | Doğrulanamadı | Bu sıra kurucunun tercihi. Türkçe pilot İngilizce talebi veya uyarlama maliyetini ölçmeyecek. [Başlangıç fikri](brief/00-fikir.md) |

## 2. Konumlandırma ve gerçek fark

**Kanıt ne diyor**

“Benzer kanal çok az” varsayımı örneklerle çürütülüyor. İlim Halkası Fâtiha’yı kelimelerle çözüyor, Şadi Eren önceki örneklere dönüyor, Necla Yasdıman kelime meali, i‘rab ve tefsiri birleştiriyor. Kuranı Anlama sıklıkla, MUHKEM animasyon ve hafıza çalışmasıyla başlıyor. İncelenen açık derslerden yedi günlük bağımsız aktarım sonucu doğrulanamadı. [İlim Halkası][ilim] · [Şadi Eren][sadi] · [Necla Yasdıman][necla] · [Kuranı Anlama][elli] · [MUHKEM][muhkem]

**Bizim önerimiz / yorumumuz**

Öğrenci “âlemlerin Rabbi” örneğini izledikten sonra başka bir tamlamayı kendi başına çözebilmeli. “İnsanların Rabbi” yerine “Rabbin insanları” yazarsa iki adı da tanımış olabilir. “Kimin Rabbi?” diye sorup cevabı Arapça parçada göstermesini isteyelim. Böylece hangi ilişkiyi ters kurduğunu görebilir. Hafızlarda ezberin, ilahiyat eğitimi almamış yetişkinlerde terimlerin, gençlerde ise telefondan çalışmanın çözümü nasıl etkilediğini izleyelim. Kurs geliştikçe uzmanların denetlediği eşdeğer sorular ve anonim hata kayıtları, hangi açıklamanın sonraki ayette işe yaradığını gösterebilir.

Yayın kararı çıkarsa kısa bir videoda tek bir ilişkiyi gösterip izleyiciyi numaralı ana derse yönlendirelim. Kaç kişinin Shorts’tan derse geçtiğini, ikinci derse döndüğünü ve alıştırmayı teslim ettiğini ayrı izleyelim. Öğrenme kararını yazılı çözümler belirlesin.

## 3. Ders modeli

**Kanıt ne diyor**

İkinci dil meta-analizi aralıklı çalışmada orta-büyük yarar bildiriyor. Üniversite derslerinde araya bellek soruları koymak öğrenmeyi destekledi. MOOC videolarında kısa bölümlerin izlenmesiyle ilgili gözlem, ideal ders süresini belirlemiyor. Türkçe Kur’an Arapçasında aynı etki büyüklüğü doğrulanamadı. [Kim ve Webb][kim] · [Szpunar ve ark.][szp] · [Guo ve ark.][guo]

**Bizim önerimiz / yorumumuz**

Örnek oturumun sorusu “Kimin Rabbi?” Aşağıdaki süreler oynatıcıdaki dokuz dakikayı ve izleyicinin ayrıca ayırdığı on beş dakikayı gösterir. Ayet parçaları kaynak yazımıyla alınmıştır.

| Dakika | Ekranda ne var | Ne duyuluyor | İzleyici ne yapıyor | Cevabını nasıl kontrol ediyor | Ne zaman tekrar edecek |
|---|---|---|---|---|---|
| 0–1 | Fâtiha’nın رَبِّ ٱلْعَٰلَمِينَ parçası görünür. [Tanzil 1:2][f] | Anlatıcı “Kimin Rabbi?” diye sorar. | İlk tahminini söyler. | Tahminini bir sonraki açıklamayla karşılaştırır. | 3. dakikada yardımsız dener. |
| 1–3 | Bir ok iki adı birbirine bağlar. | Anlatıcı iki adı okur ve Türkçede neden “âlemlerin Rabbi” dediğimizi açıklar. | Her iki dilde adların sırasını izler. | “Kimin?” sorusuna karşılık gelen adı ekranda bulur. | 3. dakikada aynı bağı kurar. |
| 3–5 | Önce bağlantıyı gösteren ok, sonra Türkçe karşılık gizlenir. | “Videoyu durdur ve tamlayanı işaretle.” | Hangi adın soruyu yanıtladığını gösterir. | Video sürünce kendi işaretini yeniden beliren okla karşılaştırır. | 5. dakikada yeni örneğe geçer. |
| 5–7 | Nâs’ın بِرَبِّ ٱلنَّاسِ parçası görünür. [Tanzil 114:1][nas] | Anlatıcı baştaki edatı ayırarak okur. | Türkçesi görünmeden parçanın anlamını söyler. | “İnsanların Rabbine” karşılığıyla kendi cevabındaki yönü ve edatı kontrol eder. | 7. dakikada iki örneğe birlikte döner. |
| 7–9 | İki pasajın yerini ayet numaraları ve iki boş kutu alır. | “İki adda nasıl bir ilişki gördün?” | Bağı kendi cümlesiyle açıklar. Dilerse bugün ne fark ettiğini söyler. | Açıklamasını ekrandaki örnek cevapla karşılaştırır. | Video bitince kâğıtta dener. |
| 9–15 | Video kapanır. İki pasaj çalışma kâğıdındadır. | Sesli yönerge sona ermiştir. | İki bağı çizer ve Türkçelerini yazar. | İlk cevabını saklar, anahtarı 15. dakikada açar. | 15–20. dakikalarda yanlış adımı yineler. |
| 15–20 | Kâğıtta veya telefonda alıştırma anahtarı açıktır. | Sessiz çalışır. | Hatasını kelime, yön veya edat olarak işaretler. | Yanlış adımı yeniden çözüp anahtarla karşılaştırır. | Ertesi gün iki bağı hatırlamaya çalışır. |
| 20–24 | Çalışma kâğıdında tekrar tarihleri için kutular vardır. | Sessiz çalışır. | Üç tarihi takvimine yazar. | İlk iki tekrarda Türkçeyi kapatır, yanıtladıktan sonra açar. | 1. ve 3. gün aynı ilişkileri, 7. gün yeni bir örneği çözer. |

Başlangıç için numaralı oynatma listesi, tek sayfalık alıştırma, telefonda okunabilen anahtar ve tekrar takvimi yeterli olabilir. İki grupta da geri dönenlerin en az üçte biri neyi ne zaman çalışacağını karıştırırsa önce kâğıdı sadeleştirelim. Sorun sürüyor ve elle takip haftada iki saati aşıyorsa öğrenciye sıradaki tekrarı ve önceki hatasını gösteren küçük bir araç deneyelim.

## 4. Ölçülebilir müfredat

**Kanıt ne diyor**

Bir lemma, çekimli biçimlerin bağlandığı sözlük maddesidir. QAC verisinde lemma etiketi taşıyan 74.608 gövde geçişi var. En sık 100 lemma bunların 42.921’ini kapsıyor (%57,53). Yalnızca isim, özel isim, sıfat, fiil ve zarfları kendi aralarında sıralarsak ilk 100 madde 52.199 geçişin 23.882’sini kapsıyor (%45,75). Hesapta önek ve sonekler ayrı kelime sayılmıyor. Bu oranlar bir kelimeyle karşılaşma sıklığını anlatır. Öğrencinin ayeti anlayıp anlamadığını yazılı çözümü gösterir. [QAC verisi][raw] · [Yöntem ve kod](arastirma/B-kaynaklar.md)

**Bizim önerimiz / yorumumuz**

Haftalık iki saati şöyle deneyelim. İki yeni derse 24’er dakika, üç tekrara 12’şer dakika, bağımsız okumaya da 36 dakika ayıralım. Ayda dört öğretim haftasıyla yılda 96 ders eder. Kalan haftalar telafiye ayrılabilir. Tablodaki sıklık değerleri en sık N lemma için hesaplanmıştır. Öğretim sırası önkoşullara göre değiştiğinde seçilen kelimelerin kapsamını yeniden hesaplayalım. Aylık hedefler pilot sonucuna göre ayarlanabilir.

| Dönem | En sık lemmaların kapsamı | Derste çalışılacak yapı ve pasaj | Yeni metinde kelime hedefi | Yeni metinde anlam hedefi |
|---|---|---|---|---|
| 1. aya kadar, ders 1–8 | 24 lemma, 27.655 geçiş (%37,07) | Fâtiha 1:2–5 ile iki isimli tamlama, edat ve bağlı zamir çalışılır. | 10 biçimden 8’ine bağlama uygun karşılık verir. | 5 parçanın 3’ünde iki adın ilişkisini Türkçe kurar. |
| 3. aya kadar, ders 9–24 | 60 lemma, 37.415 geçiş (%50,15) | İhlâs 112:1–4 ile isim cümlesi, sıfat, şahıs ve olumsuzluk çalışılır. | 15 biçimden 12’sini ekinden ayırıp tanır. | 5 cümlenin 3’ünde yüklemi ve olumsuzluğun kapsamını açıklar. |
| 6. aya kadar, ders 25–48 | 100 lemma, 42.921 geçiş (%57,53) | Yûsuf 12:4–6 ile geçmiş ve geniş/şimdiki zaman çekimi, özne ve nesne çalışılır. | 20 çekimli biçimden 16’sını tanır. | 5 cümlenin 4’ünde kimin ne yaptığını söyler. |
| 9. aya kadar, ders 49–72 | 180 lemma, 49.223 geçiş (%65,98) | Kehf 18:9–13 ile bağlaç, ilgi cümlesi ve zamirin hangi ada döndüğü çalışılır. | Önceki aylardan seçilen 25 biçimden 20’sini tanır. | İkişer cümlelik 5 parçanın 3’ünde olayların bağını ve zamirin karşılığını gösterir. |
| 12. aya kadar, ders 73–96 | 300 lemma, 54.951 geçiş (%73,65) | Yûsuf 12:89–92 ile şart ve sonuç, vurgu ve konuşan kişinin değişimi çalışılır. | 30 biçimden 24’ünü tanır. | 5 yeni pasajın 4’ünde ana düşünceyi yazar ve metinden iki işaretle gerekçelendirir. |

Her ölçümde hedef dışı nadir sözcüğe yalın sözlük ipucu ver, hedef kelimeyi ipucusuz sor. İpucu kullanımını kaydet. Öğretim örnekleri ve aylık test havuzu ayrı tutulur. Öğrenciye sunulabilecek iki hedef cümlesi:

- “İlk ayın sonunda daha önce çözmediğin beş kısa ayet parçasının üçünde ‘kimin nesi?’ ilişkisini bulup kendi Türkçenle ifade etmeyi hedefleyeceksin.”
- “Altıncı ayda beş yeni cümlenin dördünde kimin ne yaptığını göstermek ve cevabını Arapça metinden kontrol etmek için çalışacaksın.”

| Ders | Başlık | Ders | Başlık |
|---|---|---|---|
| 1 | Kimin Rabbi? İki adı bağlamak | 7 | Zamir kime dönüyor? |
| 2 | İki tamlayan: “ve” neleri bağlıyor? | 8 | Karışık okuma ve ilk ay kontrolü |
| 3 | Tamlamayı daha uzun ayette bulmak | 9 | İsim cümlesinde kimden söz ediliyor? |
| 4 | Adın başındaki edatı ayırmak | 10 | Ne söyleniyor? Yüklemi bulmak |
| 5 | Sıfat mı, tamlayan mı? | 11 | Fiilde kişi işaretini okumak |
| 6 | Ada bitişen kişi zamiri | 12 | Olumlu ve olumsuz cümleyi karşılaştırmak |

Önce aynı ilişkiyi üç bağlamda çalıştırıyoruz. Ardından karıştırılan komşu yapıyı ekliyor, bağımsız cümleye geçmeden ek ve gönderimi sağlamlaştırıyoruz.

## 5. Pilot ve karar kuralı

**Kanıt ne diyor**

C’nin Felak 113:1 önerisi hedef kitlede Türkçe mealin hatırlanmasına açık. Aynı sorun hafızlarda daha geniş bir ayet havuzu için geçerli olabilir. Bir örneği az bilinir seçmek tek başına yeterli güvence sağlamaz. Bilinen sözcüğü geri çağırma deneyleri de yeni bir cümleyi çözmeyi doğrudan ölçmüyor. [C araştırması](arastirma/C-ogrenme-bilimi.md) · [Karpicke ve Roediger][kar]

**Bizim önerimiz / yorumumuz**

Üç ders boyunca öğrenci aynı yapıyı önce açıklamayla görür, sonra yönlendirmeyle çözer ve son olarak kendisi bulur. Kapalı pilot için ilahiyat eğitimi almamış yetişkinlerden, hafız olmayan 18–24 yaşındaki gençlerden ve yetişkin hafızlardan sekizer gönüllü hedefleyelim (24 kişi). Katılımcılar kısa, harekeli bir pasajı okuyabilmeli ve anlamını çıkarmak için desteğe ihtiyaç duymalı. Başlangıçta eğitim geçmişlerini ve okuma hızlarını kaydedelim.

1. **Başlangıç ölçümü.** Dört kısa parçada her çözümden önce iki soru soralım. “Bu ayetin mealini biliyor musun?” ve “Arapçasını ezbere biliyor musun?” Her biri için “evet”, “hayır” veya “emin değilim” yanıtı alınsın. Meali bilinen veya bundan emin olunmayan maddeleri ayrı raporlayıp yerlerine eş güçlükte yedek kullanalım. Yalnızca Arapçasını ezbere bilenleri ayrıca işaretleyelim. Ön testte cevapları göstermeyelim.
2. **Eşdeğer formlar.** Her grupta katılımcıların bir kısmı önce A, sonra B formunu, diğerleri ters sırayı alsın. Her formda iki tek tamlayanlı ve iki eşgüdümlü tamlayanlı örnek bulunsun. Hiçbir katılımcı aynı maddeyi iki kez görmesin. Test ayetlerini ders, ödev ve tekrar dışında tutalım. Hedef dışı adlara iki formda da aynı türden sözlük ipucu verelim.
3. **Bir hafta sonra.** İlk hafta üç ders ve bunları izleyen 1. ve 3. gün tekrarları uygulanır. Son dersten yedi gün sonra öğrenci diğer formu çözer. Her maddede aynı iki önbilgi sorusunu yeniden yanıtlar. İlk yazılı cevabı öğretmen yardımı, meal veya anahtar olmadan alalım. Meali bilinmeyen dört madde tamamlanamazsa ölçümü eksik sayalım.
4. **Puanlama.** Her maddede üç ayrı beceriye 0 veya 1 puan verelim. Kelime tanıma (K) için öğrenci “Rab” anlamındaki sözcüğü ipucusuz bulur. Yön ve sınır (Y) için baş ismi ve bütün tamlayanları gösterir. Ana anlam (A) için parçadaki ilişkiyi Türkçe eksiksiz kurar. Eş anlamlı cevapları kabul edelim. İki değerlendirici katılımcının kimliğini ve cevabın hangi testten geldiğini görmeden puanlasın. Ayrışan puanları anahtara dönerek birlikte karara bağlasınlar.

**Puanlayıcı eğitimi için açık örnekler.** Müzzemmil 73:9’daki رَّبُّ ٱلْمَشْرِقِ وَٱلْمَغْرِبِ ve Şuarâ 26:24’teki رَبُّ ٱلسَّمَٰوَٰتِ وَٱلْأَرْضِ parçaları, bir baş isme iki adın bağlanmasını gösterir. Bunları puanlayıcılarla kapsam ve yön üzerinde konuşmak için kullanalım. Herkese açık bu iki örneği pilotun asıl ve yedek formlarından çıkaralım. [Tanzil 73:9][m] · [Tanzil 26:24][su]

Öğrenci, mealini bilmediği dört maddenin en az üçünde hem Y hem A puanı alırsa başarı eşiğine ulaşır. Ön testte zaten bu düzeyde olanları ayrı gösterelim. Raporda başlayan ve iki ölçümü tamamlayan kişi sayıları, bilinen ve yedekle değiştirilen maddeler, grup sonuçları, üç puanın ön ve son dağılımları ve bireysel değişim yer alsın. Beğenileri, izlenmeleri ve tanıdık ayetteki fark edişleri ayrı kaydedelim.

- **Devam edelim.** 24 kişiden en az 18’i iki ölçümü geçerli maddelerle tamamlamalı. Başlangıçta eşik altında olan en az 12 kişi ölçülebilmeli ve bunların en az üçte ikisi son testte eşiği geçmeli. Üç koşul da sağlanırsa ders 4–12’ye geçelim.
- **Pilotu değiştirelim.** Geçerli ölçüm azsa geri dönüşü veya yedek madde havuzunu iyileştirelim. Geçerli ölçüm yeterli olduğu hâlde başarı düşükse en sık görülen hataya göre örnekleri değiştirip yeni katılımcılarla bir kez daha deneyelim.
- **Yatırımı durduralım.** İkinci pilot da ölçütleri karşılamazsa yıllık seriye geçmeyelim. Her iki deneme için de metinlerin uzman onayı gerekir. Küçük, kontrol grubu olmayan pilot olumlu sonuç verirse yöntemin katkısını incelemek için eşit süreli, yalnızca anlatım alan bir grupla karşılaştıralım.

## 6. Ses kararı

**Kanıt ne diyor**

Ses teknolojisine erişim Türkçe anlatım maliyeti için fırsat. Bu öğrencilerde sentetik sese güven ve Arapça telaffuz doğruluğu doğrulanamadı. Tilavet kullanım şartları sağlayıcı ve kayda bağlıdır. [C araştırması](arastirma/C-ogrenme-bilimi.md) · [Quran Foundation koşulları][terms]

**Bizim önerimiz / yorumumuz**

Aynı Türkçe paragrafı bir insan ve ElevenLabs seslendirsin. Dinleyiciler eşit ses düzeyindeki kayıtları, kaynaklarını bilmeden ve farklı sıralarda dinlesin. Anlaşılırlığı ve sıcaklığı soralım. Editör de vurgu hatalarını ve bunları düzeltmek için gereken süreyi kaydetsin. Sonuç uygunsa Türkçe taslaklarda sentezi kullanalım. Tekil Arapça örnekleri öğretmen, ek sınırları duyulacak bir hızda okusun. Tilaveti ise yetkin bir kâriden, pasajın bütünlüğünü koruyarak alalım. Harici kayıtta okuyucuyu, eseri, ticari video iznini ve atıf koşullarını belgeleyebildiğimizde kaydı kullanalım.

## 7. Üretim akışı

**Kanıt ne diyor**

Tanzil aynen kopyalama, kaynak bağlantısı ve bildirim koşulları koyuyor. QAC v0.4 veri dosyasının GNU GPL başlığı yanında değiştirmeden dağıtım ve atıf bildirimi bulunuyor. Meal, ders kitabı, slayt ve sesin kullanım hakları ayrıca ele alınmalı. [Tanzil lisansı][tz] · [QAC dosya başlığı][raw] · [Ses koşulları][terms]

**Bizim önerimiz / yorumumuz**

| Aşama | Araç ve sorumlu | Bir sonraki aşamaya geçiş ölçütü |
|---|---|---|
| Senaryo | Ders yazarı Markdown kullanır. | Her dersin tek hedefi, açık yönergesi, kabul edilebilir cevapları, sık hataları ve tekrar günleri vardır. Yazar özgün örnek ve görseller hazırlar. |
| Metin ve anlam | Yazar ve Arapça uzmanı sabit Tanzil Uthmani dosyası, Python, QAC ve Kur’an Yolu ile çalışır. | Betik parçayı sure, ayet ve kelime aralığına göre alır. Uzman ekleri ve ilişkileri QAC ile, özgün Türkçe açıklamanın bağlamını meal ve tefsirle denetler. [Tanzil][tz] · [QAC][qac] · [Diyanet][dib] |
| Slayt | Tasarımcı kaynak metni şablona aktarır. | Sağdan sola sıra ve harekeler telefonda okunur. Bağları gösteren oklar renksiz de anlaşılır ve cevap öğrenciye süre tanındıktan sonra görünür. |
| Ses | Ses editörü insan kaydını veya onaylı Türkçe sentezi dinler. | Terimler anlaşılırdır. Ehil okuyucu Arapça telaffuzu ve tilavetin kesildiği yerleri onaylar. Kayıt izni belgelenmiştir. |
| Altyazı | Türkçe editörü ve Arapça uzmanı zaman kodlu VTT dosyasını inceler. | Türkçe satırlar sesle uyumludur. Arapça satırlar kaynak kontrolünden geçmiştir. Ekip son videoda yönü ve zamanlamayı izler. |
| Son kontrol | Bağımsız uzman videoyu telefonda ve masaüstünde inceler. | İlk üç dersin ve test anahtarlarının tamamı onay alır. Yorum farkı ilahiyat uzmanıyla görüşülür. Tartışmalı örnek tek cevaplı testten çıkarılır, açık hatalar yayından önce düzeltilir. |
| Yayın | Kurucu oynatma listesini ve sürüm kaydını yönetir. | Pilot sonunda yayın kararı verilirse açıklamaya çalışma kâğıdı, sonraki ders, kaynaklar, lisans bildirimi ve düzeltme için iletişim yolu eklenir. |

**Metin kontrolünde iki ayrıntı.** Tanzil Uthmani metni bütünüyle Unicode NFC biçiminde değildir. Örneğin kaynakta şedde (U+0651) kesreden (U+0650) önce gelebilir. Kontrol betiği alıntı ile referansın geçici kopyalarını NFC’ye dönüştürerek karşılaştırsın. Slayta ve altyazıya ise doğrudan kaynaktan alınan özgün karakter dizisini aktarsın. Böylece karşılaştırma, lisansın aynen aktarma koşulunu bozmaz. [Uthmani dosyası][download] · [Tanzil lisansı][tz]

Tanzil’in `txt-2` çıktısında Fâtiha ve Tevbe dışındaki surelerin ilk ayet satırı besmeleyle başlar. Betik kelimeleri saymadan önce yalnızca bu satırlardaki besmele önekini ayırsın. Kontrol örnekleri 114:1’de aralığın doğru parçayı verdiğini, 1:1’de besmelenin korunduğunu ve 9:1’de ilk kelimenin atlanmadığını sınasın. [Kaynak dosya][download] · [Nâs 114:1][nas]

`sources/` sürümü, sağlama toplamını ve lisansları saklar. Her ders klasöründe senaryo (`lessons/001/script.md`), ayet aralıkları (`verses.json`), slaytlar, ses, altyazı, çalışma kâğıdı ve uzman incelemesi bulunur. `checks/` referans ve altyazı denetimlerini içerir. Pilot maddeleri, yedekleri ve cevap anahtarları yalnızca özel depoda tutulur. Herkese açık repoda `assessment/` altında veya başka bir yolda paylaşılmaz.

## 8. Kurucuya açık kararlar

**Kanıt ne diyor**

Ders örnekleri ve ses kullanım koşulları tasarımı yönlendiriyor. Uzmanın ayırabileceği süre, gönüllülerin dönüşü ve haftalık yükün uygunluğu henüz doğrulanamadı. [Rakip incelemesi](arastirma/A-rakipler.md) · [Kayıt koşulları][terms]

**Bizim önerimiz / yorumumuz**

| Kurucunun kararı | Öneri |
|---|---|
| Kim denetleyecek, kaç saat ayırabilecek? | Kurucu, Kur’an Arapçası ve tefsir bağlamını değerlendirebilen bağımsız bir ilahiyatçı belirlesin. İlk senaryo ve örnek form için iki saatlik deneme öneriyoruz. Üç dersin toplam saati ve ücreti bu provadan sonra uzmanla kesinleşsin. |
| Pilot gönüllülerine nasıl ulaşılacak? | Onaydan sonra bir yetişkin kursu öğretmeni, bir üniversite topluluğu ve bir hafızlık mezun grubu aracılığıyla davet iletelim. Her çevreden sekiz gönüllü hedefleyelim. |
| Öğrenciye haftada iki saat önerelim mi? | İki saati deneme programı olarak açıklayalım. Katılımcıların gerçek çalışma sürelerini gördükten sonra haftalık vaadi kesinleştirelim. |
| Tilaveti kim okuyacak? | Önceliği yazılı yayın izni veren yetkin bir kâriyle kendi kaydımıza verelim. Bu mümkün olmazsa kullanım kapsamı belgelenmiş harici kaydı seçelim. |
| Kanal adı ve anlatıcı karakteri gerekli mi? | Pilotta açıklayıcı bir çalışma adı ve tutarlı bir anlatım sesi kullanalım. Kalıcı ad ve karakter tasarımını yayın kararına bırakalım. |
| Gizli ölçüm malzemelerine kim erişecek? | Pilot sorularını ve anahtarlarını yalnızca kurucunun ve ölçüm ekibinin eriştiği ayrı bir özel depoda tutalım. Gönüllülere sadece kendilerine atanmış formu uygulama sırasında gösterelim. |

## 9. Yol haritası

**Kanıt ne diyor**

Açık ders örnekleri erişimi gösteriyor. Rakiplerde aynı koşullarda gecikmeli öğrenme, kendi üretim maliyetimiz ve bu formatın geri dönüş oranı doğrulanamadı. [İlim Halkası][ilim] · [A araştırması](arastirma/A-rakipler.md)

**Bizim önerimiz / yorumumuz**

| Zaman | Ne hazır olacak? | Kurucu neye karar verecek? |
|---|---|---|
| 2. hafta | Kurucu ve uzman üç senaryoyu, özel test formlarını ve yedeklerini inceler. Sesli bir slaytı telefonda denerler. | Metinler, haklar, formların güçlüğü ve saat bütçesi uygunsa kapalı pilot başlar. |
| 4. hafta | Üç dersin ardından son dersten yedi gün sonraki yazılı çözümler toplanır. | Kurucu, bağımsız puanlama sonuçlarına göre ders 4–12’ye geçilmesine veya pilotun değişmesine karar verir. |
| 8. hafta | İlk pilot başarılıysa kalan dokuz ders sıralanır ve haftada iki ders üretme kapasitesi kontrol edilir. Diğer durumda düzeltilmiş pilot ve gecikmeli ölçüm tamamlanır. | İkinci denemenin ardından Bölüm 5’teki kurala göre seri sürer veya durur. Kamuya açılma ve Shorts deneyi için ayrıca karar verilir. |

## Açık sorular / test edilmesi gerekenler

**Kanıt ne diyor**

Aralıklı çalışma için araştırma desteği var. Öğrencinin evde ilk cevabını anahtarı açmadan yazacağı ve belirlenen günlerde döneceği henüz doğrulanamadı. [Kim ve Webb][kim]

**Bizim önerimiz / yorumumuz**

Pilotta kaç kişinin ilk cevabını sakladığını, hafızlar için kaç yedek gerektiğini ve bir dersin kaç uzman saati aldığını kaydedelim. Özellikle şu soruyu izleyelim. Tamlamayı ters kuran öğrenci, Türkçe açıklamadan sonra yeni bir ayette yönü bulabiliyor mu? Yayın kararı çıkarsa Shorts üzerinden gelenlerin ikinci derse dönüşünü de ölçelim.

## Kaynakça

**Kanıt ne diyor**

Erişim tarihi 2026-12-06. Araştırma dosyaları yöntem, örneklem ve sınırlılıkları ayrıntılandırır: [A — Rakipler](arastirma/A-rakipler.md), [B — Kaynak ve sıklık hesabı](arastirma/B-kaynaklar.md), [C — Öğrenme bilimi](arastirma/C-ogrenme-bilimi.md).

- Türkçe ders örnekleri: [İlim Halkası, Fâtiha][ilim] · [Şadi Eren, 1. ders][sadi] · [Necla Yasdıman, Fâtiha][necla] · [Kuranı Anlama, %50 kelime kursu][elli] · [MUHKEM, Kur’an Arapçası Eğitimi][muhkem].
- Kim, S. K. ve Webb, S. (2022). The Effects of Spaced Practice on Second Language Learning: A Meta-Analysis. *Language Learning*, 72, 269–319. [DOI][kim]
- Karpicke, J. D. ve Roediger, H. L. (2008). The Critical Importance of Retrieval for Learning. *Science*, 319, 966–968. [DOI][kar]
- Guo, P. J., Kim, J. ve Rubin, R. (2014). How Video Production Affects Student Engagement: An Empirical Study of MOOC Videos. *Learning at Scale*, 41–50. [DOI][guo]
- Szpunar, K. K., Khan, N. Y. ve Schacter, D. L. (2013). Interpolated memory tests reduce mind wandering and improve learning of online lectures. *PNAS*, 110, 6313–6317. [DOI][szp]
- [Quranic Arabic Corpus v0.4, morfoloji dosyası][raw] · [QAC dağıtım sayfası][qac] · [Tanzil metin koşulları][tz] · [Diyanet, Kur’an Yolu][dib] · [Quran Foundation, Developer Terms][terms].
- Arapça alıntıların denetlendiği [Tanzil Uthmani indirmesi][download] ve ayet görünümleri: [1:2][f] · [114:1][nas] · [73:9][m] · [26:24][su].

**Bizim önerimiz / yorumumuz**

Üretimde her alıntıyı ayet, yazım sürümü ve kelime aralığıyla ilişkilendirelim. Buradaki sıklık değerlerini ve akademik bulguları kursa ait öğrenci sonucu olarak sunmayalım.

[ilim]: https://www.youtube.com/watch?v=8t0uf86IYVw
[sadi]: https://www.youtube.com/watch?v=kKdEypPUchs
[necla]: https://www.youtube.com/watch?v=0TJyeZu7JNE
[elli]: https://www.youtube.com/watch?v=_AXrdQ3bGeY
[muhkem]: https://muhkem.org.tr/kurs/sayfa/kur-an-arapcasi-egitimi
[kim]: https://doi.org/10.1111/lang.12479
[kar]: https://doi.org/10.1126/science.1152408
[guo]: https://doi.org/10.1145/2556325.2566239
[szp]: https://doi.org/10.1073/pnas.1221764110
[download]: https://tanzil.net/pub/download/index.php?quranType=uthmani&outType=txt-2&agree=true
[f]: https://tanzil.net/#1:2
[nas]: https://tanzil.net/#114:1
[m]: https://tanzil.net/#73:9
[su]: https://tanzil.net/#26:24
[qac]: https://corpus.quran.com/download/default.jsp
[raw]: https://raw.githubusercontent.com/cltk/arabic_morphology_quranic-corpus/master/quranic-corpus-morphology-0.4.txt
[tz]: https://tanzil.net/docs/Text_License
[dib]: https://kuran.diyanet.gov.tr/tefsir/sure/1/ayet/5?kaynak=1
[terms]: https://api-docs.quran.com/legal/developer-terms/
