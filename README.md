# YMKNav

Ana ekranda dört başlıkta rota gösteren navigasyon uygulaması:

1. **En az yol ücreti**: ücretli otoyol kilometresi ve köprü/tünel geçişleri, 2026 otomobil (1. sınıf) tarifeleriyle
2. **En hızlı**
3. **En kısa**
4. **En az yakıt**: Nissan Qashqai e-Power (seri hibrit) için hız, yokuş, geri kazanım, dur-kalk ve klima hesaba katılarak

## Kullanım

GitHub Pages ile yayınlanır: `https://fyumak.github.io/YMKNav/`. Telefonda tarayıcının "Ana ekrana ekle" seçeneğiyle uygulama gibi kurulabilir.

## Google servisleri (isteğe bağlı)

Ayarlar'a bir Google Maps Platform API anahtarı girilirse adres önerileri **Places API (New)**, rotalar ve canlı trafikli süreler **Routes API** ile alınır. Anahtar yalnızca kullanıcının cihazında (localStorage) saklanır, depoya girmez. Anahtarı Google Cloud'da `https://fyumak.github.io/*` adresiyle ve bu iki API ile (artı Maps JavaScript API) sınırlayın. Google ücretli yol parçalarını adım adım vermediği için yol ücreti, OSRM'nin ücretli yol verisiyle eşleştirilerek 2026 tarifesinden hesaplanır.

## Veri kaynakları

- Rota: [Valhalla](https://valhalla1.openstreetmap.de/) FOSSGIS genel sunucusu (ücretli yol bilgisi, Türkçe talimat), yedek olarak [OSRM](https://project-osrm.org/)
- Adres arama: [Photon](https://photon.komoot.io/), yedek olarak Nominatim
- Yükseklik: [Open-Meteo Elevation API](https://open-meteo.com/en/docs/elevation-api)
- Harita: OpenStreetMap standart karoları, © OpenStreetMap katkıcıları

Yol ücretleri ve yakıt fiyatı uygulamadaki **Ayarlar** bölümünden güncellenebilir. Tüm değerler tahminidir.
