# Gözde İş Yeri Yönetimi — Android güncelleme kanalı

Bu depo Android uygulamasının **sürüm bildirimleri** için hazırlanmıştır.

## Sabit güncelleme adresi
`https://raw.githubusercontent.com/smftr/Gozde-Work/main/release.json`

**Önemli:** Depo şu anda **private**. Kimlik doğrulamasız Android uygulaması özel depodaki raw dosyayı okuyamaz. Bildirimlerin çalışabilmesi için ya bu depoyu public yapmak ya da yalnızca güncelleme manifestini ve APK'yı yayımlayan ayrı bir herkese açık depo/HTTPS adresi kullanmak gerekir. Gizli kaynak kodlarını ve müşteri bilgilerini herkese açık yapmayın.

## Yayın adımları
1. Flutter ile Android APK'yı derleyin; cihazda kurulum ve uygulama verilerinin korunmasını test edin.
2. APK'yı GitHub Releases üzerinden gerçek bir HTTPS indirme bağlantısına yayımlayın. Release dosyaları erişilebilir olmalıdır.
3. `release.example.json` dosyasını esas alarak `release.json` oluşturun veya güncelleyin. `build` sayısı **kurulu uygulamanın build numarasından büyük** olmalı; `url` gerçek, indirilebilir bir APK'ya gitmelidir.
4. Android'de uygulamayı açın; **Android güncellemeleri → Şimdi kontrol et** ile denetleyin. Bildirimler uygulama açıkken veya yeniden açılınca görünür; uygulama kapalıyken anlık push bildirimi henüz yoktur.

ChatGPT sohbetinde yeni ZIP oluşturmak tek başına otomatik bildirim başlatmaz. İlgili sürümün APK'sı ve release.json ayrıca yayımlanmalıdır.

## Güvenlik
Yönetici kullanıcıları, firma/kayıt verileri, özel anahtarlar veya yedekleri bu depoya koymayın. Otomatik APK kurulumuna izin verilmez: kullanıcı onayıyla indirme bağlantısı açılır.
