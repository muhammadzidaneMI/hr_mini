# Setup Proyek hr_mini

1. Pastikan Flutter SDK versi stabil terbaru sudah terpasang (`flutter --version`).
2. Unduh package: `flutter pub get`
3. Generate file mock: `dart run build_runner build --delete-conflicting-outputs`
4. Jalankan test: `flutter test`
5. Untuk build rilis bertanda tangan, buat file `android/key.properties` lokal Anda sendiri (jangan pernah di-commit ke Git).
