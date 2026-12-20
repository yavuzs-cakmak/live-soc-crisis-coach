## TR
# Live SOC / Incident Response Crisis Coach

Gerçek zamanlı sesli ve kameralı çalışan, aktif siber güvenlik olaylarında (DDoS, şüpheli outbound trafik, ransomware vb.) analisti adım adım yönlendiren bir SOC kriz koçu prototipi.

> **Not:** Güvenlik ve maliyet nedeniyle canlı demo kapatılmıştır; yerel kurulum adımları ve demo kaydı bu repoda paylaşılmıştır.

## Demo

https://github.com/user-attachments/assets/fda76c58-7401-4a65-987c-208d35514486

## Öne Çıkan Özellikler ve Araçlar

Asistan, konuşma ve kamera akışı sırasında arka planda aşağıdaki araçları otomatik olarak orkestre eder:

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


## EN

# Live SOC / Incident Response Crisis Coach

A real-time voice- and camera-enabled SOC crisis coach prototype that guides analysts step by step during active cybersecurity incidents (DDoS, suspicious outbound traffic, ransomware, etc.).

> **Note:** For security and cost reasons, the live demo has been shut down. Local setup instructions and a demo recording are shared in this repository.

## Demo

https://github.com/user-attachments/assets/fda76c58-7401-4a65-987c-208d35514486

## Key Features & Tools

During voice and camera interactions, the assistant automatically orchestrates the following tools in the background:

- **`set_severity(level, reason)`:** Sets and updates the incident severity level from `SEV1` to `SEV4`.
- **`record_ioc(indicator, kind, note)`:** Logs suspicious IPs, domains, hashes, URLs, or accounts as Indicators of Compromise (IOCs).
- **`set_timer(minutes, label)`:** Starts countdown timers for packet captures (pcap), monitoring, and SLA tracking; automatically follows up when time is up.
- **Post-Mortem Report:** Exports the incident log as a Markdown file at the end of the session via the **Export Report (.md)** button.

## Project Structure

| Path | Description |
| :--- | :--- |
| `sous_chef/` | Agent logic (`agent.py`) and custom SOC tools (`tools.py`) |
| `server/` | FastAPI WebSocket server and dark-themed web UI (`index.html`, `style.css`) |
| `lab/` | Setup, Cloud Run deployment, and cleanup scripts (`setup.sh`, `cleanup.sh`) |

## Tech Stack

Google ADK (Python) · Gemini Live API (`gemini-3.8-live` / Vertex AI) · FastAPI · WebSockets · Google Cloud Run

## Local Setup

```bash
git clone [https://github.com/yavuzs-cakmak/live-soc-crisis-coach.git](https://github.com/yavuzs-cakmak/live-soc-crisis-coach.git)
cd live-soc-crisis-coach


# Install dependencies and start the server (with Google Cloud / Vertex AI credentials)
uv sync
uv run uvicorn server.main:app --port 8080
```

> Recommendations are for response guidance only; always validate critical isolation and access decisions with your team. When you're done, run ./lab/cleanup.sh to remove the cloud resources.
 
---
This project was adapted from [Build a Voice Cooking Assistant with ADK](https://github.com/omarcevi/voice-cooking-assistant) workshop template organized as part of Virtual DevFest Türkiye.
