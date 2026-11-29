# Gözde İş Yeri Yönetimi — Android güncelleme kanalı

## Aktif sürüm kontrol bağlantısı
https://raw.githubusercontent.com/smftr/Gozde-Work/main/release.json

Bu bağlantı Android uygulamasının sürüm kontrolü içindir. Şu anda `release.json` yalnızca mevcut 1.0.39+40 sürümünü bildiriyor: **yeni bir APK henüz yayımlanmadı**. Sahte güncelleme bildirimi gönderilmez.

## Güvenlik uyarısı
Bu GitHub deposu **PUBLIC** durumundadır. Müşteri kayıtlarını, gerçek yedekleri, giriş bilgilerini, signing keystore/parolasını veya özel tutulacak kaynak kodunu bu depoya yüklemeyin. Kaynak geliştirmelerini ayrı bir PRIVATE depoda yönetin veya bu depoyu private yapmadan otomatik yükleme betiğini kullanmayın.

## Nasıl güncelleme yayımlanır?
1. Flutter Android uygulamasını derleyin ve aynı signing key, applicationId ve yükselen versionCode ile imzalayın.
2. Gerçek Android cihazda mevcut kurulumun üzerine yükleme ve veri koruma testleri yapın.
3. GitHub **Releases** bölümünden APK'yı yayımlayın.
4. `release.json` içindeki `build` (APK versionCode ile aynı), `version`, `notes` ve gerçek APK indirme `url` alanlarını güncelleyin. Yalnızca APK herkese açık ve kurulabilir olduktan sonra yükseltin.
5. Önceki uygulama sürümünde Android Güncellemeleri → Kaydet ve kontrol et adımını uygulayın.

`release.example.json` yalnızca örnektir. Güncelleme bildirimi uygulama açıkken kontrol yoluyla gelir. **Kapalı uygulamaya push bildirim gönderilmez.**

## GitHub Actions
`.github/workflows/android-build.yml` bir build iş akışıdır. Flutter projesinin `gozde/` altında bulunması gerekir. APK build artifact kendi başına herkese açık bir güncelleme indirme bağlantısı değildir. GitHub Actions iş akışının var olması bir Android APK'nın başarıyla derlendiğini kanıtlamaz.
