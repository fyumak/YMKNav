# YMKNav

Ana ekranda dört başlıkta rota gösteren navigasyon uygulaması:

1. **En az yol ücreti**: ücretli otoyol kilometresi ve köprü/tünel geçişleri, 2026 otomobil (1. sınıf) tarifeleriyle
2. **En hızlı**
3. **En kısa**
4. **En az yakıt**: Nissan Qashqai e-Power (seri hibrit) için hız, yokuş, geri kazanım, dur-kalk ve klima hesaba katılarak

## Kullanım

GitHub Pages ile yayınlanır: `https://fyumak.github.io/YMKNav/`. Telefonda tarayıcının "Ana ekrana ekle" seçeneğiyle uygulama gibi kurulabilir.

## Veri kaynakları

- Rota: [OSRM](https://project-osrm.org/) genel sunucusu (OpenStreetMap verisi)
- Adres arama: [Photon](https://photon.komoot.io/), yedek olarak Nominatim
- Yükseklik: [Open-Meteo Elevation API](https://open-meteo.com/en/docs/elevation-api)
- Harita: CARTO Voyager, © OpenStreetMap katkıcıları

Yol ücretleri ve yakıt fiyatı uygulamadaki **Ayarlar** bölümünden güncellenebilir. Tüm değerler tahminidir.
