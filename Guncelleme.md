# Hata ve güncelleme

Önce [örnek öğrenci](Ogrenci-ekleme) adımını uygulayın. Yalnızca size ait deneme kaydıyla çalışın.

Aynı numarayı tekrar eklemeyi deneyin. İlk komutun hata vermesi beklenir. `echo $?` son komutun çıkış kodunu gösterir.

```bash
./scripts/sis.sh add 00942 "Başka Öğrenci" "Fizik"
echo $?
```

Beklenen kod `4`. Mevcut öğrencinin adı değişmez. Güncelleme için numarayı koruyarak hem adı hem bölümü verin.

```bash
./scripts/sis.sh update 00942 "Deniz Kaya" "Yazılım Mühendisliği"
./scripts/sis.sh list
```

[Wiki ana sayfası](Home)
