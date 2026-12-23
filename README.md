# click. Digital Studio

موقع عرض الدعوات الرقمية التفاعلية بتاعة click. Digital Studio.

## محتويات المجلد

- `index.html`: الصفحة الرئيسية للموقع.
- `i18n-en.js`: الترجمة الإنجليزي (العربي هو الأساسي).
- `invitations/`: ملف HTML لكل دعوة تفاعلية (٥٠ دعوة).
- `thumbs/`: صور الكروت المصغّرة للدعوات.
- `formats/`: نماذج البوست والستوري والكارت المطبوع.
- `videos/`: بوسترات فيديوهات الدعوة. ملفات الـ MP4 بتتحط هنا بنفس الاسم (مثال: `v-envelope.mp4`).

## قبل الرفع

افتحي `index.html` ودوري على `const WHATSAPP=''`، وحطي رقمك بالصيغة الدولية من غير `+`، مثال: `const WHATSAPP='201012345678'`.

## النشر على Cloudflare Pages

1. ادخلي على Cloudflare Dashboard، واختاري Workers & Pages، وبعدين Create، وبعدين Pages.
2. اختاري واحدة من الطريقتين:
   - **Connect to Git:** وصّلي الريبو ده. سيبي Build command فاضي، وخلي Output directory `/`.
   - **Upload assets:** ارفعي المجلد ده زي ما هو.
3. اللينك هيطلع بالشكل ده: `https://click-digital-studio.pages.dev`

الموقع ملفات ثابتة بس، ومش محتاج أي build.
