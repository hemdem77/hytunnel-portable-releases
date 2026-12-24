# HY Tunnel Portable Server

Bu depo HY Tunnel portatif sunucu uygulamasının derlenmiş dağıtımlarını içerir. Proje kaynak kodu, bağlantı ayarları, erişim anahtarları ve sunucu sertifikaları yayımlanmaz.

## Windows

1. [Releases](https://github.com/hemdem77/hytunnel-portable-releases/releases/latest) bölümünden Windows x64 paketini indirin ve çıkarın.
2. `HYTunnel-Portable.exe` uygulamasını açın. Kurulum veya ayrıca .NET yükleme gerekmez.
3. İlk kullanımda **sağ üstteki üç nokta → Ayarlar** bölümünden yöneticinizin verdiği **portatif sunucu sertifikasını** yükleyin. Mevcut kurulumun profili otomatik korunur.
4. **Üç nokta → Ayarlar** bölümünde sunucu adını yazıp kırmızı **Kaydet** düğmesine tıklayın. Ad ana ekranda ve clientların sunucu listesinde görünür. Ana ekrandaki güç düğmesi sunucuyu başlatır/durdurur.
5. İsterseniz **Üç nokta → Ayarlar → Windows ile başlat** seçeneğini işaretleyin. Uygulamanın dosyasını kalıcı bir konumda tutun.

Küçült (−) düğmesi pencereyi görev çubuğuna indirir. Kapat (X) düğmesi pencereyi gizler; sunucu bildirim alanında ve arka planda çalışmaya devam eder. Menüdeki **Çık** sunucuyu durdurur ve uygulamadan çıkar. Çalışırken ad değiştirmek kısa bir yeniden bağlantı başlatır.

Ana ekranda sunucu adı, bağlantı durumu ve bağlı cihaz sayısı gösterilir. Bağlantı açık göstergesi yeşildir. İsim değiştirme, Windows başlangıcı ve sertifika yükleme Ayarlar bölümündedir. Client daveti, sertifika yedekleme, cihaz listesi ve log ekranı yoktur. Uygulama log dosyası tutmaz. Clientlar portatifi ana sunucunun listesinden otomatik bulur; ayrıca davet dosyası gerekmez.

## Windows güncellemeleri

0.4.2 ve sonraki Windows sürümleri açılıştan kısa süre sonra ve uygulama açıkken saatte bir güncellemeleri kontrol eder. **Üç nokta → Güncellemeleri denetle** ile hemen kontrol edebilirsiniz. Güncel sürümde yeşil onay, kurulu sürüm ve son denetim saati gösterilir. Denetleme sırasında yükleme çubuğu görünmez. İlerleme çubuğu, MB ve yüzde yalnız yeni paket indirilirken görünür; pencereyi gizleyip aynı menüden tekrar açabilirsiniz. Bağlantı hatasında aynı ekrandan tekrar deneyebilirsiniz.

Güncellemeler sabit yayıncı imzası, paket boyutu ve SHA-256 ile doğrulanır. Yeni sürüm uygulandıktan sonra sağlık kontrolü yapılır; başarısızlıkta önceki EXE'ye dönülür ve aynı sorunlu sürüm otomatik tekrar denenmez. Sunucu çalışıyorsa güncelleme sırasında kısa bir yeniden bağlantı olur. Profil ve sunucu sertifikası korunur.

**0.4.1 ve daha eski sürümlerde bir kez güncel ZIP'i indirin. Eski portatif arayüzünde üç nokta → Çık ile uygulamayı sonlandırın; ardından yeni EXE'yi açıp güç düğmesine basın.** Pencerenin X düğmesi yalnız arka plana küçültür, eski uygulamadan çıkış için menüdeki Çık kullanılmalıdır. Eski EXE'lere güncelleme özelliği uzaktan eklenemez. Sonraki imzalı güncellemeler uygulama tarafından alınır. Uygulamayı kendi kullanıcınızın yazabildiği kalıcı bir konumda tutun.

## Linux

`linux-x64` ve `linux-arm64` arşivleri [0.4.0 sürümündeki](https://github.com/hemdem77/hytunnel-portable-releases/releases/tag/v0.4.0) arayüzsüz sunucu paketleridir. Arşivdeki yönergeleri ve systemd örneğini kullanın. Bu Windows güncelleme akışı Linux paketlerine uygulanmaz; Linux sunucu paketi 0.4.0 ve manuel dağıtım olarak devam eder.

## Bağlantı ve doğrulama

Doğrudan veri taşıması desteklenir; NAT ve ağ güvenlik duvarı koşulları doğrudan erişimi etkileyebilir. Portatif sunucunun kayıt ve yetkilendirmesi için mevcut HY Tunnel ana sunucusu gerekir.

İndirilen dosyaların SHA-256 değerleri aynı sürümdeki `SHA256SUMS.txt` dosyasındadır. Paketlerde bağlantı sertifikası ve özel anahtar bulunmaz; bunları yöneticinizden ayrı alın. Üçüncü taraf lisansları `THIRD-PARTY-NOTICES.txt` dosyasındadır.

