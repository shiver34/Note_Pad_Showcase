# 📓 Note Pad — Focus & Vault Note App

**Note Pad**, klasik not alma uygulamalarının ötesine geçerek; sesli kayıt, akıllı liste formatlama, PIN korumalı gizli kasa, Pomodoro odaklı "Odak Bahçesi" ve görsel dışa aktarma yeteneklerini tek bir estetik arayüzde birleştiren kapsamlı bir mobil prodüktivite platformudur.

> 🔒 **Kaynak Kod Bildirimi:** Bu projenin kaynak kodları, fikri mülkiyet ve ticari/özel sebeplerle gizli (private) tutulmaktadır. Bu depo (repository), bir portföy çalışması olarak projenin yeteneklerini, mimarisini ve gelişim sürecini sergilemek amacıyla oluşturulmuştur. Uygulamanın APK sürümüne aşağıdaki indirme bağlantısından ulaşabilirsiniz.

---

## 📱 Ekran Görüntüleri
<img width="1280" height="2856" alt="Screenshot_1785836919" src="https://github.com/user-attachments/assets/e50fc966-9995-420d-9d97-bb5482c47f5f" />
<img width="1280" height="2856" alt="Screenshot_1785836892" src="https://github.com/user-attachments/assets/45b52f28-be2f-48c7-8f63-4a6484f0ed31" />
<img width="1280" height="2856" alt="Screenshot_1785836887" src="https://github.com/user-attachments/assets/1ea520e1-83fd-4508-922c-b0e6920b6a2a" />
<img width="1280" height="2856" alt="Screenshot_1785836774" src="https://github.com/user-attachments/assets/761e21d4-694e-4b93-8e69-26accae55ed0" />
<img width="1280" height="2856" alt="Screenshot_1785836884" src="https://github.com/user-attachments/assets/45930137-1f28-46d6-92e0-eb36b4b08642" />
<img src="https://github.com/user-attachments/assets/9339916b-5827-470f-9b18-9afb44f18520" width="250"/>


---

## ✨ Öne Çıkan Özellikler

### 🛡️ Güvenlik ve Gizlilik
*   **Güvenli Kasa (Secure Vault):** Hassas notları kilit altında tutan, özel klavye arayüzüne sahip 4 haneli PIN şifreleme sistemi (Kilitli notlar ana akışta tamamen gizlenir).

### 🍅 Odaklanma & Oyunlaştırma
*   **Odak Bahçesi (Focus Garden) & Pomodoro:** Ders ve çalışma notlarına özel 25 dakikalık entegre Pomodoro sayacı. Tamamlanan her odaklanma seansı sonunda kullanıcının dijital bahçesinde büyüyen ve saklanan koleksiyonluk emoji bitkileri.

### 🎙️ Gelişmiş Medya & Metin Yönetimi
*   **Sesli Not Kaydı & İnteraktif Dalga Formu:** Uygulama içi ses kaydı alma, çoklu ses eki ekleme ve CustomPainter ile çizilmiş özelleştirilmiş dalga formu (Audio Waveform) görselleştiricisi.
*   **Akıllı Editör & Otomatik Formatlama:** Madde işaretli, numaralı listeleri ve üstü çizili metinleri yazarken otomatik algılayıp biçimlendiren editör. (Ayrıca `@` işareti ile notlar arası çapraz referans / bağlama mekanizması).

### 🎨 İhracat (Export) ve Widget'lar
*   **Estetik Görsel & PDF Çıktısı:** Notları sosyal medyada paylaşmak için özel gradyan arka planlar, filigran seçenekleri ve karanlık mod desteğiyle yüksek çözünürlüklü PNG görsel kartı veya PDF haline getirip paylaşabilme.
*   **Kalıcı Bildirim & Yüzen Kabarcık (Floating Overlay):** Cihazın durum çubuğunda sürekli duran kalıcı bildirim veya ekranın üzerinde duran yüzen buton (Floating Bubble) sayesinde her an tek dokunuşla hızlı not penceresi açma.
*   **Dinamik Tema & Depolama Analizi:** Material 3 tabanlı özel V0 renk paleti ve notların/ses dosyalarının diskte ne kadar yer kapladığını hesaplayan depolama yönetimi ekranı.

