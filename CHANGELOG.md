# Sürüm notları

## v2.4.1 — Tarama düzeltmeleri
- Dar pencerede İndirme Merkezi'ndeki gelişmiş seçenekler artık taşmıyor.
- Ctrl+1…9 kısayolları yan menüdeki sırayı açıyor (önceden bazı sekmeler atlanıyordu).
- İndirilen eklentilerin KURULUM.txt dosyasına uygulamaya uygun not eklendi.
- Gizlilik metni ve üçüncü taraf listesi güncellendi.

## v2.4.1 (English)
- Download Center options no longer overflow in a narrow window; Ctrl+1…9 follows the sidebar order; setup notes and privacy text updated.

---

## v2.4.0 — Tüm VOID eklentileri tek yerde
- **Eklenti** sekmesinden **VOID Quality 2.0.0**, **VOID Deals 1.8.0** ve **VOID Capture 1.5.0** tek tuşla indirilir.
- Her eklenti için kısa kullanım ipuçları ve adım adım kurulum (Chrome, Opera, Brave).
- İndirilen eklentiler uygulama güncellenince yenilenir; daha yeni bir sürümü elle koyduysan geri alınmaz.

## v2.4.0 (English) — All VOID extensions in one place
- Download VOID Quality, VOID Deals and VOID Capture from the Extension tab, with setup steps.
- Downloaded copies are refreshed with app updates, never downgraded.

---

## v2.3.1 — Eklenti uygulamanın içinde, arka plan sesi düzeltmesi
### Yeni
- **🧩 Eklenti sekmesi:** VOID ile indir eklentisi **İndirme Merkezi → Eklentiyi indir** ile tek tuşta Belgeler'e iner; adım adım kurulum, eşleştirme kodu ve bağlantı durumu tek ekranda.
- **💻 Hakkında:** diğer GitHub projeleri (VOID Quality, Deals, Capture) ve bağlantılar, tıklanabilir.
- Uygulama güncellenince indirilmiş eklenti dosyaları da yenilenir.
### Düzeltmeler
- **Arkadan gelen yayın sesi:** Kick bağlantısı için kullanılan gizli pencere, ana sayfadaki canlı yayını oynatıyordu. Pencere susturuldu ve yayın artık hiç indirilmiyor.
- **Bağlantı penceresi:** Üst bardaki **Bağlı** düğmesine basınca açılan pencere artık içeriğin üstünde.
- Pencere küçültülünce ya da tepsiye gizlenince oynatıcılar duruyor.
- Eklenti bağlandığı hâlde "Henüz bağlanmadı" yazabilmesi giderildi.
- Güvenlik: `cross-spawn` bağımlılığı güncellendi.

## v2.3.1 (English) — Extension inside the app, background sound fix
- New **Extension** tab: get the "VOID ile indir" extension from the Download Center with one click, with setup steps, pairing code and connection status.
- About page: other GitHub projects with clickable links.
- Downloaded extension files are refreshed when the app updates.
- Fixed live stream audio coming from the hidden window used to reach Kick; the stream is no longer downloaded at all.
- The connection status popup now opens above the content.
- Players pause when the window is minimized or hidden to the tray.
- Security: updated the `cross-spawn` dependency.

---

## v2.3.0 — Tarayıcı eklentisi ve güçlü torrent
Uygulama içinden güncelleyebilir ya da yeni kurulum dosyasını çalıştırabilirsin; ayarların ve geçmişin korunur.

### Yeni
- **🧩 VOID ile indir (Chrome, Opera, Brave):** indirmeleri uygulamaya devreder, videoların üstüne indir düğmesi koyar, sağ tık menüsü ekler. Kurulumu İndirme Merkezi → Tarayıcı eklentisi bölümünde.
- **🚀 Torrentte uTP desteği:** TCP yanında uTP eşlerine de bağlanır.
- **★ Dosya önceliği, sıralı indirme ve İzle düğmesi.**
- **📡 RSS beslemeleri:** süzgece uyan yeni öğeleri kendiliğinden indirebilir.
- **🔎 Internet Archive araması.**
- **🎞️ m3u8 yayın listeleri** tek MP4 olarak iner; `.torrent` adresleri doğrudan eklenir.

