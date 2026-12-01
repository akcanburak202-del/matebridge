---
id: T-391
title: İstemci — pencereyi ve video yüzeyini güvenli yap (FLAG_SECURE)
status: review
phase: 7
owner: android-client-dev
depends_on: [T-185]
decisions: [0045, 0026]
files:
  - client-android/app/src/main/kotlin/dev/matebridge/client/MainActivity.kt
  - client-android/app/src/main/kotlin/dev/matebridge/client/session/DevKnobs.kt
  - client-android/app/src/test/
  - docs/KNOBS.md
  - docs/LOGGING.md
  - backlog/tasks/T-391-client-flag-secure.md
---

## Amaç

Karar 0045. Tablette alınan ekran görüntüleri ve ekran kayıtları Mac içeriğini taşıyor; Huawei Bulut Fotoğraf açıksa bunlar Huawei'ye yükleniyor. İstemci penceresi güvenli olunca tablette hiçbir uygulama (sistem ekran görüntüsü, kayıt, MediaProjection, yansıtma, son uygulamalar küçük resmi) MateBridge'in gösterdiğini yakalayamaz.

## Kapsam dışı

- Panel anahtarı (karar 0045 madde 2).
- Host tarafı, protokol.
- Ayrı pencere açan diyaloglar/popup'lar (Mac içeriği göstermiyorlar). Kod incelemesinde Mac görüntüsü gösteren başka bir pencere bulunursa *Açık sorular*'a yaz.

## Kabul kriterleri

- [ ] `MainActivity.onCreate` içinde, `setContentView`'dan önce `window.addFlags(FLAG_SECURE)`. Bağlantı ekranında da akışta da sürekli; hiçbir kod yolu bayrağı kaldırmaz (geliştirici kaçışı hariç).
- [ ] Video `SurfaceView` için `setSecure(true)`, yüzey oluşmadan önce (görünüm kurulurken) çağrılır.
- [ ] Geliştirici kaçışı: `DevKnobs`'a `secure` (Boolean, varsayılan `true`) eklenir; yalnız `--ez dev true` ile birlikte etkili (0026). `false` ise ne bayrak ne `setSecure` uygulanır. `dev_knobs` logunda yalnız anahtar adı görünür.
- [ ] Log: açılışta bir kez `MB/session ev=window_secure on=<0|1>` (info). `docs/LOGGING.md` güncel.
- [ ] `docs/KNOBS.md`'ye `--ez secure false` satırı (yalnızca geliştirici, T-391, karar 0045); anahtar sayısı güncellenir.
- [ ] `DevKnobs` birim testi: varsayılan `true`; `dev` kapısı yokken `secure=false` yok sayılır; kapıyla `false`.
- [ ] `./scripts/check.sh` geçiyor. Cihaza kurulum ve deneme bu kartta YOK; orkestratör yapar.

## Plan

1. `DevKnobs`: `secure: Boolean = true` alanı + `SPECS`'e `Spec("secure", BOOL, debugOnly = true)`; `parse` `x.bool("secure", true)` ile gated görünümden okur (kapı yoksa `ignored`'a düşer, değer true kalır).
2. `MainActivity.onCreate`: `setContentView`'dan önce `devKnobs.secure` ise `window.addFlags(FLAG_SECURE)`; `ev=window_secure on=0|1` bir kez; `video` bulunduktan hemen sonra, holder callback eklenmeden önce `video.setSecure(true)`. Bayrağı kaldıran kod yok.
3. Test: varsayılan true, kapısız `secure=false` yok sayılır (`ignored=secure`), kapıyla false (`knobs` içinde `secure:0`); mevcut tam liste testleri güncellenir.
4. `docs/KNOBS.md` satır 23p + sayılar (22 / 21), `docs/LOGGING.md` `ev=window_secure`.

## Handoff

_(Ajan bitirince doldurur.)_

- **Commit:** (kod commit'i; SHA orkestratör `git log task/T-391-client-flag-secure` ile görür)
- **Dokunulan dosyalar:** MainActivity.kt, session/DevKnobs.kt, DevKnobsTest.kt, docs/KNOBS.md (satır 23p, sayılar 22/21), docs/LOGGING.md, bu kart.
- **Varsayımlar:** `ev=window_secure` `session` bileşeniyle yazılır (MbLog varsayılanı). `secure` anahtarı `ev=profile knobs=` içinde `secure:0` olarak görünür (yalnız kapıyla false iken). Başka Mac içeriği gösteren pencere bulunmadı (diyaloglar kapsam dışı, incelenmedi ayrıca).
- **Test edilmeyenler / cihazda doğrulanacaklar:** (orkestratör listesi) akış sırasında `adb shell screencap -p` → siyah/boş; geliştirici kaçışıyla açılışta görüntü var; tablet ekran görüntüsü (bildirim paneli) siyah; son uygulamalarda küçük resim siyah; fps, `cap_dec` gecikmesi ve Oyun 120 öncekiyle aynı; kalem/klavye/imleç etkilenmiyor.
- **Açık sorular:** yok. check.sh: ALL OK.
