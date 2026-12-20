

https://github.com/user-attachments/assets/9633be01-db39-488c-a5e0-f0ea76f51785



https://github.com/user-attachments/assets/fda76c58-7401-4a65-987c-208d35514486

# Live SOC / Incident Response Crisis Coach

Gerçek zamanlı sesli ve kameralı çalışan, aktif siber güvenlik olaylarında (DDoS, şüpheli outbound trafik, ransomware vb.) analisti adım adım yönlendiren bir SOC kriz koçu prototipi.

> **Not:** Güvenlik ve maliyet nedeniyle canlı demo kapatılmıştır; yerel kurulum adımları ve demo kaydı bu repoda paylaşılmıştır.

## Demo

![Demo Ekran Görüntüsü](docs/demo.png)
<!-- Veya GitHub Edit ekranına MP4 videoyu sürükleyip bırakarak oluşan linki buraya ekleyebilirsin. -->

## Öne Çıkan Özellikler ve Araçlar

Asistan, konuşma ve kamera akışı sırasında arka planda aşağıdaki araçları (tools) otomatik olarak orkestre eder:

* **`set_severity(level, reason)`:** Olay şiddetini `SEV1`–`SEV4` arasında belirler ve günceller.
* **`record_ioc(indicator, kind, note)`:** Şüpheli IP, domain, hash, URL veya hesapları IOC olarak kaydeder.
* **`set_timer(minutes, label)`:** Paket yakalama (pcap), gözlem ve SLA süreleri için sayaç başlatır; süre dolduğunda otomatik devreye girer.
* **Post-Mortem Raporu:** Oturum sonunda **Rapor İndir (.md)** butonuyla olay günlüğünü Markdown formatında dışa aktarır.

## Proje Yapısı

| Yol | Açıklama |
| :--- | :--- |
| `sous_chef/` | Ajan mantığı (`agent.py`) ve özel SOC araçları (`tools.py`) |
| `server/` | FastAPI WebSocket sunucusu ve koyu temalı web arayüzü (`index.html`, `style.css`) |
| `lab/` | Kurulum, Cloud Run deploy ve temizlik betikleri (`setup.sh`, `cleanup.sh`) |

## Teknoloji Yığını

Google ADK (Python) · Gemini Live API (`gemini-3.8-live` / Vertex AI) · FastAPI · WebSockets · Google Cloud Run

## Yerel Kurulum

```bash
git clone [https://github.com/yavuzs-cakmak/live-soc-crisis-coach.git](https://github.com/yavuzs-cakmak/live-soc-crisis-coach.git)
cd live-soc-crisis-coach

# Bağımlılıkları kur ve sunucuyu başlat (Google Cloud / Vertex AI kimliği ile)
uv sync
uv run uvicorn server.main:app --port 8080
```

> Öneriler yalnızca müdahale rehberidir; kritik izolasyon ve erişim kararlarını ekibinle doğrula. İşiniz bittiğinde bulut kaynaklarını `./lab/cleanup.sh` ile temizleyebilirsiniz.

---
*Bu proje, Virtual DevFest Türkiye kapsamında düzenlenen [Build a Voice Cooking Assistant with ADK](https://github.com/omarcevi/voice-cooking-assistant) workshop şablonundan uyarlanarak geliştirilmiştir.*
