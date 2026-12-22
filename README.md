# ตั้งวง ชงเล่า — Photobooth Quiz V6

เว็บกิจกรรม Photobooth แบบ HTML/CSS/JavaScript ไม่ใช้ AI Generate ภาพ และไม่ส่งรูปผู้เล่นออกจากอุปกรณ์

## โครงสร้างโปรเจกต์

```text
photobooth-quiz-source-v6/
├── index.html
├── css/styles.css
├── js/config.js                 # ต้องใส่ Google Apps Script Web App URL
├── js/app.js                    # กล้อง, คำถาม, ผลลัพธ์ 9 ทรง, PNG และส่ง Event เข้า Sheets
├── assets/                      # โลโก้, พื้นหลัง, กรอบ Photobooth
├── google-sheets-backend/Code.gs
├── google-sheets-backend/appsscript.json
├── google-sheets-backend/SETUP-GUIDE.md
└── README-GOOGLE-SHEETS.md
```

## ข้อมูลที่บันทึกใน Google Sheets

มี 2 แท็บ:

- `Events`: หนึ่งแถวต่อหนึ่ง Event; มีเวลาไทย, วันที่, เวลา, ชื่อ Event, Count (1 ต่อ Event), Session ID แบบไม่ระบุตัวตน, Device, OS, Browser, เมือง/จังหวัด/ประเทศโดยประมาณ, Location Source, Venue Code, ผลลัพธ์, แบรนด์, สูตร, วิธีรับรูป และ Referrer Host
- `Daily Summary`: ยอดรายวัน — Unique Sessions, เริ่มเล่น, ยืนยันอายุ, ยืนยันรูป, ตอบคำถามครบ, เปิดผลลัพธ์, กดดาวน์โหลด, กดแชร์ และ Total Events

Event names: `session_start`, `activity_start`, `age_gate_confirmed`, `photo_confirmed`, `quiz_completed`, `result_view`, `photobooth_download_action`, `photobooth_share_action`.

## ต้องตั้งค่าก่อนเปิดใช้งานจริง

1. สร้าง Google Sheet ของกิจกรรม
2. เปิด **Extensions > Apps Script** แล้ววาง `google-sheets-backend/Code.gs`
3. รัน `setupSheet()` หนึ่งครั้งและอนุญาตสิทธิ์
4. เลือก **Deploy > New deployment > Web app**; เลือก Execute as owner/Me และให้ผู้เล่นส่ง POST ได้ (`Anyone`)
5. คัดลอก URL ที่ลงท้าย `/exec`
6. ในเวอร์ชันนี้ตั้งค่า URL ไว้ใน `js/config.js` แล้ว หากเปลี่ยน deployment ให้แก้ `googleSheetsEndpoint`
7. Deploy เว็บผ่าน HTTPS
8. ทดสอบยินยอมเก็บสถิติและเล่นครบ Flow จากนั้นตรวจแท็บ `Events` และ `Daily Summary`

คำแนะนำละเอียดอยู่ใน `README-GOOGLE-SHEETS.md`. ยังไม่เชื่อมกับ Google Account จริงจนกว่าจะ deploy Apps Script และใส่ endpoint URL ของเจ้าของชีต

## Location และความเป็นส่วนตัว

ระบบขอความยินยอมก่อนเริ่มเก็บ Event. หลังยินยอม เว็บใช้ GeoJS เพื่อประมาณเมือง/จังหวัด/ประเทศจาก public IP (ไม่ใช้ GPS). GeoJS จะเห็น public IP ในคำขอ แต่โค้ดไม่เก็บ IP, latitude หรือ longitude ลง Sheet. พื้นที่อาจคลาดเคลื่อนจาก VPN หรือเครือข่ายมือถือ; หากต้องการแยกสถานที่จัดงานที่แม่นยำ ให้ใช้ QR URL เช่น `?venue=centralworld`, `?venue=bitec`, `?venue=themall`.

ไม่เก็บรูปภาพ, คำตอบรายข้อ, ชื่อ, เบอร์โทร หรืออีเมล. ผู้เล่นที่ปฏิเสธ consent ยังเล่นได้ แต่จะไม่ถูกนับในสถิติ. `Unique Sessions` คือ session ที่ยินยอมและส่ง Event สำเร็จ ไม่ใช่บุคคลจริงแบบยืนยันตัวตน.

## ข้อจำกัด

- โค้ดพร้อมให้ติดตั้ง แต่ต้อง deploy Web App ใน Google Account ของเจ้าของกิจกรรม จึงจะมี endpoint ให้เว็บไซต์ส่งข้อมูลได้
- endpoint เป็น public web app สำหรับรับ Event จึงมีความเสี่ยงจากการส่งข้อมูลปลอม/สแปม แม้โค้ดจำกัด Event list, payload size และ deduplicate แล้วก็ตาม
- Browser ใช้ `no-cors` เพื่อเข้ากับ Apps Script redirect จึงอ่านข้อความตอบกลับจากหน้าเว็บไม่ได้ ต้องตรวจความสำเร็จจาก Google Sheet จริง
- V6 ถอด GTM/GA event tracking ออกจากเวอร์ชันใช้งานเพื่อให้ Google Sheets เป็นจุดเก็บสถิติหลัก; ไฟล์ V5 ที่มี GTM เก็บไว้ใน Full Backup สำหรับ rollback

## เช็กลิสต์ทดสอบก่อน Launch

- [x] `googleSheetsEndpoint` ชี้ไปยัง Web App URL ที่ลงท้าย `/exec` (URL ที่ผู้ใช้ให้มาตั้งค่าไว้แล้ว)
- [ ] Deploy ผ่าน HTTPS
- [ ] Consent แสดงและปฏิเสธได้
- [ ] เมื่อยินยอม มี `session_start` เข้าแท็บ Events
- [ ] ทดสอบ `activity_start`, `photo_confirmed`, `quiz_completed`, `result_view`
- [ ] กดบันทึก/แชร์แล้วเห็น Download/Share Event
- [ ] ตรวจ Device, OS, Browser, Location, Date และ Count
- [ ] ตรวจ Daily Summary เพิ่มยอดถูกต้อง
- [ ] ใช้ `?venue=centralworld` หรือ Venue Code จริงเพื่อทดสอบแยกสถานที่
- [ ] ทดสอบบน iPhone, Android และ Desktop
