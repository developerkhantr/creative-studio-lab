# Creative Studio v0.5

Mevcut GitHub deposunda index.html, sw.js, README.md dosyalarını değiştirin. Önce v0.2 JSON yedeği alın. Yeni sürüm bekliyorsa Sürüm kontrolü > Yeni sürümü yükle. v0.2 den geçişte eski sekmeleri kapatıp tekrar açmak gerekebilir. Site verilerini silmeyin.

- Emoji ve reklam modlarında en fazla 20 ek katman: metin, şekil, konuşma balonu ve yerel görsel.
- Katman sıralama, gizleme, kilitleme, ek katman çoğaltma/silme. Hazır karakter ve reklam katmanları silinmez; gizlenebilir.
- Ek görsellerde yüzdesel kırpma, renk, yazı tipi, boyut, kontur.
- IndexedDB otomatik taslak (son düzenlemeden yaklaşık 650 ms sonra); kalıcı arşiv için Cihaza kaydet. JSON yedek arşiv kayıtlarını içerir, otomatik taslağı içermez. Eski v1/v2 yedekler içeri alınabilir; v3 yedeği eski sürüm okuyamaz.
- Sticker 512x512; reklam 1080x1350. Diğer oranlar, görsel tutamaçlar, otomatik arka plan silme sonraki sürümlere bırakıldı.
- Ücretsiz, harici API yok. WhatsApp paket kurulumu yok; paylaşım cihazda test edilmeli.


## v0.5 yenilikleri
- Nesneye tıklayarak seçim, köşeden orantılı ölçekleme, yuvarlak tutamaçla döndürme. Seçim çerçevesi yaklaşık geometrik sınırdır ve dışa aktarılan görsele dahil değildir.
- Merkez hizalama ve kılavuz çizgileri; Alt ile geçici kapatma.
- Ürün ve ek görseller için tıklama/sürükleme ile kırpma penceresi. Kırpma orijinal dosyayı değiştirmez.
- Reklam ölçüleri 1080×1080, 1080×1350, 1080×1920, 1920×1080. Sticker 512×512 sabit.
- Serbest metin/şekil/balon için gölge ve renk geçişi. Rastgele karakter, mizahi slogan seçenekleri.
- v0.3 yerel veri tabanı ve taslak anahtarı korunur. Güncellemeden önce JSON yedeği önerilir.
- Otomatik arka plan kaldırma, genişletilmiş karakter kütüphanesi ve doğrudan WhatsApp paket yükleme bu sürümde yoktur.
- Chromium testleri: boyutlar, döndürme, görsel kırpma, katman işlemleri, kayıt şeması, PNG/WebP. Gerçek HTTPS/IndexedDB/PWA/WhatsApp testleri yayımlanmış sitede yapılmalıdır.

## v0.5 – Karakter ve fotoğraf stüdyosu
- 4 yüz şekli, 4 kaş, 3 burun, 4 sakal/bıyık, 4 kıyafet, 4 el hareketi ve kıyafet rengi. Anne/baba/genç başlangıç örnekleri ve rastgele karakter.
- Aile karakterleri: mevcut karakter ayarlarını ayrı bir yerel kayıt olarak sakla; düzenle veya sahneye şeffaf PNG katmanı olarak ekle. Eklenen kopya piksel görselidir; karakterin düzenlenebilir aslı arşivde kalır. Karakter arşivi mevcut JSON yedeğine dahildir.
- Fotoğraf katmanlarında yerel bağlantılı renk silgisi, tolerans, elle silme ve geri getirme fırçası. Pencere içinde 8 işlem geri alma; uygulama geçmişinde de geri alma. Yapay zekâ ile nesne tanıma yoktur. Uygulandıktan sonra yeniden açılan silgide kaynak, son düzenlenmiş görseldir; eski orijinali proje geçmişinden geri al veya yeniden yükle.
- Retro ve çizgi roman reklam şablonları; dört sticker paket metin seçeneği (mevcut slogan/aile tepkileri/gençlik mizahı/yazısız). ZIP, WhatsApp'a otomatik kurulmaz.
- Eski kayıt şeması korunur. GitHub üzerinde yalnızca index.html, sw.js ve README.md değişir.
- Test: Chromium içerik yükleme ortamında çizim, şema, renk silgisi, undo, görsel katmanı ve reklam şablonu doğrulandı. Gerçek IndexedDB, HTTPS, PWA, mobil dokunmatik ve WhatsApp teslimi yayımlanan sitede doğrulanmalıdır.
