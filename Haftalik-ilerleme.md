# 15–17 Aralık 2026 çalışma notu

15 Aralık'ta Docker geliştirme ortamı, özel ağ, kalıcı volume ve PostgreSQL bağlantısı hazırlandı. 16 Aralık'ta C++ komutları, transaction testleri ve GitHub Actions eklendi.

17 Aralık'ta [öğrenci alanları](https://github.com/ibrahimAcar20/System-Programing/issues/12) ve [Docker yaşam döngüsü](https://github.com/ibrahimAcar20/System-Programing/issues/13) yönergeyle karşılaştırıldı. Eski kayıtlar korunarak soyad ve e-posta desteği eklendi. Geçici ortamda iki kez başlatma, durdurma ve aynı veriyi yeniden okuma denendi. [İlk doğrulama koşusu](https://github.com/ibrahimAcar20/System-Programing/actions/runs/50061841508) başarılı oldu.

## v1.0 doğrulaması

Altı özellik PR’ı sırasıyla develop dalına alındı. [Sürüm PR’ı](https://github.com/ibrahimAcar20/System-Programing/pull/15) ile main dalına aktarılan dosyalar test edilen b514b1c sürümüyle aynı. [Son main kontrolü](https://github.com/ibrahimAcar20/System-Programing/actions/runs/50114598155) başarılı oldu.

[Kaynak kodu](https://github.com/ibrahimAcar20/System-Programing/tree/v1.0) ve [Docker Hub imajı](Yayin-imaji) ayrı etiketlerle yayımlandı. Git etiketi kaynak dosyalarını, Docker etiketi AMD64 ve ARM64 için çalıştırılabilir imajları seçer. Test edilen imajın sabit kimliği [doğrulama raporunda](https://github.com/ibrahimAcar20/System-Programing/blob/v1.0/docs/DOGRULAMA.md) bulunuyor.
