# Sürüm notları

## v1.17.0
Bu sürüm 1.15 ve 1.16'daki yenilikleri de içerir (ayrı yayınlanmadılar).
- **İngilizce dil desteği:** Arayüz, hata mesajları, bildirimler, tepsi menüsü ve kurulum sihirbazı Türkçe ve İngilizce. Ayarlar > Dil / Language: "Otomatik" (Windows'un diline uyar; Türkçe değilse İngilizce), Türkçe, English. Değişince uygulama kendini yeniler. Video/kanal adları gibi senin verilerin çevrilmez.
- Kurulum sihirbazı Windows'un diline göre açılır (Türkçe / English).
- **Gece / gündüz modu** (1.15): Ay/güneş düğmesi, Ayarlar > Görünüm'de Gece / Gündüz / Sistem, Ctrl+T.
- **Zamanlanmış indirme, kanal takibi, kuyruğu dışa/içe aktarma, geçmişte oynat** (1.16).

## v1.16.0
- **Zamanlanmış indirme:** Kuyruk panelindeki "Zamanla" ile bir saat seç; kuyruk o saatte kendiliğinden başlar (saat geçmişse ertesi gün). Sürerken panelde "Kuyruk … başlayacak" yazar, "Kaldır" ile iptal edilir. Uygulama kapanıp açılsa da zamanlama korunur; bilgisayar uykudan dönerse süre dolmuşsa hemen başlar.
- **Kanal takibi:** Kanal tarayıcıdaki "Takip et" düğmesiyle ya da Ayarlar > Kanal takibi'nden en fazla 10 kanal takip edebilirsin. Her 20 dakikada bir yeni klip aranır; bulunursa bildirim gelir ve tıklayınca kanal açılır. İlk eklemede mevcut klipler için bildirim gelmez. Bildirimler kapalıysa (Ayarlar) takip bildirim göstermez.
- **Kuyruğu dışa / içe aktar:** Bekleyen, duraklatılmış ve hatalı indirmeler `.json` dosyasına kaydedilir; içe aktarırken yalnızca geçerli kayıtlar alınır, zaten kuyrukta olanlar tekrar eklenmez.
- **Geçmişte "Oynat":** İndirilen dosya varsayılan oynatıcıyla açılır (yalnızca geçmişte kayıtlı video/ses dosyaları).
- **Ctrl+T:** Gece / gündüz temasını değiştirir.

## v1.15.0
- **Gece / gündüz modu:** Üst çubuktaki ay/güneş düğmesiyle tek tıkta tema değişir. Ayarlar > Görünüm'de "Gece", "Gündüz" ve "Sistem" (Windows'un ayarını izler) seçenekleri var. Seçim hatırlanır; pencere açılırken de seçtiğin temanın rengiyle açılır. Varsayılan gece olarak kalır, yani mevcut görünüm değişmez.
- README görselleri ve ana ekran logosu yeni logoya göre güncellendi.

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
