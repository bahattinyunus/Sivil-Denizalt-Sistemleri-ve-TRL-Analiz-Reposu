# Edge AI ve Görsel Algılama (Underwater Vision)

Sualtı dünyasında görsel algılama, ışığın kırılması, renk sönümlenmesi ve bulanıklık gibi zorluklar nedeniyle ileri seviye yapay zeka teknikleri gerektirir.

## 1. YOLOv8-Marine Modeli

Nesne tespiti (Object Detection) için YOLOv8 mimarisini, su altı veri kümeleriyle (SUIM, Brackish vb.) eğitiyoruz.

*   **Tespit Edilen Nesneler:** İnsan (Dalgıç), Denizaltı, Kablo, Boru Hattı, Deniz Canlıları.
*   **Optimizasyon:** NVIDIA Jetson platformlarında 30+ FPS için TensorRT dönüşümü.

## 2. Görüntü İyileştirme (Color Restoration)

Suyun derinliğine bağlı olarak kırmızı ışık ilk kaybolandır. Görsel algılama algoritmalarının başarısını artırmak için gerçek zamanlı renk restorasyonu uyguluyoruz.

*   **Yöntem:** Dark Channel Prior (DCP) veya GAN tabanlı modeller.
*   **Donanım:** Jetson Orin Nano / Jetson Xavier NX.

## 3. Gerçek Zamanlı Takip (Tracking)

Bir kez tespit edilen nesnenin, kareler arasında takibi (DeepSORT veya ByteTrack) yapılarak denizaltının o nesneye göre konumlanması (Station Keeping) sağlanır.

---
*Gelecek Çalışmalar: Su altı bulanıklığını gerçek zamanlı temizleyen "De-hazing" algoritmalarının Edge cihazlarda optimize edilmesi.*
