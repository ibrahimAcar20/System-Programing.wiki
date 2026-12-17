# Sorun giderme

Uygulama günlükleri standart hata akışına UTC zamanıyla yazılır. Örneğin `action=list status=0` listelemenin başarılı olduğunu gösterir. Günlük satırlarında öğrenci adı bulunmaz. Liste çıktısı öğrenci bilgileri içerdiğinden ekran görüntülerinde örnek kayıtlar kullanın.

| Çıkış kodu | Anlamı ve izlenecek yol |
| --- | --- |
| 0 | İşlem başarılı. |
| 2 | Numarayı, alanları, tırnakları ve silme onayını kontrol edin. |
| 3 | Öğrenci bulunamadı. Baştaki sıfırlar dahil numarayı listeden doğrulayın. |
| 4 | Numara kullanımda. Yeni bir numara seçin veya mevcut kaydı güncelleyin. |
| 5 | PostgreSQL bağlantısı kurulamadı. Docker'ı ve `./scripts/status.sh` çıktısını kontrol edin. |
| 6 | SQL hatası. Tablo eksikse `./scripts/sis.sh init` çalıştırın. |
| 7 | Beklenmeyen uygulama hatası. Komutu ve günlükteki işlem adını kontrol edin. |

Bunlar C++ komutlarının kodlarıdır. Bash betikleri, Docker ve CTest kendi hata kodlarını döndürebilir. Derlenmiş program bulunamazsa önce `./scripts/start.sh`, ardından `./scripts/sis.sh build` çalıştırın.

[Wiki ana sayfası](Home)
