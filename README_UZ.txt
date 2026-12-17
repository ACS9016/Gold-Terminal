GOLD TERMINAL v2.0 - ANDROID STUDIO LOYIHASI

Talablar: Android Studio (Ladybug yoki yangiroq), JDK 17, internet.

Yig'ish:
1. ZIP ni oching, Android Studio -> Open -> Gold_Terminal papkasi.
2. Gradle sync tugashini kuting.
3. Build -> Build Bundle(s) / APK(s) -> Build APK(s).
   Yoki terminalda:  ./gradlew assembleDebug   (Windows: gradlew.bat assembleDebug)
4. APK: app/build/outputs/apk/debug/app-debug.apk

Yangiliklar (v2.0):
- Gradle wrapper qo'shildi (buyruq satridan yig'ish mumkin)
- Rasmiy TradingView vidjetlari: jonli narx + Advanced Chart (EMA, RSI)
- Boshqa saytlarga o'tish bloklandi (tashqi brauzerga yo'naltiriladi)
- Fayl kirishi o'chirildi, zamonaviy "orqaga" tugmasi, ikonka
- Internet yo'qligi haqida xabar

Eslatma: o'quv/kuzatuv vositasi; BUY/SELL tavsiyasi bermaydi.
Vidjetlardan foydalanishda TradingView shartlariga rioya qiling (Google Play uchun ayniqsa).

KOMPYUTERSIZ YIG'ISH (GitHub orqali):
1. github.com da bepul akkaunt oching va yangi repository yarating.
2. Shu papkadagi hamma fayllarni (.github papkasi bilan) repository'ga yuklang
   (Add file -> Upload files).
3. Repository'da Actions -> "Build APK" -> Run workflow ni bosing.
4. 3-5 daqiqadan so'ng ish tugagach, pastdagi "Artifacts" bo'limidan
   GoldTerminal-debug-apk ni yuklab oling, ichidan app-debug.apk chiqadi.
5. APK ni telefonga o'tkazib o'rnating (Noma'lum manbalardan o'rnatishga ruxsat bering).
