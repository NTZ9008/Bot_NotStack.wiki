Welcome to the Bot_NotStack wiki!
# เอกสารประกอบโครงการ Bot_NotStack

ศูนย์รวมข้อมูลทางเทคนิค สถาปัตยกรรมระบบ และบันทึกประวัติการพัฒนาของโครงการ **Bot_NotStack** ระบบบอท Discord แบบรองรับหลายเซิร์ฟเวอร์ (Multi-Server) และแพลตฟอร์มบริหารจัดการชุมชนครบวงจร

---

## สารบัญเอกสาร (Documentation Index)

* **[[บันทึกประวัติการปล่อยเวอร์ชัน (Release Notes)|Release-Notes]]** — สรุปลำดับเหตุการณ์และรายละเอียดการปรับปรุงระบบทั้งหมดตั้งแต่รุ่น `v1.0.0` จนถึงรุ่นปัจจุบัน (`v4.2.0`)

---

## ความสามารถหลักของระบบ (รุ่นล่าสุด v4.2.0)

* **Member Relationship Board:** กระดานวิเคราะห์ความสัมพันธ์ของสมาชิกจากข้อมูลกิจกรรมแชทและการใช้งานห้องเสียง พร้อมกระดานขนาดย่อ (Mini-Board) บนหน้าภาพรวมระบบ
* **Custom Log Summary & Thai PDF Export:** ระบบสร้างรายงานสรุปกิจกรรมตามช่วงเวลาที่กำหนด พร้อมรองรับการส่งออกเอกสาร PDF ขนาด A4 ภาษาไทยด้วย Puppeteer Core
* **Live Voice Channel Listener:** ระบบรับฟังเสียงสนทนาสดจากห้องเสียงใน Discord ผ่านหน้าเว็บแดชบอร์ดโดยใช้ Web Audio API
* **Guild-Scoped Gemini BYOK:** รองรับการกำหนดค่า Gemini API Key แยกตามเซิร์ฟเวอร์ (เข้ารหัสด้วยมาตรฐาน AES-256-GCM) พร้อมระบบติดตามโควตารายโมเดลและการสลับโมเดลสำรองอัตโนมัติ (Multi-Model Pool Fallback)
* **Fund Collection & Analytics:** ระบบบริหารจัดการกองทุนและการเงิน รองรับการส่งออกการ์ดสรุปผลรูปแบบ PNG และไฟล์ CSV สำหรับงานตรวจสอบบัญชี
* **Jira Ticket & GitHub PR Integration:** ระบบเปิดห้องแจ้งปัญหาเพื่อส่งข้อมูลเข้าสู่ Jira Issue โดยตรง และระบบแจ้งเตือนสถานะ GitHub Pull Request รูปแบบ Rich Embed
* **Observability & Security:** เชื่อมต่อระบบติดตามผลผ่าน Prometheus และ Grafana Alertmanager (`/grafana`), ระบบรักษาความปลอดภัยห้องเสียง (Voice Guard) และการตรวจสอบคุณภาพโค้ดด้วย CodeQL และ SonarQube Cloud

---

## สถาปัตยกรรมระบบ (System Architecture)

โครงการพัฒนาในรูปแบบ **Monorepo (Turborepo)** โดยแบ่งโครงสร้างหลักดังนี้:
* **Backend (`apps/backend`):** NestJS, `discord.js` v14, `@discordjs/voice`, Prisma 7 ORM และ PostgreSQL
* **Frontend (`apps/frontend`):** React, Vite, TanStack Router & Query และ Tailwind CSS (เผยแพร่ผ่านระบบ Cloudflare Workers)
* **Shared (`packages/*`):** โมดูลสำหรับแบ่งปัน Type, Schema และไฟล์กำหนดค่าส่วนกลางระหว่างระบบ
* **CI/CD & Quality Gates:** GitHub Actions, Release Please, SonarQube Cloud, CodeQL และ Renovate Bot