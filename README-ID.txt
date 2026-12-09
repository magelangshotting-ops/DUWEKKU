DUWEKKU — Proyek Android (WebView)

STATUS
Ini adalah proyek sumber Android Studio untuk membungkus prototipe DUWEKKU.html menjadi aplikasi Android. File APK belum dikompilasi.

CARA MEMBUAT APK
1. Buka Android Studio.
2. Pilih Open, lalu pilih folder DUWEKKU-Android.
3. Tunggu Gradle Sync selesai dan izinkan Android Studio memasang Android SDK Platform 35 jika diminta.
4. Pilih Build > Build Bundle(s) / APK(s) > Build APK(s).
5. APK debug biasanya muncul di app/build/outputs/apk/debug/app-debug.apk.

CATATAN
- Aplikasi memuat HTML dari assets lokal; antarmuka dan penyimpanan web lokal berasal dari prototipe.
- Akses kamera/pilih foto ditangani melalui pemilih file Android.
- Pengenalan suara menggunakan dukungan WebView/perangkat dan mungkin berbeda antarperangkat.
- Pembacaan OCR struk membutuhkan internet saat pustaka OCR dimuat.
- Uji backup dan pemulihan sebelum menyimpan data penting.
