# GuruHans — PWA + APK Android

Paket ini dibuat dari file terakhir `GuruHans_kartu_kuis_dipulihkan.html`.
Logika materi, katalog, bank soal, jumlah soal, penilaian, navigasi, dan gaya halaman tetap berasal dari HTML tersebut. Perubahan web yang ditambahkan hanya metadata instalasi PWA dan pendaftaran service worker. APK memuat salinan HTML yang sama secara lokal melalui Android WebView.

## Isi paket

- `website/` — file PWA untuk diterbitkan ke GitHub Pages.
- `android/` — proyek Android Studio berbasis Java + Android WebView untuk menghasilkan APK.
- `.github/workflows/deploy-pwa.yml` — menerbitkan website PWA dari folder `website/`.
- `.github/workflows/build-android-apk.yml` — membangun APK debug melalui GitHub Actions.

## 1. Unggah paket ke GitHub

1. Buat repository baru di GitHub, misalnya `guruhans-app`.
2. Ekstrak ZIP paket ini di komputer.
3. Unggah seluruh isi folder `GuruHans_PWA_Android` ke akar repository dengan tetap mempertahankan struktur folder `website/`, `android/`, dan `.github/`. GitHub Desktop adalah cara termudah untuk mengunggah semua folder sekaligus.
4. Commit dan push ke branch `main`.

Paket sudah memiliki workflow untuk menerbitkan PWA dan membangun APK. Tidak perlu memindahkan `index.html` dari folder `website/` ke akar repository.

## 2. Aktifkan PWA di GitHub Pages

1. Di repository GitHub, buka **Settings → Pages**.
2. Pada **Build and deployment → Source**, pilih **GitHub Actions**.
3. Kembali ke tab **Actions**. Workflow **Deploy GuruHans PWA to GitHub Pages** akan berjalan otomatis setelah ada push ke `main` yang mengubah folder `website/`; workflow juga bisa dijalankan manual.
4. Setelah workflow berhasil, buka tautan website pada ringkasan job atau halaman **Settings → Pages**.
5. Di Android, buka tautan tersebut menggunakan Chrome. Pilih menu Chrome → **Install app** atau **Tambahkan ke layar utama**.

GitHub Pages bersifat publik ketika diterbitkan. Pada paket GitHub Free, repository untuk Pages harus publik. Materi dan kode di repository yang dipublikasikan dapat dilihat pengunjung; jangan menyimpan data pribadi siswa, kata sandi, atau rahasia di sana.

## 3. Hasilkan APK Android melalui GitHub Actions

1. Pastikan folder `android/` dan `.github/workflows/build-android-apk.yml` ikut ada di repository.
2. Buka tab **Actions**.
3. Pilih workflow **Build GuruHans Android APK** lalu klik **Run workflow**. Workflow juga berjalan otomatis saat ada perubahan pada folder `android/` di branch `main`.
4. Setelah selesai, buka hasil workflow dan unduh artifact **GuruHans-Android-debug-APK**.
5. Ekstrak ZIP artifact, lalu pasang `app-debug.apk` di perangkat Android. Android mungkin meminta izin memasang aplikasi dari sumber tersebut.

APK yang dihasilkan adalah **debug APK yang dapat dipasang untuk uji coba dan distribusi terbatas**. Untuk rilis resmi/Play Store, buat kunci penandatanganan release sendiri dan simpan kunci tersebut secara rahasia (misalnya sebagai GitHub Actions Secrets); jangan unggah kunci rilis ke repository.

## 4. Build APK dari Android Studio (opsional)

1. Buka Android Studio dan pilih **Open**.
2. Pilih folder `android/`.
3. Pastikan JDK 17 dan Android SDK API 37 tersedia.
4. Proyek menggunakan Android Gradle Plugin 9.6.0, Gradle 9.9.3, dan AndroidX WebKit 1.18.0. Skrip `gradlew`/`gradlew.bat` yang disertakan mengunduh Gradle 9.9.3 satu kali bila belum ada.
5. Jalankan `./gradlew assembleDebug` (Windows: `gradlew.bat assembleDebug`) dari folder `android/`, atau gunakan menu **Build → Build Bundle(s) / APK(s) → Build APK(s)** di Android Studio.

## Perilaku penyimpanan dan koneksi

- Materi, soal, dan gambar yang berada di HTML ikut dibundel; APK dapat membuka konten tersebut tanpa internet.
- PWA menyimpan app shell setelah pertama kali dibuka online; setelah cache berhasil dibuat, halaman utama dapat dibuka offline.
- Tautan referensi eksternal tetap memerlukan internet.
- File sumber terakhir menggunakan `localStorage` untuk data/progres lokal dan tidak menunjukkan integrasi Firebase/backend. Karena itu, data PWA di Chrome dan data APK di WebView adalah dua penyimpanan terpisah dan tidak otomatis tersinkron antarperangkat.
- Menghapus data browser atau data aplikasi Android dapat menghapus penyimpanan lokal pada konteks masing-masing.

## Memperbarui GuruHans

Jika ada revisi HTML baru, ganti `website/index.html` untuk PWA dan `android/app/src/main/assets/index.html` untuk APK. Untuk salinan APK, pertahankan bridge cetak Android yang berada di bagian paling bawah dokumen. Commit perubahan ke `main`; workflow terkait akan berjalan otomatis.
