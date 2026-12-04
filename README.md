# Creative Studio Lab v0.2
CODE QUEST — Emoji ve Reklam Fabrikası. Harici kütüphane, ücretli API veya sunucu gerektirmez.

## Mevcut GitHub Pages kurulumunu güncelleme
Önce uygulamadan JSON yedeği indir. Bu klasördeki index.html, sw.js ve README.md dosyalarını mevcut deponun ana dizinine yükle (aynı isimli dosyaları değiştir). Diğer dört dosya önceki sürümle aynıdır. Commit changes sonrası Actions yayın sonucunu kontrol et. Sayfayı yenile; eski sürüm görülürse Ctrl+F5 yap. Tarayıcı site verilerini temizleme; yerel arşivi silebilir. Aynı alan adı ve IndexedDB adı korunmuştur.

## v0.2 yenilikleri
- Uzun saç çizimi yeniden yapıldı: iç beyaz çene konturu kaldırıldı; saç uçları çenenin aşağısına uzatıldı. Uzun dalgalı, küt, topuz eklendi.
- Altı mimik, göz rengi, dört aksesuar. Altı farklı ifade içeren WebP ZIP paketi.
- Hazır katmanlar: karakter/slogan veya marka/fotoğraf/slogan. Seçili katmanı sürükle; yatay/dikey konum, ölçek ve dönüş ayarları mevcut. Ok tuşlarıyla da taşı. Serbest katman ekleme/silme ve sıra değiştirme henüz yok.
- Geri al / ileri al (40 geçmiş durumu; yakın zamanlı metin ve sürgü değişiklikleri gruplanabilir). Ctrl+Z / Ctrl+Y, metin alanı dışında.
- Lüks, pop ve minimal reklam şablonları.
- v1 JSON yedeklerini içe aktarma desteği; yeni yedek formatı v2. Eski IndexedDB kayıtları varsayılan yeni ayarlarla açılır. Geri yükleme yeni kopyalar oluşturur.
- Service Worker önbellek sürümü güncellendi.

## Test
1. Uzun düz/dalgalı saç, gözlük ve mimikleri dene; otomatik uzun saç geometrisi testine bak.
2. Katmanı taşı, döndür, büyüt; geri/ileri al. PNG ve WebP indir; 6'lı ZIP'i aç.
3. Reklam şablonlarını değiştir; fotoğraf yükle ve taşı. Kaydet, sayfayı yenile, aç. Eski JSON yedeğini geri yükle.
4. Android/iOS paylaşımı ve WhatsApp içinden sticker oluşturma; çevrimdışı yeniden açma. ZIP bir WhatsApp kurulum paketi değildir.

Geliştirme ortamında tarayıcıya HTML doğrudan verilerek çizim, PNG alfa, WebP boyut, uzun saç piksel kontrolü, sürükleme, ölçek, geri/ileri alma, fotoğraf yükleme, ZIP üretimi ve eski tasarım şeması kontrolü yapıldı. Yerel sunucu erişimi engelli olduğundan gerçek HTTPS, IndexedDB, Service Worker ve WhatsApp entegrasyonu yeniden doğrulanmalıdır.
