![Sivil Denizaltı Analiz Banner](assets/banner.png)

# 🌊 Sivil Denizaltı Sistemleri & Teknoloji Hazırlık (TRL) Analiz Reposu

Bu repo, küresel sivil denizaltı endüstrisinin teknolojik haritasını çıkarmak, mevcut modelleri asimetrik mühendislik perspektifiyle analiz etmek ve bu sistemlerin **Teknoloji Hazırlık Seviyelerini (TRL)** standartlaştırmak amacıyla oluşturulmuş bir "Mühendislik İstihbarat" merkezidir.

Geleneksel denizaltı sektörünün yüksek maliyetli ve kapalı devre ekosistemlerini; **Edge-AI**, **ROS2**, **Otonom Navigasyon** ve **LCHI (Low-Cost High-Impact)** stratejileriyle hibritleyen bir vizyonu temsil eder.

---

## 🎯 Vizyon ve Mühendislik Manifestosu

Su altı teknolojileri, havacılık ve uzay sanayisinden sonra mühendisliğin en zorlu sınırıdır. Bu depoda hedefimiz:
*   **Donanım Bağımlılığını Azaltmak:** Pahalı akustik sistemler (DVL, USBL) yerine yazılım tabanlı zeka (Visual Odometry, SLAM) geliştirmek.
*   **Demokratikleştirme:** Blue Robotics gibi açık kaynaklı platformları, Triton seviyesindeki devlerin güvenlik protokolleriyle harmanlamak.
*   **Sektörel Şeffaflık:** Markaların pazarlama dökümanlarının arkasındaki gerçek TRL seviyelerini ve mimari zayıflıkları (Single Point of Failure) ortaya koymak.
*   **Veri Odaklı Analiz:** OSINT ve tersine mühendislik metodolojileriyle su altı araçlarının operasyonel limitlerini doğrulamak.

---

## 📂 Repo Hiyerarşisi

```text
sivil-denizalti-trl/
├── docs/
│   ├── TRL_Kriterleri_ve_Klas_Kurallari.md  (DNV, ABS, Lloyd's Standartları)
│   ├── LCHI_Mühendislik_Manifestosu.md      (Maliyet-Etki Stratejileri)
│   └── Sualtı_Haberlesme_Protokolleri.md    (Acoustic vs. Optical)
├── modeller/
│   ├── 01_Luks_ve_Rekreasyonel/             (U-Boat Worx, Triton, DeepFlight)
│   ├── 02_Kitlesel_Turizm/                  (Atlantis, Silvercrest, Mobimar)
│   ├── 03_Bilimsel_ve_Ekstrem/               (Nuytco, Triton SPD, JSC Malakhit)
│   ├── 04_Ozel_Gorev_ve_Hibrit/             (SEAmagine, GSE Trieste, Ortega)
│   ├── 05_Acik_Kaynak_ve_Disruptive/        (Blue Robotics, Tethys, OpenROV)
├── otonomi_ve_yazilim/
│   ├── ROS2_Marine_Stack/                   (Navigasyon Dömleri)
│   ├── Edge_AI_Gorsel_Algilama/             (YOLOv8-Marine, TensorRT)
│   └── Sensor_Fusion_Algoritmalari.md       (IMU + Pressure + Vision)
└── README.md
```

---

## 🏢 Sektörel Klasifikasyon ve Dünya Devleri

Sektördeki oyuncuları operasyonel kabiliyetlerine ve mühendislik felsefelerine göre 5 ana kategoride inceliyoruz:

### 💎 1. Ultra-Lüks ve Rekreasyonel Devler (The Aesthetics)
Bu grup, panoramik görüş açısı ve kullanıcı deneyimini (UX) merkeze alır.
* **U-Boat Worx (Hollanda):** Sektörün en geniş model gamına sahip lideri. *Odak:* "Super Sub" ile yüksek su altı hızı.
* **Triton Submarines (ABD):** Akrilik küre teknolojisinin zirvesi. *Odak:* 11.000 metreye inebilen "Limiting Factor".
* **DeepFlight (İngiltere/ABD):** Hidrodinamik kanatlı uçuş konsepti. *Odak:* Pozitif yüzerlilikle güvenli dalış.

### 🚢 2. Endüstriyel ve Kitlesel Turizm (The Carriers)
Aynı anda onlarca yolcuyu güvenle taşıyan "Ağır Sıklet" sistemler.
* **Atlantis Submarines (Kanada):** 60+ yolcu kapasitesiyle ticari operasyonların standardı.
* **Mobimar (Finlandiya):** Kuzey denizi standartlarında yüksek dayanımlı turistik platformlar.

### 🔬 3. Bilimsel Araştırma ve Ekstrem Derinlik (The Explorers)
Malzeme biliminin (Titanyum, Seramik, Kalın Akrilik) sınırlarını zorlayanlar.
* **Nuytco Research:** Graham Hawkes ekolü, tek kişilik atmosferik dalış giysileri ve DeepWorker serisi.
* **JSC Malakhit (Rusya):** Nükleer dışı sivil araştırma denizaltılarında derinlik rekorları.

### 🛠 4. Niş Mühendislik ve Özel Görevler (The Specialists)
Butik çözümler ve hibrit (Askeri/Sivil) mimariler.
* **SEAmagine:** Bilimsel manipülatör kollar ve sensör entegrasyonu.
* **GSE Trieste:** Toroidal gövde yapıları ve özel itki sistemleri.

