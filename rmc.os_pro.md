# RMC.OS PRO

เอกสารสรุปของไฟล์ [`rmc.os_pro.html`](./rmc.os_pro.html)

## ภาพรวม

`rmc.os_pro.html` คือหน้า dashboard หลักของระบบ `RMC.OS PRO` สำหรับติดตามสถานะการผลิตคอนกรีตในมุมมองแบบหลายแท็บ โดยรวมทั้ง

- ภาพรวมการเดินเครื่อง
- รายงานและการคาดการณ์
- ตัวชี้วัดประสิทธิภาพ
- หน้าจอ `Concrete POS` แบบฝังภายในหน้าเดียว

หน้าใช้ `Tailwind CSS` ผ่าน CDN ร่วมกับ CSS ภายในไฟล์ และใช้ฟอนต์ `Prompt` กับ `JetBrains Mono`

## โครงสร้างหน้าจอ

หน้าแบ่งออกเป็น 3 ส่วนหลัก

1. `Sidebar` ด้านซ้าย
   ใช้สำหรับสลับแท็บหลักของระบบ

2. `Header` ด้านบน
   แสดงชื่อระบบ `RMC.OS PRO`, ชื่อแท็บปัจจุบัน, คำอธิบายแท็บ, สถานะ PLC, วันที่/เวลา และปุ่ม `E-STOP`

3. `Main Content`
   เปลี่ยนเนื้อหาตามแท็บที่เลือกผ่าน `switchTab(tab)`

ด้านล่างสุดมี `Footer` สำหรับแสดง log สั้น, operator และค่าเฉลี่ยรอบการผลิต

## แท็บหลัก

### 1. `dashboard`

แท็บภาพรวมการปฏิบัติการ (`Operations Overview`)

เนื้อหาหลักโดยรวม:

- การชั่งวัตถุดิบ
- สถานะ stock และ silo
- สถานะ mixer / batch
- ข้อมูลการผลิตแบบ realtime

เหมาะสำหรับ operator ที่ต้องการดูสถานะการผลิตปัจจุบันในหน้าเดียว

### 2. `reports`

แท็บรายงาน (`Forecast & Reports`)

เน้นข้อมูลด้าน:

- การใช้วัตถุดิบ
- แนวโน้มการจ่าย dispatch
- มุมมองรายงานสรุป

### 3. `performance`

แท็บประสิทธิภาพ (`Performance Analytics`)

แสดงข้อมูลเชิง KPI เช่น:

- readiness ของ plant
- อัตราการผลิต
- เวลาผลิตเฉลี่ย
- แนวโน้ม performance

### 4. `pos`

แท็บ `Concrete POS Screen`

เป็นการฝัง [`concrete-pos.html`](./concrete-pos.html) ผ่าน `iframe` เพื่อให้เปิดดูหน้าจอ POS ภายใน `RMC.OS PRO` ได้โดยตรง และมีปุ่ม `Open Full Screen` สำหรับเปิดแยกแท็บ

## พฤติกรรมสำคัญของ JavaScript

### `tabMeta`

เก็บ label และ description ของแต่ละแท็บ เพื่อนำไปแสดงใน header

### `switchTab(tab)`

หน้าที่หลัก:

- สลับ class `active` ให้แท็บและ content
- อัปเดตสถานะปุ่มใน sidebar
- เปลี่ยนข้อความใน header ตามแท็บปัจจุบัน
- ถ้าเข้าแท็บ `pos` จะเรียกการ fit ขนาด frame อัตโนมัติ

### `updateClock()`

อัปเดตวันที่และเวลาใน header ทุก 1 วินาที

### `updatePosFrameBase()` และ `resizePosFrame()`

ใช้คำนวณขนาดจริงของหน้า `concrete-pos.html` แล้วทำการ scale ให้พอดีกับพื้นที่แสดงผลในแท็บ `POS` โดยไม่มีการตัดขอบ

## ส่วนเชื่อมโยงกับไฟล์อื่น

- [`concrete-pos.html`](./concrete-pos.html)
  ใช้เป็น embedded POS UI ภายในแท็บ `pos`

- [`index.html`](./index.html)
  ใช้เป็นหน้า portal สำหรับเข้า `rmc.os_pro.html` ร่วมกับหน้าอื่นในระบบ

## Dependency ภายนอก

- `https://cdn.tailwindcss.com`
- Google Fonts:
  - `Prompt`
  - `JetBrains Mono`

## เหมาะกับการใช้งานแบบใด

`RMC.OS PRO` เหมาะสำหรับมุมมอง supervisory dashboard หรือ operator console ที่ต้องการสลับหลายมิติของข้อมูลในหน้าเดียว โดยไม่ต้องออกจาก workflow หลักของระบบ

## หมายเหตุ

- ค่าแสดงผลจำนวนมากในไฟล์นี้เป็น mock/demo data สำหรับ UI
- มีการใช้ทั้ง sidebar tab ใหม่ และ top nav เดิมบางส่วน โดย top nav หลักถูกซ่อนไว้ในเชิงการใช้งานจริงและ sidebar เป็นตัวนำทางหลัก