### Bilmen gerekenler
- Eklenti mağazada değildir; "Paketlenmemiş öğe yükle" ile elle kurulur.
- DRM korumalı yayınlar indirilmez; WebRTC eşleri desteklenmez; korsan içerik araması yoktur.
- Kurulum dosyası imzasız olduğu için antivirüs yanlış pozitif verebilir.

---

## v2.3.0 (English) — Browser extension and stronger torrents
- **VOID ile indir extension (Chrome, Opera, Brave):** hands downloads to the app, download button on videos, right-click menu.
- uTP torrent peers, file priority, sequential download, Watch button.
- RSS feeds with optional auto-download, Internet Archive search.
- m3u8 playlists saved as one MP4; `.torrent` addresses can be added directly.
- The extension is loaded unpacked; DRM streams and WebRTC peers are not supported.

---

## v2.2.0 — İndirme Merkezi
Uygulama içinden güncelleyebilir ya da yeni kurulum dosyasını çalıştırabilirsin; ayarların ve geçmişin korunur.

### Yeni
- **İndirme Merkezi (yeni sekme):** Kick ve YouTube dışındaki her şey için tek yer.
- **Hızlandırılmış dosya indirme:** `http/https` bağlantısını dosya başına 1–16 paralel bağlantıyla indirir; kesilirse kaldığı yerden sürer. Hız sınırı, sağlama toplamı (SHA-256 / SHA-1 / MD5) doğrulaması, klasör seçimi, dosya adı değiştirme, toplu bağlantı ekleme ve türe göre klasörleme var.
- **Torrent ve magnet:** `magnet:` bağlantısı ya da `.torrent` dosyasıyla indir, indirmeden önce dosyaları seç, istersen süre ya da oran kadar paylaş, indirme/yükleme sınırı koy.
- **Sürükle-bırak:** bağlantıyı, magnet'i ya da `.torrent` dosyasını pencereye bırak.
- Duraklat / devam et, **Tümünü duraklat / Tümünü sürdür**, toplam hız göstergesi ve geçmişte **Dosya/Torrent** süzgeci.
- İndirme Merkezi'nin kendi sırası var; Kick indirmelerini bekletmez.

### Düzeltmeler
- Windows paketine doğru ffmpeg (`ffmpeg.exe`) konuldu; paket artık yayından önce otomatik denetleniyor.

### Bilmen gerekenler
- Torrentte IP adresin diğer eşlere görünür ve vekil ayarı torrent eşlerine uygulanmaz; gizlilik için VPN kullan.
- Torrent motoru yalnızca TCP, DHT ve izleyici kullanır (uTP ve WebRTC eşleri yok); bilinen torrent istemcilerinden daha yavaş olabilir.
- Telif hakkıyla korunan içerikleri izinsiz indirmek ve paylaşmak sana aittir.
- Kurulum dosyası imzasız olduğu için antivirüs yanlış pozitif verebilir.

---

## v2.2.0 (English) — Download Center
Update from inside the app or run the new installer; your settings and history are kept.

- **Download Center (new tab):** one place for everything that is not Kick or YouTube.
- **Accelerated file downloads:** 1–16 parallel connections per file with resume, speed limit, checksum (SHA-256 / SHA-1 / MD5) verification, custom folder, file renaming, bulk add and folders by type.
- **Torrent and magnet:** download via `magnet:` link or `.torrent` file, choose files first, optionally share by time or ratio, set download/upload limits.
- **Drag and drop** links, magnets or `.torrent` files onto the window.
- Pause / resume, **Pause all / Resume all**, total speed indicator and a **Files/Torrents** history filter.
- The Download Center has its own queue and does not block Kick downloads.
- Fix: the Windows package now ships the correct ffmpeg (ffmpeg.exe) and is verified before release.
- Note: your IP is visible to torrent peers and the proxy setting does not apply to them; TCP/DHT/trackers only, so it may be slower than dedicated clients. The installer is unsigned.

---

## v2.0.0 — Büyük güncelleme
Uygulama içinden güncelleyebilir ya da yeni kurulum dosyasını çalıştırabilirsin; ayarların ve geçmişin korunur.

