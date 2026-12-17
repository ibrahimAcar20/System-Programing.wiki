# Kayıt ekleme ve listeleme

Önce `./scripts/sis.sh list` ile **00942** numarasının boş olduğunu kontrol edin. Doluysa demo boyunca tüm adımlarda farklı bir boş numara kullanın. Yalnızca bu demo için eklediğiniz kaydı değiştirin.

```bash
./scripts/sis.sh add 00942 Deniz Kaya "Bilgisayar Mühendisliği" deniz@example.org
./scripts/sis.sh list
```

Numara 1–12 rakamdan oluşur. Baştaki sıfırlar korunur. E-posta için deniz@example.org biçimini kullanın. Ad, soyad ve bölüm 1–100 karakter olmalı, yalnızca boşluk içermemelidir. Birden fazla kelimeyi çift tırnak içine alın. Liste numaraya göre metin sırasındadır.

[Wiki ana sayfası](Home)
