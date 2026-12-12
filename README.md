# Denizli Çözüm Masası

**Denizli’de mahalle sorunlarını fotoğraf ve konumla bildirmek ve çözümünü takip etmek için tasarlanmış bir web ve mobil uygulama prototipi.**

Pamukkale Üniversitesi öğrencisi Hasan Şeker tarafından geliştirildi. Proje, vatandaşın bildirimini PostGIS tabanlı akıllı kurallarla doğru belediye ve birime ulaştırmayı; belediye personeli ile saha ekibinin çözüm sürecini aynı kayıt üzerinden şeffaf biçimde takip etmesini amaçlıyor.

**[Animasyonlu tanıtımı izle · 43 saniye · 60 FPS · Full HD](https://lhasanseker.github.io/denizli-cozum-masasi/)**

[![Denizli Çözüm Masası — 60 FPS Full HD animasyonlu tanıtım videosunu izle](docs/kapak.jpg)](https://lhasanseker.github.io/denizli-cozum-masasi/)

Kaldırım hasarı örneği üzerinden bir bildirimin açık/koyu tema arayüzüyle nasıl oluşturulduğunu, Merkezefendi Belediyesi Fen İşleri’ne nasıl yönlendirildiğini, belediye yönetim paneli ile Kanban akışında nasıl izlendiğini ve vatandaşın sonucu nasıl takip ettiğini izleyin.

## Bir bildirim nasıl ilerler?

1. **Vatandaş bildirir.** 12 hazır kategoriden birini seçer (veya kendi yazar), haritada konumu işaretler, fotoğrafını ekler ve yapay zekâ içerik doğrulamasıyla bildirimi gönderir.
2. **Sistem yönlendirir.** PostGIS ilçe sınır geometrileri ve yönlendirme kuralları, sorumlu belediyeyi ve ilgili birimi otomatik belirler.
3. **Ekip çözümü kaydeder.** Belediye personeli talebi yönetim paneli veya Kanban görünümünden inceleyip saha ekibine atar. Saha ekibi yapılan çalışmayı önce/sonra fotoğrafla kaydeder.
4. **Vatandaş sonucu takip eder.** Başvurusunun durumunu giriş yapmadan takip numarasıyla (`DNZ-2026-000005`) görebilir, çözümü onaylayıp puanlayabilir.

## Arayüzden görüntüler

Görüntüler prototipin web ve mobil arayüzünden örnek verilerle alındı.

![Denizli Çözüm Masası ana sayfası ve örnek bildirim akışı](docs/screenshots/ana-sayfa.jpg)

| Belediye yönetim paneli | Mobil görünüm · Koyu tema |
| --- | --- |
| <img src="docs/screenshots/yonetim-paneli.jpg" width="720" alt="Belediye bazında açık başvurular ve saha ekibi iş yükü"> | <img src="docs/screenshots/mobil-web.jpg" width="220" alt="Telefonda bildirim ve takip ekranı"> |
