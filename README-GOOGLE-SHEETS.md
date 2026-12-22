# เชื่อม Photobooth กับ Google Sheets

## สิ่งที่จะได้
- แท็บ `Events`: หนึ่งแถวต่อหนึ่ง Event พร้อมวันที่/เวลา (Asia/Bangkok), Device, OS, Browser, เมือง/จังหวัด/ประเทศโดยประมาณ, จุดงาน, Event และผลลัพธ์ทรง
- แท็บ `Daily Summary`: สรุปยอดรายวัน เช่น Unique Sessions, Activity Starts, Photos Confirmed, Quizzes Completed, Downloads, Shares และ Total Events
- ระบบไม่เก็บรูปภาพ ไม่เก็บคำตอบรายข้อ ไม่บันทึก IP/พิกัด latitude-longitude ลงชีต

## ขั้นตอนตั้งค่า (ทำในบัญชี Google ของเจ้าของกิจกรรม)
1. สร้าง Google Sheet ใหม่ เช่น `ตั้งวง ชงเล่า — Photobooth Tracking`.
2. ในชีต เลือก **Extensions > Apps Script**.
3. เปิด `Code.gs` เดิม แล้วแทนที่ด้วยเนื้อหาใน `Code.gs` ที่มาพร้อมแพ็กเกจนี้ จากนั้นกด Save.
4. เลือกฟังก์ชัน `setupSheet` แล้วกด Run หนึ่งครั้ง อนุญาตสิทธิ์ให้ Apps Script เขียนชีต จากนั้นกลับไปที่ Google Sheet จะเห็นแท็บ `Events` และ `Daily Summary`.
5. เลือก **Deploy > New deployment > Web app**.
6. ตั้ง `Execute as: Me` และให้ผู้เข้าชมเว็บส่งข้อมูลได้โดยเลือก access แบบ `Anyone` (ชื่อสิทธิ์อาจต่างกันตามบัญชี/องค์กร). กด Deploy และอนุญาตหากระบบถาม.
7. คัดลอก URL ของ Web App ที่ลงท้ายด้วย `/exec`.
8. `js/config.js` ถูกตั้งค่าเป็น Web App URL ที่ได้รับแล้ว ตรวจสอบว่า URL ยังตรงกับ Deployment ปัจจุบัน:
   `googleSheetsEndpoint: 'https://script.google.com/macros/s/AKfycbwocCK6aH96Odl7CDdmaKPgyOhcdl4VUwp9pp_lmKRfAG_QuJ8PTtTYjz0SWwBCX-M4RA/exec'`
9. Deploy ไฟล์เว็บทั้งหมดขึ้น Hosting ผ่าน HTTPS.
10. ทดสอบบนเว็บจริง: ยินยอมเก็บสถิติ, เริ่มเล่น, ยืนยันรูป, ตอบครบ, ดูผล, คลิกดาวน์โหลด/แชร์ แล้วตรวจแถวใหม่ใน `Events` และยอดใน `Daily Summary`.

## ชื่อ Event ที่เก็บ
`session_start`, `activity_start`, `age_gate_confirmed`, `photo_confirmed`, `quiz_completed`, `result_view`, `photobooth_download_action`, `photobooth_share_action`.

## การดู Location
เว็บใช้ GeoJS เพื่อหาเมือง/จังหวัด/ประเทศโดยประมาณจาก IP หลังผู้ใช้ยินยอม ไม่ใช้ GPS. คำขอ GeoJS จะเห็น public IP ของผู้ใช้งาน แต่โค้ดจะไม่ส่ง IP, latitude หรือ longitude ลง Google Sheet. GeoIP อาจระบุพื้นที่คลาดเคลื่อน โดยเฉพาะเครือข่ายมือถือ/VPN. ถ้าต้องการรู้ว่ามาจากจุดกิจกรรมใดอย่างแม่นยำ ให้ทำ QR แยก URL เช่น `https://your-domain.example/?venue=centralworld`, `?venue=bitec` และ `?venue=themall`.

## ข้อจำกัดและความปลอดภัย
- คุณต้อง deploy Apps Script ใน Google Account ของกิจกรรมเอง; ผู้ช่วยไม่สามารถอนุญาตสิทธิ์เข้าบัญชี/สร้าง Web App ในนามคุณจากไฟล์ที่นี่ได้.
- Web App ต้องเปิดรับ POST จากผู้เล่นโดยไม่ให้พวกเขาเข้าถึงหน้า Sheet. เก็บ Google Sheet ให้เป็น Private และแชร์เฉพาะทีมที่เกี่ยวข้อง.
- endpoint สำหรับรับ event เป็น URL สาธารณะ จึงมีความเสี่ยงจากการส่งข้อมูลปลอม/สแปม. โค้ดจำกัดรายชื่อ Event, ขนาด payload, ทำ dedupe และล็อกการเขียน แต่ไม่ใช่ระบบที่มี authentication ระดับสูง. สำหรับงานที่มีทราฟฟิกสูงหรือข้อมูลสำคัญ ควรใช้ Backend ที่มี rate limiting/auth.
- ผู้เล่นที่ไม่ยินยอมจะเล่นได้ตามปกติ แต่จะไม่ถูกนับใน tracking. จำนวน Unique Sessions คือจำนวน session ที่ยินยอมและส่ง `session_start` สำเร็จ ไม่ได้หมายถึงบุคคลไม่ซ้ำแบบระบุตัวตน.
- `Daily Summary` อัปเดตเมื่อ event เข้าถึง Apps Script. เพราะ browser ใช้ `no-cors` เพื่อเข้ากับ Apps Script redirect จึงอ่านคำตอบ server กลับมาในหน้าเว็บไม่ได้; ตรวจความสำเร็จที่ Google Sheet และทดสอบหลัง Deploy.
- ถ้ามีการแก้ Code.gs หลังเผยแพร่ ต้องเข้า **Deploy > Manage deployments > Edit** แล้ว deploy เวอร์ชันใหม่.
