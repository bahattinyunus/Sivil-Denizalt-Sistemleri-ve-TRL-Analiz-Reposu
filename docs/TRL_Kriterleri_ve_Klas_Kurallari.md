# TRL Kriterleri ve Klas Kuralları Analizi

Bu doküman, sivil denizaltı sistemlerinin Teknoloji Hazırlık Seviyelerini (TRL) ve uluslararası klas kuruluşlarının (DNV, ABS, Lloyd's Register) sertifikasyon süreçlerini teknik detaylarıyla inceler.

## 1. TRL Seviyeleri ve Sualtı Mühendisliği Karşılıkları

Sivil denizaltı sektöründe TRL seviyeleri, sadece teorik olgunluğu değil, aynı zamanda basınç dayanımı ve sistem güvenilirliğini de temsil eder.

| TRL | Tanım | Teknik Gereksinimler | Klas Onayı Durumu |
| :--- | :--- | :--- | :--- |
| **1** | Temel İlkelerin Gözlenmesi | Hidrodinamik teoriler, yeni nesil malzeme (grafen, seramik) araştırmaları. | Onay gerekmez. |
| **2** | Teknoloji Konseptinin Formüle Edilmesi | Kavramsal tasarım, CFD (Computational Fluid Dynamics) analizleri. | Onay gerekmez. |
| **3** | Analitik ve Deneysel Kanıt (PoC) | Ölçekli model havuz testleri, kritik alt sistemlerin laboratuvar testleri. | Bilgi amaçlı başvuru. |
| **4** | Laboratuvar Ortamında Doğrulama | Basınç tankı testleri (Hyperbaric testing), otonomi algoritmalarının simülasyonu. | Tasarım onayı başlangıcı. |
| **5** | İlgili Ortamda Doğrulama | Sığ deniz testleri, batarya ve itki sistemlerinin su altı performansı. | Alt sistem sertifikasyonu. |
| **6** | Sistem/Prototip Gösterimi | Tam ölçekli prototipin operasyonel derinliğin %50'sinde testi. | Geçici klas onayı. |
| **7** | Operasyonel Ortamda Sistem Gösterimi | İnsanlı dalış testleri, acil durum kurtarma prosedürleri doğrulaması. | Klas onayı (Full Class). |
| **8** | Sistemin Tamamlanması ve Kalifikasyon | Son kullanıcı eğitimleri, bakım periyotlarının netleşmesi. | Operasyonel lisans. |
| **9** | Operasyonel Başarı | 500+ saat başarılı ticari veya bilimsel görev geçmişi. | Sürekli klas denetimi. |

## 2. Klas Kuruluşları ve Standartlar

Sivil denizaltıların güvenliği, aşağıdaki üç ana kuruluşun belirlediği kurallar çerçevesinde denetlenir:

### A. DNV (Det Norske Veritas)
- **Standart:** DNV-OS-E402
- **Odak:** Özellikle turistik denizaltılarda (Passenger Submersibles) dünya lideridir. Akrilik kürelerin (Acrylic Viewports) tasarımı ve güvenlik katsayıları konusunda en katı kurallara sahiptir.

### B. ABS (American Bureau of Shipping)
- **Standart:** Rules for Building and Classing Underwater Vehicles and Systems
- **Odak:** ABD merkezli projeler ve derin deniz araştırma araçları (DSV). Titanyum gövde yapılarında derin tecrübeye sahiptir.

### C. Lloyd's Register
- **Standart:** Rules and Regulations for the Construction and Classification of Submersibles and Underwater Systems
- **Odak:** Avrupa ve Birleşik Krallık menşeli özel yat altı (Tender) denizaltıları.

## 3. Klasifikasyon Sürecinde Kritik Mühendislik Noktaları

1.  **FOS (Factor of Safety):** İnsanlı sistemlerde basınç gövdesi için FOS genellikle 1.5 ile 4.0 arasında değişir (Malzemeye göre).
2.  **LSS (Life Support Systems):** En az 72 saatlik yedekli oksijen ve CO2 temizleme kapasitesi.
3.  **Haberleşme:** Su yüzeyi ile hem akustik (UWT) hem de görsel haberleşme zorunluluğu.
4.  **Yüzdürülebilirlik:** Güç kaybı durumunda aracın otomatik olarak yüzeye çıkmasını sağlayan "Drop Weight" sistemleri.

---
*Not: Bu repo içindeki tüm analizler, yukarıdaki TRL matrisine göre puanlanmaktadır.*
