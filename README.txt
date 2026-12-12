वेबसाइट चालू करने का तरीका
1. supabase.com पर नया project बनाएँ। SQL Editor में schema.sql पेस्ट करके Run करें।
2. Authentication > Users > Add user से अपना ईमेल और पासवर्ड बनाएँ। उसका User UID कॉपी करके SQL Editor में चलाएँ:
   insert into admins values('यहाँ-UID');
3. Project Settings > API से Project URL और Publishable key (sb_publishable_...) लेकर index.html में SUPABASE_URL और SUPABASE_KEY में भरें।
   Secret key (sb_secret_...) कभी न डालें।
4. github.com पर नई repository में ये फ़ाइलें डालें, फिर vercel.com पर उसे Import करके Deploy करें।
5. एडमिन पैनल: आपकी-साइट का पता + #admin
