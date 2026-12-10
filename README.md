# VIN Scanner (Android, Offline)

แอปสแกนบาร์โค้ดเทียบกับ VIN Number ใน master (HONDA.xlsm) ทำงานโดยไม่ใช้อินเทอร์เน็ต

## การใช้งาน
1. แท็บ **Master** → เลือกไฟล์ Import (.xlsm/.xlsx/.xls/.csv) ระบบหาหัวตาราง `VIN Number`, `B/L Number`, `Port`, `Destination` ให้อัตโนมัติ
2. แท็บ **สแกน** → กดปุ่มยิงบาร์โค้ดของเครื่อง
   - พบใน master → บันทึก Barcode, B/L Number, Port, Destination, วันเวลา (เสียงบี๊บสั้น)
   - ไม่พบ → มีหน้ายืนยันการเพิ่ม → กดยืนยันแล้วบันทึก Barcode + วันเวลา
   - สแกนซ้ำ → ถามก่อนว่าจะบันทึกซ้ำหรือไม่
3. กด **Export CSV** → ไฟล์อยู่ที่ `Download/VINScanner/scan_YYYYMMDD_HHMMSS.csv` (UTF-8 เปิดด้วย Excel ได้)

ข้อมูลเก็บในเครื่อง ปิดแอปแล้วเปิดใหม่ข้อมูลยังอยู่ การ Import master ใหม่ไม่ลบข้อมูลที่สแกนแล้ว
ล้างข้อมูลสแกนได้ที่แท็บ "รายการสแกน" (ควร Export ก่อน)

## ตั้งค่าเครื่อง Handheld
ตั้งค่าตัวสแกนเป็นโหมด **Keyboard / Keystroke output** และให้ส่ง **Enter** ต่อท้าย (Suffix = Enter/CR)
- Zebra: แอป DataWedge → Profile0 → Keystroke output = เปิด, Send ENTER key
- Honeywell: Settings → Scan Settings → Default profile → Data processing → Wedge method = Keyboard, Suffix = Enter
- Urovo / iData / Chainway: Scanner settings → Output mode = Keyboard (Input method) และ Add Enter

## วิธี Build APK
**ทางที่ 1 — Android Studio:** เปิดโฟลเดอร์นี้ → รอ Gradle sync → Build > Build App Bundle(s)/APK(s) > Build APK(s)
APK อยู่ที่ `app/build/outputs/apk/`

**ทางที่ 2 — GitHub (ไม่ต้องติดตั้งอะไร):** อัปโหลดโฟลเดอร์นี้ขึ้น GitHub repository (branch `main`)
→ แท็บ Actions → "Build APK" จะรันอัตโนมัติ → ดาวน์โหลด APK จาก Artifacts

**ทางที่ 3 — Command line:** ติดตั้ง JDK 17 + Android SDK แล้วรัน `./gradlew assembleRelease`

ติดตั้ง APK: คัดลอกไฟล์ลงเครื่อง → เปิดไฟล์ → อนุญาต "ติดตั้งจากแหล่งที่ไม่รู้จัก"

## แก้ไขหน้าจอ/การทำงาน
ตัวโปรแกรมทั้งหมดอยู่ที่ `app/src/main/assets/index.html` (HTML/JavaScript ไฟล์เดียว)
