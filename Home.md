# SIS — Öğrenci Bilgi Sistemi

C++17 komut satırı uygulaması öğrenci numarasını, adı, soyadı, bölümü ve e-postayı PostgreSQL'de saklar. Geliştirme ortamında sis-app ve sis-db ayrı container'larda çalışır. Birbirlerine sis-net ağı üzerinden ulaşırlar. Veriler sis-data volume'unda tutulur.

## Başlangıç

1. [Gereksinimler ve kurulum](Gereksinimler)
2. [Ayarlar ve kalıcılık](Ayarlar)
3. [Günlük kullanım](Gunluk-kullanim)

## Uygulamalı demo

Aşağıdaki sırayı izleyin. 00942 numarası zaten kayıtlıysa tüm örneklerde başka bir boş numara kullanın.

1. [Öğrenci ekleme](Ogrenci-ekleme)
2. [Mükerrer numara ve güncelleme](Guncelleme)
3. [Yeniden başlatma ve rollback](Kalicilik)
4. [Onaylı silme](Silme)
5. [Çıkış kodları ve sorun giderme](Sorun-giderme)

## Dağıtım

- [Yerel imaj kontrolü](Yayin-imaji)
- [Yetkili yayın adımları](Yayin-sureci)
- [Doğrulanmış CI çalışması](https://github.com/ibrahimAcar20/System-Programing/actions/runs/49859891770)
- [Kaynak sürümü](https://github.com/ibrahimAcar20/System-Programing/tree/e5f6841)

[Haftalık ilerleme ve güncel geliştirme dalı](Haftalik-ilerleme)
