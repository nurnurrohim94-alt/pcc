# Kamera Tajam (Samsung S21 FE, Android 8+)

1. Buka folder ini di Android Studio (Koala atau lebih baru), tunggu Gradle sync.
2. Unduh model ESRGAN TFLite (input 50x50, output 200x200), simpan sebagai:
   app/src/main/assets/esrgan.tflite
   Sumber: TensorFlow Hub "captain-pool/esrgan-tf2" (versi TFLite) atau contoh Super Resolution di tensorflow.org/lite/examples.
   Tanpa file ini, aplikasi tetap jalan dengan pertajam biasa.
3. Aktifkan USB debugging di S21 FE, colok, lalu Run.
Hasil tersimpan di Galeri > Pictures/KameraTajam.
