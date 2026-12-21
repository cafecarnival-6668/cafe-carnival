# CAFE CARNIVAL — QR Ordering Website

यह एक शुरुआती full-stack website project है: customer menu/cart/order page, 10 table-specific QR codes, admin dashboard, SQLite order storage, live dashboard refresh, menu editing और WhatsApp Cloud API template notification integration.

## 1) चलाने के लिए
- Node.js 18 या नया इंस्टॉल करें.
- इस फोल्डर में terminal खोलें.
- `npm install`
- `.env.example` की कॉपी `.env` नाम से बनाएं.
- `ADMIN_PASSWORD` और `SESSION_SECRET` बदलें.
- `npm start`
- Customer demo: `http://localhost:3000/?table=1`
- Admin: `http://localhost:3000/admin`

## 2) Live website और QR
इसे Node.js hosting/VPS पर deploy करें. `.env` में `BASE_URL` को असली HTTPS domain से बदलें, जैसे `https://order.yourdomain.in`. इसके बाद Admin में 10 QR images डाउनलोड करके हर टेबल पर लगाएं. QR तभी सभी ग्राहकों के फोन पर काम करेंगे जब वेबसाइट public HTTPS URL पर deploy होगी.

## 3) WhatsApp notifications
- Meta WhatsApp Cloud API setup करके permanent access token और Phone Number ID लें.
- `.env` में `WHATSAPP_ACCESS_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID`, `WHATSAPP_TO=917236043532` भरें.
- Meta WhatsApp Manager में `cafe_new_order` नाम का approved message template बनाएं. Template body में पांच text placeholders क्रम से रखें: Order ID, Table, Customer, Items, Total. भाषा `en` या `.env` में चुनी भाषा रखें.
- Template approval के बाद server पर env values डालकर restart करें.
- सुरक्षा के लिए token कभी frontend code या public chat में न डालें.

WhatsApp पर business-initiated alert के लिए approved template और Meta account setup जरूरी हो सकता है. केवल WhatsApp नंबर डालने से automatic notification चालू नहीं होती. ग्राहक के ऑर्डर के बाद वेबसाइट WhatsApp chat भी खोलती है; ग्राहक को वहाँ Send दबाना होगा.

## 4) अभी की सीमाएं / production से पहले
- Admin password/session के लिए मजबूत secrets, HTTPS और hosting पर persistent disk जरूरी हैं.
- SQLite database file `cafe-carnival.sqlite` को persistent storage पर रखें और नियमित backup लें.
- इस starter में payment gateway, tax/GST invoice, inventory, printer integration और staff roles शामिल नहीं हैं.
- Admin live orders 5 सेकंड में refresh होते हैं; यह WebSocket push नहीं है.
- Demo menu prices editable हैं.
