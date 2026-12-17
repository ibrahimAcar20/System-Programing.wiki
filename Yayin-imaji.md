# Docker Hub imajı

[Docker Hub · ibrahimacr20/sis-project-app](https://hub.docker.com/r/ibrahimacr20/sis-project-app)

`v1.0` ve `latest` etiketleri Linux AMD64 ve ARM64 için yayımlandı. Belirli bir sürümü denemek için aşağıdaki komutları çalıştırın.

```bash
docker pull ibrahimacr20/sis-project-app:v1.0
docker run --rm --network none ibrahimacr20/sis-project-app:v1.0 --help
```

Yardım ekranı veritabanı gerektirmez. Öğrenci işlemlerinden önce proje kökünde `./scripts/start.sh` çalıştırın. Bu adım eski tablolara soyad ve e-posta sütunlarını da ekler.

## Yayın imajını yerelde doğrulama

```bash
./scripts/push.sh --check
docker run --rm --network none sis-release:check --help
```

Bu komutlar imajı yüklemez. Varsayılan ayarlarla, çalışan veritabanındaki kayıtları yayın imajından okumak için aşağıdaki komutu kullanın. Dosyanın sahibi olan normal kullanıcı hesabıyla çalıştırın.

```bash
docker run --rm --network sis-net --user "$(id -u):$(id -g)" \
  --mount "type=bind,src=$HOME/.config/sis/sis-data.password,dst=/run/secrets/sis_password,readonly" \
  -e PGHOST=sis-db -e PGDATABASE=sis -e PGUSER=sis_admin -e PGCONNECT_TIMEOUT=5 \
  ibrahimacr20/sis-project-app:v1.0 list
```

[Wiki ana sayfası](Home)