### Yeni
- **Düzenleyici:** Videodan bölüm kes/birleştir, hız (0,25×–4×), ses seviyesi/normalleştirme, dikey şablon (oyun üstte, kamera altta), logo, giriş/çıkış, Kick sohbetini videoya gömme, en hareketli anları bulma, çevrimdışı otomatik altyazı. Sonuç indirme kuyruğundan geçer.
- **İndirme motoru:** MP4 / WebM / MP3 / M4A çıktı, hedef dosya boyutu (Discord, WhatsApp, X ya da özel), NVIDIA / AMD / Intel donanım hızlandırma (hata olursa otomatik işlemciye döner), kesilen doğrudan indirmeye devam, canlı yayın kaydı.
- **Kütüphane:** favoriler, etiketler, koleksiyonlar, galeri görünümü, istatistik ve disk kullanımı, temizlik önerisi, kopya dosya bulucu, "zaten indirilmiş" uyarısı.
- **Otomasyon:** kanal kuralları (görüntülenme/süre/kelime), zamanlı toplu indirme, klasör izleme.
- **Sistem:** vekil (proxy) ayarı, tanılama paketi (kişisel veri içermez), mini mod (Ctrl+M), taşınabilir sürüm betiği, isteğe bağlı Discord durumu.
- **Arayüz:** yeni açılış ekranı ve yumuşak geçiş, zil simgeli güncelleme penceresi ("Daha sonra / Güncelle"), çizgi simgeli ilk açılış turu.

### Düzeltmeler
- İngilizce arayüz yeni özellikler dahil baştan sona tarandı ve çevrildi.

