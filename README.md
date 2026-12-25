# ⚙️ Akıllı Kestirimci Bakım ve Resmi Dokümantasyon Sistemi

![HTML5](https://img.shields.io/badge/HTML5-Saf%20Kod-E34F26?style=flat-square&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla%20JS-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Kurulum](https://img.shields.io/badge/Kurulum-S%C4%B1f%C4%B1r%20Kurulum-2EA44F?style=flat-square)
![Bağımlılık](https://img.shields.io/badge/Harici%20CDN-Yok%20(Offline%20Uyumlu)-0078D4?style=flat-square)
![Lisans](https://img.shields.io/badge/Model-White--Label%20%2F%20S%C4%B1f%C4%B1r%20Veri-6F42C1?style=flat-square)

Üretim tesisleri, atölyeler ve KOBİ'ler için geliştirilmiş; **kurulum gerektirmeyen, tamamen tarayıcı tabanlı, markasız (white-label)** kestirimci bakım takip ve resmi A4 dokümantasyon uygulaması.

Kağıt ve dağınık Excel dosyalarındaki bakım takibini dijitalleştirir, sensör verileriyle makine sağlık durumunu izler ve denetimlere (ISO 9001, AS9100, İSG vb.) uygun **ıslak imzalı A4 resmi bakım formu** üretir.

> 🔗 **Canlı Demo:** [Uygulamayı Tarayıcıda Dene](https://KULLANICI_ADIN.github.io/REPO_ADIN/)  
> *(İlk açılışta kendi firma adınızı ve logonuzu yükleyerek 1 dakikada test edebilirsiniz.)*

---

## ✨ Temel Özellikler

| Özellik | Açıklama |
| :--- | :--- |
| **🎨 Markasız (White-Label) Kurulum** | Kod içinde hiçbir sabit firma adı, logo veya demo veri bulunmaz. İlk açılış sihirbazıyla her firma kendi logosunu (PNG/JPG/SVG), alan adını ve doküman kodunu tanımlar. |
| **🔐 Rol Tabanlı Kurumsal Giriş** | **Yönetici** ve **Personel** rolleri ayrılmıştır. Yalnızca yönetici tarafından tanımlanan yetkili personel, kurumsal e-posta ve 4 haneli PIN ile giriş yapabilir. |
| **📡 Çoklu Sensör Veri Aktarımı** | **CSV dosya yükleme**, **JSON veri girişi**, **Web Serial API** (USB/COM port üzerinden canlı okuma) ve manuel ölçüm girişi desteklenir. |
| **📈 Canlı Sağlık Skoru ve RUL Takibi** | Gelen sensör verilerine göre makine sağlık skoru (%), risk seviyesi, tahmini kalan ömür (RUL) ve canlı HTML5 Canvas zaman serisi grafiği hesaplanır. |
| **✅ Tik Atmalı Saha Kontrolü** | Yönetici makine bazlı bakım adımlarını oluşturur. Personel sahada ilgili maddeye tik attığında güncel sensör değeri ve saat otomatik olarak kayda işlenir. |
| **🖨️ A4 Islak İmzalı Resmi Form** | Bakım tamamlandığında firma logolu, doküman kodlu, kayıt numaralı ve personel/yönetici ıslak imza kutulu temiz A4 yazdırma ve PDF çıktısı üretilir. |
| **☁️ Ücretsiz Ortak Senkronizasyon** | Varsayılan olarak cihazda (`localStorage`) offline çalışır. İstenirse yerleşik **Google Apps Script** şablonuyla Google Sheets üzerinden tüm ekiple ortak senkronize edilebilir. |

---

## 📸 Ekran Görüntüleri

<!-- Ekran görüntülerini repo içine "screenshots" klasörü açıp yükledikten sonra dosya adlarını aşağıda güncelleyebilirsin -->

| İlk Kurulum ve Markalama | Canlı İzleme ve Sensör Grafiği |
| :---: | :---: |
| ![Kurulum Ekranı](screenshots/kurulum.png) | ![Sensör İzleme](screenshots/izleme.png) |

| Personel Saha Kontrol Ekranı | A4 Islak İmzalı Resmi Form |
| :---: | :---: |
| ![Saha Kontrol](screenshots/personel.png) | ![A4 Resmi Form](screenshots/form.png) |

---

## 🚀 Hızlı Başlangıç

### 1. Canlı Demo Üzerinden Kullanım
1. [Canlı Demo linkini](https://KULLANICI_ADIN.github.io/REPO_ADIN/) tarayıcınızda açın.
2. Açılan **İlk Kurulum Sihirbazı**nda şirket adınızı, logonuzu, kurumsal e-posta alan adınızı (ör. `@firmaniz.com`), doküman kodunuzu ve ilk yönetici hesabınızı oluşturun.
3. **Yönetici Paneli** üzerinden makinelerinizi, bakım adımlarınızı ve yetkili personel listesini ekleyin.
4. Personel hesabıyla giriş yaparak bakım maddelerine tik atın ve tek tıkla A4 ıslak imzalı formunuzu oluşturun.

### 2. Yerel Bilgisayarda Çalıştırma (Offline)
Uygulama harici hiçbir kütüphane veya CDN kullanmaz; tek bir `index.html` dosyasından oluşur:

```bash
git clone [https://github.com/KULLANICI_ADIN/REPO_ADIN.git](https://github.com/KULLANICI_ADIN/REPO_ADIN.git)
cd REPO_ADIN
```

Ardından `index.html` dosyasını çift tıklayarak Chrome, Edge veya herhangi bir modern tarayıcıda açabilirsiniz. *(USB/COM port üzerinden Web Serial API kullanımı için masaüstü Chrome veya Edge ve HTTPS/localhost ortamı önerilir.)*

---

## ☁️ Ekip İçi Ortak Kullanım (Google Sheets Bağlantısı)

Farklı telefon ve bilgisayarlardaki teknisyenlerin aynı makine listesini görmesi ve tüm kayıtların tek merkezde toplanması için:

1. Yönetici hesabıyla giriş yapın ve **Ortak Bağlantı / Google Sheets** sekmesine gidin.
2. Ekranda hazır verilen **Google Apps Script (`Code.gs`)** kodunu kopyalayın.
3. Yeni bir Google E-Tablosu oluşturup **Uzantılar > Apps Script** bölümüne yapıştırın ve **Web Uygulaması (Web App)** olarak dağıtın.
4. Oluşan Web App URL'sini uygulamadaki ortak bağlantı alanına yapıştırıp kaydedin.

Artık tüm cihazlar ücretsiz olarak kendi Google E-Tablonuz üzerinden senkronize çalışır.

---

## 🔒 Veri Gizliliği ve Mimari

* **Sıfır Veri (Zero-Data) Politikası:** Bu depodaki kaynak kod hiçbir gerçek şirket verisi, şifre veya örnek kayıt içermez.
* **Veri Sahipliği:** Girilen tüm makine, personel, sensör ve bakım kayıtları yalnızca kullanıcının kendi tarayıcısında (`localStorage`) veya kullanıcının bağladığı kendi Google E-Tablosunda saklanır.
* **Yedekleme ve Taşıma:** Yönetici panelinden tüm sistem tek tıkla **JSON** olarak yedeklenebilir, başka bir cihaza aktarılabilir veya bakım geçmişi **Excel (CSV)** formatında dışa aktarılabilir.

---

## 🛠️ Kullanılan Teknolojiler

* **Frontend:** Saf HTML5, CSS3 (`@media print` A4 sayfa motoru), Vanilla JavaScript (ES6+)
* **Görselleştirme:** Native HTML5 Canvas API
* **Donanım / Sensör Arayüzü:** Web Serial API, FileReader API (CSV / JSON)
* **Veri Depolama & Senkronizasyon:** Web Storage API (`localStorage`) & Google Apps Script (Opsiyonel)

---

## 📩 İletişim ve Özelleştirme

Firmanıza özel kurulum, mevcut kalite yönetim (ISO 9001 / AS9100) formlarının birebir uyarlanması, PLC/sensör entegrasyonu veya geri bildirimleriniz için iletişime geçebilirsiniz:

* **LinkedIn:** [LinkedIn Profil Linkin](https://www.linkedin.com/in/KULLANICI_ADIN/)
* **E-posta:** `iletisim@ornek.com`

---

## 📄 Lisans

Bu proje **MIT Lisansı** altında paylaşılmıştır. İhtiyaçlarınıza göre özgürce inceleyebilir ve uyarlayabilirsiniz.
