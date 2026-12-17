# Yayın imajını yerelde doğrulama

```bash
./scripts/push.sh --check
docker run --rm --network none sis-release:check --help
```

Bu komutlar imajı yüklemez. Varsayılan ayarlarla, çalışan veritabanındaki kayıtları yayın imajından okumak için aşağıdaki komutu kullanın. Dosyanın sahibi olan normal kullanıcı hesabıyla çalıştırın.

```bash
docker run --rm --network sis-net --user "$(id -u):$(id -g)" \
  --mount "type=bind,src=$HOME/.config/sis/sis-data.password,dst=/run/secrets/sis_password,readonly" \
  -e PGHOST=sis-db -e PGDATABASE=sis -e PGUSER=sis_admin -e PGCONNECT_TIMEOUT=5 \
  sis-release:check list
```

[Wiki ana sayfası](Home)
