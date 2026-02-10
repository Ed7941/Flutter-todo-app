# Flutter To-Do List App 📝

Güzel, işlevsel ve kullanıcı dostu bir Flutter To-Do List uygulaması.

## ✨ Özellikler

- ✅ Görev ekleme, düzenleme ve silme
- ✅ Görev tamamlanma durumu işaretleme
- ✅ Son tarih (Due Date) belirleme
- ✅ Yerel veri saklama (SharedPreferences)
- ✅ Aktif/Tamamlanan görevleri ayrı sekmelerinde gösterme
- ✅ Material Design arayüz
- ✅ Türkçe dil desteği

## 🛠️ Gereksinimler

- Flutter SDK >= 3.0.0
- Dart >= 3.0.0
- Android SDK (APK için)

## 📦 Kurulum

### 1. Projeyi klonlayın
```bash
git clone https://github.com/Ed7941/flutter-todo-app.git
cd flutter-todo-app
```

### 2. Bağımlılıkları yükleyin
```bash
flutter pub get
```

### 3. Uygulamayı çalıştırın

**Emülatörde:**
```bash
flutter run
```

**Gerçek cihazda:**
```bash
flutter run
```

## 🚀 APK Çıkarma

### Seçenek 1: Komut Satırından (En Kolay)

```bash
# Release APK oluştur
flutter build apk --release

# APK konumu:
# build/app/outputs/flutter-apk/app-release.apk
```

### Seçenek 2: Bölünmüş APK (Farklı Cihazlar için)

```bash
# Bölünmüş APK oluştur
flutter build apk --split-per-abi --release

# APK konumu:
# build/app/outputs/flutter-apk/
# - app-armeabi-v7a-release.apk
# - app-arm64-v8a-release.apk
# - app-x86-release.apk
# - app-x86_64-release.apk
```

### Seçenek 3: Android Studio İle

1. Android Studio'yu açın
2. Projeyi aç (flutter-todo-app)
3. Build → Build Bundle(s) / APK(s) → Build APK(s)
4. Oluşturulan APK'ları `build/app/outputs/flutter-apk/` içinde bulun

## 📱 Cihaza Yükleme

### APK'yi Cihaza Yükleme
```bash
flutter install
```

Veya APK dosyasını doğrudan cihaza kopyalayın ve çalıştırın.

## 🏗️ Proje Yapısı

```
flutter-todo-app/
├── lib/
│   ├── main.dart                 # Uygulamanın giriş noktası
│   ├── models/
│   │   └── todo_model.dart       # To-Do veri modeli
│   ├── providers/
│   │   └── todo_provider.dart    # State Management (Provider)
│   ├── screens/
│   │   └── home_screen.dart      # Ana ekran
│   └── widgets/
│       ├── todo_item.dart        # Task gösterme widget'ı
│       ├── add_todo_dialog.dart  # Görev ekleme dialogu
│       └── edit_todo_dialog.dart # Görev düzenleme dialogu
├── pubspec.yaml                  # Project dependencies
└── README.md                      # Bu dosya
```

## 📚 Kullanılan Paketler

- **provider (^6.0.0)**: State yönetimi
- **intl (^0.19.0)**: Tarih formatı
- **shared_preferences (^2.2.0)**: Yerel veri saklama

## 🎮 Nasıl Kullanılır

1. **Görev Ekle**: Sağ alttaki "+" butonuna tıklayın
2. **Görev Tamamla**: Sol taraftaki checkbox'ı işaretleyin
3. **Görev Düzenle**: Görevin üzerinde sağ tıklayın → "Düzenle"
4. **Görev Sil**: Görevin üzerinde sağ tıklayın → "Sil"
5. **Tablar**: Alt navigation bar'dan "Aktif", "Tamamlanan" ve "Tümü" sekmelerine geçin

## 🐛 Sorun Giderme

### APK Oluştururken Hata Alıyorsam?

```bash
# Gradle cache'i temizle
flutter clean
flutter pub get

# Tekrar dene
flutter build apk --release
```

### Bağımlılık Hatası?

```bash
# Pub cache'i güncelle
flutter pub get
flutter pub upgrade
```

### Android SDK Hatası?

Flutter ortamını kontrol edin:
```bash
flutter doctor
```

## 📝 Geliştirme Notları

- SharedPreferences kullanarak veriler yerel cihazda saklanır
- Provider pattern ile state management sağlanır
- Material Design 3 arayüzü kullanılır
- Türkçe arayüz

## 🔄 GitHub Actions ile Otomatik Build

Repository'ye push yaptığınızda otomatik olarak APK oluşturulur. "Actions" sekmesinden indirebilirsiniz.

## 📄 Lisans

Bu proje MIT Lisansı altında açıktır.

## 👨‍💻 Geliştirici

- GitHub: [@Ed7941](https://github.com/Ed7941)

## 🤝 Katkıda Bulunun

Issues açabilir veya pull requests gönderebilirsiniz!

---

**Eğer beğendiyseniz ⭐ star vermeyi unutmayın!**