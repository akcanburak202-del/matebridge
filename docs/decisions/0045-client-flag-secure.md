# 0045 — İstemci penceresi güvenli (FLAG_SECURE): tablette ekran görüntüsü ve kayıt Mac içeriğini yakalamaz

- **Durum:** kabul (kullanıcı onayı 2026-12-01: "FLAG_SECURE için kartı aç")
- **Tarih:** 2026-12-01

## Bağlam

2026-12-01 gizlilik taraması (tablet + Mac): ekranı izleyen bir uygulama bulunmadı. Tablette erişilebilirlik servisi olarak yalnız Huawei HiWrite açık. Ekran yakalama izni (MediaProjection) olan uygulama yok, cihaz yöneticisi yok. Asıl sızıntı yolu şu zincir: tablette alınan bir ekran görüntüsü ya da ekran kaydı Galeri'ye düşer, Huawei Bulut Fotoğraf açıksa (`hicloud_cloudPhoto=1`) da kendiliğinden Huawei sunucularına yüklenir. MateBridge penceresi güvenli değil, yani bu görüntüler Mac'te çalışılan içeriği de taşıyor. Aynı açık şunlar için de geçerli: tablette ileride ekran yakalama izni alabilecek bir uygulama, Huawei'nin ekran tanıma özellikleri (HiTouch/AI Lens, Celia), son uygulamalar küçük resmi ve başka bir ekrana yansıtma (Huawei Share/cast).

## Karar

1. `MainActivity` penceresi her zaman `WindowManager.LayoutParams.FLAG_SECURE` taşır: bağlantı ekranında da, akış sırasında da. Görüntüyü gösteren `SurfaceView` ayrıca `setSecure(true)` ile işaretlenir.
2. Panel anahtarı yok. Kullanıcı isterse ayrı bir kararla eklenir.
3. Geliştirici kaçışı: `--ez dev true --ez secure false`. Kalıcı değildir, yalnız o açılışta geçerlidir; `adb shell screencap` ile hata ayıklama görüntüsü almak için. `DevKnobs` kapısının arkasındadır (0026), KNOBS'a yazılır.
4. Protokol ve host değişmez.

## Sonuçlar

- Tablette MateBridge açıkken ekran görüntüsü, ekran kaydı, `adb screencap`, son uygulamalar küçük resmi ve başka ekrana yansıtma siyah çıkar. Bunun bedeli kullanıcıya önceden söylendi.
- Mac tarafını korumaz. Mac'te Ekran Kaydı izni olan bir uygulama sanal ekranı yine görebilir (tarama: Mac'teki TCC listesine kullanıcı bakacak).
- Root ya da sistem imzası olan bir yakalayıcıyı engellemez; Android'in sunduğu en güçlü uygulama içi korumadır.
- Risk: Huawei'de güvenli katmanın görüntü yolunu (HWC birleştirme, AGP 120 Hz, T-319 fling boost) etkilemesi beklenmiyor. Cihazda gecikme ve fps aynı mı diye bakılır.
- Yeniden düşünülür: kullanıcı ekran görüntüsü almak isterse (panel anahtarı) ya da bir Huawei özelliği güvenli pencerede bozulursa.
