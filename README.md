# Creative Studio v0.4

Mevcut GitHub deposunda index.html, sw.js, README.md dosyalarını değiştirin. Önce v0.2 JSON yedeği alın. Yeni sürüm bekliyorsa Sürüm kontrolü > Yeni sürümü yükle. v0.2 den geçişte eski sekmeleri kapatıp tekrar açmak gerekebilir. Site verilerini silmeyin.

- Emoji ve reklam modlarında en fazla 20 ek katman: metin, şekil, konuşma balonu ve yerel görsel.
- Katman sıralama, gizleme, kilitleme, ek katman çoğaltma/silme. Hazır karakter ve reklam katmanları silinmez; gizlenebilir.
- Ek görsellerde yüzdesel kırpma, renk, yazı tipi, boyut, kontur.
- IndexedDB otomatik taslak (son düzenlemeden yaklaşık 650 ms sonra); kalıcı arşiv için Cihaza kaydet. JSON yedek arşiv kayıtlarını içerir, otomatik taslağı içermez. Eski v1/v2 yedekler içeri alınabilir; v3 yedeği eski sürüm okuyamaz.
- Sticker 512x512; reklam 1080x1350. Diğer oranlar, görsel tutamaçlar, otomatik arka plan silme sonraki sürümlere bırakıldı.
- Ücretsiz, harici API yok. WhatsApp paket kurulumu yok; paylaşım cihazda test edilmeli.


## v0.4 yenilikleri
- Nesneye tıklayarak seçim, köşeden orantılı ölçekleme, yuvarlak tutamaçla döndürme. Seçim çerçevesi yaklaşık geometrik sınırdır ve dışa aktarılan görsele dahil değildir.
- Merkez hizalama ve kılavuz çizgileri; Alt ile geçici kapatma.
- Ürün ve ek görseller için tıklama/sürükleme ile kırpma penceresi. Kırpma orijinal dosyayı değiştirmez.
- Reklam ölçüleri 1080×1080, 1080×1350, 1080×1920, 1920×1080. Sticker 512×512 sabit.
- Serbest metin/şekil/balon için gölge ve renk geçişi. Rastgele karakter, mizahi slogan seçenekleri.
- v0.3 yerel veri tabanı ve taslak anahtarı korunur. Güncellemeden önce JSON yedeği önerilir.
- Otomatik arka plan kaldırma, genişletilmiş karakter kütüphanesi ve doğrudan WhatsApp paket yükleme bu sürümde yoktur.
- Chromium testleri: boyutlar, döndürme, görsel kırpma, katman işlemleri, kayıt şeması, PNG/WebP. Gerçek HTTPS/IndexedDB/PWA/WhatsApp testleri yayımlanmış sitede yapılmalıdır.
