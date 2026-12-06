# AI QURAN – APK বানানোর নিয়ম

1. GitHub-এ নতুন repository বানান (যেমন `ai-quran`)।
2. এই ZIP-এর সব ফাইল ও ফোল্ডার repository-তে আপলোড করুন (`.github` ফোল্ডারসহ)।
3. Repository-র **Actions** ট্যাবে যান। আপলোডের পর "Build APK" নিজে চলবে। না চললে বামে **Build APK** → **Run workflow** চাপুন।
4. ৫–১০ মিনিট পর সবুজ ✓ আসলে ওই run খুলুন।
5. নিচে **Artifacts** থেকে **AI-QURAN-apk** ডাউনলোড করুন।
6. ZIP খুলে `app-debug.apk` ফোনে ইনস্টল করুন (প্রয়োজনে "Unknown sources" চালু করুন)।

অ্যাপ বদলাতে চাইলে `www/index.html` বদলে commit করুন, নতুন APK নিজে তৈরি হবে।
