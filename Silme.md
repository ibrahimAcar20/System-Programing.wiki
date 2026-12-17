# Onaylı silme

Önce [örnek öğrenci](Ogrenci-ekleme) adımını uygulayın. Yalnızca size ait deneme kaydıyla çalışın.

Önce onaysız komutu deneyin. Çıkış kodu `2` olur ve kayıt korunur.

```bash
./scripts/sis.sh delete 00942
echo $?
```

Sadece bu demoda oluşturduğunuz kaydı silmek istiyorsanız numarayı doğrulayıp çalıştırın.

```bash
./scripts/sis.sh delete 00942 --confirm
./scripts/sis.sh list
```

[Wiki ana sayfası](Home)
