# Creative Studio Lab 0.1

İlk teknik prototip. Emoji ve reklam tasarımı, yerel arşiv, dışa aktarım ve paylaşım testleri. Ücretli API yok. Google Sheets, Apps Script ve ntfy bu sürüme bağlanmadı.

## GitHub Pages ile yayınlama
1. GitHub hesabında `creative-studio-lab` adlı yeni bir Public repository oluştur.
2. ZIP'i aç; içindeki dosyaları depo köküne yükle (index.html doğrudan kökte olsun).
3. Settings > Pages > Build and deployment > Source: Deploy from a branch > main > / (root) > Save.
4. Pages ekranında gösterilen HTTPS adresini Android Chrome'da aç. Normal sekme kullan; gizli sekme kullanma.
5. İlk açılıştan sonra test panelindeki sonuçları incele.

## Cihaz test sırası
- Emoji: saç/rengi, ifade, gözlük ve Türkçe yazıyı değiştir.
- PNG indir: galeri/dosya yöneticisinde aç; şeffaflık görüntüleyiciye göre farklı görünebilir.
- WebP indir: 512 x 512, en fazla 100.000 bayt hedefi.
- 3'lü ZIP indir, içinden WebP dosyalarını çıkar. Bu bir otomatik WhatsApp kurulum paketi değildir.
- Paylaş / WhatsApp: sistem paylaşım ekranı geliyorsa WhatsApp'ı seç. Dosya paylaşımı desteklenmezse PNG indirilir. Görsel paylaşımı ile sticker kütüphanesine ekleme farklıdır.
- WhatsApp'ın kendi sticker oluşturucusunda kaydedilen PNG veya destekleniyorsa WebP dosyasını seç ve sohbet içinde dene.
- Cihaza kaydet; sayfayı yenile ve arşivden aç. JSON yedek indir, tekrar yükle (yeni kopyalar eklenir).
- Reklam modunda ürün fotoğrafı yükle, marka ve slogan değiştir, PNG/WebP indir ve kaydet.
- HTTPS üzerinde PWA/Service Worker kayıt sonucunu kontrol et. Tarayıcı menüsünden ana ekrana eklemeyi dene. İlk yükleme tamamlandıktan sonra uçak modunda uygulamayı tekrar aç.
- Testleri çalıştır > Test raporunu kopyala. WhatsApp ve çevrimdışı sonuçlarını ayrıca not et.

## Sınırlar
Yerel kayıtlar tarayıcıya ve site adresine bağlıdır. Tarayıcı verisi temizlenirse silinebilir. JSON yedek kişisel fotoğrafları içerir; herkese açık GitHub deposuna yükleme. Gerçek cihazda WhatsApp paylaşımı, PWA kurulumu, IndexedDB ve WebP uyumluluğu doğrulanmalıdır. Otomatik WhatsApp sticker kurulumu yok. Henüz katmanlı sürükle-bırak editör, bulut senkronizasyonu veya hesap yönetimi yok.

## Dosyalar
index.html: tek sayfa, CSS + JavaScript dahil; sw.js: çevrimdışı önbellek; manifest.webmanifest ve icon dosyaları: PWA kurulumu.

Geliştirme kontrolü: JavaScript sözdizimi ve bağımsız ZIP üreticisi (CRC32, UTF-8) test edildi. Tarayıcı navigasyonu ortam kısıtlaması nedeniyle test edilemedi.
