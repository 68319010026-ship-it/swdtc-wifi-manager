# SWDTC Wi-Fi Manager (Full-Stack Cloud Starter)

## โครงสร้างโฟลเดอร์
- `database/schema.sql` — นำไปรันใน TiDB Cloud SQL Editor
- `backend/` — Node.js + Express + mysql2 สำหรับ Deploy บน Render
- `frontend/` — ไฟล์หน้าเว็บ (วางไฟล์ `index.html`, `login.html`, `style.css`, `i18n.js`, `app.js` จาก repo เดิม + `config.js`)

## ลำดับการ Deploy
1. **TiDB Cloud:** สร้าง Cluster แล้วรัน `database/schema.sql`
2. **GitHub:** อัปโหลด `database/`, `backend/`, `frontend/` ขึ้น Repo
3. **Render:** สร้าง Web Service ชี้ Root Directory ไปที่ `backend`
   - Build Command: `npm install`
   - Start Command: `npm start`
   - ตั้งค่า Environment Variables ตาม `.env.example`
4. **Cloudflare Pages:** เชื่อมต่อ Repo ชี้ Root Directory ไปที่ `frontend` แล้วแก้ `config.js` ให้ชี้ไปที่ URL ของ Render
