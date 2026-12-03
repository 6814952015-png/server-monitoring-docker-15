# ระบบตรวจสอบสถานะเซิร์ฟเวอร์ (Server Status Monitor)

ระบบสำหรับตรวจสอบสถานะการเชื่อมต่อของเซิร์ฟเวอร์แบบ Real-time

## สมาชิกผู้พัฒนา
- นายศรัณยพงศ์ ทองอินทร์ 6814952015

## วิธีการติดตั้งและรันระบบ
1. Clone repository นี้ไปยังเครื่องคอมพิวเตอร์ของคุณ
2. ตั้งค่าเซิร์ฟเวอร์ที่ต้องการทดสอบใน `config/servers.json`
3. รันคำสั่ง:
   ```bash
   docker-compose up -d
ผลการทดสอบการทำงาน
<img width="1919" height="1079" alt="chapter 4 1" src="https://github.com/user-attachments/assets/45b52d4d-a75c-489a-b61a-95d8af95b07a" />
<img width="1894" height="1075" alt="chapter 4 2" src="https://github.com/user-attachments/assets/794fe709-6347-461f-9d30-8d1796486a5e" />


ภาพแสดงสถานะระบบตอนปกติ (Online)
<img width="1917" height="1025" alt="chapter 4 1 1" src="https://github.com/user-attachments/assets/4a4e8673-9fbc-4c71-829f-bf692b89a83a" />
<img width="1919" height="1071" alt="chapter 4 2 1" src="https://github.com/user-attachments/assets/390a0f2f-de3f-4f86-a018-46cb92feb2a3" />


