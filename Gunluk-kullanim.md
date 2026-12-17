# Günlük kullanım

- Kaynak değişince `./scripts/sis.sh build` ile yeniden derleyin.
- `./scripts/stop.sh` container'ları ve ağı kaldırır. Geçici dosyalar kaybolur. `./scripts/start.sh` aynı volume ile yeni container’lar oluşturur.
- `./scripts/reset.sh --recreate` iki container'ı kaldırıp yeniden oluşturur. **Container içindeki geçici dosyalar silinir.** Veritabanı volume'u korunur. Derleme ve tablo hazırlığı otomatik yapılır.
- **Kalıcı veri kaybı riski.** `reset.sh --purge VOLUME_ADI` yalnızca yapılandırmadaki volume adını aynen onayladığınızda veritabanını da siler. Demo sırasında kullanmayın.
- Dockerfile içindeki geliştirme bağımlılıkları değişirse önce `docker build --target development -t sis-dev:local .` çalıştırın. Yeni imajın mevcut container'a uygulanması için yeniden oluşturma gerekir.

[Wiki ana sayfası](Home)