### Bilmen gerekenler
- Çevrimdışı altyazı ilk kullanımda yaklaşık 150 MB program ve model indirir; yalnızca Windows'ta çalışır.
- Kesilen indirmeye devam şimdilik doğrudan dosya indirmelerini kapsar (HLS/VOD'u kapsamaz).
- Kurulum dosyası henüz kod imzalı değil; Windows SmartScreen uyarısı çıkabilir (imzalama için sertifika gerekir).
- Discord durumu için kendi Discord uygulama kimliğini girmen gerekir (Ayarlar).

---

## v2.0.0 (English) — Major update
Update from inside the app or run the new installer; your settings and history are kept.

- **Editor:** cut/join segments, speed (0.25×–4×), volume/normalize, vertical template (game on top, camera below), logo, intro/outro, burn Kick chat into the video, find the most active moments, offline automatic subtitles. Results go through the download queue.
- **Download engine:** MP4 / WebM / MP3 / M4A output, target file size (Discord, WhatsApp, X or custom), NVIDIA / AMD / Intel hardware acceleration (falls back to the processor on errors), resume interrupted direct downloads, live stream recording.
- **Library:** favorites, tags, collections, gallery view, statistics and disk usage, cleanup suggestion, duplicate finder, "already downloaded" warning.
- **Automation:** channel rules (views/length/words), scheduled batch download, folder watch.
- **System:** proxy setting, diagnostics bundle (no personal data), mini mode (Ctrl+M), portable-build script, optional Discord status.
- **Interface:** new splash screen with a smooth transition, update window with a bell icon ("Later / Update"), first-run tour with line icons.

Good to know: offline subtitles download about 150 MB of program and model on first use and work on Windows only; resume covers direct-file downloads (not HLS/VOD); the installer is not code-signed yet, so Windows SmartScreen may warn; Discord status needs your own Discord application ID (Settings).

---

## v1.19.0 — Yeni özellikler
Uygulama içinden güncelleyebilir ya da yeni kurulum dosyasını çalıştırabilirsin; ayarların ve geçmişin korunur.

### Yeni
- **Toplu yapıştırma:** Birden çok bağlantıyı aynı anda yapıştır; sırayla analiz edilip kuyruğa eklenir.
- **Kuyruk bitince eylem:** Hiçbir şey yapma / bildirim / uyku / bilgisayarı kapat. Uyku ve kapatma öncesi 30 saniyelik geri sayım penceresi çıkar; "Vazgeç" ile iptal edilir.
- **Kanal klasörleri:** Açılırsa indirmeler kanal adına göre alt klasörlere ayrılır (Ayarlar).
- **İlk açılış turu:** İlk kullanımda kısa tanıtım; Ayarlar'dan yeniden açılır.
- **Kısayol listesi:** `?` tuşuyla tüm klavye kısayolları görünür.
- **GitHub'a bildir:** Hata raporu, hazır Issue şablonuyla (sürüm ve ayrıntılar dolu) GitHub'da açılır.
- **Depo:** Issue şablonları (hata / öneri) ve İngilizce ekran görüntülü README.en eklendi.

### Düzeltmeler
- İngilizce arayüzde kalan Türkçe metinler tarandı ve çevrildi.

### Bilmen gerekenler
- 1.18.0'dan güncelleyenler "Neler değişti" penceresini görür.
- Uyku/kapatma eylemleri yalnızca Windows'ta çalışır.

---

## v1.19.0 (English) — New features
Update from inside the app or run the new installer; your settings and history are kept.

- **Bulk paste:** paste several links at once; they are analyzed in turn and added to the queue.
- **After the queue finishes:** do nothing / notify / sleep / shut down. Sleep and shutdown show a 30-second countdown window; "Cancel" aborts.
- **Channel folders:** when on, downloads are sorted into per-channel subfolders (Settings).
- **First-run tour:** a short intro on first use; reopen it from Settings.
- **Shortcut list:** press `?` to see every keyboard shortcut.
- **Report on GitHub:** opens a pre-filled Issue (version and details included).
- **Repo:** Issue templates (bug / idea) and a README.en with English screenshots.
- Fix: remaining Turkish strings in the English UI were scanned and translated.
- Sleep/shutdown actions work on Windows only.

---

## v1.18.0 — Büyük güncelleme
Bu sürüm 1.14.0'dan bu yana yapılan her şeyi içerir; aradaki sürümler (1.15–1.17) ayrı yayınlanmadı. Uygulama içinden güncelleyebilir ya da yeni kurulum dosyasını çalıştırabilirsin; ayarların ve geçmişin korunur.

- **"Neler değişti" penceresi:** Yeni sürüm bulununca değişiklikler ekranda listelenir; "Şimdi güncelle" ya da "Sonra" seçilir. Her sürüm için bir kez kendiliğinden açılır, güncelleme çubuğundaki "Neler değişti" düğmesiyle tekrar açılır. Not: bu pencere 1.18.0'dan itibaren çalışır; 1.17.0 ve öncesinden 1.18.0'a güncellerken eski sürüm bunu göstermez.
- **Açılış ekranı:** Uygulama açılırken logo, "VOID PREMIUM" yazısı ve akan yükleme çubuğuyla kısa bir açılış ekranı gösterilir; ana pencere hazır olunca kendiliğinden kapanır. Windows ile tepside başlatılırken (gizli başlangıç) gösterilmez. "Animasyonları azalt" açıksa hareket yumuşatılır.



### Yeni
- **İngilizce dil desteği:** Arayüz, hata mesajları, bildirimler, tepsi menüsü ve kurulum sihirbazı Türkçe ve İngilizce. Ayarlar > Dil / Language'dan "Otomatik" (Windows'un diline uyar; Türkçe değilse İngilizce), "Türkçe" ya da "English" seç. Değişince uygulama kendini yeniler. Video ve kanal adları gibi senin verilerin çevrilmez. Kurulum sihirbazı da Windows'un diline göre açılır.
- **Gece / gündüz modu:** Üst çubuktaki ay/güneş düğmesi ya da Ctrl+T ile tema değişir. Ayarlar > Görünüm'de Gece, Gündüz ve Sistem (Windows'u izler) seçenekleri var. Seçim hatırlanır; pencere seçtiğin temanın rengiyle açılır.
- **Zamanlanmış indirme:** Kuyruk panelindeki "Zamanla" ile bir saat seç; kuyruk o saatte kendiliğinden başlar (saat geçmişse ertesi gün). Uygulama kapanıp açılsa da zamanlama korunur. "Kaldır" ile iptal edilir.
- **Kanal takibi:** Kanal tarayıcıdaki "Takip et" düğmesiyle ya da Ayarlar > Kanal takibi'nden en fazla 10 Kick kanalı takip et. Her 20 dakikada bir yeni klip aranır; bulunursa bildirim gelir, tıklayınca kanal açılır. İlk eklemede mevcut klipler için bildirim gelmez. Bildirimler kapalıysa takip de bildirim göstermez.
- **Kuyruğu dışa / içe aktarma:** Bekleyen, duraklatılmış ve hatalı indirmeler `.json` dosyasına kaydedilir; başka zaman ya da başka bilgisayarda içe aktarılır. Yalnızca geçerli kayıtlar alınır, kuyrukta zaten olanlar tekrar eklenmez.
- **Geçmişte "Oynat":** İndirilen dosya tek tıkla varsayılan oynatıcıda açılır (yalnızca geçmişte kayıtlı video ve ses dosyaları).
- **Ctrl+T:** Temayı değiştirir.

