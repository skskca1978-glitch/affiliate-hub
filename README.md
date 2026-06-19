# ดีลพุ่ง — Affiliate Aggregator

เว็บแอป "ศูนย์รวมสินค้ามาแรง" พร้อม deploy บน Vercel

## โครงสร้างไฟล์
```
.
├── index.html        # หน้าเว็บหลักทั้งหมด (Grid, Tabs, Filter, Tracking) — vanilla JS ไม่ต้อง build
├── api/
│   ├── products.js    # Stub: จุดต่อยอดดึงข้อมูลจาก Affiliate API/Feed จริง
│   └── track.js        # Stub: จุดต่อยอดบันทึก click event เพื่อวิเคราะห์ performance
└── vercel.json
```

## Deploy ขึ้น Vercel
1. สร้าง repo ใหม่ใน GitHub แล้วอัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้
2. ไปที่ https://vercel.com/new แล้วเชื่อมต่อ repo
3. ไม่ต้องตั้งค่า Build Command ใด ๆ (เป็น static site + serverless functions อัตโนมัติ)
4. กด Deploy — เสร็จแล้ว

หรือใช้ Vercel CLI:
```bash
npm i -g vercel
cd affiliate-app
vercel
```

## สถานะปัจจุบัน (เฟส 1 — Demo/Frontend)
- `index.html` ใช้ **mock data** (ตัวแปร `PRODUCTS` ในไฟล์) เพื่อให้เห็นหน้าตา/UX ที่สมบูรณ์ทันที ไม่ต้องพึ่ง backend
- ระบบ filter, sort, category tab, lazy-load รูป, และ click tracking (บันทึกลง `localStorage` เป็น placeholder) ทำงานได้จริงแล้ว
- ปุ่ม "ดูราคา" และการคลิก Tile จะ redirect ไปยัง affiliate link พร้อม UTM tracking parameters (`utm_source`, `utm_medium`, `utm_campaign`, `ref`)

## สิ่งที่ต้องต่อเพื่อขึ้น production จริง (เฟส 2)
1. **เชื่อม Affiliate API จริง** ใน `api/products.js`
   - เช่น Shopee Affiliate, Lazada Open Platform, Involve Asia, Accesstrade
   - ใส่ API key เป็น Environment Variable บน Vercel (Project Settings → Environment Variables)
2. **ตั้ง Cron Job ให้รีเฟรช feed ทุก 6-12 ชม.**
   - เพิ่มใน `vercel.json`:
     ```json
     "crons": [{ "path": "/api/refresh-feed", "schedule": "0 */6 * * *" }]
     ```
   - สร้าง `api/refresh-feed.js` ที่ดึงข้อมูลใหม่ → ตรวจสอบลิงก์ตาย/หมดสต็อก → เขียนทับ cache
3. **เปลี่ยนจาก localStorage → DB จริงสำหรับ analytics**
   - แนะนำ Vercel KV, Vercel Postgres, หรือ Supabase
   - แก้ `trackClick()` ใน `index.html` ให้ยิง `fetch('/api/track', {...})` แทน localStorage (มีคอมเมนต์ไว้ในโค้ดแล้ว)
4. **แก้ frontend ให้ fetch จาก `/api/products` แทน mock array**
   - เปลี่ยนบรรทัด `const PRODUCTS = [...]` เป็น fetch ตอน init

## หมายเหตุดีไซน์
- Mobile-first: grid 2 คอลัมน์บนมือถือ ขยายเป็น 3-4 คอลัมน์บนจอใหญ่
- โทนสี: พื้นหลังเข้ม (ink) + accent ส้มแดง/ทอง เพื่อให้ปุ่ม CTA และ badge ส่วนลดสะดุดตาเร็วที่สุด
- ทุก tile ครบข้อมูลตัดสินใจภายในสายตาแรก: รูป, ชื่อย่อ, ราคา/ราคาก่อนลด, % ส่วนลด, badge สถานะ, ยอดขาย, ปุ่ม CTA
- รูปภาพใช้ lazy-load ผ่าน `IntersectionObserver` เพื่อความเร็วโหลดหน้า