### ⚡ 5. Demokratik ve Disruptive Platformlar (The Playground)
Maliyetleri 1/100 oranına düşüren otonomi odaklı girişimler.
* **Blue Robotics (ABD):** Su altı robotik dünyasının "Arduino"su. LCHI stratejimizin ana referansı.
* **Tethys Robotics:** Mikro-ROV ve dar alan navigasyonunda AI lideri.

---

## 📊 Teknoloji Hazırlık Seviyesi (TRL) Matrisi

Repoda kullanılan TRL puanlama sistemi, su altı dinamiklerine uyarlanmış NASA standartlarıdır:

| TRL | Safha | Sivil Denizaltı Betimlemesi | Kritik Milestone |
| :--- | :--- | :--- | :--- |
| **1-3** | **Teorik/PoC** | Malzeme analizleri, CFD simülasyonları. | Tasarımın Fizibilitesi |
| **4-5** | **Validasyon** | Test havuzlarında çalışan kontrol kartları. | Laboratuvar Doğrulaması |
| **6** | **Prototip** | Gerçek basınç altında insansız sistem testi. | Çevresel Testler |
| **7-8** | **Kalifikasyon** | İnsanlı dalış testleri, Klas (DNV/ABS) onayı. | Sertifikasyon Süreci |
| **9** | **Operasyonel** | 500+ saatlik başarılı ticari/bilimsel görev. | Sektörel Güvenilirlik |

---

## 💡 LCHI Stratejik Bileşenleri: "Suyun Altında Akıllı Tasarruf"

LCHI (Low-Cost High-Impact) yaklaşımımız, pahalı donanım yerine akıllı yazılımı koyarak şu dönüşümleri hedefler:

1.  **DVL Yerine VIO:** 50.000$'lık Doppler Velocity Log yerine, aşağı bakan kameralar ve Edge-AI ile görsel odometri kullanımı.
2.  **Akrilik Küre Optimizasyonu:** Cam yerine yüksek dayanımlı polimerlerin optik ve basınç karakteristiklerinin analizi.
3.  **Bulut Tabanlı Dijital İkiz:** Su altı aracının tüm sensör verilerini yüzeye taşıyarak gerçek zamanlı dijital ikiz üzerinden analiz.

---

## 🚀 Yol Haritası (Roadmap)

- [x] **Faz 1: Veri Toplama ve Klasifikasyon:** Sektörel oyuncuların ve TRL kriterlerinin belirlenmesi.
- [/] **Faz 2: Teknik Derinleşme:** Haberleşme protokolleri ve sensör füzyon algoritmalarının dokümantasyonu.
- [ ] **Faz 3: Simülasyon Ortamı:** Gazebo/Ignition üzerinde LCHI odaklı bir denizaltı modelinin oluşturulması.
- [ ] **Faz 4: Edge-AI Entegrasyonu:** Jetson platformunda çalışan su altı nesne tespit modelinin yayını.

---

## 🤝 Kurulum ve Katkı Sağlama

```bash
git clone https://github.com/arch-yunus/Sivil-Denizalt-Sistemleri-ve-TRL-Analiz-Reposu.git
cd Sivil-Denizalt-Sistemleri-ve-TRL-Analiz-Reposu
```

**Katkı Sağlayabileceğiniz Alanlar:**
*   🌊 **Navigasyon:** ROS2 Nav2 stack'inin su altı akustiğine entegrasyonu.
*   📸 **Görüntü İşleme:** Gerçek zamanlı su altı renk düzeltme algoritmaları.
*   📐 **Mekanik:** LCHI odaklı basınç kabini tasarımları ve malzeme analizleri.

---

*"Mesele sadece derine inmek değil, oraya zekayı götürmektir."*

```text
© 2024 Sivil Denizaltı Analiz Merkezi - Engineering Intelligence for the Deep.
```

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<h3>🌊 Sivil Denizaltı Sistemleri &amp; Teknoloji Hazırlık (TRL) Analiz Reposu — YAPAY ZEKA</h3>

<p>
  <i>Akıllı sistemler, veri ve geleceğin teknolojileri için geliştirilen öncü çalışma.</i>
</p>

<p>
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-0B1F3A?style=for-the-badge" alt="Arat Dynamics Engineering" />
  </a>
  <a href="https://github.com/bahattinyunus/Sivil-Denizalt-Sistemleri-ve-TRL-Analiz-Reposu#readme">
    <img src="https://img.shields.io/badge/PROJECT%20FOCUS-YAPAY%20ZEKA-C8102E?style=for-the-badge" alt="PROJECT FOCUS: YAPAY ZEKA" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/OPEN_SOURCE-ARAT_DYNAMICS-1E293B?style=for-the-badge" alt="Open source by Arat Dynamics" />
  </a>
</p>

<p>
  <strong>Building What Comes Next</strong><br/>
  <sub>Tasarım &amp; Mühendislik: <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> &nbsp;·&nbsp; <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a></sub>
</p>

<p>
  <sub><a href="https://github.com/bahattinyunus/Sivil-Denizalt-Sistemleri-ve-TRL-Analiz-Reposu#readme">↑ Başa Dön</a></sub>
</p>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
