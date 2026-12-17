SHIHAB SHOP POS PRO — সেটআপ নির্দেশিকা

এই ZIP-এ আছে:
1) index.html — দোকানের Admin Panel
2) manifest.json — ফোনে PWA হিসেবে ইনস্টল করার তথ্য
3) sw.js — বেসিক অফলাইন ক্যাশ
4) icon.svg — অ্যাপ আইকন

গুরুত্বপূর্ণ: ZIP আপলোড করলেই সরাসরি কাজ শুরু হবে না। প্রথমে Firebase Config বসাতে হবে।

ক) Firebase Config বসানো
1. index.html ফাইলটি খুলুন (কম্পিউটারে Notepad/VS Code; ফোনে কোনো text/code editor)।
2. FIREBASE_CONFIG = { ... } অংশ খুঁজুন।
3. Firebase Console > Project settings > Your apps > shihab shop > Config থেকে নিজের মানগুলো সংশ্লিষ্ট জায়গায় বসান।
4. PASTE_ দিয়ে শুরু হওয়া placeholder যেন না থাকে।
5. ফাইল Save করুন।

খ) GitHub-এ আপলোড
1. shihab-shop-pos-pro repository খুলুন।
2. Add file > Upload files নির্বাচন করুন।
3. ZIP আগে Extract করুন।
4. Extract করা ফোল্ডারের ভেতরের চারটি ফাইল (index.html, manifest.json, sw.js, icon.svg) repository-এর root-এ আপলোড করুন। ZIP ফাইলটি নিজে আপলোড করলেই ওয়েবসাইট চালু হবে না।
5. Commit changes চাপুন।

গ) GitHub Pages চালু
1. Repository > Settings > Pages।
2. Build and deployment: Deploy from a branch।
3. Branch: main; Folder: /(root)।
4. Save। প্রকাশিত URL একই Pages অংশে দেখাবে।

ঘ) লগইন
Firebase Console > Authentication > Users-এ আগে তৈরি করা admin email/password দিয়ে লগইন করুন।
Firebase Realtime Database Rules-এ কেবল নিজের Admin UID-কে অনুমতি দিন। Public read/write (true) করবেন না।

ডেটা:
- services, sales, customers, expenses, due — Realtime Database-এ থাকে।
- CSV ডাউনলোড Excel-এ খোলা যায়।
- Print / PDF দিয়ে রিপোর্ট বা রসিদ প্রিন্ট করা যায়।

সীমাবদ্ধতা ও পরবর্তী উন্নয়ন:
- এটি একটি প্রাথমিক এক-অ্যাডমিন POS সংস্করণ। পণ্য-স্টক, ক্রয়, একাধিক কর্মচারী, উন্নত লাভ-ক্ষতি, স্বয়ংক্রিয় ব্যাকআপ ও PDF/Excel ফরম্যাটেড রিপোর্ট এখনো যুক্ত নেই।
- Realtime Database-এ ডেটা মুছে গেলে তা ফিরিয়ে আনার জন্য আলাদা backup ব্যবস্থা দরকার।
- ফোনে ইনস্টল করতে GitHub Pages-এর HTTPS URL Chrome-এ খুলে browser menu থেকে Install app / Add to Home screen বেছে নিন।
