# Sualtı Haberleşme Protokolleri: Akustik, Optik ve Kablolu Sistemler

Sualtı dünyasında veri iletimi, elektromanyetik dalgaların (RF) su tarafından hızla sönümlenmesi nedeniyle kara sistemlerinden tamamen farklıdır. Bu doküman, sivil denizaltı sistemlerinde kullanılan temel haberleşme katmanlarını analiz eder.

## 1. Akustik Haberleşme (Acoustic Communication)

En yaygın ve en uzun menzilli haberleşme yöntemidir. Ses dalgalarının su altındaki yayılımını kullanır.

| Özellik | Değer / Durum | Açıklama |
| :--- | :--- | :--- |
| **Menzil** | 1km - 50km+ | Frekansa bağlı olarak değişir. |
| **Bant Genişliği** | 100 bps - 50 kbps | Çok düşüktür, sadece telemetri ve kısa mesajlar için uygundur. |
| **Gecikme (Latency)** | ~1.5 saniye / km | Sesin sudaki hızı (1500 m/s) nedeniyle yüksektir. |
| **TRL Seviyesi** | 9 | Endüstride standartlaşmış teknolojidir. |

**Kritik Protokoller:** JANUS (NATO standardı), LinkQuest, EvoLogics.

## 2. Optik Haberleşme (Optical Communication)

Yüksek hızlı veri transferi için mavi/yeşil lazer veya LED teknolojilerini kullanır.

*   **Avantajları:** 10 Mbps - 1 Gbps arası hızlar. Video akışı için uygundur.
*   **Dezavantajları:** Çok kısa menzil (10m - 100m). Suyun bulanıklığından (Turbidity) doğrudan etkilenir.
*   **Kullanım Senaryosu:** ROV'un denizaltı ile "docking" anında veri boşaltması veya kısa mesafeli sürü operasyonları.

## 3. Kablolu (Tethered) Sistemler

Fiziksel bir bağlantı (Bakır veya Fiber Optik) üzerinden haberleşme.

*   **ROV (Remotely Operated Vehicles):** Sürekli yüksek çözünürlüklü video ve güç aktarımı sağlar.
*   **Güvenlik:** Kopma riski her zaman mevcuttur. LCHI stratejimizde, kablo yönetim sistemlerinin (Tether Management Systems) optimizasyonu kritiktir.

## 4. Akustik vs. RF (Radyo Frekansı)

| Parametre | RF (Havada) | Akustik (Suda) |
| :--- | :--- | :--- |
| **Yayılım Hızı** | 300,000,000 m/s | ~1,500 m/s |
| **Sönümlenme** | Düşük | Yüksek (Frekans arttıkça artar) |
| **Ortam Koşulları** | Hava durumu | Sıcaklık, Tuzluluk, Derinlik (Ses hızı profili) |

## 5. LCHI Haberleşme Vizyonu

Geleceğin düşük maliyetli denizaltı haberleşmesinde aşağıdaki hibrit modelleri test ediyoruz:
1.  **SDR (Software Defined Radio) Tabanlı Akustik:** Standart ses kartları ve DSP algoritmalarıyla düşük maliyetli modem üretimi.
2.  **Görsel Haberleşme:** Işık frekansları (Li-Fi) üzerinden kısa mesafe yüksek hızlı veri takası.
3.  **Akustik Ağa Dayalı Navigasyon:** USBL (Ultra-Short Baseline) sistemlerinin ROS2 ile entegrasyonu.

---
*Mühendislik Notu: Su altında haberleşme bir lüks değil, hayatta kalma protokolüdür.*