### İyileştirmeler
- **Kurulum dili seçimi:** Kurulum başlarken English / Türkçe seçilir; sihirbaz seçilen dilde açılır.
- **Hareketli sol alt köşe:** Süzülen kırmızı çizgiler, nefes alan logo parıltısı, PREMIUM yazısında ışık geçişi. "Animasyonları azalt" açıksa hareket durur.
- Sol menüdeki "Kick İndir" sekmesi "Kick" oldu.
- **Programlar listesi:** Uygulama Windows'un "Yüklü uygulamalar" / "Program ekle kaldır" listesine daha eksiksiz bilgiyle (boyut, sessiz kaldırma, bağlantı) kaydedilir.
- **Yeni logo her yerde:** Masaüstü ve Başlat menüsü kısayolları, uygulama simgesi ve görev çubuğu yeni logoyu kullanır. Kurulum, Windows'un simge önbelleğini de yeniler; eski logo görünmeye devam ederse bilgisayarı yeniden başlatman yeterli.
- Yeni logo ve cilalı arayüz: kartlarda derinlik, ışıltılı ilerleme çubukları, yumuşak sayfa geçişleri (animasyonları azalt ayarı açıksa kapanır).
- Uygulama simgesi, kurulum ekranı ve README görselleri yeni logoya göre güncellendi.

### Bilmen gerekenler
- Dil varsayılanı "Otomatik"tir. Windows'un dili Türkçe değilse uygulama İngilizce açılır; Ayarlar'dan Türkçe'ye çevirebilirsin.
- Dosya adı şablonundaki `{kanal} {başlık} {tarih} {tür}` etiketleri dilden bağımsız çalışır.



---

## v1.18.0 (English) — Major update
This release contains everything since 1.14.0; the versions in between (1.15–1.17) were never published separately.

- **"What's new" window:** when an update is found the changes are listed on screen with "Update now" or "Later". It opens once per version and can be reopened from the update bar. Note: this works from 1.18.0 on; apps on 1.17.0 or older do not show it when updating to 1.18.0.
- **Splash screen:** a short branded splash (logo, "VOID PREMIUM", animated loading bar) is shown while the app starts and closes by itself when the main window is ready. It is not shown for hidden (tray) starts.

---



### New
- **English language support:** The interface, error messages, notifications, tray menu and installer are available in Turkish and English. Choose Settings > Language: "Auto" (follows Windows; English if Windows is not Turkish), "Türkçe" or "English". The app reloads when you change it. Your own data, such as video and channel names, is not translated. The installer also opens in your Windows language.
- **Day / night mode:** Switch themes with the moon/sun button in the top bar or Ctrl+T. Settings > Appearance offers Night, Day and System (follows Windows). Your choice is remembered.
- **Scheduled downloads:** Pick a time with "Schedule" in the queue panel and the queue starts by itself (next day if the time has passed). It survives restarts; "Remove" cancels it.
- **Channel following:** Follow up to 10 Kick channels from the channel browser or Settings. New clips are checked every 20 minutes and you get a notification; clicking it opens the channel. Existing clips do not trigger notifications when you first add a channel.
- **Queue export / import:** Save pending, paused and failed downloads to a `.json` file and import them later or on another computer. Only valid entries are accepted and duplicates are skipped.
- **Play from history:** Open a downloaded file in your default player with one click.

### Also
- The new logo is used everywhere (desktop/Start menu shortcuts, app and taskbar icon); the installer refreshes the Windows icon cache.
- The installer asks for its language (English / Türkçe) at the start.
- The bottom-left corner of the sidebar is animated (turned off when Windows "reduce animations" is on). The "Kick İndir" tab is now just "Kick".

### Notes
- The language default is "Auto". If Windows is not set to Turkish the app starts in English; switch back in Settings.



---

