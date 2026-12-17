# Yayın sorumlusu için

İş akışı `main` dalına ulaştığında GitHub Actions değişkenlerine `DOCKERHUB_USERNAME` ve yalnızca depo adını içeren `DOCKERHUB_REPOSITORY` tanımlanır. `DOCKERHUB_TOKEN` GitHub Actions sırrı olarak saklanır. Herkese açık teslim için hedef deponun görünürlüğünü kontrol edin.

Yayın onayından sonra Actions altında SIS CI iş akışını `main` üzerinden elle başlatın. `publish` seçeneğini işaretleyin ve yeni sürüm etiketini girin. `v1.0` zaten iki mimari için yayımlandı. Tek mimarili bir derlemeyle bu etiketin üzerine yazmayın. `v1.0` için hem Actions hem yerel yayın komutu `latest` etiketini de günceller. Hedef `<okul-kullanıcı-adı>/sis-project-app` olmalıdır. Kontroller geçince aynı imaj gönderilir. Başka bir ortamda oturum açmadan sürümlü imajı çekip yardım komutunu doğrulayın. Yerel `push.sh` betiğindeki `--publish` seçeneği de gerçek yükleme yapar.

[Wiki ana sayfası](Home)
