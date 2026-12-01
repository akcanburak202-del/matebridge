# Runtime log kuralları

Loglar hem hata ayıklamanın hem de ajanların cihazdaki davranışı "görmesinin" tek yolu. Mac ve tabletteki loglar aynı oturum kimliğiyle eşleştirilebilmelidir.

## Satır formatı (her iki taraf)

```text
<mono_ms> <LEVEL> <component> sid=<session> gen=<n> ev=<event_name> key=value ...
```

- `mono_ms`: monoton saat (Mac: `ContinuousClock`/`mach_absolute_time`, Android: `SystemClock.elapsedRealtime`). Duvar saati ayrıca satır başına eklenebilir ama karşılaştırmalar monotonla yapılır.
- `LEVEL`: `E` hata, `W` uyarı, `I` bilgi, `D` debug (varsayılan kapalı).
- `component`: `capture`, `encoder`, `net`, `vdisplay`, `input`, `pen`, `kbd`, `decoder`, `render`, `session`, `cursor` (Mac, yerel imleç), `camera` (Mac ve tablet: tablet kamerası, T-354/T-355).
- `ev`: snake_case olay adı, ör. `ev=connect_ok`, `ev=frame_drop reason=stale`.

## Nereye yazılır

| Taraf | Canlı | Dosya |
|---|---|---|
| Mac | `os.Logger` subsystem `dev.matebridge.host` | `~/Library/Logs/MateBridge/host.log` (döner, maks. 5×10 MB) |
| Android | `Log` tag `MB/<component>` (`adb logcat -s 'MB/*'`) | uygulama dizininde `logs/client.log` (döner), `adb` ile çekilir |

## Gizlilik (kesin kural)

- Tuş karakteri, metin, pano içeriği **asla** loglanmaz. Keycode yalnızca `D` seviyesinde.
- Ekran görüntüsü/kare içeriği loglanmaz.
- Loglar repoya commit'lenmez (`.gitignore`).

## Build kimliği (her iki taraf, T-145/T-146)

Her süreç başlangıcında tam olarak bir satır. Hangi build'in çalıştığını log'dan okumak için kullanılır.

- Mac (`session`, `host.log`'un ilk satırı, `listening`'den önce): `ev=app_start version=<CFBundleShortVersionString> build=<YYYYMMDDhhmmss> sha=<kısa SHA>[-dirty] os=<macOS sürüm metni>`.
- Tablet (`MB/session`): `ev=app_start version=<versionName> sha=<kısa SHA>[-dirty] built=<UTC, dakika> sdk=<API> os_build=<Build.DISPLAY>`. Süreç başına bir kez; aktivite yeniden yaratılınca tekrarlanmaz.
- Değer içindeki boşluk (Mac'te `=` de) `_` olur, böylece her alan tek `key=value` kalır; ör. `os=Version_27.0.1_(Build_26A434)`.
- Bilinmeyen değer `unknown` (`swift run`, git olmadan derleme). Seri numarası, cihaz kimliği ya da ad yazılmaz.
- Tablette `versionCode` T-301'den beri derleme dakikasıdır (2026-01-01 UTC'den beri), commit sayısı değil; commit `versionName` (`0.1-<sha>`) ve `app_start sha=` alanındadır. `scripts/install-apk.sh` varsayılan olarak debug olmayan `daily` APK'yı kurar (`--debug` debug APK), `adb install -r -d` ile. Debug olmayan uygulamada sürüm düşürme yapılamaz: eski bir APK `INSTALL_FAILED_VERSION_DOWNGRADE` alır, yeniden derlemek gerekir. Eşleşme anahtarları silineceği için uygulama asla kaldırılmaz.

## Tek kopya (Mac, `session`, T-224)

- `W session ev=second_instance action=exit existing_pid=<pid>`: aynı bundle id'li daha eski bir kopya çalışıyor; bu süreç dinleyici, menü simgesi ve ekran kurmadan çıkar (`app_start` satırından hemen sonra). Daha eski kopya kapanmak üzereyse (`quit` + hemen `open`) yeni kopya en çok 5 sn bekler; o sürede eski kopya kapanırsa normal başlar. Aynı anda başlayan iki kopyadan yalnız yeni olan çıkar.

## Taşıma ve dinleyici olayları (Mac, `session`)

- `ev=listening control_port=… video_port=… service_class=signaling|video|off [video_class=… control_class=…] ip_tos=off|video=0x..,control=0x.. [ip_tos_invalid=<metin>] video_socket=bsd notsent_lowat_kb=<n> control_socket=bsd tcp_log=auto|on|off profile=all|usb_only`: dinleyiciler hazır. `profile=usb_only` ise iki dinleyici de yalnız `127.0.0.1`'e bağlıdır ve Bonjour yayını yoktur (T-189, karar 0027).
  - `service_class` → `MATEBRIDGE_SERVICE_CLASS` (T-088). Varsayılan T-124'ten beri `signaling`: `video_class=interactiveVideo control_class=interactiveVoice` (Wi-Fi'de video AC_VI, kontrol/ses AC_VO). `off` sınıfları ayarlamaz (T-088 öncesi davranış) ve yalnızca `service_class=off` yazar. Tanınmayan değer varsayılana düşer. USB'de (adb tüneli) etkisizdir.
  - `ip_tos` → `MATEBRIDGE_IP_TOS` (T-326, varsayılan `off`): dinleyicilerin açık IP TOS baytı (DSCP << 2), örn. `ip_tos=video=0x88,control=0xb8`; ayarlanmayan dinleyici yazılmaz. Geçersiz değer `ip_tos=off ip_tos_invalid=<temizlenmiş metin>` olur.
  - `video_socket` ve `control_socket` T-186'dan beri hep `bsd` (çekirdek soketi). Network.framework (`nw`) soketleri kaldırıldı (karar 0026); `MATEBRIDGE_VIDEO_SOCKET`/`MATEBRIDGE_CONTROL_SOCKET` artık okunmaz. Alanlar log ayrıştırıcıları kırılmasın diye sabit olarak kalır.
  - `tcp_log` → `MATEBRIDGE_TCP_LOG` (T-126), bkz. aşağıda "Kontrol ve video soketlerinin TCP durumu".
- `ev=bonjour_registered port=…`: `bsd` kontrol dinleyicisinin `_matebridge._tcp` kaydı yapıldı. Ad loglanmaz.
- `ev=bonjour_failed code=<dns_sd hata kodu> retry_s=<n>`: kayıt başarısız ya da sonradan koptu; 1…30 sn geri çekilmeyle yeniden denenir. Oturumlar etkilenmez.
- `ev=control_accept_paused errno=…` / `ev=video_accept_paused errno=…`: tanımlayıcı/tampon tükendi, kabul 1 sn duraklar.
- `ev=control_listener_socket_error error=…` / `ev=video_listener_socket_error error=…`: dinleme soketi açılamadı ya da bozuldu. Dinleyiciler yeniden başlatılır.
- `ev=connection_refused video=true|false reason=too_many_unauthenticated|socket_setup|profile [profile=usb_only]`: bağlantı reddedildi. `reason=profile`: "Yalnız USB" modunda loopback olmayan eş.
- `W net ev=ip_tos_failed video=true|false errno=<n>` (T-326): açık TOS istendi ama çekirdek reddetti (`IP_TOS` ve `IPV6_TCLASS` ikisi de başarısız); bağlantı başına bir kez, bağlantı varsayılan TOS ile çalışır.
- `ev=network_profile profile=all|usb_only from=… action=restart|deferred` (T-189): mod değişti. `restart`: canlı oturum yokken dinleyiciler kapanıp (kapanış beklenir) yeniden açıldı; `deferred`: oturum bitince uygulanacak.
- `ev=port_fallback … after=profile_switch` (E): mod değişiminden sonraki yeniden başlatmada sabit port (47001/47002) alınamadı. USB (adb reverse) sabit portlara gittiği için hatadır.
- `ev=send_backlog [reason=write_refused]`: kontrol bağlantısı yazılamıyor (eş okumuyor ya da bağlantı kapandı). Bağlantı kapatılır ve girdi bırakılır.

## Eşleşmiş bağlantıda kanıt (Mac, `session`, T-041/T-152)

- `ev=paired_proving conn=…`: PAIRED bağlantı ACCEPTED aldı, oturum ilk doğrulanmış kaydı bekliyor (devralma olmadan). Beklenen sıra: `handshake mode=paired` → `paired_proving` → `session_started`.
- `ev=takeover_proving conn=…`: aynı, ama aynı cihazın canlı bir oturumu devralınacak.
- `ev=proof_timeout conn=…` (W): 5 sn içinde doğrulanmış kayıt gelmedi, bağlantı BYE'sız kapatıldı. T-152'den beri devralma olmayan bağlantılarda da çıkar; sık görülüyorsa tablet yanlış anahtar kullanıyor olabilir (T-156).

## Onay penceresi (Mac, `session`, T-043/T-155)

- `ev=approval_pending replaced=none|same|other`: yeni bir eşleşme isteği Mac'te onay penceresi açtı. `same`: açık bir öksüz pencerenin yerini aynı cihazın yeni isteği aldı (kod değişti). `other`: farklı bir cihaz aldı; pencerede kırmızı "FARKLI bir cihaz" uyarısı ve cihaz parmak izi görünür. `other` bayrağı o pencere için kullanıcı karar verene ya da süre dolana kadar kalır. Ad, kod ve parmak izi loglanmaz.
- `ev=approval_repositioned conn=N reason=screen_change|offscreen` (info): T-383, the open approval window was re-centered onto a screen. `screen_change`: it was opened while no screen existed. `offscreen`: a screen change left it mostly off every screen.

## Kontrol ve video soketlerinin TCP durumu (Mac, `net`, T-126)

Yalnız ölçüm; davranışı değiştirmez. Etkin oturumun kontrol bağlantısı (ses buradan gider) ve bağlı video bağlantısı oturum kuyruğunda saniyede bir okunur. Her biri için soket başına saniyede bir `getsockopt(TCP_CONNECTION_INFO)` yapılır.

- Ne zaman açık: `MATEBRIDGE_TCP_LOG`.
  - Ayarsız (`auto`): Wi-Fi oturumunda açık. USB'de yalnız `MATEBRIDGE_SENDQ_LOG=1` ya da `MATEBRIDGE_LAT_TRACE=1` ile açılır, çünkü adb loopback'te RTT ve yeniden gönderim bilgi taşımaz.
  - `1`: her oturumda açık.
  - `0`: kapalı.
