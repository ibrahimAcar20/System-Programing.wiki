# Ayarlar ve kalıcılık

Varsayılanlar için dosya oluşturmanız gerekmez. Özelleştirme gerekiyorsa ilk çalıştırmadan önce `cp -n .env.example .env` ile yerel bir kopya oluşturun. Ayarları her satırda bir `ANAHTAR=değer` olacak şekilde, tırnaksız yazın.

| Ayar | Varsayılan | İşlev |
| --- | --- | --- |
| APP_CONTAINER | sis-app | C++ geliştirme ortamı |
| DB_CONTAINER | sis-db | PostgreSQL sunucusu ve ağ adı |
| DOCKER_NETWORK | sis-net | Özel bridge ağı |
| DB_VOLUME | sis-data | Kalıcı veri alanı |
| POSTGRES_DB | sis | Veritabanı |
| POSTGRES_USER | sis_admin | İlk kurulum kullanıcısı |

`POSTGRES_PASSWORD` alanını boş bırakın. Parola ilk çalıştırmada proje dışında `~/.config/sis/<volume>.password` dosyasına yazılır. Bu dosyayı koruyun, paylaşmayın ve Git'e eklemeyin. Mevcut volume kullanılırken kullanıcı ve veritabanı adlarını değiştirmek eski verileri taşımaz.

[Wiki ana sayfası](Home)
