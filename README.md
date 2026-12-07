# C# Desktop Tools

Gömülü sistemlerle bilgisayar arasında köprü kuran C# WinForms uygulamaları.

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![.NET Framework](https://img.shields.io/badge/.NET_Framework-WinForms-512BD4?style=flat-square)
![MQTT](https://img.shields.io/badge/MQTT-M2Mqtt-660066?style=flat-square&logo=mqtt&logoColor=white)

## Projeler

| Klasör | Ne yapıyor |
|---|---|
| [`serial-mqtt-terminal`](serial-mqtt-terminal) | Mikrodenetleyici kartlarıyla seri port üzerinden haberleşen ve MQTT broker'a bağlanan masaüstü aracı |
| [`nutrition-calculator`](nutrition-calculator) | Bazal metabolizma hızı, günlük enerji ihtiyacı ve beden kütle indeksi hesaplayıcı |

## serial-mqtt-terminal

STM32 ve Arduino kartlarımı test ederken kullandığım araç. Bir ana menüden iki ekrana geçiliyor.

**Seri port ekranı**
- Bilgisayara bağlı COM portlarını otomatik listeler, baud rate seçilir
- 8 veri biti, çift parite, 1 stop biti ile bağlanır
- Karttan gelen veriyi `DataReceived` olayıyla okuyup ekrana yazar
- Kullanıcının yazdığı komutu karta gönderir

**MQTT ekranı**
- Broker adresi, kullanıcı adı ve şifre arayüzden girilir; koda yazılmaz
- Bir konuya (topic) abone olup gelen mesajları listeler
- Seçilen konuya mesaj yayınlar
- M2Mqtt kütüphanesi, QoS 1 (en az bir kez teslim)

## nutrition-calculator

Boy, kilo ve aktivite düzeyi girilir; uygulama bazal metabolizma hızını, aktivite katsayısıyla günlük enerji ihtiyacını ve beden kütle indeksini hesaplar. Aktivite düzeyi (çok hafif, hafif, orta) seçilince uygun katsayılar listelenir.

## Çalıştırma

1. İlgili klasördeki `.sln` dosyasını Visual Studio ile açın.
2. serial-mqtt-terminal için **Tools → NuGet Package Manager → Restore** ile M2Mqtt 4.3.0 paketini yükleyin.
3. F5 ile çalıştırın.

Gereksinim: Windows; serial-mqtt-terminal için .NET Framework 4.7.2, nutrition-calculator için 4.8.
