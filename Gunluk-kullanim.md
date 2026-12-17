# Günlük kullanım

- Kaynak değişince `./scripts/sis.sh build` ile yeniden derleyin.
- `./scripts/stop.sh` ve ardından `./scripts/start.sh` mevcut container'ları kullanır.
- `./scripts/reset.sh --recreate` iki container'ı kaldırıp yeniden oluşturur. **Container içindeki geçici dosyalar silinir.** Veritabanı volume'u korunur. Ardından tekrar derleyin.
- Dockerfile içindeki geliştirme bağımlılıkları değişirse önce `docker build --target development -t sis-dev:local .` çalıştırın. Yeni imajın mevcut container'a uygulanması için yeniden oluşturma gerekir.

[Wiki ana sayfası](Home)
