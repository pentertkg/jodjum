# JoDJuM — Handoff

บันทึก 6 ตุลาคม 2026 (Asia/Bangkok) สำหรับทำต่อวันที่ 7 ตุลาคม 2026

## สถานะเมื่อจบงาน

- โปรเจกต์: `C:\Users\juggrit.p\Documents\my_project\Jodjum`
- GitHub: https://github.com/pentertkg/jodjum — branch `main`
- Commit โค้ดล่าสุด: `5a937a44377b888d94146fc043112d7402f6a129`
- ตรวจไวยากรณ์และ `npm test` ผ่าน 118 checks จากการรันล่าสุด
- Push และ pull แบบ fast-forward สำเร็จ HEAD ตรงกับ origin/main ก่อนสร้างเอกสารนี้
- เอกสารนี้เป็นไฟล์ handoff ที่เพิ่มหลังการ sync ครั้งล่าสุด ยังไม่ได้ commit

## เว็บจริง

1. Vercel: https://jodjum-seven.vercel.app/
   - โลโก้ล่าสุด deploy แล้ว ตรวจภาพโหลดสำเร็จและคลิกจากหน้า Settings กลับภาพรวมได้
   - แก้ 500 FUNCTION_INVOCATION_FAILED แล้ว: เดิม Node preset ใช้ `server.cjs` เป็น Function
   - `vercel.json` ระบุ `framework: null`, `buildCommand: ""`, `outputDirectory: "dist"` อย่าเปลี่ยนเป็น Node preset
   - Deployment ที่ตรวจโลโก้: `dpl_7Rnz1Yrg2AWjiW4HuQXpVPQmC7Vo`
2. Sites เดิม: https://jodjum-worklog.efintools01.chatgpt.site
   - รักษาการเข้าถึงส่วนตัวเฉพาะเจ้าของ ไม่ขยายสิทธิ์โดยไม่มีคำขอ
   - Project ID: `appgprj_6ac4a94cf73c8191a61474692626a1a3`
   - ล่าสุด publish succeeded: `appgdep_6ac4cd3b08b48191aa4be22d6e34534f`
   - Saved version: `appgprj_6ac4a94cf73c8191a61474692626a1a3~appgver_c105c375a2d4819198c4cb2d8a6e957e`
   - แยก checkout ของ Sites: `C:\Users\juggrit.p\Documents\my_project\Jodjum-production-source`
   - Source SHA ของ Sites ต่างจาก GitHub เพราะเป็นคนละ repository: `af39589c0d18c6bf67e2992712b8346f1cee9d07`

## สิ่งที่ทำแล้ว

- Work log, รายงาน, XLSX export, Dynamic Form Builder และ JSON backup/import
- UI แนว Notion ใช้ Acid Jungle เป็นสีเน้น พร้อมเพิ่มความคมชัดข้อความและช่องกรอก
- เอาไอคอนตกแต่งเหนือหัวข้อออก ลดช่องว่างด้านบน
- เปลี่ยนโลโก้มุมซ้ายบนเป็นรูปที่ผู้ใช้ส่งมา ลบพื้นหลังลายตารางด้วย imagegen
- Asset: `dist/assets/jodjum-logo.png` เป็น PNG โปร่งใส รวม wordmark และ tagline
- โลโก้เป็นลิงก์ `/` แต่ click ใช้ `go('dashboard')` เพื่อรักษากล่องยืนยันเมื่อมีการแก้ฟอร์มค้างอยู่ และ focus หัวข้อหลังกลับหน้าแรก
- Popup ยืนยัน, validation, โปรเจกต์, dropdown, วันที่และเวลาเป็น UI เว็บ การเลือกไฟล์ยังเป็น file chooser ของระบบ
- ป้องกันเขียนทับข้ามแท็บด้วย Web Locks, ตรวจ snapshot, rollback, Undo และเก็บ draft แยกตามงาน
- เตือนสำรอง JSON ครั้งแรกเมื่อมีงานจริงและทุก 7 วัน เลื่อนเตือน 24 ชั่วโมง ทำงานขณะเปิดเว็บ
- คู่มือย้ายข้อมูลอยู่ใน Settings และ `PRODUCTION.md`

