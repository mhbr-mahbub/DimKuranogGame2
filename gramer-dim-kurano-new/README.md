# গ্রামের ডিম কুড়ানো — Android APK

এই প্রজেক্টটি Android WebView অ্যাপ। গেমটি `app/src/main/assets/game.html` ফাইলে আছে।

## GitHub থেকে APK Build
1. নতুন GitHub repository তৈরি করুন (নাম: `gramer-dim-kurano`, branch `main`)।
2. এই ZIP extract করে এর ভেতরের সব ফাইল/ফোল্ডার repository root-এ upload করুন। `.github/workflows/android.yml` path-টি ঠিক রাখতে হবে।
3. সব commit করুন।
4. Actions → Build Android APK → Run workflow।
5. Build সফল হলে run page-এর Artifacts থেকে `GramerDimKurano-APK` download করুন; ZIP extract করে `app-debug.apk` ইনস্টল করুন।
