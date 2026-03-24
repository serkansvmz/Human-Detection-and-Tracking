# 🚶‍♂️ Real-Time Human Detection & Tracking with YOLOv8 and DeepSORT
Bu proje, YOLOv8 nesne tespit algoritması ve DeepSORT (Simple Online and Realtime Tracking) algoritmasını kullanarak videolardaki insanları yüksek doğrulukla tespit eder ve her bir kişiye benzersiz bir ID atayarak takip eder. Güvenlik sistemleri, müşteri analitiği ve otonom sistemler için temel bir yapı sunar.

## 🚀 Özellikler
- **Hızlı Tespit:** Ultralytics YOLOv8 (Nano) modeli ile optimize edilmiş performans.

- **Kararlı Takip:** DeepSORT entegrasyonu sayesinde nesne çakışmalarında (occlusion) ID koruması.

- **Otomatik Kayıt:** İşlenen videolar output/ klasörüne yüksek uyumlulukla (.avi / XVID) kaydedilir.

- **Canlı Sayaç:** Ekranın sol üst köşesinde anlık olarak takip edilen toplam insan sayısı gösterilir.

## 🛠️ Kurulum
**1. Depoyu Klonlayın**
   ```bash
   git clone https://github.com/serkansvmz/Human-Detection-and-Tracking.git
   ```
   ```bash
   cd human-detection-tracking
   ```

**2. Gerekli Kütüphaneleri Yükleyin**
   ```bash
   pip install -r requirements.txt
   ```
Eğer requirements.txt oluşturmadıysanız: 
   ```bash
   pip install ultralytics opencv-python deep-sort-realtime
   ```

## 💻 Kullanım
-**Videonuzu test_videos/ klasörüne yerleştirin** (Örn: test_video.mp4).

-**main.py dosyasındaki input_video yolunun doğru olduğundan emin olun.**

-**Uygulamayı çalıştırın:**
   ```bash
   python main.py
   ```
-**Çıkış:** ESC tuşuna basarak işlemi sonlandırabilirsiniz.

-**Sonuç:** İşlenmiş video output/output_tracked.avi yoluna kaydedilecektir.

## 📊 Proje Yapısı
### Plaintext

**human-detection-tracking/**

**├── main.py**             # Ana uygulama ve görüntü işleme döngüsü

**├── test_videos/**        # Giriş video dosyaları (Gitmeyecek)

**├── output/**             # İşlenmiş çıktı videoları (Gitmeyecek)

**├── yolov8n.pt**          # YOLOv8 model ağırlıkları (Otomatik iner)

**├── requirements.txt**    # Bağımlılık listesi

**└── README.md**           # Proje dökümantasyonu

## 🛠️ Kullanılan Teknolojiler
**Python 3.10+**

**OpenCV:** Görüntü işleme ve video I/O işlemleri.

**YOLOv8 (Ultralytics):** Derin öğrenme tabanlı nesne tespiti.

**DeepSORT:** Kalıcı nesne takibi algoritması.

## 📌 Gelecek Planları
[ ] Belirli bir çizgiyi (ROI) geçenleri sayma özelliği.

[ ] NVIDIA CUDA (GPU) desteği ile FPS optimizasyonu.

[ ] Belirli bölgelere girildiğinde uyarı sistemi.

**Geliştiren: Serkan Sevmez**
