# HY Tunnel Portable Server

Bu depo HY Tunnel portatif sunucu uygulamasının derlenmiş dağıtımlarını içerir. Proje kaynak kodu, bağlantı ayarları, erişim anahtarları ve sunucu sertifikaları yayımlanmaz.

## Windows

1. [Releases](https://github.com/hemdem77/hytunnel-portable-releases/releases/latest) bölümünden Windows x64 paketini indirin ve çıkarın.
2. `HYTunnel-Portable.exe` uygulamasını açın. Kurulum veya ayrıca .NET yükleme gerekmez.
3. İlk kullanımda sağ üstteki menüden yöneticinizin verdiği **portatif sunucu sertifikasını** yükleyin. Mevcut kurulumun profili otomatik korunur.
4. Sunucu adını yazıp onay işaretine tıklayın. Güç düğmesi sunucuyu başlatır/durdurur. Bu ad clientların sunucu listesinde görünür.
5. İsterseniz **Windows ile başlat** seçeneğini işaretleyin. Uygulamanın dosyasını kalıcı bir konumda tutun.

Pencerenin kapatma düğmesi uygulamayı bildirim alanına küçültür; sunucu arka planda çalışır. Menüdeki **Çık** sunucuyu durdurur ve uygulamadan çıkar. Çalışırken ad değiştirmek kısa bir yeniden bağlantı başlatır.

Arayüzde yalnız bağlantı durumu ve bağlı cihaz sayısı gösterilir. Client daveti, sertifika yedekleme, cihaz listesi ve log ekranı yoktur. Uygulama log dosyası tutmaz. Menüde sunucu sertifikası yükleme ve çıkış bulunur. Clientlar portatifi ana sunucunun listesinden otomatik bulur; ayrıca davet dosyası gerekmez.

## Linux

`linux-x64` ve `linux-arm64` arşivleri arayüzsüz sunucu paketleridir. Arşivdeki yönergeleri ve systemd örneğini kullanın. Bu sürümde kompakt masaüstü arayüzü ve Windows başlangıç seçeneği Windows paketine aittir.

## Bağlantı ve doğrulama

Doğrudan veri taşıması desteklenir; NAT ve ağ güvenlik duvarı koşulları doğrudan erişimi etkileyebilir. Portatif sunucunun kayıt ve yetkilendirmesi için mevcut HY Tunnel ana sunucusu gerekir.

İndirilen dosyaların SHA-256 değerleri aynı sürümdeki `SHA256SUMS.txt` dosyasındadır. Paketlerde bağlantı sertifikası ve özel anahtar bulunmaz; bunları yöneticinizden ayrı alın. Üçüncü taraf lisansları `THIRD-PARTY-NOTICES.txt` dosyasındadır.
