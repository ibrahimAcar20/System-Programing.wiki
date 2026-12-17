# Gereksinimler

- Linux veya macOS üzerinde Bash, Git, OpenSSL, tar (`--no-xattrs` desteğiyle) ve Docker CLI.
- Çalışan Docker Desktop ya da Docker Engine ve yerel Docker erişimi.
- İlk derleme için internet. CMake, g++ ve libpqxx geliştirme imajına kurulur. Betikleri denetlemek için ayrıca ShellCheck kullanabilirsiniz.

Bu sürümü içeren dalı açın. Proje kökünde `CMakeLists.txt`, `Dockerfile` ve `scripts/sis.sh` bulunmalı. Aşağıdaki komutlar Docker Compose kullanmaz.

```bash
docker version
./scripts/start.sh
./scripts/status.sh
./scripts/sis.sh list
```

`docker version` çıktısında sunucu bilgisi görünmelidir. Durum kontrolünde iki container için `running` ve PostgreSQL için `accepting connections` beklenir. Başlatma betiği veritabanının hazır olmasını bekler ve SQL sorgusuyla bağlantıyı doğrular. Başlatma sırasında uygulama derlenir ve `init` eski kayıtları korur. Eksik soyad ve e-posta alanları güncellenene kadar boş görünür.

[Wiki ana sayfası](Home)
