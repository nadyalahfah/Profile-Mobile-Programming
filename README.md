# Profile Mobile Programming

Project ini merupakan aplikasi mobile sederhana yang dibuat menggunakan Flutter. Project ini berisi tampilan halaman profil yang menampilkan informasi diri dalam bentuk profile card.

Project ini dibuat sebagai latihan pada mata kuliah Mobile Programming untuk memahami penggunaan widget Flutter dan cara membuat tampilan aplikasi yang sederhana dan responsive.

## Tampilan Profile

Halaman profile berisi beberapa informasi, seperti:

* Foto atau avatar
* Nama
* NIM
* Kelas
* Email
* Cita-cita

Selain menampilkan informasi, terdapat juga tombol `Edit Profile` dan beberapa interaksi pada halaman profile.

## Fitur

Beberapa fitur yang terdapat pada aplikasi ini:

* Menampilkan informasi profile
* Tampilan dengan background gradient
* Penggunaan card untuk menampilkan informasi
* Tombol Edit Profile
* Feedback menggunakan SnackBar ketika tombol Edit Profile ditekan
* Animasi pada avatar ketika ditekan
* Tampilan dapat menyesuaikan ukuran layar

Pada bagian avatar digunakan `GestureDetector` untuk mendeteksi ketika avatar ditekan. Setelah ditekan, ukuran avatar akan berubah menggunakan animasi `ScaleTransition`.

Tombol `Edit Profile` juga memiliki event ketika ditekan dan akan menampilkan pesan `Edit Profile clicked` menggunakan `SnackBar`.

## Teknologi yang Digunakan

* Flutter
* Dart
* Material Design
* Google Fonts

Pada project ini digunakan package `google_fonts` untuk menggunakan font Poppins pada tampilan aplikasi.

## Struktur Project

Bagian utama dari project:

```text
Profile-Mobile-Programming/
├── android/
├── assets/
├── fonts/
├── ios/
├── lib/
│   └── main.dart
├── linux/
├── macos/
├── test/
├── web/
├── windows/
├── .gitignore
├── .metadata
├── pubspec.yaml
└── README.md
```

File utama yang digunakan untuk membuat tampilan aplikasi berada pada:

```text
lib/main.dart
```

Di dalam file tersebut terdapat `MyProfileApp` sebagai aplikasi utama dan `ProfileScreen` sebagai halaman profile.

## Cara Menjalankan

Pastikan Flutter sudah terinstall di komputer.

Clone repository:

```bash
git clone https://github.com/nadyalahfah/Profile-Mobile-Programming.git
```

Masuk ke folder project:

```bash
cd Profile-Mobile-Programming
```

Kemudian jalankan:

```bash
flutter pub get
flutter run
```

Project dapat dijalankan menggunakan emulator Android, perangkat Android, atau platform lain yang didukung oleh Flutter.

## Tujuan

Project ini dibuat untuk mempraktikkan dasar-dasar pembuatan aplikasi mobile menggunakan Flutter, terutama dalam penggunaan widget, layout, styling, event, dan animasi sederhana.
