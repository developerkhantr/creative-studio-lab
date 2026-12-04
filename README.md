# Creative Studio Lab v0.7 — Profesyonel çalışma alanı

## Güncelleme
Mevcut GitHub Pages deposunun ana dizininde `index.html`, `sw.js` ve `README.md` dosyalarını değiştir. Önce mevcut tasarımı arşive kaydet ve JSON yedeği al. Site verilerini silme. Sürüm kontrolü / Yeni sürümü yükle düğmelerini kullan. Tam pakette 7 dosya var. Mevcut IndexedDB veri tabanı ve JSON v3 şeması korunur.

## Yeni özellikler
- Daha geniş masaüstü çalışma alanı ve isteğe bağlı odak görünümü (tarayıcı tam ekranı değil). Yaratıcı, Ayarlar, Katmanlar ve Çizim sekmeleri; önceki araçlar korunur.
- Sığdırmaya göre %50–200 yakınlaştırma, +/- düğmeleri ve taşan çalışma alanında kaydırma. Çıktı boyutu yakınlaştırmadan etkilenmez.
- Katman listesinde fareyle sürükleyerek sıralama. Mobilde eski Üste/Alta düğmeleri de kullanılabilir. Kilitli katman sürüklenemez.
- Katman kutucuklarıyla geçici çoklu seçim; ok düğmeleri ve 5/20/50 piksel adımlarıyla birlikte taşıma. Gizli/kilitli katmanlar taşınmaz. Birlikte taşıma tek geri alma işlemidir. Kalıcı grup, grup döndürme/ölçekleme ve çoklu fare sürükleme yoktur.
- Serbest çizim penceresi: mevcut tasarımı arka plan referansı olarak gösterir, fırça/silgi, renk ve kalınlık seçimi, 8 geri alma adımı. Sadece çizimler şeffaf PNG katmanı olarak eklenir; kaynak çizgiler sonradan vektör olarak düzenlenemez.
- Renk damlalığı: görünür tuvalden renk al; seçili metin/şekil/balon renginde, temel avatarın ten renginde veya başlık/sloganda uygula. Şeffaf piksel ya da fotoğraf renk değiştirme kapsam dışıdır.
- Üç yeni hazır tasarım: aile haberleri, hediye kuponu, film afişi. Toplam sekiz yaratıcı şablon.
- Kişisel şablon: adıyla cihazda sakla, kopyasını aç, sil. Mevcut arşiv formatında `[Şablon]` isim önekiyle saklanır; mevcut JSON yedeklerine dahildir. Ek şema veya sunucu gerekmez.
- Otomatik testlere yeni şablon şeması, çizim alfa örneği ve çalışma alanı kontrolleri eklendi. Önceki metin gölge/kontur/geçiş seçenekleri korunur; yeni gelişmiş tipografi efektleri sonraki sürüme bırakıldı.

## Doğrulama
Node sözdizimi, Chromium içerik yüklemesiyle çizim ve etkileşim: önceki piksel/şema kontrolleri, çoklu taşıma ve undo, fareyle sıralama, yakınlaştırma, odak görünümü, çizim katmanı ve şema, damlalık, hediye kuponu şablonu ve 390 px mobil viewport yatay taşma kontrolü başarılı. JavaScript çalışma hatası görülmedi. Ağ navigasyonu ortam tarafından engellendi. IndexedDB kişisel şablon kalıcılığı, HTTPS, Service Worker, çevrimdışı kullanım, paylaşım, gerçek telefon ve WhatsApp yeniden test edilmelidir. Otomatik paket kurulumu yoktur. Google Sheets/Apps Script/ntfy bağlantısı veya ücretli API yok; görseller cihaz içinde işlenir.

## Önceki sürüm
v0.6: görsel karakter seçimi, fotoğraf sticker sihirbazı, beş hazır şablon, dekorasyonlar, konuşma balonları. v0.5: karakter arşivi, renk bağlantılı sihirli silgi ve fırça. v0.4: seçim çerçevesi, kırpma, dört reklam oranı. v0.3: serbest katmanlar (20 ek katman sınırı), otomatik taslak, güncelleme sistemi. Eski kayıt ve yedekler desteklenir. Kişisel şablonlar da normal arşivde görülebilir. Otomatik taslak arşiv yedeğine dahil değildir; önce Cihaza kaydet.
