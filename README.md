# Adımım — tarayıcı sürümü

## Kullanım
Bu klasör statik bir web uygulamasıdır. Android Chrome'da sensör erişimi için **HTTPS** üzerinden yayınlanmalıdır.

1. Bu klasörün içeriğini HTTPS destekleyen bir statik site barındırıcısına yükleyin.
2. Oluşan HTTPS adresini Android telefonda Chrome ile açın.
3. Chrome menüsünden **Ana ekrana ekle** veya **Uygulamayı yükle** seçeneğini seçin.
4. Uygulamayı ana ekrandaki Adımım simgesinden açın.

## Önemli sınır
Tarayıcı tabanlı hareket sayımı yaklaşık bir tahmindir; gerçek donanım adım sayacı değildir. Sayfa arka plana alındığında, ekran kilitlendiğinde veya tarayıcı kapandığında sensör olayları durabilir. Günlük hedef, elle adım ekleme ve geçmiş cihazın tarayıcı depolamasında saklanır. Tarayıcı verileri temizlenirse bu kayıtlar silinebilir.

Mesafe, adım başına 0,7 metre varsayımıyla yaklaşık hesaplanır. Gerçek adım sayımı ve arka planda çalışma için yerel Android APK daha uygundur.
