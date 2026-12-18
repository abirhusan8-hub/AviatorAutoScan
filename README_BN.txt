AVIATOR AUTO SCAN — Android project (phone-only cloud build package)

গুরুত্বপূর্ণ: এটি এখনো তৈরি APK নয়। এই ZIP-এ GitHub Actions cloud build workflow যোগ করা হয়েছে, যাতে ফোনের browser দিয়েই build চালানো যায়।

ফোন দিয়ে APK বানানোর সংক্ষিপ্ত ধাপ:
1. github.com-এ account খুলে Sign in করুন।
2. New repository তৈরি করুন; নাম দিন AviatorAutoScan এবং Public বা Private যেকোনোটি বেছে নিন।
3. ZIP-টি ফোনে Extract করুন।
4. GitHub repository-তে Add file > Upload files দিয়ে Extract করা ফোল্ডারের ভেতরের সব ফাইল ও .github ফোল্ডারসহ আপলোড করুন। ফাইলগুলো repository-র root-এ থাকতে হবে; AviatorAutoScan নামে আরেকটি ভেতরের folder-এ নয়।
5. Commit changes চাপুন।
6. Repository-র Actions tab খুলুন। Build Android APK workflow চলবে।
7. সবুজ check হলে workflow-তে ঢুকে Artifacts থেকে AviatorAutoScan-debug-apk ডাউনলোড করুন।
8. ZIP artifact Extract করে app-debug.apk ইনস্টল করুন। Android-এ unknown apps install অনুমতি চাইতে পারে।

সীমাবদ্ধতা:
- অ্যাপটি স্ক্রিনে দৃশ্যমান multiplier OCR দিয়ে পড়ার চেষ্টা করে; OCR ভুল করতে পারে।
- এটি পরবর্তী crash point জানে না বা নির্ভরযোগ্য betting signal দিতে পারে না।
- কোনো auto-bet বা auto-cashout নেই।
- এটি প্রথম সংস্করণের source project; APK build সফল হবে—এ নিশ্চয়তা নেই। Build error হলে Actions log পাঠান।

প্রকল্পের ফাইলগুলো GitHub repository-র root-এ রাখতে হবে।
