# Hata ve güncelleme

Önce [örnek öğrenci](Ogrenci-ekleme) adımını uygulayın. Yalnızca size ait deneme kaydıyla çalışın.

Aynı numarayı tekrar eklemeyi deneyin. İlk komutun hata vermesi beklenir. `echo $?` son komutun çıkış kodunu gösterir.

```bash
./scripts/sis.sh add 00942 Başka Öğrenci Fizik baska@example.org
echo $?
```

Beklenen kod `4`. Mevcut öğrencinin adı değişmez. İlk komut tüm alanları günceller. İkinci komut yalnızca e-postayı değiştirir.

```bash
./scripts/sis.sh update 00942 Deniz Kaya "Yazılım Mühendisliği" deniz@example.org
./scripts/sis.sh update 00942 --email deniz.kaya@example.org
./scripts/sis.sh list
```

[Wiki ana sayfası](Home)
