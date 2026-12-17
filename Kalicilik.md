# Kalıcılık ve işlem güvenliği

Önce [örnek öğrenci](Ogrenci-ekleme) adımını uygulayın. Yalnızca size ait deneme kaydıyla çalışın.

Bu adım iki container'ı kısa süreliğine durdurur. Devam eden başka bir işlem yokken uygulayın.

```bash
./scripts/stop.sh
./scripts/start.sh
./scripts/sis.sh list
./scripts/sis.sh test
```

Önce [güncelleme](Guncelleme) adımını uyguladıysanız yeni bölüm listede görünmeli. CTest çıktısında `rollback` dahil 10 testin geçtiğini kontrol edin. PostgreSQL testleri oturuma özel geçici tablolar kullanır.

**Sunum sorusu:** İki öğrenci tek işlemde kaydedilirken ikinci kayıt başarısız olursa ilk kayıt ne olur?

**Örnek cevap:** Rollback testinde önce yeni bir numara, ardından zaten var olan bir numara eklenir. İkinci ekleme hata verince işlem nesnesi commit çağrılmadan kapanır. PostgreSQL ilk eklemeyi de geri alır. Test, yeni bir sorguyla yalnızca başlangıçtaki kaydın kaldığını kontrol eder. Ayrı CLI çağrıları ise ayrı işlemlerdir.

[Wiki ana sayfası](Home)
