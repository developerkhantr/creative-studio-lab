# Creative Studio Lab v0.8 — Animasyon stüdyosu

## Güncelleme
Mevcut GitHub Pages deposunun ana dizininde `index.html`, `sw.js` ve `README.md` dosyalarını değiştir. Önce tasarımını Cihaza kaydet ve JSON yedeği al. Site verilerini silme. Sürüm kontrolü / Yeni sürümü yükle düğmelerini kullan. Tam pakette 7 dosya vardır. IndexedDB adı, eski kayıt formatı ve JSON v3 yedek şeması korunur. Animasyon ayarları isteğe bağlı `animation08` alanında tutulur; eski tasarımlar varsayılan hareketle açılır.

## Kullanım
1. Emoji veya reklam tasarımını oluştur.
2. Animasyon sekmesine geç. Tüm tasarımı veya görünür/kilitsiz tek bir katmanı seç.
3. Zıplama, sallanma, dönüş, nabız, kayma, sabit hareket veya özel anahtar karelerden birini seç. 1–5 saniye, 4/8/12 FPS. Başlangıç, orta ve son anahtar karelerde X/Y yüzdesi, boyut ve dönüş açısı düzenlenebilir. Son poz başlangıçla farklıysa döngüde sıçrama olabilir.
4. İsteğe bağlı ana avatar mimikleri: göz kırpma, konuşma benzeri ağız hareketi ve kahkaha. Bunlar sesle senkronize değildir; reklam ve görsel olarak eklenen avatar kopyalarında mimik değişmez.
5. Oynat/duraklat, zaman çizelgesinde sürükle, hareketi gözden geçir. Animasyon düzenleyicisi ana statik tasarımı değiştirmez.
6. WebP, GIF veya PNG kareleri ZIP olarak indir. Son çıktı paylaşım menüsünden gönderilebilir; destek yoksa indirme yapılır. ZIP ayrıca kare sürelerini içeren `zamanlama.json` barındırır.
7. Animasyon ayarları taslak ve proje arşivinde saklanır. Yedek için önce Cihaza kaydet. İndirilen dosyalar ayrıca cihazda durur.

## Çıktı ve sınırlar
- Sticker WebP: 512×512, animasyonlu RIFF, şeffaflık, sürekli döngü. 500.000 bayt hedefi için kalite kademeli azaltılır; hedef karşılanmazsa çıktı indirilir ama uyarı gösterilir. FPS veya süre düşürülmelidir. WhatsApp üçüncü taraf sticker koşulları: https://github.com/WhatsApp/stickers
- Reklam WebP / PNG kareleri: uzun kenar en fazla 512 px, oran korunur. GIF uzun kenar en fazla 320 px, 256 renk sabit palet ve ikili şeffaflık; yumuşak kenarlarda renk kaybı olabilir. Statik yüksek çözünürlüklü PNG/WebP özellikleri değişmedi.
- Animasyon tek katman veya tüm tasarım için geçerli; çok kanallı zaman çizelgesi ve ses kayıt/senkronizasyon henüz yok. GIF/WebP ses içermez. Otomatik WhatsApp paket kurulumu yok.
- Harici kütüphane, API, Sheets veya sunucu depolaması kullanılmaz. WebP kodlama tarayıcı desteğine bağlıdır.

## Doğrulama
Node sözdizimi ve Chromium içerik yüklemesi: önceki piksel/şema testleri, animasyon anahtar kareleri ve şeffaflık, oynatma, özel poz, avatar hedefi ve göz kırpma, 4 kare WebP/GIF/ZIP gerçek indirme testleri başarılı. Pillow ile WebP ve GIF tüm kareleri çözüldü, hareket ve ilk kare şeffaflığı kontrol edildi. Varsayılan 2 saniye/8 FPS WebP 512×512 16 kare 308808 bayt, 9:16 reklam 288×512 16 kare 137544 bayt; 390 px viewport yatay taşma yok. Test ortamında gerçek site navigasyonu engellendi; HTTPS/IndexedDB/Service Worker/paylaşım, animasyon ayarının kalıcı arşivde geri yüklenmesi, gerçek telefon ve WhatsApp manuel test gerektirir.

## Önceki sürümler
v0.7: sekmeli çalışma alanı, yakınlaştırma, çoklu taşıma, katman sıralama, çizim, damlalık, kişisel şablon. v0.6: görsel karakter seçimi, fotoğraflı sticker, yaratıcı şablonlar/dekorasyon. v0.5: aile karakter arşivi ve yerel arka plan silme. v0.4: seçim çerçevesi, kırpma, dört reklam oranı. v0.3: serbest katmanlar, otomatik taslak ve güncelleme. Önceki statik özellikler korunur.

## v0.9 — Dublaj stüdyosu
- Dublaj sekmesinde mevcut tasarımdan sahne oluştur; en fazla 6 sahne ve toplam 60 saniye. Sahne başına 1–20 saniye. Sıralama, silme, mevcut tasarımı sahneye uygulama ve sahneyi editöre açma.
- Mikrofon kaydı (kullanıcı izni, 20 sn otomatik durdurma) veya ses yükleme (3 MB, 120 sn, tarayıcı çözücüsünün desteklediği biçimler). Ses dalgası, başlangıç/bitiş kırpması, sahne adı, konuşan adı, altyazı. Tek ses kanalı/sahne; ayrı ayrı sahneler ile karşılıklı konuşma yapılabilir.
- Ana çizgi avatar ses seviyesine göre ağzını açar/kapatır; gerçek fonem eşleme değildir. Ek karakterler, fotoğraflar ve reklamlar bu mimik özelliğini kullanmaz. Önceki animasyon hareketi sahne içinde devam eder.
- Film oranları 720×720, 720×1280, 1280×720. Gerçek zamanlı sesli WebM: tarayıcı Web Audio + Canvas captureStream + MediaRecorder. İptal edilebilir. Üretimde sekmeyi açık tut. MP4 yok; WhatsApp kabulü cihazda denenmeli.
- Dublaj verisi mevcut tasarım/JSON yedeği içinde yerel olarak saklanır. Dublaj başına 18 MiB JSON karakter sınırı; büyük fotoğraflar veya kayıtlar bu sınıra takılabilir. 50 MB mevcut yedek içe aktarma sınırı devam eder. Düzenli yedek al.
- Otomatik kontrol: sahne şeması ve toplam süre, ses seviyesi ve kırpma, sahne geçişi/altyazı, video API desteği (manuel). Gerçek mikrofon ve PWA/IndexedDB/WhatsApp doğrulaması yayınlanan HTTPS sürümünde yapılmalı.
- Geliştirme testi: Chromium'da iki sahneli 2 sn önizleme ve yüklenen WAV ile WebM dışa aktarıldı; ffprobe VP9 720×720 ve Opus 48 kHz doğruladı. Ses seviyesi sıfırdan farklı. Yerel HTTP erişimi ortam tarafından engellendi; gerçek kalıcı kayıt, mikrofon ve PWA doğrulanmadı.
