# Bazalt — ikas Studio theme

![Bazalt](images/kapak.png)

Spor mağazaları için bir ikas teması. Bu sayfada temanın **öne çıkan kurguları** görsellerle anlatılıyor: editörde yaptığın ayarın sitede nasıl göründüğü.
*A sports store theme for ikas. This page shows the key setups: what you set in the editor and what happens on the site.*

**Temayı satın al / Get the theme:** https://themes.ikas.com/tr/temalar/63040f64-5d09-4a04-8bae-5f37beace6d0

**Canlı önizleme / Live preview:** https://dev-bazalt.ikas.shop

> Görsellerin alt kısmında o bölümün **editör paneli** çizili. Tablolardaki numaralar, editör çizimindeki koyu renkli işaretlerdir. Turuncu işaretler yalnız özellikleri gösterir.
> *The lower part of each image shows the editor panel; table numbers match the dark markers there. Orange markers only point out features.*

---

## 1. Ürün kartından satın al · Buy from the product card

Temanın en önemli özelliği. Alıcı kartın üzerine geldiğinde bir deste açılır: renk fotoğrafları, bedenler ve sepete ekle. Ürün sayfasını açmadan bedenini seçip sepete ekler. Hızlı bakış, arama sonuçları ve sepet cebi de sepete ekler.
*On hover, the card opens a deck with color photos, sizes and an add button.*

![Kart destesi](images/kart-destesi.gif)

![Ürün kartından satın al](images/kart-destesi.jpg)

**Kartın davranışı / How the card behaves:**

- Beden seçilmeden "Sepete ekle"ye basılırsa hızlı bakış açılır; sepete eksik ürün girmez.
- Ek seçim isteyen ürünlerde (ör. kişiselleştirme) buton ürün sayfasına gider.
- Kartta seçilen renk ve beden ürün sayfasına taşınır.
- Telefonda üzerine gelme olmadığı için kartta küçük bir ekle butonu çıkar.

### Arama · Search

**Editörde:** Üst Menü › Menü Çubuğu › **Arama**

| # | Editörde | Sitede |
|---|---|---|
| 1 | `Arama › Arama Kutusu Yazısı` | Arama kutusundaki yazı |
| 2 | `Arama › Sepete Ekle` | Sonuç kartındaki ekle butonu |
| 3 | `Arama › Tüm Sonuçlar Metni` | Tüm sonuçlar butonu |

`Önerilen Ürünler` arama açılınca, kutu boşken gösterilen ürünlerdir.

### Sepet çekmecesi · Cart drawer

**Editörde:** Üst Menü › Menü Çubuğu › **Sepet Çekmecesi**

| # | Editörde | Sitede |
|---|---|---|
| 1 | `Sepet Çekmecesi › Çekmece Başlığı` | Çekmecenin başlığı |
| 2 | `Sepet Çekmecesi › Ücretsiz Kargo Limiti` ve `Kargo Kalan Metni` | Ücretsiz kargo çubuğu ve kalan tutar |
| 3 | `Sepet Çekmecesi › Kupon Başlığı` | İndirim kodu alanı |
| 4 | `Sepet Çekmecesi › Ödeme Butonu` | Ödemeye geç butonu |
| 5 | `Sepet Çekmecesi › Sepete Git Bağlantısı` | Sepeti aç butonu |

`Kargo Kalan Metni` içindeki `{amount}` kalan tutarla değişir. Limit dolunca `Kargo Kazanıldı Metni` görünür.

---

## 2. Kart ayarları · Card settings

Kartın her parçası editörden açılıp kapatılır.
*Every part of the card can be switched on or off.*

![Kart ayarları](images/kart-ayarlari.jpg)

**Editörde:** Kategori sayfası › Ürün Listesi › **Davranış**

| # | Editörde | Sitede |
|---|---|---|
| 1 | `Davranış › Favori Butonu` | Kartın köşesindeki kalp |
| 2 | `Davranış › Sepete Ekle Barı` | Destedeki sepete ekle barı |
| 3 | `Davranış › Renk Kutusunda Görsel` | Renk kutularında ürün fotoğrafı |
| 4 | `Davranış › Marka Göster` | Ürün adının üstündeki marka |

Aynı ayarlar Spor Seçici ve Kombini Al bölümlerinde de var. Ürün Listesi'nde ayrıca `Sayfalama` (Numaralı sayfalar / Kaydırdıkça yükle), `Sıralama Göster` ve `Görünüm Seçici` bulunur.

---

## 3. Spor dalına göre gezinme · Browse by sport

Doğru spora dört yol çıkar: mega menü, "Sporunu seç" ızgarası, spor sekmeleri ve koleksiyon panelleri.
*Four ways lead to the right sport.*

![Spor sekmeleri](images/spor-sekmeleri.gif)

