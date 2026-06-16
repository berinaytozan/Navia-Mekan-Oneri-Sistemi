# Navia-Mekan-Oneri-Sistemi
Proje Mimarisi & Teknolojiler

Proje, modern ve ölçeklenebilir bir yazılım mimarisi hedeflenerek **Mobil Uygulama (Frontend)** ve **Arka Uç (Backend)** olmak üzere iki ayrı katmanda geliştirilmiştir:

###  Frontend
* **Framework:** Flutter (Dart) ile cross-platform (iOS & Android) geliştirme yapılmıştır.
* **Tasarım:** Modern UI/UX prensiplerine uygun, karanlık/aydınlık tema destekli arayüz (Figma üzerinden tasarlanmıştır).
* **Özellikler:** Keşfet ekranı, gelişmiş filtreleme chipleri, dinamik mekan detay sayfaları ve bildirim yönetimi.

###  Backend & Veritabanı
* **Framework:** Python (FastAPI) ile yüksek performanslı, asenkron REST API mimarisi kurulmuştur.
* **Veritabanı:** MySQL (İlişkisel veritabanı tasarımı kullanılmıştır).
* **Önemli Veritabanı Revizyonları:** 
  * Mekan türü filtrelemesi (Kafe, Restoran, Pub/Bar vb.) eklenmiştir.
  * Tasarım chiplerine uygun olarak gelişmiş kriterler (Pet Dostu, Ekonomik, Vegan, Kutu Oyunları vb.) veritabanı seviyesinde ilişkilendirilmiştir.
  * Bildirimler ekranı için dinamik `bildirim` tablosu mimariye entegre edilmiştir.

---

##  Klasör ve Dosya Yapısı

* **`mekanoneriproject - Kopya.zip`**: Projenin tüm Flutter (mobil uygulama) kaynak kodlarını içerir.
* **`proje - Kopya.zip`**: FastAPI ile yazılmış backend API kodlarını ve gerekli kütüphane bağımlılıklarını barındırır.
* **`proje_veritabani_guncellenmis3.sql`**: Projenin en güncel, tabloları ve örnek mekan verileri hazır olan MySQL veritabanı döküm dosyasıdır.

---

## Temel Özellikler

* **Akıllı Filtreleme:** Kullanıcılar; Wi-Fi, Priz, Sessiz Ortam gibi klasik kriterlerin yanında Pet Dostu, Vegan, Ekonomik veya Kutu Oyunları gibi spesifik tercihlere göre nokta atışı mekan bulabilirler.
* **Kategori Tabanlı Listeleme:** Sessiz (Çalışma alanları), Eğlence, Sosyal, Açık Hava ve Yemek gibi kategorilerle optimize edilmiş kullanıcı deneyimi.
* **Gelişmiş Profil & Ayarlar:** Kullanıcıların kendi bildirim tercihlerini (Mekan önerileri, kampanyalar vb.) ve tema modlarını (Karanlık/Aydınlık) özelleştirebildiği ayarlar paneli.