- `I net ev=tcp conn=control|video conn_id=<n> retx_pkts_delta= rxmit_bytes_delta= ooo_bytes_delta= tx_pkts_delta= srtt_ms= rttvar_ms= rttcur_ms= rto_ms= snd_cwnd= snd_wnd= ssthresh= sndbuf_bytes= unacked_bytes= notsent_bytes= user_pending_bytes=<n>|na loss_recovery=0|1 transport=usb|wifi`: her soket için saniyede bir satır, önce kontrol.
  - `*_delta`: önceki satırdan bu yana artış. Bağlantının ilk satırı bağlantı başından sayar.
    - `retx_pkts`, `rxmit_bytes`: yeniden gönderilen paket ve bayt.
    - `ooo_bytes`: tabletten sıra dışı gelen bayt (Mac'e doğru yön). API paket sayısı vermez.
    - `tx_pkts`: gönderilen paket.
  - `srtt_ms`, `rttvar_ms`, `rttcur_ms`, `rto_ms`: yumuşatılmış RTT, sapması, son RTT ve yeniden gönderim zaman aşımı (ms).
  - `snd_cwnd`, `snd_wnd`, `ssthresh`: tıkanıklık penceresi, tabletin alma penceresi ve yavaş başlangıç eşiği (bayt).
  - `sndbuf_bytes`: çekirdek gönderim tamponu (`tcpi_snd_sbbytes`), onaylanmamış + gönderilmemiş bayt.
  - `unacked_bytes`, `notsent_bytes`: **tahmin**, çünkü herkese açık API bu ikisini ayırmaz.
    - `unacked_bytes = min(sndbuf_bytes, snd_cwnd, snd_wnd)`: Nagle kapalı, pencere izin veriyorsa bayt yoldadır.
    - `notsent_bytes = sndbuf_bytes − unacked_bytes`.
    - `snd_cwnd` ≫ `sndbuf_bytes` iken (çoğu an) bu ayrım anlamsızdır: `unacked_bytes = sndbuf_bytes`, `notsent_bytes = 0` çıkar. Bu durumda `unacked_bytes`'ı yalnız `sndbuf_bytes` (tampondaki toplam) olarak okuyun (karar 0021).
  - `user_pending_bytes`: `bsd` soketinde çekirdeğin henüz almadığı, kullanıcı alanında bekleyen bayt. `nw`'de `na`.
  - `loss_recovery=1`: okuma anında TCP kayıp kurtarmadaydı (`TCPCI_FLAG_LOSSRECOVERY`).
- `D net ev=tcp_snap … trigger=send_gap`: ses `ev=send_gap` satırının hemen ardından kontrol soketinin anlık durumu. Alanlar `ev=tcp` ile aynıdır. `*_delta` son `ev=tcp` satırından bu yanadır ve tabanı ilerletmez. `send_gap` saniyede en çok 5 kez yazıldığı için ek okuma da en çok 5'tir.
  - Retx olan bir saniye için ayrı satır yazılmaz. O saniyenin `ev=tcp` satırı zaten okuma anındaki durumu taşır.
- `W net ev=tcp_unavailable conn=control|video conn_id=<n> reason=no_endpoints|unavailable`: soket okunamadı (ör. `nw` bağlantısında çekirdek tanımlayıcısı yok). Bağlantı başına bir kez yazılır.
- Video `ev=sendq` satırı (T-088) değişmedi. Kare başına ayrı bir örnekleyiciyle çalışır, iki satır birbirini etkilemez.
- Okuma: ses boşluğu sırasında `retx_pkts_delta` > 0 ya da `rto_ms` büyükse TCP yeniden gönderimi sorumludur. `notsent_bytes` / `user_pending_bytes` büyükse gönderim kuyruğu sorumludur. İkisi de temizse ve `srtt_ms` sıçramışsa hava kanalında (AP ya da tablet) kuyruklanma olasıdır.

## Sayaçlar

`ev=stats` satırı: fps, bitrate, kuyruk derinlikleri, düşürülen kare, girdi olay sayısı. Ekrandaki istatistik katmanı da aynı sayaçlardan beslenir.

İstemci video satırları (T-141): `MB/decoder ev=stats` ile `MB/render ev=stats` ve `ev=present` varsayılanda **10 s** pencereyi özetler. Toplamlar ve yüzdelikler pencere üzerinden kesindir, `interval_ms` gerçek pencere uzunluğudur. `--ez stats_1s true` açılış parametresi 1 s pencereye döndürür.
- Kare gelmeyen pencere yazılmaz. Akış biterken ya da yeniden yapılandırılırken yarım pencere yazılır.
- Açılışta `render ev=stats_log window_ms=10000|1000`.
- Vsync döngüsü ≥ 1 s uyuduğunda `render ev=idle state=on since_frame_ms=<n>`, uyanınca `state=off idle_ms=<n>`.
- `render ev=present ... phase_lock=0|1 rephase=<n>`: `phase_lock=1` faz kilidi açık. T-208'den beri içerik aralığı panel periyodunun tam katı olduğunda da (n ≤ 2; 120 Hz panelde 60 fps) kilitli; kilitliyken her kare n vsync tutulur. Pace trace'te bu kareler `path=locked`, `k=2`. Kilitli slotunu kaçırıp bir sonraki vsync'te gösterilen kare `slot_ns > lock_slot_ns` olur (düşürülmez). Tutma dağılımı: `tools/pacing/sim.py TRACE --holds`.
  - T-220: içerik aralığı ölçülen yakalamalardan da çıkarılır. Hızlı panelde (> 90 Hz) son 16 yakalama aralığının en az 12'si iki panel periyoduna (±1 ms) eşitse aralık 2 periyot sayılır; 8'in altına düşünce çıkarım kalkar. Örnek: Oyun 120 akışında 60 fps oyun, 120 Hz panel. Bu durumda da `phase_lock=1` ve 2:1 kilit kurulur. Aynı ızgarada n değişince (1 ↔ 2) kilit yeniden kurulur.
- `render ev=present ... fb_level= d_jitter_us= d_extra_us= d_cap_us=` (T-251): uyarlamalı pacer'ın geri besleme seviyesi ve D'nin bileşenleri (jitter p99, ek pay, tavan); pacer yoksa `-`. `pace_trace.csv` son sütunu `level`. Geliştirici düğmeleri (`--ez dev true` ile): `--ei pace_dcap_half N` (D tavanı N yarım periyot, 1–8), `--ez pace_feedback false` (seviye 0'da sabit); etkin düğmeler her renderer'ın ilk `render ev=stats` satırında `pacer_knobs=<-|pace_dcap_half:N;pace_feedback:0>`.
- `skip_pct` (T-220, kaynağı T-225; `render ev=stats` ve katman): **tek sunum ölçütü** (T-303'ten beri tek zamanlayıcı uyarlamalı; tampon 0 ve sabit tampon kalktı). `AdaptivePacer` geri beslemesi (`level`) bunu kullanır.
  - **Kaynak (T-225): MediaCodec frame-rendered geri çağrılarının zaman damgaları.** Gösterilen kare = geri çağrısı gelen kare; zamanı geri çağrının kendi `nanoTime`'ıdır. Damga bırakmadan ~31 ms sonra gelir (istenen render zamanı değil), ama yalnız aralıklar kullanıldığı için sabit fark önemsizdir.
  - Tutma, bir sonraki gösterilen karenin damgasına olan uzaklıktır (vsync cinsinden, `round(fark / panel periyodu)`).
  - Bu tutma içerik kadansı n ile karşılaştırılır. n, yakalama aralığından gelir; aralıkların ±1 ms içinde düzenli olması gerekir.
  - `skip_pct` = n'den **uzun** tutulan aralıkların yargılanan aralıklara oranı (%). Uzun tutmanın nedeni geç kare ya da arada düşen kare olabilir.
  - Bırakılıp geri çağrısı hiç gelmeyen kare (SurfaceFlinger düşürdü) gösterilmemiş sayılır; öncülü uzun tutulmuş çıkar. Aynı vsync'e düşen iki geri çağrıda yeni olan eskisinin yerine geçer.
  - Kaynak boşluğu, düzensiz yakalama, panel hızı değişimi ve tam sayı olmayan kadans (144 Hz'de 60 fps) yargılanmaz.
  - Codec hiç geri çağrı bildirmiyorsa (`codecReportsShown` yok) ölçüt T-220'nin bırakma-anı modelinden hesaplanır (`hold_src=latch`).
  - Değişiklik 1 (T-220): önceden `skip_pct` uyarlamalı modda zamanlayıcının kendi kararıydı, diğer modlarda geri çağrı ölçeriydi.
  - Değişiklik 2 (T-225): T-220'nin bırakma-anı modeli Oyun karelerinin ~%20'sini yanlış sayıyordu (pacer kareyi bir vsync'ten 7 ms önceye kadar tutar, `releaseOutputBuffer` dönüş saati son tarihin 1 ms içinde kalır). Cihazda model %17-20, geri çağrı %0-3 verdi. Pacer şişkin yüzde yüzünden `level`'ı yükseltip D'yi sınıra yapıştırıyordu. Eski modelli ve yeni (geri çağrılı) `skip_pct`'ler birbiriyle karşılaştırılamaz.
  - `latch_skip_pct` (T-225, tanı; `render ev=present` satırında): T-220 modelinin uzun tutma yüzdesi. Her kare bırakıldığı vsync'e yazılır: pacer'ın istediği slot, kare son tarihten sonra verildiyse bırakmadan sonra yetişebileceği ilk vsync. Saat ve vsync ızgarası `releaseOutputBuffer` döndükten sonra okunur. Pace trace bu değeri `latch_slot_ns` / `latch_period_ns` sütunlarında tutar. `skip_pct`'ten belirgin büyükse model yanlış sayıyordur (yukarıdaki neden).
  - `cb_skip_pct` (tanı): geri çağrı damgalarının ham boşluk sayacı (`PresentMeter`). Aralık, kadansı yarım panel periyodundan fazla aşıyorsa atlama sayılır (T-225: eşik 1,5 × kadans iken n=2'de 3 vsync'i göremiyordu). `skip_pct` içerik koşularına ve kısa/uzun ayrımına dayanır, `cb_skip_pct` yalnız boşluğa. Çapraz kontrol: `dumpsys SurfaceFlinger --latency`.
- `render ev=present ... hold_n=<n> hold_short_pct=<%|-> hold_long_pct=<%|-> hold_src=cb|latch latch_skip_pct=<%|->` (T-220, T-225): log penceresinde aynı ölçüt.
  - `hold_n`: yargılanan aralık sayısı.
  - `hold_short_pct`: kadanstan kısa tutulanlar (ör. 120 Hz'de 60 fps karenin 1 vsync kalması).
  - `hold_long_pct`: uzun tutulanlar (`skip_pct` ile aynı tanım).
  - `hold_src`: sayıların kaynağı: `cb` geri çağrı damgaları, `latch` bırakma-anı modeli (geri çağrı yok).
  - `latch_skip_pct`: aynı pencerede bırakma-anı modelinin uzun yüzdesi (tanı).
  - Kalan aralıklar tam tutulmuştur.
- Pace trace (`--ez pace_trace true`) son iki sütunu `cb_ns` ve `cb_period_ns` (T-225): karenin frame-rendered geri çağrısının `nanoTime`'ı (0 = geri çağrı yok, `9223372036854775807` = codec kullanılabilir zaman vermedi; istemci diziyi keser) ve ölçütün o geri çağrıyı yargılarken kullandığı panel periyodu (geri çağrı teslim anındaki). `tools/pacing/sim.py TRACE --holds` varsa onları kullanır (eski izlerde `latch_period_ns`; `--latch` eski modeli zorlar).
- Host'a giden STATS mesajı ve katman 1 s'de bir kalır. Diğer saniyelik satırlar (`session ev=net`, `audio ev=stats`, `diag ev=stall_stats`) değişmedi.

## Keyframe isteği birleştirme (Mac, `net`, T-122)

İstemcinin `KEYFRAME_REQUEST`'i yolda ya da yeni yazılmış bir IDR varsa yeni IDR zorlamaz (`KeyframeRequestCoalescer`).

- `ev=keyframe_request reason=<n> action=forced|coalesced|config_resent idr_forced=0|1 since_idr_ms=<n>|-` (info): her istek için bir satır.
  - `reason`: 0 STARTUP, 1 DECODE_ERROR, 2 FRAMES_DROPPED.
  - `forced`: yeni IDR zorlandı.
  - `coalesced`: zorlanmadı, yalnız sayıldı. Sebep: zorlanmış bir IDR henüz yazılmadı (en çok 1 sn) ya da son IDR yazımı 250 ms'den yeni.
  - `config_resent`: STARTUP / DECODE_ERROR. `CODEC_CONFIG` yeniden kuyruğa kondu. `idr_forced=0` ise zorlanmış IDR hâlâ kodlayıcıdaydı ve config'in arkasından gelir. Önceden yazılmış bir IDR yeniden kurulan çözücüye yaramaz, o yüzden yeni IDR zorlanır.
  - `since_idr_ms`: son keyframe yazımının (çekirdeğe verilmesinin) bitişinden bu yana; hiç yazılmadıysa `-`.
  - Eski ayrı `ev=codec_config_resent` satırı yerine `action=config_resent`.
- `net ev=stats` satırının sonuna: `idr=<n> idr_bytes_max=<n>`: önceki stats satırından bu yana yazımı biten keyframe sayısı ve en büyüğünün `VIDEO_FRAME` yük boyutu (bayt).

### IDR neden günlüğü (Mac, `video`, T-371)

Yalnız gözlem; hiçbir karar değişmedi. Host kodlayıcıya `ForceKeyFrame` gönderen her karar (birleştirilenler ve ertelenenler hariç) nedeniyle kaydedilir.

- `video ev=idr_forced view=main|aux cause=<neden> since_last_ms=<n>|-` (info, `sid=0 gen=0`): zorlama başına bir satır. `since_last_ms`: aynı akışta bir önceki kayıttan bu yana (ilkinde `-`). Akış başına en çok 10 satır/sn; fazlası satır olmaz ama aşağıdaki sayaçlara girer.
  - `queue_overflow`: ana ya da yardımcı kuyruk delta düşürdü ve koalesör (`hostDrop` / `checkDeferred`) IDR'ye karar verdi. Ertelenen zorlama, süresi dolunca bu nedenle çıkar.
  - `transport_refused`: gönderici aktarımın kalıcı olarak reddettiği ya da düşürdüğü kare için zorladı (en sık 500 ms'de bir; `VideoSender`). T-378: satırın sonuna ` refusal=write|seal|invalid|other` eklenir (yalnız bu nedende). Geçici `busy` artık zorlamaz: kare tutulup yeniden denenir (`busy` bu alanda görünmez; sayısı `send_retry`).
  - `client_request`: istemcinin `KEYFRAME_REQUEST`'i zorladı (`action=forced`, ya da config yeniden gönderilirken kodlayıcıda bekleyen yoksa).
  - `consumer`: yeni tüketici bağlandı (`prepareForNewConsumer`).
  - `periodic`: kimsenin zorlamadığı bir keyframe'in yazımı bitti: oturumun uzun güvenlik aralığı (300 sn) ya da kodlayıcı başlangıcı. Bu bir host kararı değildir, yalnız yazım anında kaydedilir.
  - `other`: yukarıdakilerden hiçbiri (şu an kullanılmıyor, yeni yol eklenirse varsayılan).
- `net ev=stats` satırının sonuna (yalnız ana akış, yalnız sıfırdan büyük olanlar, önceki stats satırından bu yana): `idr_cause_<neden>=<n>`; `idr_coalesced=<n>` (zorlamayan, birleştirilen istemci istekleri); `idr_deferred=<n>` (ertelenen kuyruk düşüşleri). `idr_coalesced` (T-378): zorlanan IDR yoldayken (en çok 1 sn, `pendingTimeoutUs`; sert üst sınır) gelen FRAMES_DROPPED istekleri ve host düşüşleri birleşir; 1 sn sonra yeni istek yeniden IDR zorlar. STARTUP/DECODE_ERROR her zaman IDR zorlar. Yardımcı (aux) keyframe yazımı bitince değil kuyruğa girince değil, gerçekten yazılınca tamamlanmış sayılır. Sayaçlar satır hız sınırından etkilenmez. Yardımcı akışın stats satırı yok; onun zorlamaları yalnız `idr_forced view=aux` satırlarıyla görünür.
- T-378: `net ev=stats` (sender mevcutken, önceki satırdan bu yana, yalnız sıfırdan büyükler): `send_retry=<n>` (aktarım geçici `busy` dedi; aynı kare tutuldu, `seq` ilerlemedi, keyframe istenmedi) ve `refusal_write|seal|invalid|other=<n>` (kalıcı red; her biri keyframe isteğine gider ve `idr_forced ... refusal=` satırı üretir).
- `tools/measure/game_ab.py`: kol özetinde nedene göre toplamlar, olay penceresinde `idr_<neden>_5s` satırları (yalnız görülen nedenler) ve olay tablosunda `idr causes` sütunu. `mblog.py` `cause` değerini yalnız yukarıdaki altı addan biri ise tutar.

## Ses gönderim zamanlaması (Mac, `audio`, T-116)

Yalnız ölçüm; davranışı değiştirmez. Değerler oturum kuyruğunda (`dev.matebridge.session`) toplanır.

- `ev=send writes=… queue_lag_ms_p50_max=a/b cap_to_write_ms_p50_max=a/b write_int_ms_max=… write_block_ms_max=… partial_writes=… pending_bytes_max=… gaps=…` (info): ses yazımı olan her ~1 sn'de bir; `AUDIO_CONFIG` geçince kalan pencere de yazılır.
  - `queue_lag_ms`: `sendAudio` çağrısından oturum kuyruğunda drain geçişinin başlamasına kadar (p50 / en büyük).
  - `cap_to_write_ms`: paketin `capture_time_us` değerinden mühürleme + yazım çağrısının dönüşüne kadar (p50 / en büyük).
  - `write_int_ms_max`: ardışık iki `AUDIO_FRAME` yazımı arasındaki en büyük aralık. `AUDIO_CONFIG` (akış sınırı) aralığı sıfırlar.
  - `write_block_ms_max`: tek bir mühürleme + yazım çağrısının en uzun süresi.
  - `partial_writes` / `pending_bytes_max`: yazımdan sonra kullanıcı alanında bekleyen bayt kalan yazım sayısı ve en büyük bekleyen bayt. `bsd` kontrol soketinde bu, çekirdeğin almadığı bayttır (EAGAIN ya da kısmi yazım). `nw`'de çekirdek görülemez; yazımdan önce Network.framework'ün henüz işlemediği bayt yazılır.
  - `gaps`: aralığı 20 ms'yi aşan yazım sayısı (hız sınırına takılanlar dahil).
- `ev=send_gap int_ms=… queue_lag_ms=… pending_bytes=… last_rx=<tür>|na last_rx_ago_ms=… slow_rx=<tür>|na slow_rx_ms=…` (debug): bir ses yazımı öncekinden 20 ms'den sonra geldiğinde, saniyede en çok 5 satır.
  - `last_rx`: oturum kuyruğunda bu yazımdan önce işlenen son kontrol mesajının türü (`MessageType` adı, ör. `pen`, `key`). `last_rx_ago_ms` bu mesajın işlenmesinin ne kadar önce bittiğini verir.
  - `slow_rx`: önceki ses yazımından bu yana en uzun işlenen kontrol mesajının türü. `slow_rx_ms` işleme süresidir (CGEvent dahil).
  - Yalnız mesaj türü yazılır; tuş, metin ve pano içeriği asla yazılmaz.

## Ses varış zamanlaması (tablet, `MB/audio`, T-117)

Yalnız ölçüm; davranışı değiştirmez. Yalnız güncel kontrol bağlantısının paketleri ölçülür; yeni bağlantıda ve her `AUDIO_CONFIG`'de sıfırlanır.

- Ses `ev=stats` satırının sonuna eklenen alanlar (1 ondalık ms; veri yoksa `-`):
  - `arr_int_ms_p50`, `arr_int_ms_max`: ardışık AUDIO_FRAME'lerin `read()` dönüş anları arasındaki aralık (aynı okumadan çıkanlar 0). 1 s'den uzun aralık akış duraklaması sayılır, dahil edilmez.
  - `owd_ms_p50`, `owd_ms_p95`, `owd_ms_max`: tek yön gecikme = varış (`read()` dönüşü, şifre çözmeden önce) + ClockSync farkı − `capture_time_us` − paket süresi (paketin son karesinin yaşı). Negatif olabilir (fark hatası ±RTT/2).
  - `per_read_max`: bir `read()`'den çıkan en çok ses paketi.
  - `decrypt_ms_max`: paketi üreten `RecordDecoder.next()` çağrısı (şifre çözme + çözümleme).
  - `arr_gaps`: penceredeki > 20 ms aralık sayısı; `arr_n`: penceredeki paket sayısı.
- `D audio ev=audio_arrival_gap gap_ms= owd_ms= per_read= decrypt_ms= since_video_ms= suppressed= gc_count= gc_time_ms= gc_blocking_count= gc_blocking_time_ms=` (debug, saniyede en çok 5): ardışık iki paket arası > 20 ms.
  - `suppressed`: önceki satırdan beri hız sınırına takılan boşluk sayısı.
  - `since_video_ms`: boşluğu bitiren ses okumasının dönüşü − video okuyucunun son veri dolu `read()` dönüşü (negatif: video arada geldi; `-`: video okuması yok). Video fps=0 iken anlamsız büyür.
  - GC alanları ART kümülatif sayaçlarıdır (`Debug.getRuntimeStat`); iki satır arası fark okunur.
  - Okuma: owd normal + aralık büyük → host geç yazmış (T-116 `ev=send_gap` ile karşılaştır); owd büyük → aktarım; video akarken `since_video_ms` ≈ `gap_ms` → tablet okuması duraklamış.

## Ses güvenlik payı (tablet, `MB/audio`, T-118)

- `ev=safety_start api=aaudio|track stored=<ms|-> used=<ms> source=…`: çıkış açılırken bir kez yazılır. `stored`: saklanan değer. `used`: başlangıç payı; saklanan değer en çok 30 ms (`SafetyMemory.REMEMBER_MAX_MS`) olarak okunur, AAudio'da taban 20 ms.
- Ses `ev=stats` satırına eklenen alanlar:
  - `refill_trims`: alt taşmadan sonraki toplu varışta, çalma başlamadan eşiğin üstündeki fazla atıldığı başlangıç sayısı;
  - `refill_trim_ms`: atılan toplam süre.

## Sessizlikte çıkış duraklatma (tablet, `MB/audio`, T-287)

Anahtar `--es audio_idle_pause off|pause|stop` (KNOBS 23g). Varsayılan `pause` (60 sn sessizlik sonrası); `off` duraklatmayı kapatır ama `first_sound` yine yazılır (A/B tabanı).

- `I ev=idle_pause stream_id= api= mode=pause|stop idle_s= state= pause_ms= count=`: 60 sn paket gelmedi ve AAudio çıkışı duraklatıldı; `mb-audio` park eder.
- `W ev=idle_pause_failed stream_id= api= mode= code= state= pause_ms=`: duraklatma başarısız; bu akış için duraklatma kapanır.
- `I ev=resume stream_id= api= mode= ok=1 paused_ms= wake_ms= request_ms= start_ms= started=0|1`: ilk paketle devam. `request_ms` yalnız `requestStart` çağrısının süresi. `start_ms` çağrıdan önce başlar ve akış STARTED bildirene kadar sürer; durum yazmalardan sonra yoklanır. 2 sn içinde STARTED gelmezse `started=0`. İstek başarısızsa hemen `ok=0` (W) yazılır ve çıkış yeniden kurulur.
- `I ev=resume_skipped stream_id= reason=rebuild paused_ms=`: devam yerine çıkış yeniden kuruldu.
- `I ev=first_sound stream_id= api= ms= idle_pause= pauses=`: bir boşluktan sonraki ilk paketten, çıkış STARTED iken yapılan ilk başarılı yazmaya kadar geçen süre. Akış başında ve her boşluktan sonra yazılır. Çıkış tamponunun dinlenme gecikmesini içermez; A/B kollarında aynı biçimde ölçülür.
- `W ev=audio_idle_pause_unknown using=`: anahtar değeri tanınmadı.
- `ev=stats` satırına `idle_pauses=`, `ev=audio_device` satırına `idle_pause=off|pause|stop` alanı eklendi.

## Ses yakalama yeniden denemesi (Mac, `audio`, T-119)

- `ev=audio_retry reason=tap_create|aggregate_create attempt=N delay_ms=… status=… stream_id=…` (info): tap ya da aggregate oluşturulamadı (hata kodu, ya da `noErr` ama nesne yok). En çok 4 deneme yapılır: 100, 250, 500, 1000 ms; her deneme yeni bir `stream_id` alır. Hepsi başarısız olursa bugünkü `audio_unavailable` satırı yazılır.

## Süreç donma dedektörü (tablet, `MB/diag`, T-120)

Yalnız ölçüm, T-142'den beri isteğe bağlı: yalnız `--ez stall_diag true` açılış parametresiyle çalışır. Açılışta her zaman bir kez `diag ev=stall_diag enabled=0|1`. Açıkken `mb-stall` iş parçacığı oturum boyunca 5 ms'de bir uyanır. Kapalıyken `stall_*` satırı yazılmaz, ses boşluğu satırında `tick_late_ms=-`.

- `ev=stall_detector_start prio= period_ms=5 cpu_freq_files=`: `prio` iş parçacığının elde ettiği öncelik (-19 URGENT_AUDIO, -16 AUDIO). `cpu_freq_files` okunabilen `scaling_cur_freq` dosya sayısı. Kapanışta `ev=stall_detector_stop`.
- `ev=stall_stats ticks= tick_late_max_ms= stalls= suspend_ms= cpu_freq_khz=` (saniyede bir):
  - `ticks`: penceredeki tik sayısı (beklenen ~200);
  - `tick_late_max_ms`: beklenen uyanmaya göre en büyük gecikme;
  - `stalls`: 30 ms'den geç kalan tik sayısı;
  - `suspend_ms`: `elapsedRealtime − uptime` artışı (cihazın askıda geçirdiği süre);
  - `cpu_freq_khz`: çekirdeklerin en yüksek `scaling_cur_freq` değeri; okunamazsa `-`.
- `ev=stall dur_ms= suspend_ms= ctl_idle_ms= video_idle_ms= suppressed=`: tik 50 ms'den geç kaldığında, saniyede en çok 5 satır.
  - `*_idle_ms`: okuyucunun son veri dolu `read()` dönüşünden bu yana geçen süre.
  - `suppressed`: hız sınırına takılıp yazılmayan donma sayısı.
- Ses `audio_arrival_gap` satırına `tick_late_ms=` eklendi: boşluk penceresindeki tiklerin en büyük gecikmesi.
  - `gap_ms`'e yakınsa tablet süreci donmuştur;
  - ~0 ise veri gerçekten geç gelmiştir (ağ yığını ya da Mac).

## Video kuyruğu ve keyframe istekleri (tablet, `MB/decoder`, T-121)

- `ev=stats` satırının sonuna eklenen alanlar (pencere başına sıfırlanır):
  - `kf_req`: gönderilen istek;
  - `kf_held`: 500 ms sınırına takılıp bekletilen istek;
  - `overflows`: kuyruk taşması;
  - `max_pending`: bekleyen kare tepe değeri;
  - `limit`: kuyruk sınırı (fps'e göre ~64 ms);
  - `catchups` (T-252): yetişme (catch-up) bölümü sayısı; her biri eskiden bir boşaltma + keyframe isteği olacaktı;
  - `cu_skipped`: yetişmede çözülüp gerçekten gösterilmeden bırakılan kare sayısı (çıkış tarafında sayılır, `releaseOutputBuffer(render=false)`; 50 ms kuralıyla gösterilenler dahil değil);
  - `kf_avoided`: istenmeyen keyframe sayısı (şimdilik `catchups` ile aynı değer).
- `I decoder ev=catch_up frames= ms=` (T-252): bir yetişme bitince bir kez. `frames` yetişme boyunca alınan kare sayısı (en yenisi dahil; yalnız o gösterilir, ayrıca en geç 50 ms'de bir ara kare), `ms` birikimin başlangıcından en yeni karenin alınmasına kadar. Kuyruk `maxPending`'i aşınca (0,5 sn / 64 kare / 32 MB sınırı içinde) kareler atılmaz, sırayla çözülür, KEYFRAME_REQUEST gitmez; sınır aşılırsa ya da 300 ms sonunda kuyruk hâlâ normal derinlikten (`limit`) fazlaysa (varış hızı çözme hızına yetişiyor) eski `queue_overflow` + keyframe isteği yolu çalışır. Yetişirken ekran en geç 50 ms'de bir güncellenir. `--ez dev true --ez catch_up false` eski davranışı geri getirir (`ev=profile knobs=` içinde `catch_up:0`).
- `W decoder ev=queue_overflow pending= limit= in_codec= decode_last_us= since_kf= gaps_us= req=sent|held since_req_ms=`: her taşmada yazılır. `gaps_us` son varış aralıklarıdır.
  - Küçük aralıklar + düşük `in_codec`: ağ yığılması.
  - Yüksek `in_codec` / uzun `decode_last_us`: çözücü yetişmiyor.
- `I decoder ev=kf_request reason= src=overflow|deferred|retry|reset|error`: gönderilen her KEYFRAME_REQUEST için.

## Ses güvenlik payı bağlantı türüne göre (tablet, `MB/audio`, T-123)

- `ev=safety_start` satırına `transport=usb|wifi` eklendi. Pay `api/transport` başına saklanır (`aaudio/usb`, `aaudio/wifi`, `track/usb`, `track/wifi`). Eski tek anahtarlı kayıt USB değeri sayılır.
- Wi-Fi'de taban ve başlangıç 40 ms, en çok 50 ms hatırlanır, oturum içinde en çok 70 ms. USB'de bunlar 20 (Uyumlu'da 5), 30 ve 40 ms.
- `ev=safety_transport from= to= used= stored= live=0|1`: akış öncekinden farklı bir bağlantı türünde açıldığında. `live=0` akışın yeniden açıldığını gösterir; bugünkü geçiş yolu budur.

## Toplu geç varışta ileri atlama (tablet, `MB/audio`, T-125)

- Ses `ev=stats` satırına `skip_trims=` ve `skip_trim_ms=` eklendi: çalarken seviyedeki fazlalık 3 ms'lik çapraz geçişle kaç kez atıldı, toplam kaç ms atıldı.
- İki durumda atılır:
  - alt taşmadan sonraki 2 s'lik pencerede, seviye tabanı hedefin 20 ms'den fazla üstündeyse (pencere başına en çok bir kez);
  - pencere dışında, taban hedefin 60 ms'den fazla üstünde ~3 s kalırsa.
- Atlama içeren saniyenin A/V örneği `onAvOffset`'e verilmez.

## Video sağlığı ve input kapısı (tablet, `MB/decoder`, T-159, karar 0019)

- `ev=video_health state=idle|starting|healthy|fault cause=-|give_up|no_output|not_running|stuck|video_lost from=<önceki> vgen=N` (I; fault'ta W). Input yalnız `healthy`'de açık; her `starting` ve `fault` input'u kapatır (`RELEASE_ALL(USER)`). `vgen` decoder kuşağıdır (`gen=` zaten oturum kuşağı). `video_lost` (T-218): akış sırasında video bağlantısı koptu, kontrol oturumu sürse bile.
- `ev=video_recover step=restart|reconnect|manual|retry|resume|done n=N vgen=N` (W; `done` ve `resume` I): kurtarma adımları, +1 sn ve +3 sn decoder yeniden başlatma, +6 sn oturumu yeniden kurma, +15 sn "Yeniden dene". `resume` (T-218): `video_lost`'tan sonra yeni video bağlantısının ilk karesi geldi. Decoder yeni kuşakla yeniden başlar ve input o kuşağın ilk çözülmüş çıktısında açılır.
- `ev=video_recover step=manual_resume vgen=N` (I, T-294): "Yeniden dene" durumundayken video geri geldi (host'un devre kesicisi deneme kurulumu yaptı). Decoder en çok 10 sn'de bir yeniden başlar; bekleme sürerken gelen bağlantı saklanır ve süre dolunca kullanılır.
- `ev=video_retry backoff_ms=500|1000|2000|4000 empty=N` (I, T-294): video yeniden açma beklemesi değişti. Üst üste 3 bağlantı hiç kare almadan kapanınca bekleme 500 ms'den 4 sn'ye kadar ikiye katlanır. İlk kare ya da "Yeniden dene" 500 ms'ye döndürür. Olağan bağlanmada hiç yazılmaz.
  - Bölüm başına en çok 3 `resume` olur. `resume` merdiveni ertelemez.
  - `step=resume_skipped resumes=N manual=0|1` (I): bütçe doldu ya da merdiven el ile aşamasında.
  - `step=resume_stale conn=N lost_conn=N` (I): kaybedilen bağlantıdan yeni olmayan bir bağlantının geç gelen bildirimi düşürüldü.
- `ev=decoder_fault mode=create|configure|dequeue|silent armed_s=N` (W): yalnız debug hata enjeksiyonu (`--ez dev true --es decoder_fault …`; `FLAG_DEBUGGABLE` ister, yani yalnız debug APK, T-301'den beri daily'de etkisiz), görüntü N sn `healthy` kaldıktan sonra bir kez.

## Encoder gönderim sırası (Mac, `encoder`, T-162)

- Encoder'a her kare tek bir seri sahip kuyruğundan gider; rezervasyon sırası = VideoToolbox çağrı sırası, `stop` sonrası encode yok.
- `ev=slot_double_release` (W): aynı rezervasyon ikinci kez bırakıldı; sayaç değişmez. Normal kullanımda hiç görülmemeli; görülürse hata.

## Bekletilen sanal ekran (Mac, `net`, T-165)

Oturum bitince yakalama (SCK) ve encoder (VT) hemen durur; yalnız sanal ekran bekletme süresi boyunca tutulur. Süre `MATEBRIDGE_DISPLAY_KEEP_S` (10…86400 sn, aksi halde 10) ve duvar saatiyle sayılır (sürekli saat, Mac uykusunda da ilerler).

- `ev=display_parked keep_s=<n> refresh_hz=<hz> mode=<w>x<h>@2x|@1x`: oturum bitti, ekran bekletiliyor (eski `display_grace_started`'ın yerine). Bekleme sırasında `cadence`/`latency` satırı çıkmaz.
- `ev=display_park_skipped reason=no_display`: bekletilecek ekran yoktu (işlem hattı tam o anda düşmüştü).
- `ev=display_unparked parked_ms=<n> refresh_hz=<hz>`: aynı tablet döndü, bekletilen ekranda yeni yakalama ve encoder kurulur. Ekran korunursa ardından `ev=pipeline_started display=reused width=… height=… encoded=… mode=…` gelir, `display_created` gelmez.
- `ev=display_recreate reason=refresh_change refresh_hz=<eski>-><yeni>` / `reason=mode_change mode=<eski>-><yeni> refresh_hz=<eski>-><yeni>` / `reason=transfer_change transfer=<eski>-><yeni>` (T-237, SDR ↔ HDR10) / `reason=offline`: yenileme hızı, ekran kipi (piksel boyutu, HiDPI; doğal ekran ↔ oyun ekranı, T-214) ya da aktarım işlevi değişti ya da ekran bekletilirken çevrimdışı oldu (`CGDisplayIsOnline`). Eski ekran bırakılır, son kaldırmadan 0,7 sn sonra yenisi kurulur (`display_created`). T-214'ten beri bu bekleme her yeni ekran için geçerlidir (`display_teardown` ve başarısız kurulum sonrası da). Canlı mod değişiminde de (`stream_reconfigure`) aynı satırlar çıkar.
- `ev=display_teardown reason=keep_expired|device_changed|size_changed|shutdown`: ekran (bekletilen ya da çalışan) kaldırıldı. `keep_expired` süre doldu, `device_changed` başka tablet, `size_changed` başka doğal (HELLO) ekran boyutu (oyun ekranına geçiş değil), `shutdown` uygulama kapanıyor.
- `ev=display_created width=… height=… encoded=… mode=<w>x<h>@2x|@1x`: yeni bir sanal ekran kuruldu. Ekran korunarak yeniden kurulan işlem hattı (mod değişimi, bekletmeden dönüş) artık `pipeline_started display=reused` yazar.
- `ev=vd_transfer requested=0|1 applied=0|1 [reason=selector_missing|mode_nil|settings_rejected] edr_max=<x.xx|na> edr_potential=<x.xx|na> primaries=default|p3 [primaries_fallback=selector_missing] [primaries_reason=invalid_value] wide_gamut=0|1|na` (T-232; `primaries`/`wide_gamut` T-281): her `display_created`'tan sonra (doğal ya da oyun ekranı, karar 0029; korunan ekranda yazılmaz). `requested` yalnız akıştan gelir: HDR10 akışta 1, SDR'de 0 (T-237; `MATEBRIDGE_VD_TRANSFER` T-304'te kaldırıldı). HDR10'da `applied=0` olursa ekran kaldırılır ve `hdr_fallback reason=display_rejected` gelir. `applied` ekran kipinin gerçekten kurulduğu aktarım işlevi (0 = eski SDR kipi). `reason` istenen tf uygulanamadığında eski kipe dönüşün sebebi: `selector_missing` = `transferFunction:` seçicisi yok, `mode_nil` = kip nesnesi oluşmadı, `settings_rejected` = `applySettings:` reddetti. Bu durumlarda seviye `W`, aksi halde `I`. `edr_max` = `NSScreen.maximumExtendedDynamicRangeColorComponentValue` (o anki EDR başlığı), `edr_potential` = `maximumPotentialExtendedDynamicRangeColorComponentValue` (1,00 = SDR, başlık yok); AppKit ekranı listelemiyorsa `na`. Ana iş parçacığında ayrı bir görevde okunur, işlem hattının açılışını bekletmez. **T-281:** `primaries` sanal ekran descriptor'ına verilen primerler (`p3` = Display P3, HDR ekranının varsayılanı; `default` = verilmedi, SDR ya da `MATEBRIDGE_VD_PRIMARIES=default`); `primaries_fallback=selector_missing` setter yok, ekran primersiz kuruldu (`W`); `primaries_reason=invalid_value` anahtar geçersiz, `p3` sayıldı (`W`). `wide_gamut` = `CGColorSpaceIsWideGamutRGB(CGDisplayCopyColorSpace(id))`, kurulumdan ~0,5 s sonra bir kez (Safari/YouTube HDR'nin şartı, `MTShouldPlayHDRVideo`); ekran çevrimdışıysa `na`. Ekranlar'da elle atanmış renk profili bu değeri etkiler.

## Oyun ekranı (Mac, `net`, T-214, karar 0029)

`STREAM_PREFS.display_*` geçerliyse sanal ekran HiDPI olmadan (1x) o piksel boyutunda kurulur. Kip metni `<w>x<h>@2x` (doğal ekran) ya da `<w>x<h>@1x` (oyun ekranı).

- `ev=stream_prefs … display=<kip> requested_display=<w>x<h> game_display=none|applied|rejected|disabled`: `display` uygulanacak ekran kipi; `none` istek 0×0, `rejected` boyut kurallara uymadı (0×0 sayıldı, protokol hatası değil), `disabled` bu süreçte daha önce `game_display_failed` oldu.
- `ev=stream_reconfigure … display=<eski>-><yeni>`: kip değişimi ekranı yeniden kurar (`display_recreate reason=mode_change`).
- `ev=stream_session … display=<kip>`: oturum başındaki kip (hatırlanan tercih oyun ekranıysa doğrudan oyun boyutu).
- `ev=stream_config_reannounced config_id=<eski>-><yeni> reason=hello_mismatch|game_display_off[,…] display=<kip> encoded=<w>x<h> fps=<n>`: tabletin bildiği `STREAM_CONFIG` oturumun ayarıyla (bit hızı dışında) uyuşmuyor; işlem hattı kurulmadan önce yeni `config_id` ile bildirilir, istemci video bağlantısını yeniden açar. `hello_mismatch`: bu bağlantıya HELLO'da gönderilen config etkinleştirmede türetilenden farklı (arada `game_display_failed` oldu ya da önceki oturum başka tercih kaydetti; kayıt bağlantı başına, `client_nonce` ile; kaydı bulunmayan bağlantı da yeniden bildirir). `game_display_off`: sırada bekleyen oturum başlangıcı oyun ekranıyla türetilmişti, o arada oyun ekranı kapandı; doğal ekrana çevrildi.
- `W net ev=game_display_failed applied=<kip> requested=<kip> config_id=<n> encoded=<w>x<h> bitrate_kbps=<n>`: 1x ekran kurulamadı (ekran oluşmadı ya da kip seçilemedi; yakalamanın ekranı bulamaması sayılmaz); tercih ekran yok sayılarak yeniden uygulandı ve yeni `config_id` ile bildirildi. Süreç boyunca bir daha oyun ekranı kurulmaz. Önünde `display_create_failed error=…` vardır.
- `video ev=cadence_setup display[requested=… mode=<kip> mode_selected=… applied=…]` ve `encoder ev=profile … display=<kip>`: kurulan ekranın kipi.

## HDR10 akış (Mac, T-237, karar 0032)

`STREAM_PREFS.dynamic_range = 1` (istemci yalnız Oyun modunda, kullanıcı açtıysa gönderir) uygulanabilirse sanal ekran aktarım işlevi 1 ile kurulur, SCK 10-bit BT.2100 PQ (`x420`) yakalar, VT HEVC Main10 PQ + MDCV/CLL SEI kodlar ve `STREAM_CONFIG` 9/16/9/`full_range=0` bildirir. SDR yolunun satırları değişmez (yalnız aşağıdaki yeni alanlar eklenir).

- `I video ev=hdr_config requested=0|1 applied=0|1 [reason=codec_not_hevc|disabled] primaries=<n> transfer=<n> matrix=<n> full_range=0|1 display_transfer=<n> encoded=<w>x<h> fps=<n>`: her işlem hattı kurulumunda (yeni ya da korunan ekran). `requested` tabletin (normalize) `dynamic_range`'i, `applied` çalışan akış (= `STREAM_CONFIG`; H.273 kodları aynı satırda). `reason` yalnız istenip uygulanmadığında: `codec_not_hevc` = `MATEBRIDGE_CODEC=h264`, `disabled` = bu süreçte daha önce `hdr_fallback` oldu. `display_transfer` sanal ekrandan istenen aktarım işlevi (HDR10'da 1, SDR'de 0).
- `W net ev=hdr_fallback reason=display_rejected|capture_failed|encoder_rejected [detail=<kısa neden>] config_id=<n> display=<kip> encoded=<w>x<h>`: HDR10 işlem hattının bir halkası reddetti; tercih HDR'siz yeniden uygulandı ve yeni `config_id` ile SDR kodlarıyla bildirildi (protokol hatası değil). Süreç boyunca bir daha HDR kurulmaz (oyun ekranı geri dönüşüyle aynı kural). `display_rejected`: ekran tf=1 ile kurulamadı (`detail` = `selector_missing|mode_nil|settings_rejected`, ya da `applied_0`). `capture_failed`: SCK HDR yakalamayı başlatmadı (`detail` = `<hata alanı>_<kod>`; ekranın bulunamaması ve ekran uykusu sayılmaz). `encoder_rejected`: VT bir Main10/renk/meta veri özelliğini reddetti ya da oturum bu ayarlarla hazırlanamadı (`detail` = `<Özellik>_<OSStatus>` ya da `PrepareToEncodeFrames_<OSStatus>`). Önünde `display_create_failed error=…` vardır. **T-289:** çalışma anında da gelir: HDR10 işlem hattının kodlayıcısı 60 sn içinde ikinci kez düşerse `reason=encoder_rejected detail=runtime_encoder`.
- `E … ev=pipeline_failed kind=encoder|other error=<metin>` (`kind` T-289): çalışan işlem hattı düştü. `encoder` = `VideoEncoderError` (ör. art arda 5 kodlama hatası), `other` = yakalama ve diğerleri.
- `I … ev=pipeline_retry_scheduled attempt=<n> delay_ms=1000|2000|4000` (T-289): yeniden kurma planlandı; 60 sn'lik pencerede en çok 3 deneme, bekleme 1/2/4 sn. Ardından `pipeline_retry` gelir. Pencereden uzun çalışan işlem hattı yeni bütçe alır. **T-293:** aynı cihazın yeni oturumunda sıfırlanmaz; yalnızca başka cihaz, Mac uyanması ya da etkili bir STREAM_PREFS değişikliği sıfırlar (`pipeline_breaker_reset`).
- `W … ev=pipeline_retry_exhausted kind= max=3 window_s=60` (T-289): bütçe bitti; host kendiliğinden yeniden kurmaz. Devre kesici açılır (T-293, aşağıda); tablet videoya yeniden bağlanınca bekleme bitene kadar kurulum yapılmaz.
- `I|W … ev=pipeline_breaker state=open|probe|closed wait_ms=<n> level=<n>` (T-293): devre kesicinin durumu ya da basamağı değişti. `open` (W): bütçe bitti, `wait_ms` boyunca kurulum yok (10/20/30 sn, `level` 1–3). `probe`: süre doldu, sonraki kurulum deneme kurulumu. `closed`: deneme kurulumu ≥ 10 sn çalıştı ya da sıfırlandı.
- `W … ev=pipeline_rebuild_refused remaining_ms=<n> level=<n> n=<n>` (T-293): devre kesici açıkken bir kurulum istendi (video bağlantısı ya da oturum başlangıcı); ekran, yakalama ya da kodlayıcı kurulmadı, video bağlantısı hemen kapandı. İlk ret ve her 10. ret yazılır (`n` = toplam ret).
- `I … ev=pipeline_breaker_reset reason=mac_wake|prefs_change` (T-293): açık ya da denemedeki devre kesici sıfırlandı. Başka cihazın oturumu da sıfırlar, ama yalnız `pipeline_breaker state=closed` yazılır.
- `ev=stream_prefs … dynamic_range=sdr|hdr10 requested_dynamic_range=<ham değer>`: `dynamic_range` uygulanacak aralık; bilinmeyen ham değer 0 sayılır.
- `ev=stream_reconfigure … dynamic_range=<eski>-><yeni>`: aralık değişimi ekranı yeniden kurar (`display_recreate reason=transfer_change transfer=<eski>-><yeni>`).
- `ev=stream_prefs … chroma=normal|sharp requested_chroma=<ham değer>` (T-240, karar 0033): `chroma` uygulanacak tablet tercihi; bilinmeyen ham değer 0 sayılır, HDR10 uygulanırken her zaman `normal` (yok sayılır).
- `ev=stream_reconfigure … chroma=<eski>-><yeni>`: yalnız bu değişirse ekran korunur, yakalama + kodlayıcı yeni `config_id` ile yeniden kurulur (`display_recreate` yok). Uygulanan mod `encoder ev=chroma_config`'te.
- `ev=stream_config_reannounced … reason=…,hdr_off`: sırada bekleyen oturum başlangıcı HDR10 ile türetilmişti, o arada `hdr_fallback` oldu; SDR'ye çevrildi.
- `encoder ev=encoder_config … dynamic_range=hdr10` ve `encoder ev=profile … dynamic_range=hdr10`: yalnız HDR10'da eklenir; parametre setleriyle yazılan `ev=encoder_config … profile=main10`. `ev=input_retag … to=ITU_R_2020/SMPTE_ST_2084_PQ/ITU_R_2020` HDR10'da yakalama etiketleri oturumunkinden farklıysa.

## Tablette eşleşme güveni (tablet, `MB/session`, T-150/T-151, karar 0018)

Hiçbir alanda eşleşme kodu, anahtar, token, `host_id` ya da Mac adı yazılmaz. `pair_key_stored` kaldırıldı.

- Bekleyen kayıt: `pair_pending_stored re_pair=0|1`, `pair_pending_expired kind=pending|marker`, `pair_pending_drop_failed`, `pair_marker_clear_failed`, `pair_key_store_failed`.
- Onay: `pair_trust_confirmed where=live|stored host_accepted=0|1`, `pair_trust_confirm_failed`, `pair_trust_cancelled reason=user|timeout|stale`, `pair_trust_event_stale kind=confirm|cancel` (ekranda gösterilmeyen bir isteme dokunuldu, yok sayıldı), `pair_prompt_visible visible=0|1`, `pair_stored_prompt confirmed=0|1`, `pair_paired_with_pending`, `pair_rejected confirmed=0|1`.
- Kullanıcıyla başlama: `pairing_needs_user re_pair=0|1` (kullanıcının başlatmadığı bağlantıya PAIRING cevabı geldi; hiçbir şey saklanmadı), `pair_auto_skip origin=` (eşleşme isteyen adres kendiliğinden bağlanmada atlandı), `pair_cancel_latched` (İptal/zaman aşımından sonra otomatik başlatma engellendi). `pair_asked_cleared count=N usb=0|1` (T-207): güvenilen Mac kendini kanıtlayınca (ilk doğrulanmış kayıt) o Mac'e ait uç noktalardaki "eşleşme istedi" işareti kalktı; `usb=1` ise AUTO hemen USB'ye geçmeyi dener. Başka `host_id` iddia eden uç noktalar işaretli kalır. AUTO'da PAIRING isteyen USB için seçim nedeni `transport_pick reason=usb_asked` (eskiden yanıltıcı biçimde `usb_lost`).
- Unut: `pair_forget live=0|1`, `pair_forget_none`, `pair_forget_failed live=0|1`, arayüzde `pair_ui_forget_failed`.
- Arayüz: `pair_ui action=<eylem>` (yalnız eylem adı, değer yok).
- Alanlar: `session_start` ve `connect_start`'ta `user=0|1`; `transport`'ta `origin=`; `transport_pick reason=usb_asked`. `secured` artık PAIRED bağlantılarda da yazılır.
- Anahtar uyuşmazlığı (T-156): `paired_auth_fail count=N how=auth_failed|closed` (W; PAIRED bağlantı kanıttan sonra, hiçbir host kaydı doğrulanmadan bitti), 3'te `session_failed cause=KEY_MISMATCH` ve `key_mismatch_latched` (otomatik bağlanma durur; "Bağlan" `origin=connect_after_mismatch` ile yeniden dener). Herhangi bir doğrulanmış kayıt sayacı sıfırlar.

## Host gecikme izi ve tablet izi eşleşmesi (Mac, `video`, T-170)

- **Kare başına CSV** (`MATEBRIDGE_LAT_TRACE=1` → `~/Library/Logs/MateBridge/latency.csv`, host saati µs): ilk yedi sütun aynı sırada kalır (`capture_us,delivered_us,submitted_us,encoded_us,enqueued_us,write_start_us,write_done_us`), sona `pts_us,display_us,frame_seq,config_id,session_id,resubmit` eklenir. T-311 sona üç sütun daha ekler: `convert_us` (kodlayıcıya göndermeden önceki Metal geçişinin duvar süresi, µs; geçiş yoksa 0), `bytes` (VIDEO_FRAME yükü), `key` (1 = anahtar kare). İlk 13 sütun aynı sırada.
  - `capture_us` iz başlangıcıdır (`min(display, pts, delivered)`), teldeki damga **değildir**. `pts_us` teldeki `VIDEO_FRAME.capture_time_us` (SCK sunum damgası) değeridir.
  - Eşleşme: host `pts_us` == tablet `pace_trace.csv` `capture_us`. `frame_seq` gönderilen `VIDEO_FRAME.frame_seq`, `config_id`/`session_id` karenin gönderildiği oturum ve yapılandırmadır (bağlantıdan alınır; işlem hattı oturumlardan uzun yaşar).
  - `resubmit=1`: son tamponun yeniden gönderimi (durağan ekranda keyframe, boşta tazeleme). `pts_us` yapay `now + lead` damgasıdır; analizde bu satırlar atılır. `display_us=0`: SCK görüntü zamanı vermedi.
- **`ev=latency`** (saniyede bir): aşamalar sırayla `sck_lag, hold, gate_wait, gpu, slot_wait, enc, conv, queue, write, cap_to_sent` (her biri `<aşama>_ms_p50_95_99_max=`).
  - `gpu` (T-311): kodlayıcıya göndermeden önceki Metal geçişinin (keskin renk dönüşümü ya da paketleyici) duvar süresi, `hold` ile sınırlı. `420` modunda geçiş yoktur, `gpu` 0.
  - `hold = gate_wait + gpu + slot_wait`. `gate_wait` artık Metal süresini içermez (T-311 öncesi ~3 ms kapı beklemesi gibi görünüyordu). T-365: geç gönderimden sonra ızgara kaynak fazına yeniden demirlenir; öncesinde `gate_wait` bir aksaklıktan sonra dakikalarca 5–10 ms kalabiliyordu. T-368: zorunlu IDR yeniden gönderimi (`bypassGate`) ızgarayı ilerletmez ve gecikme tabanını bozmaz; öncesinde her IDR patlaması `gate_wait` p50'yi 8-9 ms'ye sabitliyordu. Anahtar sırası değişti: `ev=latency` ayrıştıran dış betikler güncellenmeli.
  - T-370: çıkış kuyruğu (kodlanmış kareler) doluyken yeni yakalama kodlayıcıya verilmez; kodlamadan önce ezilir ve mevcut `overwritten` sayacını artırır (yeni anahtar yok). Öncesinde taşan kuyruk bir kodlanmış delta'yı düşürüp zorunlu IDR zinciri başlatıyordu (`queue_drops`, `idr`). Sağlıklı akışta `overwritten` ve `gate_wait` değişmez.
  - Aşamalardan sonra işaretli `cap_to_sent_pts_ms_p50_95_99_max` gelir (`write_done − pts`, teldeki damgadan ölçülen host payı; negatif olabilir). Ardından işaretli kaymalar artık `_ms_p1_50_99=p1/p50/p99` biçimindedir: `pts_vs_display_ms_p1_50_99`, `pts_vs_deliv_ms_p1_50_99`, `display_vs_deliv_ms_p1_50_99` (eski anahtar `_ms_p50_99` kalktı). Karar 0021 (T-172) için: `pts_vs_deliv` p99 − p1 < 1 ms ise seçenek A.
- **`net ev=stats`**: tablet sayısı yakalama damgası → decoder çıkışıdır (ekranda görünme değil). Alan `cap_dec_ms=`; eski `latency_ms=` aynı değerle bir sürüm daha yazılır, sonra kalkar. Menü "· yak→çöz N ms" gösterir.

## Girdi yaşı (Mac, `input`, T-171)

Yalnız ölçüm; girdinin nasıl uygulandığını değiştirmez (bayat girdi politikası T-199, karar 0025).

- Host, etkin oturumun kontrol bağlantısına (ACCEPTED ve kanıt sonrası etkinleşmiş) 500 ms'de bir PING gönderir. Kanıt beklerken (`proving`), onay beklerken (`pending`) ve HELLO öncesi göndermez. Kontrol akışına 500 ms'de ~30 bayt ekler; Wi-Fi'de sesin arkasında kuyruklanabilir. Bu zararsızdır ama PONG RTT'sini şişirir; aşağıdaki en düşük RTT penceresi bunu eler.
- Yalnız bu PING'lere ait PONG (aynı `seq`, aynı `echo_time_us`, aynı bağlantı) saat farkı örneği olur. Tanımsız `seq`, başka bağlantı ya da yanlış echo yok sayılır. Kayıt yazılmaz.
- Saat farkı: `rtt = alış − echo`, `offset = responder − (echo + rtt/2)` (tablet − Mac). Son 8 örnekten en düşük RTT'li olan kullanılır (tabletin `ClockSync`'i ile aynı kural).
- Yaş, girdinin teslim anında (`InputController.deliver`, Mac saati) ölçülür:
  - PEN örneği: `alış − (base_time_us + dt_us − offset)`, her örnek için ayrı.
  - KEY / POINTER_REL / POINTER_ABS / SCROLL / PINCH: `alış − (time_us − offset)`.
  - Negatif yaş kırpılmaz; dağılımda kalır ve `neg` ile sayılır.
- Belirsizlik: ±(en iyi RTT / 2 + 1 ms). Tabletin olay saati (`MotionEvent.eventTime`) 1 ms çözünürlüklüdür, USB'de 1–3 ms'lik değerler bu tabandadır. Yaşlar tanı amaçlıdır; davranış bunlara bakmaz.
- `I input ev=input_age interval_ms=<n> pen_n=<n> [pen_p50_us= pen_p95_us= pen_p99_us= pen_max_us=] pointer_n=… key_n=… scroll_n=… late_250ms=<n> neg=<n> no_offset=<n> offset_rtt_us=<n>|none clock_unc_us=<n>|none`: girdi akarken yaklaşık saniyede bir.
  - Pencere ilk girdiyle açılır, ≥ 1 s olunca bir sonraki girdide ya da 1 s'lik yoklamada yazılır. Girdi yoksa satır yoktur. Oturum biterken yarım pencere de yazılır.
  - Sınıflar: `pen` (PEN örneği başına), `pointer` (REL + ABS), `key`, `scroll` (SCROLL + PINCH). PEN_GESTURE ve kontrol mesajları sayılmaz.
  - Bir sınıfta örnek yoksa yalnız `<sınıf>_n=0` yazılır. Yüzdelikler sabit boyutlu log-doğrusal histogramdan gelir (≤ %6,25 hata, kova üst sınırı, kesin `max` ile kırpılır). `max` kesindir.
  - `late_250ms`: yaşı 250 ms'yi aşan girdi. `neg`: negatif yaş. `no_offset`: ilk PONG'dan önce gelen, yaşı hesaplanamayan girdi (dağılıma girmez).
  - `offset_rtt_us`: kullanılan örneğin RTT'si. `clock_unc_us` = onun yarısı. Örnek yoksa `none`.
- `I input ev=pointer_hidden_mode state=on|off` (T-272): `CGCursorIsVisible()` değişti (oyun imleci gizledi / gösterdi). Yalnız değişimde bir satır; her `POINTER_REL`'de örneklenir, oturum başında `off` varsayılır. Gizliyken her göreli hareket iki olaydır (T-363): önce canlı imleç konumunda delta'lı `mouseMoved` (Terminal'in "yazarken gizle"sini açar, oyunlar deltayı bundan okur), sonra delta 0 ile konumu değiştiren olay; imleç ekran kenarlarının 8 pt içinde tutulur (T-361; T-272 imleci donduruyordu, `cursor: none` web sayfaları imleci geri gösteremiyordu); Dock/menü çubuğu açılmaz. Sembol yoksa her zaman görünür sayılır, satır yazılmaz.
- `input_age` satırının sonuna `pointer_hidden_n=<n>` (T-272): o pencerede imleç gizliyken işlenen göreli hareket sayısı (T-361'den sonra da sayılır).
- `input_session_end` satırının sonuna oturum toplamları eklenir, alan adları `age_` önekiyle aynıdır: `age_pen_n= …`, `age_late_250ms= age_neg= age_no_offset= age_offset_rtt_us= age_clock_unc_us=`, ayrıca `age_pongs=<n>` (kabul edilen saat örneği sayısı).
- Tuş, karakter, keycode ya da koordinat hiçbir satıra yazılmaz; yalnız sayı ve süre.

## Tablet dosya sunucusu (tablet, `MB/files`, T-153)

- `ev=server state=on|off reason=…`: WebDAV sunucusu yalnız uygulama ön plandayken, paylaşım açık, izin verilmiş ve **güvenilen bir USB oturumu** varken çalışır (güvenilen: bağlı ve o bağlantının STREAM_CONFIG'i uygulanmış). `off` nedenleri: `background`, `disabled` (ayar kapalı), `no_permission`, `no_session` (oturum yok ya da yeni bağlantı henüz güvenilmedi), `wifi` (oturum Wi-Fi'de). Her `on` yeni bir token üretir. Token, yol ve dosya adı loglanmaz.
- `ev=scope root=matebridge|download|all ro=0|1` (T-190, karar 0028): her sunucu başlangıcında sunulan kök sınıfı. Varsayılan `matebridge` (`/sdcard/MateBridge/`).
- `ev=scope_missing root= ro=` (W): klasör yok ve oluşturulamadı; sunucu kapalı kalır (`state=off reason=failed`), asla tüm depolamaya düşmez.
- `ev=scope_change root= ro= running=0|1`: klasör ya da salt okunur değişti. `running=1` ise ardından `state=off reason=destroy` ve yeni bir `state=on` gelir (Mac'in kendiliğinden yeniden bağlaması T-206).
- `ev=put_replace_failed restored=0|1` (W, T-288): PUT var olan dosyanın yerine geçemedi; istek 500 döner. `restored=1`: eski dosya geri yerinde, yüklenen geçici dosya silindi. `restored=0`: geri alma da başarısız; eski içerik yedek adıyla, yeni içerik geçici adıyla gizli (`.mbput-*`) kalır, ikisi de silinmez. Dosya adı loglanmaz.

## Girdi teslim zamanlaması (Mac, `input`, T-175)

Yalnız ölçüm; girdinin nasıl ve ne zaman uygulandığını değiştirmez. Her girdi mesajı (PEN, POINTER_REL/ABS, SCROLL, PINCH, PEN_GESTURE, KEY, RELEASE_ALL, BYE) için üç süre tutulur. PONG ve diğer mesajlar ölçülmez.

- `deliver`: `InputController.deliver`'ın çağıran taraftaki süresi, `queue.sync` atlamasının çevresinde. Girdi kuyruğunu bekleme (bekçi zamanlayıcısı, 1 s yoklama) dahildir. Oturum kuyruğu (kontrol okuması, PONG, 100 ms tik, ses boşaltma) bu süre boyunca bekler.
- `env`: girdi kuyruğunda ortam sorguları: `environment()` (Accessibility önbelleği, sanal ekran geometrisi: `CGDisplayIsOnline`/`VendorNumber`/`ModelNumber`/`Bounds`/`CopyDisplayMode`), KEY için ayrıca Caps Lock durumu. Canlı imleç sorgusu dahil değildir (kendi `cursor_query_*` alanları var). Kapı değişiminde yazılan `input_gate`/`input_displays` satırlarının maliyeti de buna girer.
- `post`: mesajın olaylarını gönderme: bırakma öncesi taze izin kontrolü + `CGEventPoster.post` (olay başına `CGEventSource`, `CGEvent` kurma, `post`). Olay yoksa ~0.
- `input_session_end` satırına, `dropped_no_display=` ile `age_` alanları arasına eklenir: `deliver_us_avg=<µs.2> deliver_us_p99=<µs> deliver_us_max=<µs> env_us_avg=<µs.2> env_us_max=<µs> post_us_avg=<µs.2> post_us_max=<µs> slow_calls=<n>`.
  - Ortalamalar iki ondalıklı µs. `deliver_us_p99` sabit boyutlu log-doğrusal histogramdan gelir (T-171 ile aynı, ≤ %6,25 yukarı, kesin `max` ile kırpılır). `max` değerleri tam µs. Mesaj yoksa hepsi `0`.
  - `slow_calls`: bir çağrısı 20 ms'yi aşan mesaj sayısı (aşağıdaki uyarı yazılsa da yazılmasa da).
- `W input ev=input_slow_call stage=env|post|deliver us=<µs>`: bir mesajda bir çağrı 20 ms'yi aştığında (kesin büyük). Mesaj başına en çok bir satır: `env` ya da `post` aştıysa büyük olanı, ikisi de aşmadıysa `deliver` (süre kuyruk beklemesine ya da işlem hattına gitti). Hız sınırı: 10 s'de en çok bir satır, diğerleri yalnız `slow_calls`'ta sayılır. Hız sınırı oturumlar arasında sıfırlanmaz (yeniden bağlanma fırtınası uyarı yağdırmaz).
- Karar eşiği (kart T-175): mesaj başına > ~50 µs ya da `deliver_us_p99` birkaç ms'nin üstündeyse optimizasyon kartı açılır (geometri önbelleği, tek `CGEventSource`, ses boşaltmayı oturum kuyruğundan almak). Altındaysa gerek yok.
- Koordinat, tuş, keycode ya da karakter yazılmaz; yalnız aşama adı, süre ve sayı.

## Touchpad üç parmak kaydırma (Mac, `input`, T-375, karar 0043)

- `I input ev=pad_swipe dir=up|down|left|right`: hareket tanındı ve Control+ok kısayolu enjekte edilmek üzere planlandı (izin ya da sanal ekran yoksa olay çıkmaz, bu satır yine yazılır).
- `I input ev=pad_swipe ignored=rate|drag|fingers|dir`: yok sayıldı. `rate`: önceki kaydırmadan sonraki 250 ms içinde; `drag`: sol düğmenin sahibi var (sürükleme); `fingers`: parmak sayısı 3 değil; `dir`: bilinmeyen yön değeri.
- Tuş kodu, karakter, koordinat yazılmaz; yalnız yön adı ya da yok sayma nedeni. Açık scroll/pinch'i bitirmek `pinch_forced_end cause=pad_swipe` (pinch için) olarak görünür.

## USB'ye geçişte kimlik kapısı (tablet, `MB/session`, T-205, karar 0018)

Aday (USB) bağlantı, ilk doğrulanmış kaydı gelene kadar terfi etmez; o sürede Wi-Fi oturumu geçerli kalır ve input oradan akar (hiçbir bırakma kaybolmaz).

- `migration_proof_wait`: aday ACCEPTED aldı, kanıt PING'i gönderildi, ilk doğrulanmış kayıt bekleniyor.
- `migration_old_gone how=bye|closed`: eski Wi-Fi bağlantısı kapandı ya da BYE(SUPERSEDED) aldı (kesin).
- `migration_old_stale` / `migration_old_recovered`: bekleme sırasında Wi-Fi heartbeat süresi doldu (geçici) / geçerli bir PONG ile geri geldi.
- `migration_proved`: adayın ilk kaydı doğrulandı, aday terfi etti.
- `transport_migrate ok=0 reason=proof_failed|proof_closed|proof_timeout`: aday kanıtlayamadı; Wi-Fi sürer (ya da eski bağlantı da gittiyse yeniden bağlanılır).

## Durağan ekran iyileştirme ve bit hızı penceresi (Mac, `video`, T-253, T-177)

**Canlı bit hızı (T-177; T-302'de silindi, T-328'de geri geldi, 2026-10-09):** çalışan oturumun bit hızını yeniden başlatmadan değiştiren ayarlayıcı (`setTargetBitrate`) yalnız Wi-Fi uyarlaması (`MATEBRIDGE_WIFI_ADAPT=1`, v2, aşağıdaki bölüm) tarafından çağrılır. `MATEBRIDGE_BITRATE_STEP` geri gelmedi. Kullanıcı değişikliği (`STREAM_PREFS`) hâlâ yeniden başlatma yolundan geçer.
- `I video ev=bitrate_set kbps=<n> avg_status=<OSStatus> limits_status=<OSStatus> aux_status=<OSStatus>|na`: canlı ayarlayıcı bir değişikliği uyguladı (sahip kuyruğunda, iki kare arasında). `kbps` ana oturumun yeni hedefi; `avg_status` `AverageBitRate`, `limits_status` `DataRateLimits` ayar sonucu (0 = kabul). `aux_status`: paketlenmiş 4:4:4 yardımcı oturumu (`AuxBitratePolicy`), yoksa `na`. Değer şu anki değere eşitse ya da oturum durmuşsa satır yazılmaz. Keyframe istenmez, yeniden başlatma yoktur.

- `I video ev=refine frames=<n> bytes=<n> first_bytes=<n> last_bytes=<n> ms=<n> reason=converged|max_frames|max_bytes|cancelled|queue_busy|timeout|failed|keyframe_pending|keyframe_due` (T-253): durağan ekran iyileştirme treninin (aynı tamponun art arda P kareleri olarak yeniden kodlanması) sonunda tren başına bir satır.
  - Tren, 200 ms yeni gerçek kare olmayınca ve çıkış kuyruğu boşken başlar; `MATEBRIDGE_REFINE=0` kapatır, `_MS`, `_KB`, `_FRAMES` ayarlar.
  - İlk karede yakınsayan ya da hiç kare üretmeden iptal olan trenler `D` düzeyinde yazılır.
  - `max_bytes`: bayt tavanı (USB 1024 KB, ağ 256 KB) YUMUŞAK bir sınırdır: kodlanmış P karesi asla atılmaz (zincir bozulur), bu yüzden en çok bir karelik aşım kabul edilir. Denetim muhafazakârdır: bir sonraki karenin şimdiye kadarki en büyük tren karesi kadar olacağı varsayılır ve sığmıyorsa durulur. İlk karenin tahmini son gerçek (hareket) karenin boyutudur (yoksa 64 KB); sığmıyorsa tren başlamaz.
  - `keyframe_due`: oturumun periyodik keyframe'i (varsayılan 300 s, `MATEBRIDGE_KEYFRAME_INTERVAL_S`) bir trenin olası uzunluğu içinde düşüyor; refine karesi hiçbir zaman IDR olmasın diye tren başlamaz ya da sürmez. `keyframe_pending`: bekleyen keyframe isteği.
  - Önceki bir trenin gecikmiş çıktısı/hatası yeni trene sayılmaz ve onu ilerletmez (kare yine normal iletilir).

Tanı ayarı (varsayılan kapalı, karar 0026; docs/KNOBS.md #42, T-298 EN9 ölçümünü bekliyor):
- `MATEBRIDGE_RATE_WINDOW_MS=<10…999>`: `DataRateLimits`'e 1 s çiftinin yanına kısa bir pencere ekler, aynı 2× patlama payıyla: `[2 × ort. bayt/s × w, w]`.
  - Yalnız kodlayıcı kurulurken uygulanır. Sonuç `encoder_set[…DataRateLimits=ok|<OSStatus>…]` içinde görünür.
  - Açıkken `ev=encoder_config` satırına `rate_window_ms=<n>` eklenir. Kapalıyken satır değişmez.

## Wi-Fi uyarlamalı bit hızı (Mac, `video`, T-379 v2, karar 0023 eki 2026-10-25)

Yalnız `MATEBRIDGE_WIFI_ADAPT=1` ve `transport=wifi` oturumunda (varsayılan kapalı; USB'de hiçbir şey yazılmaz, denetleyici kurulmaz). Hepsi yalnız sayı; metin ya da tuş yok. v1'in (T-328) `adapt_step`, `sbbytes_p95`, `admits_blocked`, `budget_bytes` alanları ve gönderim kapısı kalktı; açıkken değişen tek şey canlı kodlayıcı bit hızıdır (IDR yok, `config_id` değişmez).
- `I video ev=adapt_start ceiling_kbps=<n> floor_kbps=<n> tick_ms=100`: video bağlantısı denetime alındı (bağlantı başına bir kez; tavan oturumun yapılandırılmış bit hızı, taban `min(30000, tavan)`).
- `I|D video ev=adapt from_kbps=<n> to_kbps=<n> reason=severe|moderate|recover|emergency evidence=S,D,L,B`: bit hızı değişti ve kodlayıcıya uygulandı (iniş `I`, çıkış `D`). `evidence` adımı veren sinyaller (`S` takılma, `D` gecikme, `L` kayıp, `B` birikim; `-` yoksa, `recover` için hep `-`). `reason=ceiling` yalnız kullanıcı tavanı değişince (bugün sürücü tavanı oturum boyunca sabit tutar, görünmez).
- `I video ev=adapt_state target_kbps=<n> srtt_ms_max=<n> base_ms=<n|na> sbbytes_max=<bayt> retx_pkts=<n> stall_events=<n> stall_max_ms=<n> s_ticks=<n> d_ticks=<n> l_ticks=<n> b_ticks=<n> steps=<n>`: saniyede bir. `target_kbps` denetleyicinin hedefi (gerçek kodlayıcı değeri için `ev=bitrate_set`). `base_ms`: D için RTT tabanı (son 30 sn'de tamponu boş örneklerin %10'luk dilimi; yeterli örnek yoksa `na`, D o zaman çalışmaz). `stall_events`: o saniyede başlayan takılma (150 ms bayt ilerlemesiz) sayısı, `stall_max_ms`: süren en uzun takılma. `s_ticks…b_ticks`: o saniyede 100 ms'lik tick'lerden kaçında sinyal görüldü (karar değil, gözlem; karar yasası 0023 ekinde). `steps`: o saniyedeki değişiklik sayısı.
- S (takılma) ölçümü göndericidedir: `SocketVideoTransport.writeObservation` (kernel'e verilen kümülatif bayt, süren yazımın başlangıcı) ve `VideoFrameQueue.headEnqueuedUs` (kuyruk başındaki karenin yaşı) `SendStallDetector`'a girer.
- Bağlantı ya da kodlayıcı kapanırken kodlayıcı tavana geri alınır (`ev=bitrate_set` ile görünür).

## Akış profili (Mac, `encoder`, T-204)

- `I encoder ev=profile fps=<n> bitrate_kbps=<n> bitrate_source=env|user|prefs codec=hevc|h264 encoder_profile=fast scale_permille=<n> refresh_hz=<n> display=<w>x<h>@2x|@1x sha=<kısa SHA>[-dirty]|unknown knobs=<AD:değer>[;…]|-`
 - Kodlayıcı her oluşturulduğunda bir kez yazılır: her akış başlangıcında ve her yeniden başlatmada (ör. `STREAM_PREFS`). Hemen `ev=encoder_config`'ten sonra gelir.
 - `sha=` `ev=app_start` ile aynı kaynaktan gelir (`BuildInfo`, T-145).
 - `bitrate_source`: `env` (`MATEBRIDGE_BITRATE_KBPS`), `user` (`STREAM_PREFS.bitrate_kbps`), `prefs` (mod varsayılanı). `wifi_env` T-302'de kalktı.
 - `encoder_profile=fast` T-302'den beri sabittir (`MATEBRIDGE_ENCODER` ve LLRC yolu kaldırıldı).
 - `knobs=` ortamda tanımlı olan host ayarlarını listeler (`StreamProfileLog.knobAllowList`). Yalnız karar 0026'da "kalır" ya da "yalnızca geliştirici" sınıfındakiler sayılır. Sıra: `FPS, BITRATE_KBPS, CODEC, KEYFRAME_INTERVAL_S, RATE_WINDOW_MS, SERVICE_CLASS, NOTSENT_LOWAT_KB, SENDQ_LOG, LAT_TRACE, TCP_LOG, AUDIO, DISPLAY_KEEP_S, VD_PRIMARIES, CHROMA` (hepsi `MATEBRIDGE_` önekli). `MATEBRIDGE_REFINE*` listede yok (docs/KNOBS.md açık nokta 3).
 - Değer ham yazılır: boşluk, `=` ve `;` `_` olur, en çok 64 karakter. Varsayılana eşit ya da geçersiz değer de listelenir; etkin değerler önceki alanlardadır.
 - Kaldırılan ya da listede olmayan anahtarlar (ör. `MATEBRIDGE_IDLE_REFRESH_MS`, `MATEBRIDGE_QUALITY`, `MATEBRIDGE_VD_TRANSFER`, soket ayarları) hiç yazılmaz. Hiçbiri yoksa `knobs=-`.
- `W encoder ev=knob_ignored name=<AD> value=<değer>` (T-302): kaldırılmış bir değişken ortamda hâlâ tanımlı ve etkisiz. Her akış başında (kodlayıcı kurulurken, `encoder_config`'ten önce) girdi başına bir satır. Liste `RemovedKnobs`: `MATEBRIDGE_BITRATE_STEP`, `MATEBRIDGE_QUALITY`, `MATEBRIDGE_ENCODER`, `MATEBRIDGE_REFRESH`, `MATEBRIDGE_WIFI_BITRATE_KBPS`, ayrıca `MATEBRIDGE_CHROMA` yalnız `444` ya da `sharp_bilinear` değerinde. Değer `knobs=` ile aynı kuralla temizlenir. `MATEBRIDGE_VD_TRANSFER` (T-304) bu satırı yazmaz, sessizce yok sayılır.
- `ev=encoder_config` satırındaki sabit alanlar: `encoder_profile=fast` ve `quality=unset quality_applied=0` (T-302), `prio_speed=1 idle_refresh=off input_retag=1` (T-204). Ayarları kaldırıldı; log ayrıştırıcıları kırılmasın diye kalır.
- Artık çıkmaz: `ev=idle_refresh`, `ev=idle_refresh_copy`, `ev=idle_refresh_qp` (T-204); `ev=quality_rejected` (T-302). `ev=bitrate_set` T-328'den beri yalnız `MATEBRIDGE_WIFI_ADAPT=1` ile çıkar.

## Video teslim kapısı (tablet, `MB/session`, T-160)

- `ev=video_gate_open vgen=N config_id=N gated=N` (I): video bağlantısının ilk teslim edilen karesinde bir kez. Kare yalnız açık video bağlantısından gelir, `config_id`'si uygulanan ayara eşittir ve renderer o `StreamConfig` nesnesini kurmuşsa teslim edilir. `gated`: kapının o ana kadar düşürdüğü kare sayısı (geçişte küçük olmalı).

## Video kopuşu ve input (tablet, `MB/session`, T-218)

- `ev=video_lost vgen=N migrating=0|1` (W): akış sırasında geçerli video bağlantısı beklenmedik biçimde bitti (EOF, IO/protokol hatası, bağlanamama, keepalive zaman aşımı). Hemen ardından `MB/decoder ev=video_health state=fault cause=video_lost` gelir ve input kapanır. Kontrol oturumu sürer, video 500 ms sonra yeniden bağlanır. Yeniden yapılandırma, oturum kaybı ve göç video bağlantısını kendisi kapatır; bunlar `video_lost` yazmaz.
- `migrating=1`: kopuş, bir göç kanıtı (T-205) beklenirken geldi. Input aynı şekilde hemen kapanır. Yalnız "Görüntü durdu" katmanı bekler; böylece promosyonun yeniden yapılandırması katmanı yanıp söndürmez. Bu durumda `MB/decoder ev=video_overlay quiet=1 reason=migration vgen=N` (I) yazılır. Katman şu durumlarda gösterilir: merdivenin ilk adımında (+1 sn) görüntü hâlâ bozuksa, göç dışında yeni bir kopuşta ya da başka bir hatada.
- `ev=video_keepalive ok=1 idle_s=3 intvl_s=1 cnt=3` (I) / `ok=0 err=<adım>:<istisna>|nofd` (W): her video bağlantısında bir kez. Video soketinde TCP keepalive açılır. Yarı açık soket, son host segmentinden ~6 sn sonra okuma hatasıyla kapanır (→ `video_lost`). Durağan masaüstünde Mac çekirdeği probları yanıtlar, yanlış alarm olmaz. `ok=0` oturumu etkilemez; yalnız yarı açık soket sınırı yoktur.

## Tablet dosyalarını Mac'te yeniden bağlama (Mac, `files`, T-206)

- Kullanıcı "Tablet dosyalarını aç" ile birimi bağladıysa, tablet sunucusu aynı oturumda yeniden başlayınca (kapsam ya da salt okunur değişikliği, yeni token) Mac birimi Finder penceresi açmadan bir kez kendiliğinden yeniden bağlar.
- `ev=eject remount=off seen=notification|unmount`: kullanıcı birimi Finder'dan çıkardı; bu oturumda kendiliğinden yeniden bağlama durur ("Tablet dosyalarını aç" yeniden açar). Belirsiz durumda yeniden bağlamamayı seçer. Yol ve token loglanmaz.

## Ölü tablet birimini zorla çıkarma (Mac, `files`, T-209)

- Çıkarılamayan (meşgul, ör. Finder'da açık) bizim "MatePad" birimimiz, bağlandığı token ile bellekte tutulur. Farklı token'lı bir READY gelince birim ölüdür ve bir kez zorla çıkarılır. Aynı token'lı (canlı) birim, bilinmeyen birim ve kullanıcının kendi "MatePad"i asla zorla çıkarılmaz. Zorla çıkarma kullanıcının "Çıkar"ı sayılmaz (`ev=eject` yazılmaz).
- `ev=unmount result=ok|gone|error code=N force=1` (I/W): zorla çıkarma (`unmount(2)` `MNT_FORCE`). `gone`: birim zaten yoktu. Normal çıkarma satırında `force` alanı yoktur (`code=16` EBUSY).
- `ev=unmount result=skipped reason=identity force=1` (W): o yoldaki birim, bizim bağladığımız birim değil (`fsid`, tür ya da kaynak URL farklı; ör. kullanıcı aynı yola başka bir birim bağladı). Zorla çıkarılmaz, hatırlanan birim unutulur.
- `ev=mount already=0 reason=identity` (W): "Tablet dosyalarını aç" bilinen yolda bir birim buldu ama bizim bağladığımız birim değil (başka `fsid`). Sahiplenilmez, kaydı unutulur, yeniden bağlanır (sonucu sonraki `ev=mount` satırında).
- Bir yeniden bağlama, sıradaki tüm çıkarma ve zorla çıkarma sonuçları gelene kadar bekler.
- `ev=mount_exists dead_ours=N` (I): bağlama `ev=mount result=error code=17` (EEXIST) aldı. `N>0`: engelleyen birim bizim ölü birimimiz, zorla çıkarılıp bağlama bir kez yeniden denenir. `0`: dokunulmaz, menüde hata görünür.
- Yol ve token loglanmaz.

## Decoder kapanış sınırları (tablet, `MB/decoder`, T-161, karar 0019)

- `ev=decoder_previous_stuck vgen=N prev_vgen=N waited_ms=N out_straggler=0|1` (W): yeni kuşak (ya da aynı kuşakta yeniden başlatma, `prev_vgen=vgen`) önceki codec'i 2 sn bekledi, bitmedi; codec açılmaz, `video_health cause=stuck`.
- `ev=output_straggler vgen=N join_ms=500` (W): çıkış thread'i 500 ms'de bitmedi; sonraki kuşak onu da bekler.
- `ev=retire_lock_slow vgen=N wait_ms=20` (W): emekliye ayırma paylaşılan kilidi 20 ms'de alamadı, yine de emekliye ayırdı. Cihazda 0 olmalı.
- Decoder yeniden başlatmaları 100 ms / 500 ms / 1 sn aralıklıdır (10 sn'de 3'ten sonra `give_up`).

## Tablet gecikme aşamaları (tablet, `MB/render`/`MB/decoder`, T-168, karar 0021)

Tüm aşamalar host'un yakalama damgasından (`VIDEO_FRAME.capture_time_us`, SCK PTS) tablet saatine ölçülür (`ClockSync` ofseti). Hiçbiri "ekranda görünme" değildir. Ayrıca SCK PTS'nin geri çağrıya göre ileride olması (karar 0021; 2026-10-03/04 host loglarında pencere p50'si ~7 ms ve ~15 ms civarında iki kümede, sabit değil) bu sayılarda **yoktur**; analizde host'un aynı pencerelerdeki `pts_vs_deliv` değeri eklenir. Değerler işaretlidir (kırpma yok), log penceresi başına (10 sn) p50/p95/p99/max verilir; örnek yoksa `-`.

- **`MB/render ev=stats`** satırının sonuna eklenenler:
  - `cap_dec_p50_us= cap_dec_p95_us= cap_dec_p99_us= cap_dec_max_us=`: yakalama damgası → decoder çıkışı. Pacing, `releaseOutputBuffer`, SurfaceFlinger ve panel dahil değil. Sonradan atılan kareler de sayılır.
  - `ready_slot_p50_us= ready_slot_p95_us= ready_slot_p99_us=`: decoder çıkışı hazır → pacer'ın seçtiği vsync slotu (yalnız pacing modlarında; 120 Hz'te ~13–17 ms beklenir).
  - `cap_rel_p50_us= … cap_rel_max_us=`: yakalama damgası → `releaseOutputBuffer` (yalnız gösterilmek üzere bırakılan kareler; atılanlar hariç).
  - `cap_cb_p50_us= … cap_cb_max_us=`: yakalama damgası → codec'in frame-rendered geri çağrısı (yalnız codec-render modunda; GL yolunda `-`).
  - `render_cb_missing=`: bırakıldığı hâlde geri çağrısı hiç gelmeyen kare (sonraki karenin geri çağrısı önce geldi ya da 64 bekleyen sınırı aşıldı). GL yolunda `-`. Codec durunca bekleyenler sayılmadan atılır.
  - `discarded=`: çözülüp gösterilmeden geri verilen kare (aynı slotta yenisiyle değiştirilen ya da en yeni olmayan). `drop=` içinde de sayılır.
  - `lat_neg=`: sıfırın altındaki `cap_dec` örnek sayısı (saat ofseti hatası gecikmeden büyük). USB'de 0 olmalı.
  - `clock_unc_us=`: saat belirsizliği = en iyi RTT / 2 (USB ~2,3 ms, yüklü Wi-Fi'da ~12–14 ms; Wi-Fi yükünde sapma eksik gösterme yönünde). PONG yoksa `-`.
- **Kullanımdan kalkan takma adlar** (bir sürüm daha yazılır, sonra kalkar):
  - `latency_us=` (`MB/render ev=stats`): eski değer, yani kırpılmış (≥ 0) yakalama→decoder çıkışı örneklerinin ortalaması. Yerine `cap_dec_*`.
  - `shown=` (`MB/decoder ev=stats`): `released=` ile aynı değer, yani `releaseOutputBuffer` çağrı sayısı (ekranda gösterim değil).
- STATS `latency_avg_us` (tel) ve A/V eşleme girdisi değişmedi: kırpılmış yakalama→decoder çıkışı ortalaması. Yalnız u32'ye yazılırken kırpılır.
- Bindirme: "Gecikme" → "Yak→çöz" (aynı ortalama). Yeni satır: `Hazır→slot p50 N ms | saat ±N ms`.
- **`I decoder ev=codec_start`**: `requested_rate=` ile `accepted` arasına `is_hw=0|1|? sw_only=0|1|?` eklendi (`MediaCodecInfo.isHardwareAccelerated` / `isSoftwareOnly`; `?` = okunamadı).
- **`W decoder ev=codec_software name= mime= is_hw= sw_only=`**: codec başlangıcı başına bir kez, seçilen decoder donanım değilse ya da yalnız yazılımsa (ör. `c2.android.hevc.decoder`). Cihazda görülmemeli.

## Hedef ve gerçek yenileme hızı (tablet, `MB/render`, T-169)

Panelin gerçek hızı yalnız istenen moda bağlı değildir: bu tablette kalem, dokunma ve trackpad paneli 120 Hz'e çıkarır, yalnız klavye girdisinde panel 60 Hz'e düşebilir. Bu yüzden her ölçüm penceresi istenen ve ölçülen hızı ayrı yazar.

- **`MB/render ev=stats`** satırındaki yenileme alanları (sıra: `hz= target_hz= vsync_period_us= display_hz= vsync_ms_p50= stream_mode=`):
  - `target_hz=`: istenen panel hızı, `FrameRatePolicy.modeTargetHz` (`hz` açılış parametresi ya da akış fps'i). `0` = mod değiştirilmez.
  - `display_hz=`: `Display.refreshRate` (1 ondalık). Yalnız vekil bir değerdir. AGP'nin `final lcd fps` değeri farklı olabilir (NOTES, verify-E X12).
  - `vsync_ms_p50=`: pencere boyunca ölçülen Choreographer vsync aralığının medyanı (ms, 2 ondalık; örnek yoksa `-`). Gerçek hıza en yakın istemci sinyali budur: 120 Hz ≈ 8.33, 60 Hz ≈ 16.67.
  - `stream_mode=`: kullanıcının seçtiği mod kimliği (`daily|drawing|game`, T-223; eski beş kimlik kalktı).
  - **Kullanımdan kalkan takma ad:** `hz=`, `display_hz=` ile aynı değerdir (tam sayıya yuvarlanır). Bir sürüm daha yazılır, sonra kalkar. Satırın başında kalır, böylece basit `hz=` aramaları `target_hz=`'e takılmaz.
- **`W render ev=refresh_mismatch target_hz=<n> measured_hz=<n.n> dur_ms=<n> stream_mode=<id>`**: akış sürerken saniyelik vsync medyanından hesaplanan hız (`1e6 / p50_us`) hedeften ±%10'dan fazla saptı ve bu durum 5 sn'den uzun sürdü. Her sapma dönemi için bir satır yazılır, iki satır arasında en az 60 sn olur. Dönem 60 sn sınırı içinde başladıysa satır, sınır dolduğunda sapma hâlâ sürüyorsa yazılır. `dur_ms`, satır yazılana kadar geçen süredir. `target_hz=0`, akışsız zaman ve ölçümsüz saniyeler (vsync döngüsü uykuda) satır üretmez. Ölçümsüz boşluk 3 sn'yi geçerse ya da hedef değişirse dönem yeniden başlar.
- Ölçüm notu: "60 Hz" ölçümü için içerik yalnız klavyeyle sürülmelidir. Kalem, dokunma ve trackpad paneli 120 Hz'e çıkarır (PF3).
- **`hz_switches=<n>`** (T-243): `MB/render ev=stats` satırının **sonunda**, her zaman. Log penceresi (varsayılan 10 sn) içinde debounced `ev=display_rate` raporlarının kaç kez değiştiği (60→120 ve 120→60 ayrı sayılır). Bir vsync çalışmasının ilk raporu geçiş sayılmaz. Kare olmayan (yazılmayan) pencerenin sayısı sonrakine taşınmaz.
- `I render ev=hz_pin` (T-243 deneyi, `--es hz_pin`) **T-300'de kaldırıldı** (2026-10-08): deney olumsuzdu, anahtar yok sayılır, satır yazılmaz. `hz_switches=` kalır.

## Kaldırılan istemci deney olayları (T-183, T-300, T-303, karar 0026)

**T-300 (2026-10-08):**
- `I session ev=wifi_knobs ping_ms=<n>`: açılışta bir kez; satır artık yalnız bu alanı taşır (`tos_ctl`, `tos_video`, `wifi_ll` alanları gitti).
- Artık yazılmaz: `ev=traffic_class` (kontrol/video soketi IP_TOS), `ev=wifi_lock` (`WifiLock` düşük gecikme kilidi), `render ev=hz_pin`. `ev=profile knobs=` ve `dev_knobs ignored=` içinde `tos_*`, `wifi_ll`, `hz_pin`, `color_*`, `dec_lowlat`, `dec_oprate` görünmez; bu anahtarlar yok sayılır.
- `decoder ev=codec_start` `lowlat=` / `oprate=` alanları sabittir, bkz. "Decoder işletim hızı" bölümü.

**T-303 (2026-10-08):**
- `render ev=stats` satırında `buffer=` yok. `session ev=mode_layer` satırında `jitter=` ve `jitter_src=` yok. `session ev=profile` `pacer=adaptive` sabittir (`tools/measure/mblog.py` okur).
- Artık yazılmaz: `session ev=modes_migrated`, `session ev=transport_pref_migrated` (tek seferlik geçişler silindi; eski mod kimlikleri artık `daily` sayılır).
- `--ei jitter` yok sayılır.

**T-183:**

Artık yazılmaz: `render ev=gl_stats`, `render ev=gl_fallback`, `render ev=render_mode` (GL yolu, T-184), `ev=perf_hint`, `perf_hint_target`, `perf_hint_error`, `rvote_config`, `rvote`, `rvote_reflect`, `rvote_reflect_failed`, `crypto_bench`. `ev=display_timing`'den `keep_jitter= recenter= pacer= cpd_q_permille= cpd_hold_us= inflight=` alanları, `ev=present`'ten `recenters=` çıktı; `present` satırındaki `inflight_limit=` hep 0. Kaldırılan açılış parametreleri (`render`, `frate`, `glpts` — T-184; `perf_hint`, `rvote`, `pacer=cpd`, `inflight`, `recenter`, `keep_jitter`, `crypto_bench`, `oprate`) yok sayılır.

## Modlar: Günlük / Çizim / Oyun (tablet, `MB/session`, T-223, karar 0030)

- `I session ev=mode_layer mode=daily|drawing|game action=enter|exit overrides=<liste> bitrate_kbps=<n> audio_out=auto|exclusive|aaudio|track fingers=all|gestures|off [at=start]`: Oyun ya da Çizim'in geçici katmanı kuruldu (`enter`) ya da bırakıldı (`exit`). Eski `ev=game_mode` yerine geçer (aynı alanlar, artık `mode=` ve `fingers=` ile). `jitter=`/`jitter_src=` T-303'te kalktı.
  - `mode`: katmanı kurulan ya da bırakılan mod. Oyun ↔ Çizim geçişi tek bir `enter`dir (yeni katman baştan kurulur); Günlük'e dönüş `exit`tir. Aynı modda tekrar satır çıkmaz.
  - `overrides`: katmanın ezdiği ayarlar. Oyun `bitrate,audio,pen`; Çizim `bitrate,finger` (parmak politikası `gestures`: tek parmak hiçbir şey göndermez, iki parmak kaydırma ve sıkıştırma çalışır; kayıtlı "tamamen kapat" açıksa `off` kalır; Otomatik bit hızı ise 60 Mbps). Katmanın ezmediği ayarlar (Oyun: parmak; Çizim: ses, kalem izi/noktası) panelde değiştirilince normal olarak kaydedilir.
  - Değerler katmanın etkin değerleridir (kayıtlı ayarlar değil). `at=start`: uygulama açılışında kayıtlı mod Oyun/Çizim olduğu için kuruldu.
- `session ev=modes_migrated` T-303'te kaldırıldı (eski beş mod kimliğinin tek seferlik geçişi). Kayıtlı eski kimlik artık Günlük sayılır.
- Kare hızı seçimi ayrı bir log satırı yazmaz: sonucu yeni `ev=profile fps=` satırıdır (60↔120 değişimi Mac sanal ekranını bir kez yeniden kurar).

## Geliştirici kapısı ve akış profili (tablet, T-185, karar 0026)

- `I diag ev=dev_knobs dev=0|1 ignored=<anahtar>[,<anahtar>…]|-`: `onCreate`'te bir kez yazılır.
  - `ignored`: `--ez dev true` verilmediği için yok sayılan "yalnızca geliştirici" anahtarları, `docs/KNOBS.md` sırasıyla.
  - Yalnız anahtar adları yazılır, değerler asla (`net_bench` adresi dahil). Biçim T-127 için sabittir.
- `I session ev=window_secure on=0|1` (T-391, karar 0045): `onCreate`'te bir kez. `on=1` pencerede `FLAG_SECURE` ve video `SurfaceView`'da `setSecure(true)` var (varsayılan); `on=0` yalnız `--ez dev true --ez secure false` ile.
- **T-388 anahtarları** (`--ez dev true` ile; anahtarsız satırlar yazılmaz, mevcut satırlar bayt bayt aynı):
  - `I decoder ev=decoder_select requested=<ad> name=<çözücü adı> mime=<mime>`: `--es decoder <ad>` ana çözücüyü adıyla açtı. Hemen ardından olağan `ev=codec_start` gelir; seçilen çözücünün `FEATURE_LowLatency` desteği `low_latency=on|unsupported|n/a`, `KEY_LOW_LATENCY`'in biçime konup çözücünün kabul etmesi `low_latency_fmt=1|unset` alanlarındadır.
  - `W decoder ev=decoder_fallback requested=<ad> mime=<mime> reason=mime_unsupported|create_failed err=<sınıf>`: ad açılamadı ya da çözücü bu MIME'yi çözmüyor (ya da kodlayıcı); varsayılan `createDecoderByType` yolu kullanıldı. Ad yalnız `[A-Za-z0-9._-]{1,64}` ise kabul edilir, aksi halde anahtar yok sayılır (`ev=profile knobs=decoder:other`).
  - `I session ev=wifi_lock mode=low_latency state=held|released|unsupported`: `--ez wifi_ll true`. `held` `onStart`'ta, `released` `onStop`/`onDestroy`'da; `unsupported` (düşük gecikme kipi yok ya da kilit alınamadı) yalnızca bir kez yazılır ve hiçbir şey tutulmaz.
- `W diag ev=net_bench err=not_in_build`: `--ez dev true --es net_bench …` verildi ama bench etkinliği bu derlemede yok (debug kaynak seti olmayan derleme; T-301'den beri varsayılan `daily` APK). Oturum normal başlar.
- `I session ev=profile mode=<id> fps=<n> size=<w>x<h> scale_permille=<n> display=native|<w>x<h> [display_applied=0|1] hdr=0|1 bitrate_kbps=<n> bitrate_setting=<n>|auto transport=usb|wifi|- transport_mode=auto|usb|wifi audio=0|1 audio_out=auto|exclusive|aaudio|track pacer=adaptive sha=<kısa SHA>[-dirty]|unknown built=<UTC>|unknown dev=0|1 knobs=<anahtar>:<değer>[;…]|- chroma=0|1`
  - Uygulanan her `STREAM_CONFIG`'te (`installConfig`) bir kez yazılır, `stream_config_bitrate`'ten hemen sonra: oturum başında, mod ya da bit hızı değişiminde ve yeni config getiren her yeniden bağlanmada.
  - Alanların kaynağı:
    - `fps`, `size`, `bitrate_kbps`: STREAM_CONFIG.
    - `mode` (`daily|drawing|game`, T-223, karar 0030), `scale_permille`: tablette seçilen mod (ölçek artık hep 1000). Kare hızı ayrı bir ayardır: `fps` her zaman uygulanan STREAM_CONFIG değeridir (Günlük/Oyun için "Kare hızı" ayarı, Çizim hep 120).
    - `display` (T-215, karar 0029): STREAM_PREFS'te istenen oyun ekranı. `native` = grup yok (oyun dışı modlar ya da `--ez dev true --ei game_display 0`); oyun modunda "Oyun çözünürlüğü" ayarı, ör. `1848x1214`.
    - `display_applied` yalnız oyun ekranı istendiğinde yazılır. `1`: host uyguladı, tam geometriyle (`width_px == width_pt == w` ve `height_px == height_pt == h`, PROTOCOL §0x05). `0`: eski host ya da `game_display_failed` geri düşüşü (doğal HiDPI ekran).
    - `hdr` (T-238, karar 0032): host HDR10 uyguladı (STREAM_CONFIG `transfer = 16`). İstek `ev=hdr_request`'te; istek 1 iken `hdr=0` host'un SDR'ye düştüğünü gösterir.
    - `chroma` (T-241, karar 0033): STREAM_PREFS'te istenen "Keskin renk kenarları" (`1` açık; bütün modlarda kayıtlı ayar). Host uygulanan değeri bildirmez (Mac'te `ev=chroma_config`); HDR10 akışta host yok sayar. Satırın sonundadır.
    - `bitrate_setting`: tabletin ayarı (0 = `auto`).
    - `transport`: geçerli bağlantı. `transport_mode`: geçerli bağlantı modu ayarı ya da açılış geçersiz kılması.
    - `audio=1`: ses açık (`--ez audio false` verilmedi ve panel ayarı açık).
    - `pacer`: T-303'ten beri sabit `adaptive` (sabit tampon ve `--ei jitter` kalktı); alan `tools/measure/mblog.py` için kalır.
    - `sha=`, `built=`: `ev=app_start` ile aynı kaynak (`BuildInfo`, T-146).
  - `knobs=`: dikkate alınan açılış ayarları, `docs/KNOBS.md` sırasıyla.
    - "Yalnızca geliştirici" ayarlar yalnız `dev=1` ile sayılır. "Kalır" sınıfı (`stats_1s`, `pace_trace`, `stall_diag`) her zaman sayılır.
    - Değer bir sayı, `0/1` ya da bilinen bir kimliktir. Bilinmeyen metin `other` yazılır.
    - `net_bench*` hiç yazılmaz. Varsayılana eşit verilen değer de listelenir.
  - `is_hw` yoktur (bkz. `ev=codec_start`, T-168). Uç nokta adresi, seri numarası ve cihaz kimliği asla yazılmaz.

## Decoder işletim hızı (tablet, `MB/decoder`, T-217, T-222; anahtarlar T-300'de kaldırıldı)

- **`I decoder ev=codec_start`**: `sw_only=` ile `accepted` arasında `lowlat=off oprate=max|rejected`. T-300'den beri sabittir: `dec_lowlat` / `dec_oprate` anahtarları kaldırıldı, alanlar `tools/measure` için kalır.
  - Codec her zaman `KEY_OPERATING_RATE=32767` ile açılır (T-222 varsayılanı): `lowlat=off oprate=max requested_rate=32767`.
  - `oprate=rejected`: bu format configure/start'ta reddedildi, codec akış fps'iyle yeniden açıldı (`requested_rate=<fps>`; bkz. `dec_lowlat_rejected`).
  - `requested_rate=` gerçekten konan değerdir; codec'in kabul ettiği `accepted … operating_rate=` alanındadır.
- **`W decoder ev=dec_lowlat_rejected lowlat=off oprate=max keys=operating-rate err=<istisna sınıfı>`**: yalnız işletim hızı yedeğini anlatır. Varsayılan format configure ya da start'ta hata verdi; codec bırakılır, yeni bir codec akış fps'iyle (T-222 öncesi format) **bir kez** denenir. O da başarısız olursa olağan `decode_error` yolu işler. Olay adı geçmiş uyumu için kaldı.
- **`I decoder ev=vendor_params name=<codec> count=<n>|? keys=<ad>[,…]|-|unavailable [more=<k>]`**: `MediaCodec.getSupportedVendorParameters()` (API 31+), renderer başına codec adı için bir kez, ilk `codec_start`'tan hemen sonra. Ayardan bağımsız yazılır.
  - Yalnız parametre adları, değerler asla. En çok 64 ad; düz ad olmayanlar (`[A-Za-z0-9._-]` dışı) ve fazlası `more=` ile sayılır.
  - `count=? keys=unavailable`: API 31 altı ya da çağrı başarısız.

## Kodlayıcı donanım denetimi (Mac, `video`, T-187)

Oturum donanım kodlayıcıyı ister (`EnableHardwareAcceleratedVideoEncoder`) ama zorunlu kılmaz (`Require` değil, NOTES T-046). VideoToolbox yazılım kodlayıcıya düşerse gecikme ve CPU artar. Bu satır o durumu görünür kılar.

- `video ev=encoder_hw using_hw=1|0|unknown [status=<OSStatus>]`
  - Her pipeline oluşturulduğunda tam bir kez yazılır, hemen `ev=cadence_setup`'tan sonra: oturum başında, her `STREAM_PREFS` yeniden başlatmasında, bekletilen ekrana dönüşte ve `pipeline_retry`'da.
  - Kaynak: oturumun `UsingHardwareAcceleratedVideoEncoder` özelliği (`cadence_setup` içindeki `encoder_read[… Hardware=…]` ile aynı değer).
  - `I … using_hw=1`: donanım kodlayıcı. Menüde uyarı yok.
  - `W … using_hw=0`: yazılım kodlayıcı. Menü özet satırına `yazılım kodlayıcı` eklenir.
  - `W … using_hw=unknown status=<OSStatus>`: özellik okunamadı. `status=` `VTSessionCopyProperty` sonucudur. `0`, çağrının başarılı olduğunu ama boolean değer dönmediğini söyler. Encoder yoksa `-12903` (`kVTInvalidSessionErr`) yazılır. Menüye `kodlayıcı türü bilinmiyor` eklenir.
- Menü uyarısı o pipeline çalıştığı sürece özet satırında kalır; saniyelik güncelleme onu silmez. Pipeline durunca, bekletilince ya da yenisiyle değişince kalkar.
- Otomatik geri dönüş ya da yeniden başlatma yoktur; yalnız uyarıdır.

## Tablette ayar sıfırlama (tablet, T-191)

- `ev=settings_reset keys=<n>`: "Varsayılanlara dön" ikinci dokunuşla onaylandı; `n` silinen ayar anahtarı sayısı. Değer yazılmaz. Eşleşme kayıtları, `device_id`, son uç nokta ve `wol_*` korunur.
- `ev=audio_learned_clear at=reset|stream_start`: öğrenilmiş ses tamponu/güvenlik payı sıfırlandı (sıfırlamada ve sonraki ilk ses akışı başında).

## USB tünel bekçisi (Mac, `usb`, T-228)

- `ev=usb_tunnel state=up|down|no_device|no_adb`: `adb reverse tcp:47001/47002` bekçisinin durumu, yalnız değişince yazılır.
- Ağ üzerinden adb cihazları (`adb connect` ile `host:port`, Kablosuz hata ayıklamanın `adb-…._adb-tls-connect._tcp` mDNS adı) USB sayılmaz ve seçilmez. Yalnız ağ cihazı bağlıysa durum `no_device` olur ve tünel kurulmaz. Aynı kural `files` tarafındaki `adb forward` için de geçerlidir.
- Seri numarası loglanmaz.

### USB'de 120 Hz tutma (Mac, `usb`, T-389, karar 0044)

Yalnız `MATEBRIDGE_HOLD120=1` iken (varsayılan kapalı; kapalıyken hiçbir satır yazılmaz).

- `ev=hold120 state=on` / `state=off reason=no_device|not_usb|no_video|not_game|fps_not_120`: yalnız durum ya da kapalıyken neden değişince yazılır. `reason` ilk bozulan koşuldur (sıra: tünel+seri, USB taşıması, video, Oyun ekranı, 120 fps). `not_usb` oturum yokken de çıkar.
- `ev=hold120_stats taps=<n> skipped_input=<n> failures=<n>`: en çok 30 sn'de bir, yalnız açıkken; toplamlar denetleyicinin başlangıcından beri. `skipped_input`: son 1,5 sn'de gerçek dokunma/kalem/işaretçi mesajı geldiği için atlanan tur. `failures`: adb hatası ya da 2 sn zaman aşımı.
- Seri numarası, girdi içeriği ve tuş bilgisi loglanmaz; sahte dokunmanın koordinatı sabittir (2,2) ve yazılmaz.

## Mac'in yeni adresini yeniden keşif (tablet, `MB/session`, T-227)

Adresler yalnız son IPv4 oktetiyle yazılır (`*.107`; IPv4 olmayan `*`), tam adres ve host adı yazılmaz.

- `ev=endpoint_rediscover reason=connect_failed|down_time failures=<n> restart=<k>`: oturumun uç noktası art arda düştü (`connect_failed`: ≥ 2 düşüş; `down_time`: ilk düşüşten bu yana ≥ 4 sn) ve NSD keşfi yeniden başlatıldı. `k` bu bölümdeki yeniden başlatma sayısı; aralık 8 → 16 → 30 sn (üst sınır). Kayıtlı adres denemeleri ve T-134 uyandırma denemeleri sürer.
- `ev=endpoint_rediscover_found old=*.<o> new=*.<n>`: yeniden keşif aynı hizmeti yeni bir adreste buldu; oturum oraya bağlanıyor (eski adrese bağlanılırken bile).
- `ev=endpoint_rediscover_result result=accepted|foreign|unreachable old=*.<o> new=*.<n>`: `accepted`: yeni adresteki host aynı kimlik (son doğrulanmış oturumun host_id'si), adres kaydı güncellendi. `foreign`: orada başka bir Mac (`wrong_host`) ya da adayda kalıcı hata (ör. anahtar uyuşmazlığı); o adres bu bölümde bir daha denenmez, eski adrese dönülür. `unreachable`: yeni adres yanıt vermedi, eski adrese dönülür.
- `W session ev=wrong_host`: bölüm sırasında yapılan otomatik bağlantılar (aday, eski adrese dönüş, T-151 seçim geri dönüşü) yalnız son doğrulanmış host_id'ye gidebilir. İlk yanıttaki host_id farklıysa ya da başka bir Mac eşleşme istiyorsa, oturum makinesi bağlantıyı HELLO_ACK'tan önce kapatır ve `Failed(WRONG_HOST)` verir. O bağlantıda pano, dosya ve girdi hiç açılmaz. Kimlik yazılmaz.
- `I session ev=expect_host`: bölüm başladığında eski adresi zaten yeniden deneyen oturum da aynı kapıya bağlandı. Bundan sonraki yeniden denemelerde yalnız son doğrulanmış host kabul edilir. Uyandırma denemesi bağlanmaz. `ev=session_start ... expect_host=1`: bu başlangıç kapılı. Kimlik ve adres yazılmaz.
- `ev=endpoint_rediscover_skip new=*.<n>`: bu bölümde `foreign` çıkmış bir adres yeniden bulundu; otomatik bağlanılmadı.

## Decoder çıkış biçimi (tablet, `MB/decoder`, T-231, karar 0026)

- Renk geliştirici ayarları (`--es color_range`, `color_standard`, `color_transfer`) **T-300'de kaldırıldı** (2026-10-08): çözücü bu anahtarları yok sayıyordu (NOTES 2026-10-05). Decoder formatı her zaman STREAM_CONFIG'den bugünkü eşlemeyi (`ColorMapping`) alır. Anahtarlar yok sayılır, `knobs=`'ta görünmez.
- **`I decoder ev=decoder_output_format gen=<n> range=<v>|unset|? standard=… transfer=… hdr_static_info=<hex>|unset|empty|? req_range=<v>|unset req_standard=… req_transfer=…`**: çıkış iş parçacığı `INFO_OUTPUT_FORMAT_CHANGED` gördükten sonra, codec'in çıkış formatından.
  - `range/standard/transfer`: çıkış formatındaki `color-range/standard/transfer` (`?` = okunamadı).
  - `hdr_static_info`: `hdr-static-info` varsa ham baytlar onaltılık (en çok 64 bayt, fazlası `+<n>`); yoksa `unset`.
  - `req_*`: bu codec'in configure'da aldığı renk anahtarları (`ColorMapping`; `unset` = konmadı).
  - Codec başına: aynı alanlar art arda tekrarlanmaz, en çok 16 satır. Mevcut `ev=output_format` (codec başına bir kez) değişmedi.

## HDR10 (tablet, `MB/session`, T-238, karar 0032)

- `I session ev=hdr_caps display_hdr10=0|1 decoder_main10hdr10=0|1`: `onCreate`'te bir kez. `display_hdr10`: ekranın `HdrCapabilities`'i HDR10 (tip 2) içeriyor. `decoder_main10hdr10`: kod çözücü listesindeki ilk HEVC çözücü (`createDecoderByType`'ın seçtiği) `HEVCProfileMain10HDR10` bildiriyor. İkisi de 1 değilse panelde "HDR (Bu cihazda yok)" gri ve istek hep 0.
- `I session ev=hdr_request dynamic_range=0|1 mode=daily|drawing|game setting=on|off capable=0|1`: STREAM_PREFS'te istenen dinamik aralık değişti (ve açılıştaki ilk istek). `1` yalnız Günlük ya da Oyun + o modun ayarı açık + `capable=1` (T-280; `setting` o modun ayarı, Çizim hep `off`). Her STREAM_PREFS'te değil, yalnız değişimde yazılır.
- Uygulanan dinamik aralık `ev=profile hdr=`'de; çözücüye giden renk anahtarları `ev=decoder_output_format req_*`'ta (HDR10: `req_standard=6 req_transfer=6 req_range=2`). HDR10 akışta `ev=color_unsupported` yazılmaz (BT.2020 birincilleri `color-standard` ile taşınır).

## Boşta karartma ve kapatma (tablet, `MB/input`, T-234, karar 0031)

- `ev=idle stage=dim reason=timeout idle_ms=<n>`: "Boşta karart" süresi yerel girdisiz geçti; pencere parlaklığı düşürüldü (oturum, video, ses sürer).
- `ev=idle stage=off reason=timeout`: kısmadan 60 sn sonra da girdi yok; `FLAG_KEEP_SCREEN_ON` kaldırıldı. Ekranı tabletin kendi zaman aşımı kapatır; ardından her zamanki `activity_stop` / release-all / BYE.
- `ev=idle stage=wake reason=touch|pen|key|pad|mouse|gesture|ui|setting|game|start swallowed=<n> held_ms=<n>`: kısılmış (ya da kapatma aşamasındaki) pencere geri geldi. Satır uyandıran hareket bitince yazılır: `swallowed` Mac'e gönderilmeden yutulan olay sayısı, `held_ms` uyanmadan o ana kadar geçen süre. `ui`: Mac'e gitmeyen bir olay (panel, sistem tuşu) uyandırdı, hiçbir şey yutulmadı. `setting`/`game`: ayar değişti ya da Oyun moduna geçildi. `start`: onStart (ekran açıldı).
- `ev=idle stage=config reason=setting|game timeout_min=2|5|10|15|off game=0|1`: süre ayarı ya da Oyun modu değişti; sayaç yeniden başladı.
- Koordinat, tuş ya da karakter loglanmaz.

## Renk alt örnekleme (Mac, `encoder`/`video`, T-235, T-240, karar 0026, 0033)

Mod kaynağı (T-240): geliştirici ayarı `MATEBRIDGE_CHROMA=420|sharp_nearest|packed444` (docs/KNOBS.md #44; geçerli değer kazanır) > tabletin `STREAM_PREFS.chroma` (`1` "Keskin renk kenarları", karar 0033 → `sharp_nearest`; `2` tam renk → `packed444`) > varsayılan `420`. T-302'den beri geçersiz değer (kaldırılan `444` ve `sharp_bilinear` dahil) ayarlanmamış sayılır, tablet tercihi kazanır. `444` ve `sharp_bilinear` ayrıca `knob_ignored` yazar. T-311'den beri keskin yol tek Metal geçişidir (`sharp_fused`), çıktı bit bit aynı. `ev=chroma_config` **her oturumda** yazılır; `ev=chroma_stats` yalnız ayar tanımlıyken (T-235'teki gibi; karşılaştırma tabanı için `MATEBRIDGE_CHROMA=420`) ya da keskin yol çalışırken.

- **`I|W encoder ev=chroma_config requested=<m> applied=<m> [reason=metal_unavailable|hdr|full_chroma_denied|full_chroma_fallback|invalid_value] source=env|prefs|default chroma_format_idc=<n>|unknown profile_idc=<n>|unknown vui_full_range=0|1|unknown chroma_loc=<n>|unset|unknown [mismatch=1]`**: parametre setleri her duyurulduğunda (ilk karede ve değişince), `ev=encoder_config … level_idc=` satırının hemen ardından.
  - `source`: `env` = `MATEBRIDGE_CHROMA` geçerli bir değerle tanımlı, `prefs` = tabletin tercihi (`requested=sharp_nearest`), `default` = ikisi de yok (`requested=420 applied=420`, `I`). HDR10 uygulanırken tablet tercihi ayarlara hiç girmez (değişimi yeniden yapılandırma tetiklemez), bu yüzden orada `source=prefs reason=hdr` görülmez; tercih `ev=stream_prefs requested_chroma=1 chroma=normal` satırında görünür.
  - `requested` istenen, `applied` gerçekten kullanılan mod. `reason`: `metal_unavailable` = Metal geçişi kurulamadı (ayrıca `W encoder ev=chroma_metal_unavailable error=<neden>`), `hdr` = akış HDR10 (T-237, karar 0032): ayar yok sayılır, HDR kazanır (yakalama `x420` PQ, profil Main10, `profile_idc=2` beklenir), `full_chroma_denied` / `full_chroma_fallback` = paketlenmiş yol, aşağıda; `invalid_value` = `MATEBRIDGE_CHROMA` üç değer dışında, yok sayıldı (kaynak tablet tercihi ya da varsayılan). `llrc`, `codec`, `profile_rejected` T-302'de kalktı. `metal_unavailable`'da yakalama `420f` kalır.
  - `chroma_format_idc` / `profile_idc` SPS'ten okunur (HEVC `general_profile_idc`: 1 = Main, 4 = RExt; chroma 1 = 4:2:0, 3 = 4:4:4). `vui_full_range` ve `chroma_loc` (`chroma_sample_loc_type_top_field`; `unset` = VUI'de `chroma_loc_info` yok, varsayılan 0 = "sol") yalnız HEVC'de; H.264'te `unknown`.
  - `sharp_nearest` modunda çıkış tamponları `ChromaLocation=Center` etiketlidir; VT bunu VUI'ye `chroma_loc=1` olarak yazıyor (M6'da sentetik denemeyle görüldü).
  - `W`: istenen uygulanmadı, değer geçersiz ya da SPS'teki renk biçimi uygulanan modunkinden farklı (`mismatch=1`).
- **`I video ev=chroma_stats mode=<applied> frames=<n> conv_ms_p50_95=<a>/<b>|- gpu_ms_p50_95=<a>/<b>|- cap_enc_ms_p50_95=<a>/<b>|- conv=<n> conv_fail=<n>`**: 10 sn'lik pencere, saniyelik `ev=cadence` ile aynı döngüde (pencere dolunca).
  - `conv_ms`: Metal geçişinin duvar süresi (komut tamponu oluşturma → tamamlanma; kodlayıcının sahip kuyruğunda, VT'ye göndermeden hemen önce). `gpu_ms`: aynı komut tamponunun GPU yürütme süresi. `420`'de geçiş yoktur, `-`. T-311: tek dispatch, tek komut tamponu.
  - `cap_enc_ms`: ScreenCaptureKit geri çağrısı → kodlayıcı çıktısı (pacer beklemesi, dönüşüm ve kodlama dahil). Modlar arasında gecikme farkı bu alandan (ve `ev=latency`'den) okunur. Yeniden gönderilen kareler sayılmaz.
  - `frames` kodlanan kare sayısı; `conv` dönüştürülen kare; `conv_fail` geçişi çalışmayan kare (havuz dolu ya da GPU hatası; o kare BGRA olarak VT'ye gider, VT kendisi 4:2:0'a çevirir). İlk hata bir kez `W encoder ev=chroma_convert_failed reason=<neden>` olarak da yazılır.
  - Örnek sayısı seri başına 4096 ile sınırlı (fazlası sayılır, tutulmaz).
- **Paketlenmiş tam renk (T-258, karar 0034):**
  - `I|W encoder ev=chroma_config … applied=packed444 … layout=packed444 view=main|aux`: yukarıdaki satırın sonuna `layout=packed444` ve hangi akışın SPS'i olduğu (`view=main` ana, `view=aux` yardımcı; yardımcınınki ilk yardımcı CODEC_CONFIG'te yazılır). `reason=full_chroma_denied`: `MATEBRIDGE_CHROMA=packed444` istendi ama oturum onayı yok (HELLO bit11 + bu oturumda gelen `chroma = 2` + Günlük 60 koşulları), `sharp_nearest` çalışır.
  - **`I video ev=chroma_stats mode=packed444 frames=<ana kare> aux_frames=<n> pack_ms_p50_95=<a>/<b> pack_gpu_ms_p50_95=<a>/<b> aux_enc_ms_p50_95=<a>/<b> aux_main_bytes=<oran>|- aux_lost=<n> pack_fail=<n> main_kbps=<n> aux_kbps=<n> aux_main_key=<oran>|- aux_main_refine=<oran>|- aux_main_delta=<oran>|-`**: 10 sn'lik pencere (`ev=cadence` döngüsünde). `pack_ms`: Metal paketleyici geçişinin duvar süresi, `pack_gpu_ms` GPU süresi; `aux_enc_ms`: yardımcı VT oturumunun kare başı kodlama süresi; `aux_main_bytes`: yardımcı bayt / ana bayt (T-262 sonrası hedef: hareketli/gürültülü içerikte ~0,25-0,35); `main_kbps` / `aux_kbps`: pencerenin gerçek hızları (T-262: oran tek başına yanıltır, durağan ekranda ana ve yardımcı kare birkaç yüz bayttır ve oran ~1-1,5 çıkar ama bant ihmal edilebilir; pencerenin meşgul mü durağan mı olduğu buradan okunur); `aux_main_key` / `aux_main_refine` / `aux_main_delta`: aynı oran IDR, durağan netleştirme (T-253) ve normal delta karelerine ayrı (yardımcı IDR ile ana IDR aynı pencerede olmak zorunda değil, anahtar oranı kaba bir göstergedir); yardımcı hedef hızı ana hedefin %25'i, en az 1 Mbps (`AuxBitratePolicy`, T-262); `aux_lost`: yardımcı kodlayıcıya girmeden atılan yardımcı kareler (iki uçuş yuvası dolu); `pack_fail`: paketleyicinin çalışmadığı kare.
  - **`W video ev=chroma_fallback reason=<r> layout=packed444->420 config_id=<n>`**: yardımcı kodlama yetişemedi (`aux_loss`: pencere başına kayıp > %5, 3 ardışık saniye; yardımcı kuyruk taşması ve gönderici düşürmeleri dahil), ya da hata (`aux_encode_errors`: art arda 5 VT hatası; `pack_<neden>`: Metal geçişi; başlangıçta `metal_unavailable`, `aux_setup`, `no_aux_output`). Yeni `config_id` ile `STREAM_CONFIG.chroma_layout = 0` gönderilir (ana akış, normal 4:2:0, keskin değil); kullanıcı tercihi saklı kalır, sonraki ekran kipi değişiminde (`ev=stream_reconfigure` ile fps/ölçek/ekran/dinamik aralık değişince) yeniden denenir.
  - `ev=stream_prefs … chroma=normal|sharp|full requested_chroma=<ham>`; `ev=stream_reconfigure … chroma_layout=<eski>-><yeni>`; `ev=keyframe_request reason=<n> view=main|aux|both …` (`action=aux_only`: istek yalnız yardımcı akıştı). Yardımcı sıra/atma: `video ev=stats` `sent_*` sayaçları iki akışı birlikte sayar.
- `ev=profile knobs=` ayarı `MATEBRIDGE_CHROMA:<değer>` olarak listeler (ham değer, geçersiz olsa da). `ev=encoder_config` (oturum başı) satırına yalnız geçerli bir değer tanımlıyken `chroma=<istenen>` eklenir (T-302'den beri `chroma=invalid` yazılmaz).

## Tam renk, paketlenmiş 4:4:4 (tablet, `MB/render` ve `MB/decoder`, T-259, karar 0034)

- **`render ev=stats` satırının sonuna** (her zaman; `pacer_knobs=`'tan önce) `chroma_layout=<0|1> aux_paired_pct= aux_late= gl_ms_p50= gl_ms_p95=`. `chroma_layout=0` (doğrudan yol) iken dört alan da `-`. `chroma_layout=1` iken ayrıca `gl_drawn= gl_displaced= gl_errors= gl_outstanding_max= aux_drop= aux_kf_req= aux_restarts= aux_dead=0|1 aux_unmatched= img_errors= reuse_pct= late_upgrades=`.
  - `aux_paired_pct`: pencerede GL geçişine giren ana karelerin yüzde kaçı eşleşen yardımcı kareyle (`capture_time_us` eşitliği) birleştirildi; `aux_late`: yardımcısız (yalnız-ana) çizilen kare sayısı.
  - `gl_ms_p50/p95`: kare başına GL süresi (ms): takas öncesi `CLOCK_MONOTONIC` -> EGL `RENDERING_COMPLETE_TIME` damgası (gönderimden GPU bitişine, sırada bekleme dahil; T-261: `EXT_disjoint_timer_query` sorgusu bu cihazda ~0,01 ms gibi anlamsız değerler verdiği için kaldırıldı). Damga desteklenmiyorsa (`render_ts=0`) çizim çağrısının CPU süresi. `gl_displaced`: GL iş parçacığı yetişemeyince yenisi için atılan ana görüntü; `gl_errors`: başarısız çizim; `gl_outstanding_max`: sahnede (takas edilmiş, ekran zamanı henüz bilinmeyen) kare sayısı tepe değeri (duran kuyruk göstergesi).
  - **T-261, geçici krom yeniden kullanımı** (`ev=gl_present_init reuse=1`): yardımcı kare ana karenin slotuna yetişmeyince, değişmeyen 2x2 bloklar son tam rengi korur (4:2:0'a düşmez). `reuse_pct`: yalnız-ana karelerde seyrek örneklenen blokların (her 4. yalnız-ana çizimde 64x40 ızgara) yüzde kaçı referanstan tam renk aldı (`-` = örnek yok, ör. tüm kareler eşleşti); `late_upgrades`: yardımcısı sonradan gelen ve yeni ana kare beklemediği için tam renkle yeniden sunulan kare sayısı. Kuruluşta `W render ev=chroma_reuse_unavailable err=` (shader/FBO kurulamadı) -> tek geçişli eski çizim, `reuse=0`.
  - `aux_drop/aux_kf_req/aux_restarts/aux_dead`: yardımcı hattın kuyruğu ve çözücüsü; ana akışın `video_health`'ini ve `ev=stats` sayaçlarını **etkilemez**.
- **Ekran gecikmesi, iki yolda aynı alanlar.** `cap_cb_p50/p95/p99_us` (yakalama damgası → gösterim), `shown_*` aralıkları ve `skip_pct` iki yolda aynı hesaplanır. Doğrudan yolda gösterim zamanı codec'in kare-çizildi geri çağrısıdır; GL yolunda her karenin EGL **present** zaman damgasıdır (`EGL_DISPLAY_PRESENT_TIME_ANDROID`; yoksa compositor latch zamanı), ana kare numarasıyla eşleşir. İki zaman damgası kaynağı arasında bir vsync'e yakın fark olabilir; A/B'yi aynı oturumda Keskin ↔ Tam renk geçişiyle yapın ve farkı `cap_cb` p50/p95'ten okuyun.
- `render ev=gl_present_init frame_timestamps=<0|1> render_ts=<0|1> present_time=<0|1> reuse=<0|1> size=<WxH> swap_interval=0 reuse_tol=<n>`: GL yüzeyi kuruldu (`render_ts` = EGL rendering-complete damgası var, `gl_ms` buradan; `reuse_tol` = blok toleransı, 8 bitlik adım, negatif = kapalı).
- `render ev=full_chroma_start size= fps= extra_lead_us= aux_depth=`: paketlenmiş hat kuruldu (her `chroma_layout = 1` STREAM_CONFIG'te yeniden). `extra_lead_us`: GL geçişi için ana akışın slot öncüsüne eklenen süre.
- `render ev=full_chroma_unsupported layout= size=` / `ev=full_chroma_start_failed err=` / `ev=full_chroma_fallback reason=start` (`W`): hat kurulamadı; ana görüntü doğrudan yoldan (yalnız-ana, normal 4:2:0) gösterilir.
- `E render ev=full_chroma_failed reason=` ve `E render ev=full_chroma_disabled reason= scope=process`: GL kurulumu ya da art arda 30 çizim başarısız oldu. Bu süreç boyunca `chroma = 2` ve HELLO bit11 gönderilmez (STREAM_PREFS `chroma = 1`), görüntü doğrudan yola döner. Kalıcı yetenek kaydı değişmez; uygulama yeniden başlayınca yeniden denenir.
- `W decoder ev=aux_decode_error err=`, `E decoder ev=aux_give_up`, `I decoder ev=aux_codec_start|aux_codec_stop`, `W decoder ev=aux_stop_slow`: yardımcı çözücünün yaşam döngüsü (ana çözücünün `decode_error`/`give_up` satırlarının karşılığı; geri kurma `RestartPolicy` ile, 10 sn'de 3). Yardımcı kuyruğu taşınca ya da çözücü kurulunca `KEYFRAME_REQUEST(view=1)` gider (500 ms sınırı; `STARTUP`/`DECODE_ERROR` hemen).
- **Yetenek testi** (`MB/render`, süreç başlangıcında, yapı başına bir kez): `ev=full_chroma_cap state=passed|failed|unknown reason= cached=1` (kayıtlı sonuç), ya da test koşarsa `ev=full_chroma_selftest_detail <ham karşılaştırma satırı>` ve `ev=full_chroma_selftest result=pass|fail|inconclusive reason=`. `fail` kalıcıdır (APK güncellenene kadar): `native_library`, `raw_init_<neden>` (örn. `GL_EXT_YUV_target` yok), `raw_samples_differ`, `second_decoder`. `inconclusive` (çözücü meşgul, zaman aşımı) sonraki başlangıçta yeniden denenir, 3. denemede `fail inconclusive_*` olur. Yalnız `pass` iken `chroma = 2` ve HELLO bit11 gönderilir.
- Gizlilik: yalnız sayaçlar, boyutlar ve kodlar; kare içeriği yok.

## Wi-Fi tablet dosyaları (karar 0035; Mac `files` T-268, tablet `MB/files` T-269)

Gizlilik: yol, dosya adı, jeton, nonce, HTTP içeriği ve adres **asla** yazılmaz; yalnız durum ve sayaçlar.

- **Mac (`component=files`):** `ev=files_net` (listening/open/close/stopped, portlar, `send=open|close`; `state=listening` ve `state=cap` satırlarında `cap_bps=` ve `remote=0|1` — uzak oturumda `cap_bps=500000`, `link` değişince `state=cap` yeniden yazılır), `ev=files_conn` (kabul/red nedeni: `not_open`, `peer`, `capacity`, `unproven_limit`, `hello_timeout`, `proof_timeout`, `auth_failed`; `proven`), `ev=files_stats` saniyede bir yalnız hareket varsa (bağlantı sayıları `idle/bound/unproven/closing`, `to_tablet_bytes`, `from_tablet_bytes`, `throttled_ms`, `cap_bps`), `socket_options_refused` (W, bir kez).
- **Tablet (`MB/files`):** `files_net_recv state= port= pool= max=`, `files_net_repeat`, `files_tunnel_open pool= max=`, `files_tunnel_close reason= opened= proven= paired= failed= rejected= h2c_bytes= c2h_bytes=`, `files_conn_closed conn= reason= [h2c_bytes= c2h_bytes= ms=|idle=1]` (nedenler arasında `write_stall`, `dav_write_failed`, `scope_mismatch`), `files_conn_failed conn= reason= streak=` (W; ilk 3, sonra her 12.), `files_tunnel_no_keys` (W), `rate_cap cap_kbps= video_kbps= remote=` (T-347; `remote=1`: sabit 0,5 MB/s), `scope root=wifi ro=`, `scope_missing root=wifi` (W); `MB/session`: `files_net_ignored reason=` (W).

## Tablet kamerası (Mac `camera`, T-354, karar 0040)

Gizlilik: kare içeriği, kamera görüntüsü ve anahtar/nonce **asla** yazılmaz; yalnız durumlar ve sayaçlar. Kamera kapalıyken (`CAMERA_PREFS` OFF, bit15 yok, uzak oturum) bu bileşen **hiç** satır yazmaz: CMIO dinleyicisi, zamanlayıcı, dinleyici soket ve çözücü yoktur.

- `ev=camera state=start|stop|unavailable cam_id= [port=] [reason=]`: karar satırları. `start` dinleyici açıldıktan sonra `CAMERA_CONTROL(START)` ile birlikte; `stop reason=usage_ended|no_device|off|remote|session|released` (START gittiyse; `released`: tablette "Kamerayı şimdi kapat", `CAMERA_PREFS.release_seq` değişti, kullanım bir kez 0 olup yeniden 1 olana ya da mod OFF olana kadar START yok); `unavailable reason=no_device` (değişince bir kez); `state=failed reason=listener` (E, dinleyici bağlanamadı). `state=usb_not_supported` (I, USB oturumu: kamera portu `adb reverse` kümesinde değil, tablet UNAVAILABLE görür).
- `ev=camera state=probe reason=idle|sleep`: kullanım denetimi başladı (sink kısa süre durdurulur). `idle`: Mac'te girdi `MATEBRIDGE_CAMERA_IDLE_S` sn yok; `sleep`: Mac ya da ekran uykuya gidiyor. Başka satır yok: sonuç `stop reason=usage_ended` ya da yazımın sürmesidir.
- `ev=camera_listen state=open|close|listening|stopped|failed cam_id= [port= fallback=0|1] [reason=]`: kamera dinleyicisi. `fallback=1`: 47004 doluydu, sistem portu alındı.
- `ev=camera_conn conn= state=refused|rejected|timeout|proven|closed reason=` : bağlantı kabul/ret. Nedenler: `not_open`, `peer_mismatch`, `unproven_limit`, `version`/`session`/`cam_id` (rejected), `hello_timeout`, `proof_timeout`, `protocol_error`, `auth_failed`, `superseded` (kanıtlanmış yeni bağlantı eskisini kapattı), `peer_closed`, `session_ended`, `keys_unavailable`.
- `ev=camera_stats frames_in= bytes_in= decoded= written= dropped= sink_full= sink_paused= decode_errors= keyframe_requests= fps=`: 10 sn'lik özet (yalnız bağlantı etkinken ya da kare geldiyse). `dropped`: çözücü kuyruğu taştığı ya da keyframe beklerken atılan kare; `sink_full`: OBS sink kuyruğu dolu olduğu için atılan; `sink_paused`: kullanım yoklaması için sink durdurulmuşken atılan.
- `ev=camera_decode_error status=` (W): VideoToolbox bir kareyi çözemedi; `CAM_KEYFRAME_REQUEST(DECODE_ERROR)` gider (500 ms aralıkla). `ev=camera_keyframe_request reason=`, `ev=camera_frame_drop reason=queue_full` yalnız `D`.
- `ev=camera_cmio state=sink_started|sink_stopped [status= written= queue_full=]|sink_missing|queue_failed|start_failed|hardware_listener_failed status=`: OBS sanal kamera sink akışı (CoreMediaIO).

## Yerel imleç (Mac `cursor`, T-275, karar 0036)

Gizlilik: imleç konumu, şekil görüntüsü ve uygulama adı **asla** yazılmaz; yalnız sayaçlar, boyutlar, süreler ve kodlar.

- `I cursor ev=cursor_prefs enabled=0|1 [ignored=no_capability|reason=session_end]`: `CURSOR_PREFS` geldi (HELLO bit13 yoksa yok sayılır) ya da oturum bitince akış kapandı.
- `I|W cursor ev=cursor_video shows=0|1 ok=0|1`: yakalamada imleç değişimi (`shows=0` videodan çıkar, `shows=1` videoya döner) bitti. `ok=0` (W): ScreenCaptureKit `updateConfiguration`'ı reddetti; imleç videoda kalır, `CURSOR_*` kesilir ve tablet 1,5 s sonra kendi katmanını gizleyip `CURSOR_PREFS(0)` ile döner. Aynı olayda (ve her reddedilen denemede) `W cursor ev=cursor_video_failed shows=0|1 retry_ms=<ms> error=<domain>_<kod>`: istenen durum (`VideoCursorReconciler`) reddedilmeyle değişmez, yakalama o duruma doğru sınırlı geri çekilmeyle (0,25 s, 0,5 s ... en çok 8 s) denenir; yeni istek, yeni yakalama ya da oturum sonu geri çekilmeyi keser ve yeniden başlatır. Bir istek için reddedilme `ev=cursor_video ... ok=0` olarak yalnız bir kez bildirilir; reddedilen gizleme `CURSOR_*` akışını durdurur (ikinci imleç olmasın; tablet zaman aşımıyla videoya döner) ve imleç videoya geri istenir. Yeniden başlayan her yakalama istenen duruma uyar (varsayılan: imleç videoda).
- `I cursor ev=cursor_stats states=<n> shapes=<n> shape_bytes=<n> shapes_built=<n> shape_failed=<n> shape_checks=<n> replaced=<n> samples=<n> sample_failed=<n> sample_us_p50=<µs> sample_us_p95=<µs>`: akış açıkken saniyede bir, yalnız hareket varsa. `states`/`shapes`: yazılan `CURSOR_STATE`/`CURSOR_SHAPE` (`shape_bytes` PNG baytları); `shapes_built`: bu pencerede yeni çizilip PNG'ye kodlanan şekil; `shape_failed`: okunamayan ya da 61 440 bayta sığmayan şekil; `shape_checks`: imleç görüntüsü okunup şekil kimliği hesaplanan kontrol sayısı (oran sınırlı, en çok ~17/s; `samples` ile karşılaştır); `replaced`: tıkanma yüzünden yazılmadan yenisiyle değişen birim (§5); `samples`: yoklama + enjeksiyon örneği, `sample_failed`: imleç yerleştirilemeyen (sanal ekran yok / konum okunamadı); `sample_us_*`: bir örneğin maliyeti (konum + görünürlük + şekil çizimi/karması; yeni şekilde PNG kodlaması dahil).
- `W cursor ev=cursor_shape_failed px=<WxH>`: görüntü 61 440 bayta indirilemedi (son şekil kalır). `W cursor ev=cursor_shape_flood max_per_s=20`: bir saniyede 20'den çok yeni şekil (bir kez; görüntü kararsızsa şekil yığılmasın diye son şekil kalır).
- Karşılaştırma için tablet tarafı `CURSOR_STATE.host_time_us` ile saat farkından gecikmeyi hesaplayabilir (T-276).

## Mac uykusu (Mac, `session`/`input`/`audio`, T-132, T-299)

Mac uyumadan önce (`kIOMessageSystemWillSleep`) oturumlar BYE(HOST_SLEEP) ile biter, girdi bırakılır ve ses yakalaması kapanır. Uyku onayı en çok 300 ms bekler (`HostSleep.budgetUs`), sonra her durumda verilir.

- `I session ev=host_sleep control=<n> video=<n> wall_ms=<n>`: uyku dizisi başladı (açık kontrol ve video bağlantısı sayısı).
- `I|W session ev=host_sleep_ack waited_ms=<n> queue=ran|late flushed=true|false cut=<n> input=done|pending audio=done|pending`: uyku onaylandı.
  - `queue=late`: oturum kuyruğu kesme noktasına kadar diziyi çalıştıramadı. `flushed`: kapanan kontrol bağlantıları BYE'yi gönderip kapandı. `cut`: süre dolmadan zorla kesilen bağlantı sayısı.
  - `input=` / `audio=` (T-299): uyku katılımcıları kayıt sırasıyla. `done` = işini bitirdi, `pending` = süre içinde bitirmedi.
  - Biri eksikse (kuyruk geç, boşaltma bitmedi ya da katılımcı `pending`) seviye `W`.
- `input ev=input_release cause=host_sleep …`: girdi katılımcısı, oturum kuyruğundan bağımsız olarak, tutulan her tuşu, düğmeyi ve kalem temasını bırakır.
- `W input ev=input_sleep_owed owed=<n>`: bırakmadan sonra kısa yeniden denemeler (4 deneme, ~150 ms) bitti ve hâlâ gönderilemeyen kapanış olayı var. Katılımcı bitmez, onayda `input=pending` görünür.
- `I input ev=input_sleep_gate_end reason=wake|expired dropped_opens=<n>`: uyku girdi kapısı kalktı. Kapı uyku bırakmasından hemen önce kurulur. Açık kaldığı sürece açan olaylar (tuş/düğme/kalem basışı, kalem yaklaşması, kaydırma/sıkıştırma başlangıcı) hangi oturumdan gelirse gelsin atılır ve `dropped_opens` ile sayılır. Kapanan ve hareket olayları geçer.
  - `wake`: `NSWorkspace.didWakeNotification`. `expired`: uyanık geçen 30 sn (uyanma bildirimi kaybolsa ya da uyku iptal olsa da tablet girdisi kilitli kalmasın). Yeni oturum kapıyı kaldırmaz.
- `I audio ev=audio_capture_resume_after_sleep stream_id=<n> reason=wake|expired`: uyku penceresinde reddedilen son ses başlatma isteği uyanınca (ya da 30 sn sonra) geri yüklendi; ses, kullanıcı bir şeyi açıp kapatmadan başlar. Pencerede istek yoksa yazılmaz.
- Tuş, karakter ya da koordinat yazılmaz; yalnız sayı, süre ve neden.

## Tablet kamerası (tablet, `MB/camera`, T-355, karar 0040)

Kamera görüntüsü hiçbir yerde loglanmaz ya da yazılmaz; yalnız sayaçlar (kare sayısı, bayt, düşen kare) ve durumlar. Kamera kapalıyken (Kapalı ayarı ya da `START` yok) bu bileşen **hiç satır yazmaz**.

- `ev=camera_prefs_sent mode=0|1 facing=0|1`: `CAMERA_PREFS` gitti (oturum kabulünden sonra ve her değişiklikte; uzak oturumda hep `mode=0`).
- `ev=camera_control_recv state=0|1|2 cam_id=<n> size=<w>x<h> fps=<n>`: Mac'ten `CAMERA_CONTROL`. `W ev=camera_no_keys`: anahtar ya da denetleyici yoktu, yok sayıldı. `W session ev=camera_start_ignored reason=remote`: uzak oturumda gelen `START`.
- `ev=camera_permission granted=0|1`: çalışma zamanı izin isteminin sonucu (reddedilirse ayar Kapalı'ya döner).
- `ev=camera state=start reason=control cam_id= size=<w>x<h> fps= facing=front|back`: akış başladı (istenen boyut).
- `ev=camera state=encoder size=<kodlayıcı boyutu> src=<kamera boyutu> fps= facing=`: gerçek kodlayıcı ve kamera boyutu.
- `ev=camera state=stop reason= cam_id=`: her şey kapandı (kamera, kodlayıcı, GL, soket, iş parçacıkları). `reason`: `stop`, `unavailable`, `new_cam_id`, `session_end`, `session_switch`, `background`, `mode_off`, `permission`, `not_wanted` (denetleyici); `link_lost` / `link_rejected` / `link_keys_gone` / `pipeline_<kod>` (akış kendi kendine bitti).
- `ev=camera state=link_up|link_down|retry|keyframe_request|switch|switched cam_id= [reason=…] [up_ms=…] [n=…]`: kamera bağlantısı. `link_down reason`: `closed`, `io`, `host_eof`, `rejected`, `ack_timeout`, `protocol`, `write_stall`, `keys_gone`; `retry n=1..3` (1 sn arayla), sonra `stop`.
- `W ev=camera state=error reason=no_camera|permission|camera_access|camera_disconnected|camera_error_<n>|session|encoder|gl_<sınıf>|setup_<sınıf>`: kamera ya da kodlayıcı hatası; akış kapanır, yeni `START` beklenir.
- `ev=camera_stats cam_id= encoded=<n> sent=<n> dropped=<n> avg_bytes=<n>`: 10 sn özeti (kodlanan, gönderilen, atılan kare; ortalama kodlanmış kare boyutu). Kapanışta bir kez de `final=1 total_encoded= total_sent= total_dropped=` ile.

## Bağlantı yolu seçimi (tablet, `MB/session`, T-362, karar 0042)
- `ev=connect_path path=local|tailscale saver=0|1`: "Bağlan"a basıldığında (`saver` yalnız Tailscale'de 1 olabilir). Adres yazılmaz.
- `ev=connect_stop`: "Durdur" (bağlanma/yeniden bağlanma, bulma kaynaklı bağlanma ve Wake-on-LAN kesildi). Ardından her zamanki `ev=user_disconnect` gelir.
- `ev=manual_endpoint_migrated`: eski elle adres anahtarı bulundu ve Tailscale adresine taşındı ya da silindi (anahtar gittiği için bir kez).
- `ev=transport ... origin=tailscale`: veri tasarrufu kapalı Tailscale oturumu (`origin=remote`: tasarruf açık, 0038). Uygulama açılırken "Bağlan"a kadar hiçbir `transport`, `transport_pick`, `wol_*` ya da keşif satırı olmaz.

## Touchpad üç parmak kaydırma (tablet, `MB/input`, T-376, karar 0043)
- `I input ev=pad_swipe dir=up|down|left|right`: üç parmağın ortak yolu eşiği geçti ve `PAD_SWIPE` gönderildi. Hareket başına en çok bir satır.
- `I input ev=pad_swipe3_end dx=<n> dy=<n> sent=0|1 max=<n>`: üç parmaklı bir hareketin bitişi (son parmak kalktı). `dx`/`dy`: parmakların ortak yolunun (ağırlık merkezi) başlangıçtan son konuma ham pad birimi farkı (pad eni ~1560). `max`: harekette aynı anda görülen en çok parmak. Bu satır hiç çıkmıyorsa HarmonyOS üç parmak touchpad olayını uygulamaya iletmiyordur. Dört parmakta çıkmaz. Seyrek olduğu için info düzeyindedir (kart debug demişti; `MainActivity` kart kapsamı dışında).
- Parmak koordinatı ve tuş loglanmaz.

## USB 120 Hz tutma dokunması yutma (tablet, `MB/input`, T-390, karar 0044)
- `I input ev=hold_tap_swallowed n=<toplam>`: host'un `adb shell input touchscreen tap 2 2` dokunması (sanal/bilinmeyen aygıt, dokunmatik ekran kaynağı, tek parmak, sol üst köşe ≤ 4 px) tablette yutuldu; Mac'e gitmedi, boşta sayacını beslemedi. `n`: uygulama açıldığından beri yutulan toplam. En çok 30 sn'de bir, yalnız sayı değiştiyse. Konum ve aygıt adı yazılmaz.
