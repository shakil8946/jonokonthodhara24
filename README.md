# জনকণ্ঠধারা 24 — News Website Starter

মোবাইল-ফ্রেন্ডলি বাংলা নিউজ সাইটের starter project। এতে হোমপেজ, ক্যাটাগরি, সার্চ, নিউজ ডিটেইল, Supabase-ভিত্তিক লগইন ও Admin CRUD UI আছে। ডেমো নিউজ প্রথমে দেখা যাবে। Supabase যুক্ত না করা পর্যন্ত Admin Panel কার্যকর হবে না।

## গুরুত্বপূর্ণ নিরাপত্তা
- Supabase-এর `service_role` key কখনো frontend-এ দেবেন না। শুধু Project URL ও anon/publishable key ব্যবহার করুন।
- Admin ব্যবহারকারীর `app_metadata.role` অবশ্যই `admin` করতে হবে; সাধারণ user metadata নয়।
- বাস্তব নিউজ প্রকাশের আগে তথ্য, ছবি ব্যবহারের অধিকার ও সূত্র যাচাই করুন।
- Adsterra approval না পাওয়া পর্যন্ত ad code যোগ করবেন না। বিজ্ঞাপনে ক্লিক করতে পাঠককে বলবেন না।

## ১) Supabase সেটআপ
1. https://supabase.com এ একটি project তৈরি করুন। Free plan দিয়ে শুরু করা যায়; বর্তমান usage limit ও শর্ত দেখুন।
2. Dashboard → SQL Editor → `supabase.sql` ফাইলের SQL চালান।
3. Authentication → Users থেকে নিজের admin user তৈরি করুন (email/password)।
4. Authentication → Users-এ user খুলে app_metadata-তে `{"role":"admin"}` সেট করুন। Dashboard-এ app_metadata edit করার সুবিধা না থাকলে Supabase-এর server-side Admin API দিয়ে সেট করুন; service role key কখনো browser-এ রাখবেন না।
5. Project Settings → API থেকে Project URL এবং anon/publishable key কপি করুন।

## ২) লোকালি পরীক্ষা / Build
Node.js environment-এ:
```bash
cp .env.example .env
# .env-এ VITE_SUPABASE_URL ও VITE_SUPABASE_ANON_KEY বসান
npm install
npm run dev
npm run build
```

## ৩) Cloudflare Pages-এ প্রকাশ
1. পুরো project GitHub repository-তে upload করুন।
2. Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git।
3. Repository নির্বাচন করুন। Build command: `npm run build`; Build output directory: `dist`।
4. Settings → Environment variables-এ `VITE_SUPABASE_URL` এবং `VITE_SUPABASE_ANON_KEY` যোগ করুন।
5. Deploy করুন। পরের GitHub push-এ স্বয়ংক্রিয় redeploy হবে।

## ৪) Admin Panel ব্যবহার
সাইটের উপরের “অ্যাডমিন” বাটনে গিয়ে admin email/password দিয়ে login করুন। তারপর নতুন সংবাদ লিখুন, category, image URL, summary, full text ও author দিন।

## সীমাবদ্ধতা / পরের উন্নয়ন
- এই starter-এ image upload নেই; আপাতত public image URL ব্যবহার করা হয়। পরের ধাপে Supabase Storage যোগ করা যায়।
- SEO metadata বর্তমানে basic; প্রতিটি article-এর dynamic title/description, sitemap, robots.txt ও Open Graph পরের ধাপে যোগ করা উচিত।
- Public contact email ও social links এখন placeholder; প্রকাশের আগে নিজের সঠিক তথ্য বসান।
- এটি পূর্ণাঙ্গ সংবাদ-সম্পাদনা CMS-এর starter, স্বয়ংক্রিয় সংবাদ সংগ্রহ বা যাচাই ব্যবস্থা নয়।
