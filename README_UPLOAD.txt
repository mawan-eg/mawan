تعليمات رفع موقع موان (mawan-eg.com):
1. فك الضغط وارفع كل الملفات والمجلدات (index.html + assets/ + robots.txt + sitemap.xml + site.webmanifest) إلى المجلد الرئيسي للاستضافة (public_html أو Netlify / Cloudflare Pages / GitHub Pages).
2. تنبيه مهم للموبايل: لا تفتح index.html مباشرة من مدير ملفات الأندرويد (content://) لأن الأندرويد يمنع تحميل مجلد assets/ محلياً — الموقع يظهر بكامل تصميمه وصوره بمجرد رفعه على الاستضافة أو فتحه عبر سيرفر محلي (http://localhost).
3. لتحويل Tailwind إلى ملف CSS محلي مضغوط (tailwind.min.css):
   شغّل الأمرين التاليين في مجلد الموقع على الكمبيوتر:
   npm install
   npm run build:css
   ثم استبدل سطري Tailwind في index.html بـ:
   <link rel="stylesheet" href="tailwind.min.css" />
