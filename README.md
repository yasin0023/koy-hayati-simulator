# Köy Hayatı Simülatörü 🚜

Telefon ve bilgisayarda tarayıcı üzerinden oynanan, üçüncü şahıs kameralı 3D köy ve çiftlik oyunu.

## Oynanabilir özellikler

- Dokunulan zemine otomatik yürüme; bilgisayarda WASD / yön tuşları
- Mobilde ekrandaki ETKİLEŞ düğmesi; bilgisayarda E tuşu
- Buğday ekme, sulama, büyüme süresi, hasat ve pazarda satış
- Tohum dükkânı ve oyun içi para ekonomisi
- Tavuklardan yumurta, inekten süt toplama; hayvanların üretim bekleme süreleri
- Traktöre binme ve köy içinde sürme
- Beş aşamalı başlangıç görevi ve görev ödülü
- Oyuncu konumu, para, ürünler, ekinler, hayvan üretim süreleri ve görev ilerlemesi için otomatik kayıt
- Gerçek çiftçi, animasyonlu inek ve CC0 tavuk 3D modelleri; yükleme başarısız olursa yerleşik modeller yedek olarak görünür

## Oynama

GitHub Pages: https://yasin0023.github.io/koy-hayati-simulator/

İlk açılışta **KÖYE GİR** düğmesine bas. Telefonunda gitmek istediğin zemine dokun; karakter oraya yürür. Yakındaki tarla, hayvan, pazar veya dükkân için **ETKİLEŞ** düğmesini kullan.

## Kontroller

| İşlem | Telefon | Bilgisayar |
|---|---|---|
| Yürüme | Gitmek istediğin zemine dokun | WASD / yön tuşları |
| Etkileşim | ETKİLEŞ düğmesi | E |
| Traktör | TRAKTÖR düğmesi | TRAKTÖR düğmesi |

## Geliştirme ve yayınlama

- Three.js 0.160.0, jsDelivr üzerinden yüklenir; ilk açılışta internet bağlantısı gerekir.
- Çiftçi ve inek GLB varlıkları assets klasöründe tutulur; tavuk modeli Mint'in CC0 CDN adresinden yüklenir.
- GitHub Actions, yayınlamadan önce JavaScript sözdizimini ve GLB dosyalarının başlık/JSON yapısını kontrol eder.
- Oyun geliştirme aşamasındadır. Yeni içerikler mevcut kayıt sistemini bozmadan eklenecektir.

## Varlık lisansları

3D model kaynakları ve lisans bilgileri için ASSET_CREDITS.md dosyasına bak.
