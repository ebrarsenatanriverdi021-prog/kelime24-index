# Kelime24 📚

**İngilizce kelime öğrenmeyi kolaylaştıran kişisel kelime öğrenme projesi.**

Kelime24, İngilizce kelimeleri Türkçe anlamları, örnek cümleleri ve günlük hayatta kullanılan kelime kalıplarıyla birlikte öğrenmeyi amaçlayan bir projedir.

Projenin temel amacı yalnızca kelime ezberletmek değil, kelimelerin farklı bağlamlarda nasıl kullanıldığını göstermektir.

---

## 🎯 Projenin Amacı

Kelime24, İngilizce kelime bilgisini geliştirmek isteyen kullanıcılar için hazırlanmıştır.

Kullanıcıların:

- İngilizce kelimeleri öğrenmesini,
- Türkçe anlamlarını kolayca görmesini,
- Örnek cümlelerle kelimeleri bağlam içerisinde anlamasını,
- Günlük kullanılan kelime kalıplarını öğrenmesini,
- Farklı seviyelerde kelime bilgisini geliştirmesini

hedefler.

---

## ✨ Özellikler

### 📖 Kelime Öğrenme Sistemi

Her kelime için aşağıdaki bilgiler tutulur:

- İngilizce kelime
- Türkçe anlamı
- İngilizce örnek cümle
- Türkçe cümle çevirisi
- İngilizce kelime kalıbı
- Türkçe kelime kalıbı açıklaması
- CEFR seviyesi
- Kelime konusu
- Kelime türü

### 🎓 Seviye Sistemi

Kelime verileri CEFR seviyelerine göre sınıflandırılabilir.

- A1 – Başlangıç
- A2 – Temel
- B1 – Orta
- B2 – Orta üstü
- C1 – İleri
- C2 – Yetkin

Not: Mevcut veri setindeki seviyeler editoryal tahmindir ve resmî sınav sıklığı veya uzman onayı anlamına gelmez.

### 🗂️ Konu ve Kelime Türleri

Kelimeler konularına ve türlerine göre düzenlenebilir.

Örnek konular:
- Genel
- Eğitim
- Bilim
- Çevre
- Seyahat

Kelime türleri:
- İsim
- Fiil
- Sıfat
- Diğer

---

## ⚙️ Ayarlar ve Kişiselleştirme

Kelime24 için kullanıcıların kendi kullanım tercihlerine göre düzenleme yapabileceği bir ayarlar bölümü planlanmaktadır.

### 📱 Telefon Düzeni

Ayarlar bölümüne telefon kullanımı için özel bir düzen seçeneği eklenecektir.

Bu özellik kapsamında:

- Telefon ekranlarına uygun arayüz,
- Mobil cihazlarda kolay kullanım,
- Küçük ekranlara uyumlu içerik düzeni,
- Dokunmatik kullanıma uygun kontroller,
- Mobil görünüm optimizasyonu

hedeflenmektedir.

Kullanıcı, ayarlar bölümünden telefon düzenini etkinleştirebilecektir.

### 🍎 Scriptable Entegrasyonu

Kelime24'ün iPhone kullanıcıları tarafından Scriptable uygulaması üzerinden de kullanılabilmesi planlanmaktadır.

Scriptable, iOS üzerinde JavaScript çalıştırarak kişisel otomasyonlar ve widget'lar oluşturmayı sağlayan bir uygulamadır.

Planlanan entegrasyon:

1. Kullanıcı telefonundaki Scriptable uygulamasını açar.
2. Kelime24 için hazırlanan JavaScript betiğini ekler.
3. Betik, Kelime24'ün erişilebilir veri kaynağına bağlanır.
4. Kelime bilgileri Scriptable üzerinden görüntülenir.

Geliştirme hedefleri:
- Günün kelimesini görüntüleme,
- İngilizce kelime ve Türkçe anlamını gösterme,
- Örnek cümleyi görüntüleme,
- Kelime kalıplarını gösterme,
- iPhone ana ekranında widget kullanımı.

**Not:** Scriptable entegrasyonunun çalışması için verilerin erişilebilir bir JSON kaynağı veya API üzerinden sunulması gerekmektedir. Entegrasyon henüz geliştirme aşamasındadır.

---

## 🧩 Veri Yapısı

Kelime24, JSON tabanlı bir kelime veri formatı kullanır.

Ana veri yapısı:

```json
{
  "format": "kelime24-pack",
  "version": 1,
  "name": "Kelime24 İlk 1000",
  "description": "İngilizce kelime öğrenme veri paketi",
  "entries": []
}
```

Her kelime aşağıdaki alanlarla tanımlanır:

| Alan | Açıklama |
|---|---|
| id | Kelimenin benzersiz kimliği |
| word | İngilizce kelime |
| meaning | Türkçe anlamı |
| sentence | İngilizce örnek cümle |
| translation | Cümlenin Türkçe çevirisi |
| phrase | İngilizce kelime kalıbı |
| phraseTR | Kalıbın Türkçe anlamı |
| level | CEFR seviyesi |
| topic | Kelimenin konusu |
| pos | Kelime türü |
| source | İçeriğin kaynağı |
| reviewStatus | İnceleme durumu |
| levelBasis | Seviye belirleme yöntemi |
| personal | Kişisel içerik bilgisi |

### Örnek Kelime

```json
{
  "id": "achieve",
  "word": "achieve",
  "meaning": "başarmak; ulaşmak",
  "sentence": "You can achieve your goal.",
  "translation": "Hedefine ulaşabilirsin.",
  "phrase": "achieve a goal",
  "phraseTR": "bir hedefe ulaşmak",
  "level": "B1",
  "topic": "genel",
  "pos": "fiil",
  "personal": false
}
```

---

## 🛠️ Kullanılan Teknolojiler

Mevcut veri yapısı:
- JSON

Planlanan geliştirme ve entegrasyon alanları:
- HTML
- CSS
- JavaScript
- Responsive Web Design
- Scriptable (iOS)
- JSON API

*Bu liste projenin veri yapısını ve planlanan teknolojileri gösterir; henüz uygulanmamış teknolojiler tamamlanmış özellik olarak değerlendirilmemelidir.*

---

## 🚀 Geliştirme Yol Haritası

- [x] Kelime veri formatının oluşturulması
- [x] İngilizce-Türkçe kelime içeriklerinin hazırlanması
- [x] Örnek cümle ve kelime kalıplarının eklenmesi
- [x] Seviye ve konu bilgilerinin tanımlanması
- [ ] Kelime arama sistemi
- [ ] Seviye filtreleme sistemi
- [ ] Konu filtreleme sistemi
- [ ] Kullanıcı dostu arayüz
- [ ] Telefon düzeni ayarı
- [ ] Mobil görünüm optimizasyonu
- [ ] Scriptable entegrasyonu
- [ ] iPhone ana ekran widget'ı
- [ ] API veya JSON veri erişim sistemi
- [ ] Kişisel kelime listeleri
- [ ] Öğrenme ilerlemesinin takibi

---

## 📌 İçerik ve Veri Şeffaflığı

Kelime24 içerisinde yer alan örnekler özgün olarak hazırlanmıştır.

- İçerikler yapay zekâ desteğiyle hazırlanmıştır.
- Bağımsız bir dil uzmanı incelemesi yapılmamıştır.
- CEFR seviyeleri editoryal tahmindir.
- Veri seti resmî sınav kelime sıklığı listesi değildir.
- Bazı örnek cümleler birden fazla kelimenin öğrenilmesine katkı sağlayabilir.

Bu nedenle içerikler eğitim amaçlı yardımcı kaynak olarak değerlendirilmelidir.

---

## 🔒 Gizlilik ve Güvenlik

Kelime24 geliştirilirken kullanıcı gizliliği ve veri güvenliği dikkate alınacaktır.

Planlanan ilkeler:

- Gereksiz kişisel veri toplanmaması,
- Kullanıcı bilgilerinin korunması,
- Veri erişiminin kontrollü olması,
- API bağlantılarının güvenli şekilde yapılandırılması,
- Harici entegrasyonlarda güvenli veri aktarımı.

---

## 📅 Proje Durumu

**Kelime24 aktif geliştirme aşamasındadır.**

Yeni özellikler, arayüz düzenlemeleri ve mobil entegrasyonlar geliştirme sürecinde projeye eklenecektir.

---

## 💡 Vizyon

Kelime24'ü yalnızca bir kelime listesi olmaktan çıkararak kişiselleştirilebilir, mobil cihazlarla uyumlu ve günlük İngilizce öğrenme alışkanlığını destekleyen bir öğrenme platformuna dönüştürmek.

**Kelime24 — Her gün bir kelime, her gün bir adım ileri.**