## ขอบเขตและข้อมูล

ผู้ใช้เลือก localStorage ไม่มี backend/database หรือการซิงก์ข้ามเครื่อง
ข้อมูลแยกตาม origin และ browser profile: localhost, Vercel และ Sites ไม่แชร์ข้อมูลกัน
ยังไม่ได้ย้ายข้อมูลส่วนตัวจริงของผู้ใช้ ต้องส่งออก JSON จากต้นทาง แล้วนำเข้าปลายทางและตรวจจำนวนงาน/ฟอร์มก่อนล้างต้นทาง
การกดดาวน์โหลดไม่ยืนยันว่าไฟล์ถูกบันทึก ต้องตรวจไฟล์เอง ทดสอบ browser download event ครั้งหนึ่งไม่สำเร็จ จึงไม่อ้างว่า verified การบันทึกไฟล์จริง

## เริ่มงานพรุ่งนี้

1. อ่านไฟล์นี้และตรวจ `git status` ก่อนแก้ ห้ามทิ้งงานที่ผู้ใช้เพิ่มไว้
2. ตรวจคำขอใหม่ของผู้ใช้ ยังไม่มี feature ใหม่ที่อนุมัติค้างอยู่
3. หากต้องย้ายข้อมูล ให้ใช้ขั้นตอนใน `PRODUCTION.md` และเก็บไฟล์สำรอง/ข้อมูลต้นทางไว้จนตรวจครบ
4. หากแก้ UI ให้ตรวจ desktop/mobile และลิงก์โลโก้ รวมการออกจาก Settings ที่มีการแก้ไขค้าง
5. หลังแก้โค้ด รัน `npm run check` และ `npm test` ตามความเหมาะสม แล้ว commit/push ตามการอนุญาตเดิม ผู้ใช้ต้องการให้เทสผ่านก่อนส่ง
6. Vercel เชื่อม GitHub และ deploy จากการ push main ตรวจ alias เดิมหลัง deploy อย่านับ Ready อย่างเดียวว่าการใช้งานผ่าน
7. ถ้าต้องอัปเดต Sites ให้ใช้ skill Sites รักษา ID และ audience เดิม ไม่สร้างเว็บใหม่

## Local preview และเครื่องมือ

- `npm start` → http://127.0.0.1:4173/ (`server.cjs` ใช้สำหรับ local เท่านั้น)
- ตรวจว่าพอร์ตมี server เดิมทำงานก่อนเริ่มใหม่ อย่าหยุด server ที่ผู้ใช้ใช้อยู่โดยไม่จำเป็น
- Git CLI ใช้ authentication ได้; Vercel CLI ติดตั้งแล้วและเคยตรวจบัญชี `pentertkg` สำเร็จ
- GitHub connector เคยเขียนไม่ได้ ให้ใช้ Git CLI ที่ทำงานได้
- Sites helper บน Windows ส่ง source ได้ แต่ packaging เรียก bash ที่ใช้ไม่ได้ เคยใช้ `prepare-site-build.cjs` สร้าง staging แล้วใช้ Windows `tar` แพ็ก `dist` แทน ตรวจ SHA/manifest/asset ก่อนเผยแพร่
- อ่าน Sites skill ก่อนใช้ workflow และ mint credential ใหม่เมื่อจำเป็น ไม่บันทึก token ลงไฟล์หรือพิมพ์ใน output

## หลักฐานและเอกสาร

- `README.md`, `PRODUCTION.md`, `AUDIT.md`, `AUDIT-UX.md`
- `tests.cjs`: 118 checks รวม cross-tab writes, import/rollback, drafts, popup, backup reminder, HTTP และ XLSX
- Screenshots อยู่ใน `test-output/` (gitignored): `sidebar-logo-production.jpg`, `sidebar-logo.jpg`, `vercel-production-fixed.jpg`, `production-migration.jpg`
- `test-output/validation.xlsx` เป็นไฟล์ทดสอบ XLSX ไม่ใช่ข้อมูลส่วนตัวจริง

ไม่มีการตั้ง automation หรือ reminder สำหรับพรุ่งนี้ คำขอครั้งนี้คือบันทึก handoff เท่านั้น
