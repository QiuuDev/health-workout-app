# Health Workout App (Flutter + Firebase)

Aplikasi mobile kebugaran berbasis **Flutter** dan **Firebase** untuk mencatat data kesehatan pengguna, menghitung **BMI (Body Mass Index)**, serta menampilkan rekomendasi latihan (*workout*) yang sesuai beserta halaman detail latihannya.

## Fitur Utama

- **Autentikasi Pengguna:** pendaftaran (`register_screen.dart`) dan login (`login_screen.dart`) terintegrasi dengan Firebase Auth (`auth_controller.dart`, `firebase_auth.dart`).
- **Pencatatan Kesehatan & BMI (`health_screen.dart`):** pengelolaan data kesehatan pengguna (`data_health.dart`, `service_health.dart`) untuk menilai kondisi kebugaran.
- **Rekomendasi Latihan (`recommendation_screen.dart`):** menampilkan daftar program workout berdasarkan data kesehatan pengguna (`workout_recomendation.dart`, `service_workout_recomendation.dart`).
- **Detail Latihan (`detail_workout_screen.dart`):** menampilkan rincian gerakan/latihan yang dipilih.

## Tech Stack

- **Framework:** Flutter (Dart)
- **Backend & Auth:** Firebase Authentication & Cloud Firestore / Firebase Services

## Struktur Proyek

```text
lib/
├── main.dart
├── firebase_options.dart
├── firebase_auth/
│   ├── auth_controller.dart
│   └── firebase_auth.dart
├── models/
│   ├── data_health.dart
│   └── workout_recomendation.dart
├── services/
│   ├── service_health.dart
│   └── service_workout_recomendation.dart
└── screens/
    ├── login_screen.dart
    ├── register_screen.dart
    ├── health_screen.dart
    ├── recommendation_screen.dart
    └── detail_workout_screen.dart
```

## Cara Menjalankan

1. Clone repositori dan install dependensi:
   ```bash
   git clone https://github.com/QiuuDev/health-workout-app.git
   cd health-workout-app
   flutter pub get
   ```
2. **Konfigurasi Firebase sendiri:** tambahkan proyek Firebase Anda menggunakan `flutterfire configure` dan letakkan `google-services.json` (Android) / `GoogleService-Info.plist` (iOS) sesuai panduan di [GITHUB_SETUP.md](GITHUB_SETUP.md).
3. Jalankan aplikasi:
   ```bash
   flutter run
   ```

---

Proyek oleh [Muhammad Qodri (@QiuuDev)](https://github.com/QiuuDev)