## v1.14.0
- **Yeni logo:** 2x2 VOID işareti yenilendi: parlayan kırmızı V, metalik beyaz harfler, cam gibi çerçeve ve alt kenarda kırmızı ışık. Uygulama simgesi, görev çubuğu, masaüstü kısayolu, kurulum ekranı görselleri ve README görselleri güncellendi.
- **Arayüz cilası:** Kartlar ve istatistik kutuları hafif derinlik kazandı, üzerine gelince yükselip kırmızı parıldıyor. İlerleme çubukları ışıltılı, ana düğme daha belirgin, odaklanma halkaları yumuşak, kaydırma çubukları ince ve koyu. Sayfa geçişlerinde kısa bir yumuşak giriş var (animasyonları azalt ayarı açıksa kapanır).
- İşlevlerde değişiklik yok; yalnızca görünüm.

## v1.13.0
- **YouTube oynatma listesi:** `youtube.com/playlist?list=…` bağlantısını yapıştır; videolar listelenir, istediklerini seçersin. Seçilenler sırayla indirilir (MP4 ya da yalnızca ses, üst kalite sınırı seçilebilir). Biri indirilemezse diğerleri sürer; "İptal" ile durdurabilirsin. Özel ve silinmiş videolar otomatik atlanır.
- **YouTube altyazı:** Videoda altyazı varsa "Altyazı da indir (.srt)" seçeneği çıkar. Dil listesinde elle yazılmış altyazılar öne gelir, otomatik olanlar yalnızca videonun kendi dili, Türkçe ve İngilizce için sunulur. İstersen altyazıyı MP4'ün içine ayrı iz olarak gömer (görüntü ve ses yeniden kodlanmaz). Altyazı alınamazsa video yine kaydedilir, sebebi yazılır.
- **Hız sınırı YouTube'da da çalışır:** Ayarlar'daki MB/sn sınırı YouTube indirmelerine de uygulanır.
- **Görev çubuğunda ilerleme:** İndirirken Windows görev çubuğu simgesinde yüzde görünür. Tepsi simgesinin üzerine gelince "N indirme sürüyor" yazar; tepsi menüsüne "İndirme klasörünü aç" eklendi.
- **Bildirim sesi ayarı:** İndirme bildirimi sessiz gelsin istersen Ayarlar'dan kapatabilirsin (varsayılan açık, eskisi gibi).
- **Geçmiş temizliği:** Ayarlar > Veriler'e "Eski kayıtları sil" (30 / 90 / 180 gün / 1 yıl) ve "Geçmişi kendiliğinden temizle" eklendi. İndirilen dosyalara dokunulmaz; otomatik temizleme varsayılan olarak kapalıdır.
- **Dikey kırpma önizlemesi:** "Kırp" modunda kaydırıcıyı oynattıkça önizlemede 9:16 şeridin hangi bölgeyi tutacağı çerçeveyle canlı görünür.
- **Güncelleme çubuğu:** Yeni sürümün notu, indirme yüzdesi ya da "kuruluma hazır" durumunda da görünür kalır.
- **Pano:** Panoya kopyalanan oynatma listesi bağlantıları da algılanır.
- **Düzeltmeler:** Geçmişteki Tümü / Kick / YouTube filtresinde seçili düğme belli olmuyordu, düzeltildi. Hakkında ekranı ve kurulum dosyası artık "Tüm hakları saklıdır" diyor (eski MIT ibaresi kaldırıldı).
- **Lisans:** 1.13.0 ve sonrası, depodaki `LICENSE` ve `EULA.txt` dosyalarına tabidir. 1.12.0 ve öncesi MIT ile yayınlanmıştı.

## v1.12.0
- **Başlangıç ekranı:** Uygulama artık burada açılır. Bağlantıyı yapıştırınca Kick mi YouTube mı olduğunu anlayıp doğru bölüme geçer; kategori kartları (Kick, Kanal Tarayıcı, YouTube, Geçmiş, Ayarlar, Hakkında), özet sayılar (toplam/Kick/YouTube indirme, kuyruk, boş disk) ve son 5 indirme görünür. Eski "Ana Sayfa" artık "Kick İndir". Logoya tıklayınca da buraya dönülür.
- **YouTube geçmişi:** YouTube indirmeleri geçmişe kaydedilir (başlık, kanal, kalite, boyut). Geçmiş sayfasında Tümü / Kick / YouTube filtresi vardır; "Geçmişi temizle" seçili türü siler, indirilen dosyalara dokunmaz. YouTube kaydında "Tekrar indir" videoyu YouTube sekmesinde yeniden açar.
- **Pano ve sürükle-bırak:** YouTube bağlantıları da algılanır; çubuktaki düğme doğru sekmeye götürür.
- **Kısayollar:** Ctrl+1 … Ctrl+7 ile sekmeler arasında geçiş.

