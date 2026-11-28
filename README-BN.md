# FF Like Website Only (Demo)

এই ZIP-এ শুধু ওয়েবসাইট ও Node.js backend আছে—Telegram Bot নেই।

## Replit-এ চালানো
1. https://replit.com/ খুলে অ্যাকাউন্টে প্রবেশ করো।
2. Create App / Import code অপশন থেকে ZIP বা project upload করো (যদি ZIP import অপশন না থাকে, ফাইলগুলো Replit-এ upload করো)।
3. Shell-এ `npm install` চালাও।
4. Secrets/Environment Variables-এ `ADMIN_PASSWORD` নামে নিজের শক্তিশালী password সেট করো।
5. Run command `npm start` দিয়ে Run করো।
6. Replit-এর Preview/Webview-তে ওয়েবসাইট খুলবে।

## Local Node.js
1. `.env.example` থেকে `.env` তৈরি করো।
2. `ADMIN_PASSWORD` নিজের গোপন password দাও।
3. `npm install`
4. `npm start`
5. `http://127.0.0.1:3000`

## API
- `GET /api/packages`
- `POST /api/orders` JSON: `{"uid":"123456789","packageId":"p1"}`
- `GET /api/orders/:id`
- Admin header `x-admin-password` সহ `GET /api/admin/orders`
- Admin header সহ `PATCH /api/admin/orders/:id` JSON: `{"status":"PROCESSING"}`

স্ট্যাটাস: PENDING, PROCESSING, COMPLETED, FAILED।

## সতর্কতা
এটি শুধু order-management demo; বাস্তবে Free Fire-এ লাইক পাঠায় না। আসল লাইক পাঠানোর জন্য অনুমোদিত provider API লাগবে। এই ডেমোতে payment gateway নেই। Public launch-এর আগে HTTPS, database, rate limiting, backups এবং শক্তিশালী authentication যোগ করো।