![Spor dalına göre](images/spor-dali.jpg)

| Kurgu | Editörde |
|---|---|
| Mega menü | Üst Menü › Menü Çubuğu › Menü Öğeleri › Mega Menü Öğesi ekle |
| Sporunu seç ızgarası | Ana sayfa › Spor Dalı Izgarası › Spor Kutusu ekle |
| Spor sekmeleri | Ana sayfa › Spor Seçici › Sekme 1–5 |
| Koleksiyon panelleri | Ana sayfa › Koleksiyon Panelleri › Koleksiyon Paneli Öğesi ekle |

### Spor Seçici · Sport tabs

**Editörde:** Ana sayfa › **Spor Seçici**

| # | Editörde | Sitede |
|---|---|---|
| 1 | `İçerik › Üst Etiket` | Sekmelerin üstündeki küçük yazı |
| 2 | `Sekme 3 › Sekme Adı` | Sekmenin adı |
| 3 | `Sekme 3 › Ürünler` | O sekmede gösterilen ürünler |
| 4 | `Yerleşim › Sütun` | Bir satırdaki ürün sayısı |

Her sekmenin bir de `Tümünü Gör Bağlantısı` var. Adı boş bırakılan sekme gizlenir.

---

## 4. Ürün sayfası · Product page

Eğik fiyat bandı, beden rehberiyle bedenler, "son birkaç adet" uyarısı ve üç avantaj. Sayfada ayrıca teknik tablo, stok bildirimi, ürün grupları, birlikte al teklifleri ve birim fiyat var.
*A slanted price band, a size guide, a low stock warning and three benefits.*

![Ürün sayfası](images/urun-sayfasi.jpg)

**Editörde:** Ürün sayfası › **Ürün Detayı**

| # | Editörde | Sitede |
|---|---|---|
| 1 | `Davranış › Paylaş Butonu` | Galerinin köşesindeki paylaş |
| 2 | `Beden Rehberi › Beden Rehberi Bağlantısı` | Bedenlerin altındaki rehber bağlantısı |
| 3 | `Davranış › Az Kaldı Eşiği` | "Son 5 adet" uyarısı (stok bu sayının altına inince) |
| 4 | `Davranış › Hemen Al Butonu` | Hemen al butonu |
| 5 | `Davranış › Avantajlar` | Üç avantaj kutusu |

Beden tablosu `Beden Rehberi › Rehber İçeriği` alanına yazılır. Avantaj metinleri `Avantajlar` grubundadır. Teknik tablo için gösterilecek ürün özel alanları `İçerik › Gösterilecek Özel Alanlar`dan seçilir.

---

## 5. Sepeti büyüten kurgular · Growing the basket

Çekmecede ve sepet sayfasında ücretsiz kargo çubuğu, indirim kodu alanı, kendi ürünleriyle kampanya bloğu ve fiyat işaretli kombini al bölümü.
*Free shipping bar, discount code, a campaign block and shop the look.*

![Sepeti büyüten kurgular](images/sepeti-buyutenler.jpg)

### Sepet · Cart page

**Editörde:** Sepet sayfası › **Sepet**

| # | Editörde | Sitede |
|---|---|---|
| 1 | `İçerik › Özet Başlığı` | Özet kutusunun başlığı |
| 2 | `Kupon ve Kargo › Ücretsiz Kargo Limiti` ve `Kargo Kalan Metni` | Ücretsiz kargo çubuğu ve kalan tutar |
| 3 | `Kupon ve Kargo › Kupon Başlığı` | İndirim kodu alanı |

Sepet sayfası ile sepet çekmecesinin kargo limiti ayrı ayrı girilir; ikisine aynı sayıyı yaz.

### Kampanya paneli · Campaign panel

**Editörde:** Ana sayfa › Kampanya Bloğu › **Kampanya Paneli**

| # | Editörde | Sitede |
|---|---|---|
| 1 | `İçerik › Büyük Rakam` | Büyük indirim yazısı |
| 2 | `İçerik › Başlık` | Kampanyanın başlığı |
| 3 | `İçerik › Buton` | Fırsatları gör butonu |
| 4 | `İçerik › Bu Kampanyada Ürünleri` | Paneldeki ürünler (sepete eklenebilir) |

`Bitiş Tarihi` geri sayımı çalıştırır. Tarih geçince `Süre Doldu Metni` görünür; `Davranış › Süre Dolunca Gizle` açıksa panel gizlenir. İndirimin kendisi ikas panelindeki kampanyadan gelir.

---

## 6. Ana sayfa bölümleri · Home page sections

Ana sayfada 16 section var. Her biri editörden eklenir, sıralanır ve renk şeması alır.
*16 sections; each one is added, ordered and given a color scheme in the editor.*

![Ana sayfa](images/ana-sayfa.jpg)