---

## 🛠️ Kullanılan Teknolojiler ve Mimari

*   **Dil ve Framework:** Dart & Flutter (Cross-Platform)
*   **State Management (Durum Yönetimi):** ValueNotifier & ValueListenableBuilder ile harici kütüphanelere bağlı kalmayan, Event-Driven (Olay Güdümlü) ve son derece hafif (Lightweight) reaktif mimari.
*   **Veri Kalıcılığı:** `shared_preferences` (JSON serileştirme ile) & `path_provider` (Ses dosyalarının fiziksel yönetimi).
*   **Bildirim ve Zamanlama:** `flutter_local_notifications` & `timezone` (Hassas zamanlanmış alarmlar ve kalıcı bildirimler).
*   **Medya:** `record` & `audioplayers`
*   **Dosya Yönetimi:** `pdf` & `share_plus`

---

## 🧠 Bu Projeyi Geliştirirken Neler Öğrendim? (Teknik Kazanımlar)

Bu proje, bir uygulamanın donanım seviyesindeki yetenekleriyle (Disk I/O, Render Motoru, İşletim Sistemi Alarmları) nasıl haberleşmesi gerektiği konusunda bana büyük tecrübeler kattı:

1.  **Flutter RepaintBoundary ile Render Optimizasyonu:** Not kartlarını ekranda görüntülenenin çok daha ötesinde, `RepaintBoundary` ve `ui.Image` kullanarak piksel hassasiyetinde (3.0x pixel ratio) PNG görsellerine dönüştüren dinamik bir tuval mimarisi inşa etmeyi kavradım.
2.  **Otomatik Çöp Toplama (Garbage Collection):** Soft-delete (Yumuşak silme) mantığıyla silinen notların 3 günlük ömür döngüsünü takip edip, süre dolduğunda cihaz hafızasındaki yetim (orphaned) ses dosyalarının `File.deleteSync()` ile cihazdan tamamen silindiği bir bellek optimizasyon sistemi yazdım.
3.  **Performanslı State Mimarisi:** Ağır kütüphanelere (Bloc/Redux vb.) bağımlı olmadan, sadece `ValueNotifier` kullanarak uygulamadaki tüm tema ve hızlı not pencerelerinin anlık tepki verdiği reaktif bir durum yönetimi kurguladım.
4.  **Android 13+ Hassas Alarm Mimarisi:** `AndroidScheduleMode.exactAllowWhileIdle` mekanizmaları kullanılarak cihaz uyku modunda olsa dahi sekteye uğramayan (Doze mode) yerel bildirim altyapısı geliştirdim.
5.  **Özel Çizimler (CustomPainter) ve Byte Hesaplama:** Ses kayıtlarının frekansını CustomPainter ile manuel olarak görselleştirmeyi ve uygulamadaki metinlerin diskte kapladığı boyutu UTF-8 kodlaması üzerinden matematiksel olarak hesaplamayı öğrendim.

---

## 📥 Uygulamayı İndir ve İncele

Uygulamanın Android versiyonunu (.apk) indirerek tüm bu özellikleri cihazınızda test edebilirsiniz:

👉 **[Uygulama APK Dosyasını İndir](https://github.com/shiver34/Note_Pad_Showcase/releases/download/v1.0.0/app-release.apk)**

---

*Geliştirici:* **Abdullah Tuğra**  
*İletişim:* [LinkedIn](https://www.linkedin.com/in/abdullah-tuğra-zorbilmez-70b4b0334) | [E-Posta](mailto:abdullah66tugra@gmail.com)
