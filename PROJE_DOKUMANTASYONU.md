# MATLABRobotics - Proje Dokümantasyonu

## 📋 Genel Bakış

**MATLABRobotics**, MATLAB dilinde yazılmış kapsamlı bir robotik algoritmaları kütüphanesidir. Proje, mobil robot navigasyonu için lokalizasyon, haritalama, SLAM, yol planlama, makine öğrenmesi ve kümeleme algoritmalarının örnek implementasyonlarını içerir.

### Proje Bilgileri

- **Yazar**: Atsushi Sakai (@Atsushi_twi)
- **Durum**: Aktif geliştirme durdurulmuş (PythonRobotics'e geçiş yapılmış)
- **Lisans**: Karma (GPL, Modified BSD, MIT)
- **Toplam Dosya**: 23 MATLAB dosyası (.m)
- **Dil**: MATLAB
- **Yorum Dili**: Çoğunlukla Japonca

### Projenin Amacı

Bu proje, robotik mühendisliği öğrencileri ve araştırmacılar için eğitim materyali olarak tasarlanmıştır. Her algoritma:
- ✅ Bağımsız çalıştırılabilir
- ✅ Görselleştirme içerir
- ✅ Parametreleri ayarlanabilir
- ✅ Adım adım animasyonlu
- ✅ Temel MATLAB ile çalışır (ek toolbox gerektirmez)

---

## 📁 Proje Yapısı

```
MATLABRobotics/
├── README.md
├── Clustering/                    # Kümeleme Algoritmaları
├── CommonTools/                   # Ortak Yardımcı Araçlar
├── Localization/                  # Konum Belirleme
├── MachineLearning/              # Makine Öğrenmesi
├── Mapping/                      # Haritalama
├── PathPlanning/                 # Yol Planlama
└── SLAM/                         # Eş Zamanlı Lokalizasyon ve Haritalama
```

---

## 🔍 Klasör ve Dosya Detayları

### 1. 📊 Clustering (Kümeleme)

Veri madenciliği ve örüntü tanıma uygulamaları için kümeleme algoritmaları.

#### 📂 k-means/
```
└── kmeansSample.m
```

**kmeansSample.m** - K-Means Kümeleme Algoritması
- **Açıklama**: İki boyutlu veriyi belirtilen sayıda kümeye ayırır
- **Özellikler**:
  - Parametre: `nCluster` (küme sayısı)
  - Her iterasyonda küme merkezlerini günceller
  - Renk kodlu görselleştirme
  - Yakınsama kontrolü
- **Kullanım Alanı**: Veri sınıflandırma, örüntü tanıma, pazar segmentasyonu

---

### 2. 🛠️ CommonTools (Ortak Araçlar)

Diğer modüller tarafından kullanılan paylaşımlı yardımcı fonksiyonlar.

#### 📂 StaticsToolbox/
```
├── normcdf.m
└── normpdf.m
```

**normcdf.m** - Normal Kümülatif Dağılım Fonksiyonu
- **Açıklama**: MATLAB Statistics Toolbox'ın `normcdf` fonksiyonuna alternatif
- **Parametreler**:
  - `x`: Değer
  - `mu`: Ortalama
  - `sigma`: Standart sapma
- **Çıktı**: Kümülatif olasılık değeri P(X ≤ x)

**normpdf.m** - Normal Olasılık Yoğunluk Fonksiyonu
- **Açıklama**: Gauss dağılımı hesaplamaları için PDF fonksiyonu
- **Parametreler**: x, mu, sigma
- **Kullanım**: Kalman filtreleri, olasılıksal lokalizasyon

---

### 3. 📍 Localization (Lokalizasyon)

Mobil robotların çevre haritası üzerinde kendi konumlarını belirlemesi için algoritmalar.

#### 📂 ExtenedKalmanFilterLocalization/
```
└── ExtendedKalmanFilterLocalization.m
```

**ExtendedKalmanFilterLocalization.m** - Genişletilmiş Kalman Filtresi (EKF)
- **Durum Vektörü**: `[x, y, yaw, v]` (konum, yön açısı, hız)
- **Özellikler**:
  - Hareket modeli ve Jacobian matrisi hesaplama
  - Gözlem modeli (measurement model)
  - Predict ve Update adımları
  - Hata elipsi görselleştirmesi
  - Dead reckoning ile karşılaştırma
- **Simülasyon**: 60 saniye (dt=0.1s)
- **Kullanım**: GPS tabanlı konum belirleme, sensör füzyonu

#### 📂 ParticleFilterLocalization/
```
└── ParticleFilterLocalization.m
```

**ParticleFilterLocalization.m** - Parçacık Filtresi (PF)
- **Durum Vektörü**: `[x, y, yaw]`
- **Özellikler**:
  - RFID etiketlerinden mesafe ölçümleri
  - 100 parçacık (NP=100)
  - Low Variance Resampling algoritması
  - Gaussian likelihood ile ağırlık hesaplama
  - Parçacık normalizasyonu
- **RFID Konumları**: [10,0], [10,10], [0,15], [-5,20]
- **Maksimum Menzil**: 20m
- **Kullanım**: Çok hipotezli lokalizasyon, kaçırma problemi çözümü

#### 📂 UnscentedKalmanFilterLocalization/
```
└── UnscentedKalmanFilterLocalization.m
```

**UnscentedKalmanFilterLocalization.m** - Kokusuz Kalman Filtresi (UKF)
- **Durum Vektörü**: `[x, y, yaw, v]`
- **Özellikler**:
  - Sigma noktaları üretimi (Unscented Transform)
  - Parametreler: alpha, beta, kappa
  - Lineer olmayan sistemler için EKF'ye alternatif
  - Daha yüksek doğruluk
  - Jacobian matrisi gerektirmez
- **Kullanım**: Yüksek doğruluklu navigasyon, lineer olmayan sensörler

---

### 4. 🤖 MachineLearning (Makine Öğrenmesi)

Optimizasyon ve parametre öğrenme algoritmaları.

#### 📂 EMAlgorithm/
```
└── EMAlgorithmSample.m
```

**EMAlgorithmSample.m** - Beklenti-Maksimizasyon (EM) Algoritması
- **Açıklama**: Karma Gaussian model parametrelerini öğrenir
- **Adımlar**:
  - **E-Step**: Yük oranlarını (burden rates) hesaplar
  - **M-Step**: Ortalama (mu), standart sapma (sigma), ağırlık (z) günceller
- **Test**: İki normal dağılımdan örnekler
- **Görselleştirme**: Histogram ve tahmin sonuçları
- **Kullanım**: Görüntü segmentasyonu, veri kümeleme

#### 📂 NelderMeadMethod/
```
└── NelderMead.m
```

**NelderMead.m** - Nelder-Mead Optimizasyonu
- **Açıklama**: Simplex algoritması ile türev gerektirmeyen optimizasyon
- **Adımlar**: Sort, Reflection, Expansion, Contraction, Shrink
- **Test Problemi**: Himmelblau fonksiyonu
- **Görselleştirme**: Kontur grafiği üzerinde animasyon
- **Maksimum İterasyon**: 50
- **Kullanım**: Türev hesaplanamayan fonksiyonlar, robot kalibrasyonu

#### 📂 SteepestDescentMethod/
```
└── SteepestDescentMethod.m
```

**SteepestDescentMethod.m** - En Dik İniş Yöntemi
- **Açıklama**: Gradient tabanlı temel optimizasyon
- **Learning Rate**: α = 0.01
- **Jacobian Matrisi**: Gradyan hesaplama
- **Yakınsama**: Tolerans kontrolü
- **Kullanım**: Basit optimizasyon problemleri, eğitim amaçlı

#### 📂 ConjugateGradientMethod/
```
└── ConjugateGradientMethod.m
```

**ConjugateGradientMethod.m** - Eşlenik Gradyan Yöntemi
- **Açıklama**: Steepest Descent'ten daha hızlı yakınsama
- **Adım Uzunluğu**: Golden section method ile arama
- **Beta Hesaplama**: Polak-Ribiere formülü
- **Kullanım**: Büyük boyutlu optimizasyon, sinir ağları eğitimi

#### 📂 NewtonMethod/
```
└── NewtonMethod.m
```

**NewtonMethod.m** - Newton Optimizasyon Yöntemi
- **Açıklama**: İkinci dereceden türev (Hessian matrisi) kullanır
- **Hız**: Çok hızlı yakınsama (quadratic convergence)
- **Learning Rate**: α = 1
- **Kullanım**: Hessian hesaplanabildiğinde, küçük-orta boyutlu problemler

#### 📂 GoldenSectionMethod/
```
└── GoldenSectionMethod.m
```

**GoldenSectionMethod.m** - Altın Kesit Yöntemi
- **Açıklama**: Tek boyutlu doğrusal arama optimizasyonu
- **Altın Oran**: φ = 1.618...
- **Test Fonksiyonu**: y = (x-2)² + 5
- **Kullanım**: Line search, diğer optimizasyon metodlarına yardımcı

---

### 5. 🗺️ Mapping (Haritalama)

Robotun çevre haritasını oluşturması için algoritmalar.

#### 📂 GridMapSample/
```
└── GridMapSample.m
```

**GridMapSample.m** - Izgara (Grid) Harita Oluşturma
- **Harita Parametreleri**:
  - Merkez: [0, 0]
  - Çözünürlük: 1 metre
  - Boyut: 100x100 hücre
- **Güncelleme Yöntemleri**:
  1. **HitGridUpdate**: Sadece gözlem noktalarını işaretler (basit)
  2. **LikelihoodUpdate**: Gaussian likelihood ile olasılıksal güncelleme
  3. **RayCastingUpdate**: Işın yayma ile boş alanları belirler (en doğru)
- **Sensör**: Lazer tarayıcı
  - 360° tarama
  - 10° açı çözünürlüğü
  - Menzil: 5m - 50m
- **Görselleştirme**: 3D mesh grafiği
- **Kullanım**: Otonom navigasyon, çevre algılama

---

### 6. 🛤️ PathPlanning (Yol Planlama)

Robot navigasyonu için global ve lokal yol planlama algoritmaları.

#### 📂 Dijkstra/
```
└── DijkstraSample.m
```

**DijkstraSample.m** - Dijkstra En Kısa Yol Algoritması
- **Harita**: 11x11 grid
- **Hareket**: 8 yönlü (komşu düğümler)
- **Yöntem**:
  - Open ve Close listeleri
  - Cost hesaplama
  - Dinamik programlama ile vektör alanı
- **Engeller**: 20 rastgele engel
- **Başlangıç/Hedef**: [1,1] → [10,3]
- **Kullanım**: Garantili en kısa yol bulma, statik çevreler

#### 📂 AStar/
```
└── AStarSamle.m
```

**AStarSamle.m** - A* Algoritması
- **Heuristic**: Euclidean mesafe (norm)
- **Maliyet Fonksiyonu**: f(n) = g(n) + h(n)
  - g(n): Başlangıçtan itibaren maliyet
  - h(n): Hedefe tahmini mesafe
- **Avantaj**: Dijkstra'dan daha hızlı
- **Harita**: 11x11 grid, 8 yönlü hareket
- **Kullanım**: Gerçek zamanlı yol planlama, oyunlar, robotik

#### 📂 DynamicWindowApproach/
```
└── DynamicWindowApproachSample.m
```

**DynamicWindowApproachSample.m** - Dinamik Pencere Yaklaşımı (DWA)
- **Tip**: Yerel (local) yol planlama
- **Robot Kısıtlamaları**:
  - Maksimum hız: 1.0 m/s
  - Maksimum dönüş hızı: 20°/s
  - İvme limitleri
- **Değerlendirme Fonksiyonları**:
  - **Heading**: Hedefe yönelme açısı
  - **Distance**: Engellerden uzaklık (güvenlik)
  - **Velocity**: Hız (verimlilik)
- **Trajectory**: Yörünge üretimi ve görselleştirme
- **Hedef**: [10, 10]
- **Kullanım**: Gerçek zamanlı engel kaçınma, dinamik çevreler

#### 📂 PathSmoothing/
```
└── PathSmoothingSample.m
```

**PathSmoothingSample.m** - Yol Düzleştirme
- **Yöntem**: Gradient tabanlı optimizasyon
- **Parametreler**:
  - **Alpha**: 0.5 (orijinal yola yakınlık ağırlığı)
  - **Beta**: 0.2 (düzgünlük ağırlığı)
- **Tolerans**: 0.00001
- **Sonuç**: Köşeli yolları yumuşatır
- **Kullanım**: Robot hareketlerini konforlu hale getirme

#### 📂 CompleteCoveragePathPlanning/
```
├── CompleteCoveragePathPlanning.m
└── CompleteCoveragePathPlanning.asv (yedek)
```

**CompleteCoveragePathPlanning.m** - Tam Kapsama Yol Planlama
- **Amaç**: Tüm alanı taramak
- **Yöntemler**:
  - Distance transform
  - Obstacle transform
  - Path transform (maliyet hesabı)
- **Lokal Minima**: Çözüm mekanizması var
- **Harita**: 11x11 grid
- **Kullanım**: Temizlik robotları, tarım robotları, ot biçme makineleri

#### 📂 HybridAStar/
```
└── HybridAStarSamle.m
```

**HybridAStarSamle.m** - Hibrit A* (Eksik İmplementasyon)
- **Durum**: ⚠️ Tamamlanmamış (RRT örneği olarak başlanmış)
- **Hedef**: Otonom park etme
- **Durum Uzayı**: [x, y, yaw] (3D)
- **Özellik**: Kinematik kısıtlamalar
- **Not**: Kod henüz çalışmıyor, geliştirilmesi gerekiyor

---

### 7. 🎯 SLAM (Simultaneous Localization and Mapping)

Robot hem kendini konumlandırır hem de çevre haritasını oluşturur.

#### 📂 EKFSLAM/
```
└── EKFSLAM.m
```

**EKFSLAM.m** - EKF Tabanlı SLAM
- **Durum Vektörü**: [robot_pose; landmark_positions]
  - Robot: [x, y, yaw]
  - Her landmark: [x, y]
- **Özellikler**:
  - Dinamik durum vektörü (yeni landmark'lar eklenir)
  - Mahalanobis mesafesi ile veri ilişkilendirme
  - Kovaryans matrisi genişletme
  - Jacobian hesaplamaları
- **Landmark Konumları**: [0,15], [10,0], [15,20]
- **Sensör**: Mesafe ve açı ölçümü
  - Maksimum menzil: 20m
- **Simülasyon**: 60 saniye
- **Kullanım**: Bilinmeyen çevrede navigasyon

#### 📂 ICP/
```
└── ICPsample.m
```

**ICPsample.m** - Iterative Closest Point (ICP)
- **Amaç**: İki nokta bulutu arasında göreli hareket tahmini
- **Adımlar**:
  1. En yakın nokta bulma (FindNearestPoint)
  2. SVD ile hareket tahmini (SVDMotionEstimation)
  3. İterasyon (yakınsama kontrolü)
- **Test Verisi**:
  - 100 lazer noktası
  - Gerçek hareket: [0.5m, 0m, 10°]
- **Gürültü Parametreleri**: Translasyon ve rotasyon sigma değerleri
- **Hata Hesaplama**: RMS hatası
- **Kullanım**: LIDAR eşleştirme, 3D rekonstrüksiyon, SLAM

---

## 🏗️ Proje Mimarisi

### Kod Organizasyonu

1. **Modüler Yapı**: Her algoritma kendi klasöründe
2. **Bağımsızlık**: Her .m dosyası tek başına çalıştırılabilir
3. **Ortak Desen**:
   - Main function (ana fonksiyon)
   - Animation/visualization functions (görselleştirme)
   - Helper functions (motion model, jacobian, vb.)
   - Utility functions (derece/radyan dönüşümü)

### Ortak Kod Elemanları

- **Hareket Modelleri**: Robot kinematik modelleri
- **Gözlem Modelleri**: Sensör ölçüm modelleri
- **Görselleştirme**: MATLAB grafik fonksiyonları
- **Koordinat Dönüşümleri**: Homojen transformasyonlar
- **Japonca Yorumlar**: Çoğu dosyada Japonca açıklamalar

### Veri Akışı

1. **Başlatma (Initialization)**: Parametreler ve başlangıç durumları
2. **Ana Döngü (Main Loop)**: Simülasyon döngüsü
3. **Hesaplama (Computation)**: Algoritma hesaplamaları
4. **Görselleştirme (Visualization)**: Gerçek zamanlı grafik güncelleme
5. **Sonuçlar (Results)**: Son sonuçları görselleştirme

---

## 🔧 Teknik Detaylar

### Koordinat Sistemleri

- **2D Kartezyen**: (x, y) metre cinsinden
- **Açılar**: Radyan ve derece (dönüşüm fonksiyonları mevcut)
- **Durum Vektörleri**: Konum + yön + diğer parametreler

### Sensör Modelleri

- **Range-Bearing**: Mesafe ve açı ölçümleri
- **RFID Etiketler**: Sabit konumlu işaretleyiciler
- **Lazer Tarayıcı**: 360° tarama sensörü
- **GPS**: Konum ölçümleri (gürültülü)

### Gürültü Modellemesi

- **Process Noise (Q)**: Hareket belirsizliği
- **Measurement Noise (R)**: Sensör gürültüsü
- **Gaussian Dağılım**: Çoğu gürültü modeli normal dağılımlı

### Optimizasyon Test Problemi

Tüm makine öğrenmesi algoritmaları **Himmelblau fonksiyonunu** test problemi olarak kullanır:

```matlab
f(x1,x2) = (x1² + x2 - 11)² + (x1 + x2² - 7)²
```

**Özellikler**:
- 4 adet lokal minimum
- Çok modlu (multi-modal)
- Algoritma performansını test etmek için ideal

---

## 🚀 Kullanım Notları

### Gereksinimler

- ✅ MATLAB (temel versiyon yeterli)
- ❌ Ek toolbox gerekmez
- ✅ CommonTools klasörü PATH'e eklenebilir

### Çalıştırma

1. MATLAB'ı açın
2. İlgili klasöre gidin
3. .m dosyasını çalıştırın
4. Animasyonu izleyin

```matlab
% Örnek kullanım
cd Localization/ParticleFilterLocalization/
ParticleFilterLocalization  % Enter tuşuna basın
```

### Özelleştirme

Her dosyanın başında parametreler tanımlıdır:
- Simülasyon süresi
- Robot hızı
- Gürültü parametreleri
- Görselleştirme ayarları

### Görselleştirme

- `pause()` komutları ile adım adım animasyon
- Gerçek zamanlı grafik güncelleme
- Hata elipsleri, trajectory'ler, haritalar

---

## 📚 Algoritma Karşılaştırmaları

### Lokalizasyon Algoritmaları

| Algoritma | Doğruluk | Hesaplama | Çok Hipotez | Kullanım |
|-----------|----------|-----------|-------------|----------|
| **EKF** | Orta | Hızlı | ❌ | GPS, tek hipotez |
| **UKF** | Yüksek | Orta | ❌ | Lineer olmayan sensörler |
| **PF** | Değişken | Yavaş | ✅ | Kaçırma problemi |

### Optimizasyon Algoritmaları

| Algoritma | Yakınsama Hızı | Türev | Bellek | Kullanım |
|-----------|----------------|-------|--------|----------|
| **Steepest Descent** | Yavaş | 1. derece | Az | Basit problemler |
| **Conjugate Gradient** | Orta | 1. derece | Orta | Büyük problemler |
| **Newton** | Çok Hızlı | 2. derece | Çok | Küçük problemler |
| **Nelder-Mead** | Orta | ❌ | Az | Türev yok |

### Yol Planlama Algoritmaları

| Algoritma | Tip | Optimallik | Hız | Dinamik Engel |
|-----------|-----|------------|-----|---------------|
| **Dijkstra** | Global | ✅ Optimal | Yavaş | ❌ |
| **A*** | Global | ✅ Optimal | Hızlı | ❌ |
| **DWA** | Lokal | ❌ | Çok Hızlı | ✅ |

---

## 🎓 Eğitim Değeri

### Öğrenim Hedefleri

Bu proje şunları öğretir:
1. ✅ Kalman filtreleri (EKF, UKF)
2. ✅ Monte Carlo lokalizasyon (Parçacık Filtresi)
3. ✅ SLAM temel prensipleri
4. ✅ Grid-based haritalama
5. ✅ Yol planlama stratejileri
6. ✅ Optimizasyon yöntemleri
7. ✅ Kümeleme ve sınıflandırma

### Hedef Kitle

- 🎓 Robotik mühendisliği öğrencileri
- 🔬 Araştırmacılar
- 👨‍💻 Yazılım geliştiriciler
- 🤖 Hobi robotik meraklıları

---

## ⚠️ Bilinen Sorunlar ve Notlar

### Dil

- 🇯🇵 Çoğu yorum Japonca
- 🔤 Bazı Japonca karakterler bozuk görünebilir
- 🇬🇧 Değişken isimleri İngilizce

### Eksik/Tamamlanmamış Kodlar

- ⚠️ `HybridAStarSamle.m` - Tamamlanmamış (RRT implementasyonu eksik)
- 📝 `.asv` dosyaları - MATLAB otomatik yedekleri (silinebilir)

### Performans

- 🐢 Parçacık Filtresi (100 parçacık) yavaş olabilir
- 🐢 SLAM algoritmaları (büyük haritalar için yavaş)
- ⚡ Basit algoritmalar (Dijkstra, k-means) hızlı

---

## 📖 Lisans Bilgileri

Proje karma lisanslıdır:
- **GPL**: Bazı algoritmalar
- **Modified BSD**: Bazı algoritmalar
- **MIT**: Bazı algoritmalar

Her dosyanın başında lisans bilgisi bulunur.

---

## 🔗 İlgili Projeler

- **PythonRobotics**: Bu projenin Python versiyonu (aktif geliştiriliyor)
- **MATLAB Central**: MATLAB topluluğunda benzer projeler

---

## 📊 İstatistikler

- **Toplam Klasör**: 7 ana kategori
- **Toplam Alt Klasör**: 17
- **Toplam MATLAB Dosyası**: 23
- **Kod Satırı**: ~3000+ satır (tahmini)
- **Algoritma Sayısı**: 17 farklı algoritma

---

## 🎯 Sonuç

**MATLABRobotics**, robotik algoritmalarını öğrenmek ve anlamak için mükemmel bir eğitim kaynağıdır. Her algoritma:
- ✅ Temiz ve okunabilir kod
- ✅ Görselleştirme ile anlaşılır
- ✅ Parametreleri ayarlanabilir
- ✅ Gerçek zamanlı animasyon

Proje artık aktif geliştirilmese de, MATLAB ile robotik algoritmalarını öğrenmek isteyenler için değerli bir kaynak olmaya devam etmektedir.

---

**Dokümantasyon Tarihi**: 2025-11-23
**Analiz Eden**: Claude AI
**Versiyon**: 1.0