| Bölüm (editördeki adı) | Öne çıkan ayar |
|---|---|
| Açılış Görseli | Slaytlar, slayt adları, otomatik geçiş |
| Kayan Yazı Bandı | Kayan kelimeler |
| Spor Dalı Izgarası | Spor kutuları |
| Koleksiyon Panelleri | Panel öğeleri |
| Spor Seçici | 5 sekme, her birinin ürünleri |
| Kampanya Bloğu | Kampanya paneli, bitiş tarihi |
| Teknoloji Hikayesi | Görsel, teknik maddeler |
| Öne Çıkan Ürün | Ürün, odak etiketleri |
| Ürün Vitrini | Ürün listesi |
| Kombini Al | Kombin görseli, ürün işaretleri |
| Vitrin Mozaiği | Mozaik kutuları |
| Sporcu Yorumları | Yorum kartları |
| Hizmet Şeridi | Hizmet öğeleri |
| Takıma Katıl | Bülten metinleri |
| Üst Menü ve Alt Bilgi | Menü, duyuru şeridi, logo ve bağlantılar |

### Açılış Görseli · Hero

**Editörde:** Ana sayfa › **Açılış Görseli**

| # | Editörde | Sitede |
|---|---|---|
| 1 | `İçerik › Slaytlar` | Slaytlar (her biri Açılış Slaydı) |
| 2 | `İçerik › Slayt 2 Adı` | Sağ alttaki slayt sekmesi |
| 3 | `Davranış › Otomatik Geçiş` | Slaytların kendiliğinden geçmesi |

### Kombini Al · Shop the look

**Editörde:** Ana sayfa › **Kombini Al**

| # | Editörde | Sitede |
|---|---|---|
| 1 | `İçerik › Başlık` | Bölümün başlığı |
| 2 | `İçerik › Ürün İşaretleri` | Fotoğraftaki fiyat işaretleri (her biri Kombin Etiketi) |
| 3 | `İçerik › Kombin Ürünleri` | Yandaki ürün kartları |
| 4 | `Medya › Kombin Görseli` | Kombin fotoğrafı |

### Teknoloji Hikayesi · Technology story

**Editörde:** Ana sayfa › **Teknoloji Hikayesi**

| # | Editörde | Sitede |
|---|---|---|
| 1 | `İçerik › Başlık` | Bölümün başlığı |
| 2 | `İçerik › Teknik Maddeler` | Rakamlı maddeler (her biri Teknoloji Noktası) |
| 3 | `Yerleşim › Görsel Konumu` | Fotoğrafın solda ya da sağda olması |
| 4 | `İçerik › Üst Etiket` | Fotoğraftaki küçük etiket |

---

## 7. Tasarım sistemi · Design system

Lacivert ve beyaz, aralarında kül ve taş tonları. Büyük başlıklar Anton, etiket ve fiyatlar Archivo Narrow, metinler Inter. Üç renk şeması (Bazalt Beyaz, Lacivert, Gece) ve sekiz yazı stili var.
*Navy and white; three color schemes and eight text styles.*

![Tasarım sistemi](images/tasarim-sistemi.jpg)

**Editörde:** Stil › Renkler, Renk şemaları ve Yazı stilleri. Her section'ın renk şeması kendi ayarlarından seçilir.

---

## 8. Mobil ve diğer sayfalar · Mobile and other pages

Telefonda da aynı akış çalışır. Arama, iletişim, mağazalar, SSS, sipariş takibi ve 404 sayfaları hazır. Üyelik ve hesap sayfaları için ikas'ın 10 hazır hesap sayfası temanın renkleriyle kullanılır.
*The same flow on the phone; all store pages are ready.*

![Mobil ve sayfalar](images/mobil.jpg)

| Sayfa | Editördeki bölüm |
|---|---|
| Mağazalar | Mağaza Bulucu › Mağaza Kartı ekle |
| SSS | Sık Sorulan Sorular › SSS Maddesi ekle |
| İletişim | İletişim Masası |
| Sipariş takibi | Sipariş Takibi |
| Gizlilik ve diğer metin sayfaları | Metin Bloğu |
| 404 | 404 Sayfası |

---

## Açık / sabit · Open / fixed

| Açık (editörden değişir) | Sabit |
|---|---|
| Her metin, renk, yazı stili ve görsel | Ürün kartı ve sepetin çalışma mantığı |
| Section'ların sırası ve renk şeması | Ödeme sayfası (ikas'ın kendi sayfası) |
| Sekmeler, menü öğeleri, kampanya ürünleri | |

---

Tasarım ve kod: Hasan Güran · Lisans: CC BY 4.0 (yalnız bu rehber ve görseller)
*Design and code: Hasan Güran · License: CC BY 4.0 (this guide and its images only)*
