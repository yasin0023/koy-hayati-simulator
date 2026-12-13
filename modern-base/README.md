# FRONTLINE: Üs Komutanı

Modern askeri üs kurma ve strateji oyunu. Mobil ve masaüstü tarayıcılarında çalışır.

## MVP özellikleri
- Three.js ile izometrik 3D üs sahnesi
- Karargâh, silah fabrikası, enerji santrali, rafineri, erzak deposu, kışla, radar, hastane ve lojistik depo
- Kaynak ekonomisi, tesis inşası ve geliştirme
- Birlik eğitimi, araştırma, keşif ve görev ilerlemesi
- Yerel kayıt
- Supabase Realtime Presence/Broadcast için çevrim içi dünya bağlantı noktası

## Yayınlama
GitHub Pages ana sayfası çiftlik oyununu korur. Yeni oyun:
https://yasin0023.github.io/koy-hayati-simulator/modern-base/

## Gerçek çevrim içi oyun kurulumu
Çevrim içi oyuncu görünürlüğü ve gerçek zamanlı dünya kanalı için ücretsiz Supabase projesi gerekir:
1. Supabase'de yeni proje aç.
2. Project Settings > API bölümünden Project URL ve anon/public key değerlerini al.
3. Oyunun açılış ekranında bu iki değeri gir.
4. Aynı dünya kanalına bağlanan oyuncular presence ile birbirini görür.

Not: Bu ilk oynanabilir prototiptir. Kalıcı ortak üs verisi, PvP savaş eşleştirmesi, sunucu taraflı doğrulama, ittifak üyeliği ve güvenli hesap sistemi sonraki sunucu geliştirme aşamasıdır. Sadece tarayıcı yerel kaydıyla bunlar sağlanmaz.
