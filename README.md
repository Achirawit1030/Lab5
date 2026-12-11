# แบบฝึกหัด: การประมวลผลพร้อมกันในโปรแกรมเครือข่าย (Concurrent Network Programming)

รายวิชา: [ใส่ชื่อรายวิชา เช่น การโปรแกรมเครือข่ายคอมพิวเตอร์]
เสนอ: [ใส่ชื่ออาจารย์ผู้สอน]
จัดทำโดย: [ชื่อ-นามสกุล ของคุณ] รหัสนักศึกษา [รหัสของคุณ]

---

## 📌 สรุปแบบฝึกหัด
Repository นี้จัดทำขึ้นเพื่อส่งแบบฝึกหัดเรื่อง Concurrency ในเครือข่ายคอมพิวเตอร์ ประกอบไปด้วย 2 ส่วนหลักคือ:
1. **Multithreading** - การดาวน์โหลดข้อมูลพร้อมกันด้วยการแบ่ง Thread
2. **Asynchronous Programming** - การใช้ `asyncio` และ `aiohttp` เพื่อดึงข้อมูลแบบไม่บล็อกการทำงาน (Non-blocking I/O)

---

## 📁 โครงสร้างโปรเจกต์
- [📂 Multithreading](./Multithreading) : บรรจุไฟล์ซอร์สโค้ดและรูปภาพของแบบฝึกหัดที่ 1
- <img width="1101" height="178" alt="Screenshot 2026-12-11 100531" src="https://github.com/user-attachments/assets/1266f73b-5b3d-4ff0-b5fd-e3d38c4d2058" />

- [📂 Asynchronous](./Asynchronous) : บรรจุไฟล์ซอร์สโค้ดและรูปภาพของแบบฝึกหัดที่ 2
- <img width="743" height="157" alt="Screenshot 2026-12-11 100509" src="https://github.com/user-attachments/assets/799af5f4-fd2a-45fb-a5b4-de995849e8f0" />
<img width="271" height="288" alt="Screenshot 2026-12-11 100444" src="https://github.com/user-attachments/assets/1b4000fc-05b2-4103-929e-e602a53b7c67" />


---

## ⚙️ วิธีการทดสอบและรันโปรแกรม

### 1. การติดตั้งไลบรารีที่จำเป็น
```bash
# ติดตั้งสำหรับการทดสอบ Multithreading
pip install requests

# ติดตั้งสำหรับการทดสอบ Asynchronous
pip install aiohttp
