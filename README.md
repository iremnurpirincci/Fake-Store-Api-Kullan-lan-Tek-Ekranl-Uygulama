# Android Fake Store Client

[Fake Store API](https://fakestoreapi.com/) üzerinden ürünleri çekip başlık, fiyat ve görselleriyle listeleyen tek ekranlı Android uygulaması. Mobil uygulama geliştirme dersi ödevi olarak, MVVM yapısını ve ağ isteklerini uygulamak için geliştirildi.

## Teknolojiler

- Kotlin, Android SDK 34 (en düşük SDK 24)
- MVVM: ViewModel, LiveData, Data Binding
- Retrofit ve Gson ile ağ istekleri
- Glide ile görsel yükleme
- RecyclerView

## Proje yapısı

```
app/src/main/java/com/iremnurpirincci/odev3/
  model/        Ürün veri sınıfı
  service/      Retrofit arayüzü ve istemcisi
  viewmodel/    Veri, yükleniyor ve hata durumları
  view/         MainActivity
  adapter/      RecyclerView adaptörü
  util/         Glide yardımcı fonksiyonu
docs/screenshots/   Ekran görüntüleri
```

## Çalıştırma

1. Repoyu klonlayın ve Android Studio ile açın.
2. Gradle eşitlemesinin bitmesini bekleyin (JDK 17 gerekir).
3. SDK 24 veya üstü bir emülatörde ya da cihazda çalıştırın. İnternet bağlantısı gerekir.

Komut satırından derlemek için (Android SDK kurulu olmalıdır):

```bash
./gradlew assembleDebug        # Windows: gradlew.bat assembleDebug
```

## Lisans

[MIT](LICENSE)
