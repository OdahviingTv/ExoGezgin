# ExoGezgin – Kullanım Rehberi / User Guide

Elite Dangerous için Türkçe Windows yardımcısı. Oyun ekranında ekzobiyoloji rotasını, seçilen satıcıyı veya hedef geminin bildirilen ödülünü gösterir.

## Başlangıç

1. [**ExoGezgin v1.4.0.1 – Windows x64**](https://github.com/OdahviingTv/ExoGezgin/raw/refs/heads/main/ExoGezgin-1.4.exe) dosyasını indir ve varsa eski sürümü kapat. Windows x64 için hazırlanmıştır. Python kurman gerekmez.
2. Oyunu çerçevesiz veya pencereli modda çalıştır. Uygulamayı açıp **Ayarlar → HUD** seçeneğini etkinleştir.
3. Üst şeritten bir mod seç. **Yalnızca oyun öndeyken** açıksa masaüstünde HUD görünmez.
4. **Ctrl + Alt + M** ile taşıma moduna gir. Koyu zemini fareyle sürükle. Aynı tuşlara tekrar basınca konum kilitlenir, arka plan şeffaflaşır ve tıklamalar oyuna geçer.

## HUD modları

- **Ekzobiyoloji** — Rota sekmesinden Spansh CSV veya JSON dosyasını aç. Bir gezegeni tamamlamak ya da geri açmak için satıra çift tıkla. İlk kayıt tutarı olası bonusu içerir ve satış öncesinde garanti değildir.
- **Market** — Yerel pazarda en fazla altı ürün seçebilirsin. Başka satıcılar için **Market → Yakında bul** seçeneğini aç. Merkez sistemi kontrol et, Gemi veya Emtia seç, İngilizce adı yaz ve Enter tuşuna bas. Satıcı satırını seçip **HUD’da göster** düğmesine bas. LY sistemler arası mesafeyi, LS varış noktasından istasyona uzaklığı gösterir.
- **Hedef ve ödül** — Bir gemiye kilitlen. Oyun tarama sonucunda ödül tutarını bildirmezse bilinmiyor olarak görünür.
- **Otomatik** — Kilitli hedef, sabitlenen satıcı veya istasyon pazarı ve ardından biyoloji sırasıyla önceliklidir.

### Stok takibi

Arama penceresinde **5 dakikada bir yenile** seçeneğini aç ve pencereyi açık tut. Kapatınca son kayıt korunur ve sorgular durur. Stok ve fiyatlar gecikebilir. Veri zamanını kontrol et. Gemi stok adedi her zaman bildirilmez. Yerel ürünlere dönmek için **Market → Sabitlemeyi kaldır** düğmesini kullan.

## Kısayollar

| Tuş | İşlev |
| --- | --- |
| F1 | Ana pencerede rehber ve lisans |
| Ctrl + Alt + M | HUD’ı taşı veya kilitle |
| Ctrl + Alt + H | HUD’ı gizle veya göster |
| Ctrl + Alt + C | Market ve Otomatik modlarında sabitlenen sistemi, diğer durumlarda rota sistemini kopyala |
| Ctrl + Alt + → veya ← | Rotada ilerle veya geri al |
| Ctrl + Alt + X | Uygulamayı kapat |

HUD ekran dışında kaldıysa **Ayarlar → Konumu sıfırla** seçeneğini kullan. Oyun bilgileri gelmiyorsa aynı sekmede Journal klasörünü kontrol et.

## Veriler ve kullanım koşulları

Uygulama yerel oyun günlüklerini okur. Ayarlar, rota ve biyoloji kayıtları `%APPDATA%\ExoGezgin` içinde saklanır. Çevrimiçi satıcı araması, seçilen merkez sistemini ve aranan ürün veya gemi adını [Spansh](https://www.spansh.co.uk/) servisine gönderir.

© 2026 OdahviingTv. Tüm hakları saklıdır. Kişisel ve ticari olmayan kullanım içindir. Kurulum ve kişisel yedekleme dışında yazılı izin olmadan kopyalama, yeniden dağıtım, satış ve kendi eseri gibi sunma yasaktır. Kanunun tanıdığı haklar saklıdır. [Türkçe ve İngilizce kullanım lisansını okuyun](LICENSE).

ExoGezgin bağımsız bir yardımcı uygulamadır. Elite Dangerous, Spansh ve üçüncü taraf bileşenlerin hakları ilgili sahiplerine aittir.
