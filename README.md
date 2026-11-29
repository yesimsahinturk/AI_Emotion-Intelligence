# AI Emotion Intelligence

**Duyguları Anla, İletişimi Güçlendir.**

İş görüşmelerinde adayın yüz ifadesi, ses tonu ve konuşma içeriğinden gelen sinyalleri birlikte değerlendiren, görüşmeciye iletişim önerileri sunan bir web prototipi. Tüm analiz tarayıcıda çalışır; ham görüntü ve ses kaydedilmez.

> Sonuçlar gözlemlenebilir sinyallere dayalı **olasılıksal tahminlerdir**. Sistem adayın işe uygunluğunu, dürüstlüğünü veya kişiliğini puanlamaz ve işe alım kararını otomatikleştirmek için kullanılamaz.

## Özellikler

- **Yüz analizi:** face-api (TinyFaceDetector, 68 nokta, 7 ifade) + kaş, göz, ağız köşesi, dudak sıkma ve gülümseme ölçümleri
- **Ses analizi:** perde, şiddet, titreme, konuşma hızı, duraksama, tonlama, cümle sonu tonu (Web Audio)
- **Dil analizi:** TR/EN otomatik dil tespiti, duygu kelimeleri, olumsuzluk, çekince ve ironi işaretleri
- **Çok modlu birleştirme:** kanallar çelişirse kesin yorum yerine "belirsiz" ve uyuşmazlık uyarısı
- **Mülakat asistanı**, anlık uyarılar, soru bazında zaman çizelgesi
- **Mülakat sonu raporu** ve PDF dışa aktarma
- **Açık rıza yönetimi**, izinli görüşme geçmişi, TR/EN arayüz
- **Simülasyon modu:** açıkça etiketlenmiş yapay girdilerle tanıtım

## Çalıştırma

Dosyayı çift tıklayarak açmayın; model dosyaları ve kamera yalnızca bir yerel sunucu üzerinden çalışır.

**VS Code:** klasörü açın → *Live Server* eklentisini kurun → `index.html` üzerinde sağ tık → *Open with Live Server*.

**Komut satırı:**

```bash
python -m http.server 8000
# veya
npx serve .
```

Ardından `http://localhost:8000` adresini Chrome veya Edge ile açın (otomatik transkript bu tarayıcılarda çalışır).

## Proje yapısı

```
index.html     arayüz ve analiz motoru
face-api.js    yüz analizi kütüphanesi (@vladmandic/face-api 1.7.13)
models/        yüz modeli ağırlıkları
```

Model ağırlık dosyaları `.wasm` uzantısıyla yeniden adlandırılmıştır (içerik ikili ağırlık verisidir; manifest dosyaları bu adlara göre güncellenmiştir).

## Sınırlamalar

- Ses ve metin → duygu eşlemesi eğitilmiş bir model değil, açıkça tanımlanmış kurallardır.
- Yüklenen videodaki konuşma otomatik yazıya dökülmez.
- Otomatik konuşma tanıma tarayıcının hizmetini kullanır; bu hizmet sesi sunucuda işleyebilir.

## Lisans ve üçüncü taraf bileşenler

- [@vladmandic/face-api](https://github.com/vladmandic/face-api) — MIT
- html2canvas, jsPDF — MIT (CDN üzerinden yüklenir)
