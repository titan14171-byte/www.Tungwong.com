ตั้งวง ชงเล่า — Photobooth Quiz | Server Upload Package V4
==========================================================

ไฟล์ใน ZIP นี้เป็น Static Website ต้องวางไฟล์ตามโครงสร้างเดิม โดยให้ index.html อยู่ที่ Document Root ของเว็บไซต์

โครงสร้างที่ต้องคงไว้:
- index.html
- css/styles.css
- js/app.js
- js/config.js
- assets/background.webp
- assets/logo.webp
- assets/photobooth-frame.png

วิธีนำขึ้น Server (เช่น cPanel):
1. สำรองไฟล์เว็บไซต์เดิมบน Server ก่อนเขียนทับทุกครั้ง
2. แตก ZIP บนเครื่องของคุณ
3. อัปโหลด “ไฟล์และโฟลเดอร์ภายใน ZIP” ไปยัง Document Root เช่น public_html/ (ไม่ใช่อัปโหลด ZIP ไว้เฉย ๆ)
4. ตรวจว่า public_html/index.html อยู่ที่ตำแหน่งถูกต้อง และ css/, js/, assets/ อยู่ระดับเดียวกัน
5. เปิด HTTPS/SSL ให้เรียบร้อย
6. ทดสอบหน้าแรก, ยืนยันอายุ, กล้อง, เลือกรูป, คำถาม 3 ข้อ, ผลลัพธ์, ดาวน์โหลด/แชร์ PNG บน iPhone
7. ใช้ GTM Preview / Tag Assistant ตรวจ container GTM-TTF7SWWM และตั้ง Google tag + GA4 Event Tags ภายใน GTM ก่อน Publish

ข้อควรระวัง:
- ต้องใช้ HTTPS สำหรับกล้องบนมือถือ; localhost ใช้เพื่อพัฒนาได้เท่านั้น
- package นี้เป็นเว็บไซต์แบบ Static ไม่มีฐานข้อมูลหรือ API Server ของตัวเอง
- Analytics จะไม่ส่ง custom events หากผู้เล่นไม่ให้ความยินยอม และต้องตั้งค่า Tag/Trigger ใน GTM ให้ครบก่อนใช้งานจริง
- หากเว็บไซต์เดิมมีไฟล์อยู่แล้ว อย่าลบไฟล์อื่นก่อนตรวจสอบ สำรองไฟล์เดิมไว้นอก Document Root
- ไม่รวมรหัสผ่าน Server, SSH key, FTP account หรือ Secret ใด ๆ
