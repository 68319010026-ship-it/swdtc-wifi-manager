# Wi-Fi Account Management Website (3 Languages)

## ไฟล์ทั้งหมดในชุดนี้
- `login.html` — หน้าเข้าสู่ระบบผู้ดูแล (Login Page)
- `index.html` — หน้าแดชบอร์ดจัดการบัญชีผู้ใช้ Wi-Fi, สร้าง Voucher และตั้งค่าระบบ
- `style.css` — สไตล์ดีไซน์ Modern Dark Glass รองรับหน้าจอมือถือและเดสก์ท็อป
- `i18n.js` — ระบบเปลี่ยน 3 ภาษา (ไทย / English / 中文)
- `app.js` — ระบบ CRUD เพิ่ม/ลบ/แก้ไข/ค้นหา/กรองสถานะ/Export CSV (เก็บข้อมูลด้วย localStorage)
- `Dockerfile` & `docker-compose.yml` — สำหรับรันบน Docker พอร์ต `8080`

## ข้อมูลทดลองเข้าสู่ระบบ
- **Username:** `admin`
- **Password:** `admin123`

## วิธีรันใช้งาน
1. **เปิดดูทันที:** ดับเบิลคลิกไฟล์ `login.html`
2. **รันด้วย Docker:**
   ```bash
   docker-compose up -d --build
   ```
   จากนั้นเปิดเบราว์เซอร์ไปที่ `http://localhost:8080/login.html`