## v1.11.1
- **Güncelleme tek tıkla:** Yeni sürüm bulununca kurulum dosyası arka planda kendiliğinden indirilir ve doğrulanır (Ayarlar'dan kapatılabilir). Üstteki çubukta "Şimdi kur" çıkar; basınca GitHub'a gitmeden hemen kurulur. Çubukta artık GitHub'a yönlendiren düğme yok, yalnızca otomatik kurulum başarısız olursa yedek olarak görünür.
- Sürüm kontrolü açılıştan 8 saniye sonra ve her 6 saatte bir yapılır.
- Not: Güncelleme düğmesi v1.11.0 ile geldi; 1.10.0 ve öncesini kullananlar bu sürüme bir kez elle geçer.

## v1.11.0
- **YouTube sekmesi:** YouTube, youtu.be ve Shorts bağlantısından video indir. Kaliteyi (144p'den 4K'ya, kaynakta ne varsa) ve tahmini boyutu görerek seç; MP4 ya da yalnızca ses (MP3). "Uyumlu format" açıkken mümkün olduğunda H.264/AAC seçilir, kapatırsan en yüksek kalite alınır.
  - YouTube için gereken araçlar (yt-dlp ve Deno) ilk kullanımda GitHub'dan indirilir, sağlama toplamı doğrulanır; kurulum dosyası büyümez. yt-dlp haftada bir kendini günceller.
- **Uygulama içinden güncelleme:** Yeni sürüm bildiriminde "Şimdi güncelle" düğmesi gelir. Zip indirilir, sha256 doğrulanır, kurulum otomatik açılır; uyuşmazsa hiçbir şey çalıştırılmaz.

## v1.10.0
- **Dikey videoda kırpma konumu:** "Kırp" modunda artık hangi bölgenin kalacağını sol – orta – sağ kaydırıcısıyla seçersin (eskiden hep ortadan kırpıyordu).
- **GIF çıktısı:** Klip veya VOD'un seçtiğin aralığını (en çok 30 sn) 480 piksel genişlikte GIF olarak kaydeder.
- **Dosya adı şablonu:** Ayarlar'dan `{kanal} {başlık} {tarih} {tür}` parçalarıyla otomatik dosya adını kendin belirlersin.
- **Güncelleme kontrolü:** Açılışta yeni sürüm olup olmadığına bakar, varsa üstte haber verir; Ayarlar'dan kapatılabilir. Hiçbir şey kendiliğinden kurulmaz.
- **Hata raporu:** Ayarlar > Veriler'deki "Raporu kopyala" butonu sürüm, sistem ve son hata kayıtlarını panoya alır. Klasör yolu ve bağlantı içermez.
- **Bildirime tıklayınca:** İndirme bitince gelen bildirime tıklamak dosyayı klasörde seçili açar.
- Ayarlardaki sayı kutusu (hız sınırı) koyu temaya uyduruldu.

## v1.9.4
- Kurulum dosyası küçüldü: yalnızca Türkçe ve İngilizce dil dosyaları pakete dahil (GitHub 100 MB sınırı için).
- Uygulama adı "VOID Premium", yayımcı "VOID Premium", sağ altta kırmızı "LIMITED EDITION" yazısı.
- Durum çubuğunda Kick bağlantısı varsa yeşil nokta, milisaniye gösterimi kaldırıldı.
- Kliplerin ve VOD'ların indirmeden uygulama içinde izlenmesi ("İzle"), küçük resmi olmayan VOD'lar için kare yakalama.
- Kalite listesi düşükten yükseğe sıralı; TikTok / YouTube Shorts için ayrı dikey (9:16) bölüm.
- Panodaki Kick bağlantısını algılama, "en çok izlenen N" filtresi.
