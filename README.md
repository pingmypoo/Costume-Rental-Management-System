<div align="center">

<!-- Header Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f766e,50:10b981,100:0284c7&height=190&section=header&text=Costume%20Rental%20Management%20System&fontSize=34&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Full-Stack%20PHP%20%26amp%3B%20MySQL%20Web%20Application%20%E2%80%A2%20Customer%20Portal%20%26amp%3B%20Admin%20Back-Office&descAlignY=58&descSize=15" width="100%" alt="Costume Rental Management System Banner" />

<p align="center">
  <img src="https://img.shields.io/badge/PHP-8.x_(PDO)-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP" />
  <img src="https://img.shields.io/badge/MySQL-Relational_DB-00758F?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/JavaScript-ES6-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/XAMPP-Apache_%2B_MariaDB-FB7A24?style=for-the-badge&logo=xampp&logoColor=white" alt="XAMPP" />
  <img src="https://img.shields.io/badge/System_Analysis-ER_Diagram_%7C_DFD-10b981?style=for-the-badge" alt="System Analysis" />
</p>

<p align="center">
  <b>ระบบบริหารจัดการร้านเช่าชุดแบบ Full-Stack ครอบคลุมทั้งฝั่งลูกค้า (แค็ตตาล็อก จองชุด ชำระเงิน ออกใบเสร็จ) และหลังบ้านผู้ดูแลระบบ (จัดการสต็อก เช่า–คืน ค่าปรับ สมาชิก และรายงานสรุป)</b><br/>
  <i>A full-stack costume rental &amp; inventory management web application built with PHP (PDO) and MySQL, designed alongside full System Analysis &amp; Design specifications (Context Diagram, DFD Level 0–1, and 7-table ER Diagram).</i>
</p>

</div>

---

## ✨ Key Features | ฟีเจอร์หลักของระบบ

### 🛍️ Customer Portal (ฝั่งลูกค้า / สมาชิก)
- **Costume Catalog & Detail (`index.php`, `costume.php`):** เลือกชมชุดเช่าแยกตามหมวดหมู่ ไซซ์ สี ราคาเช่า เงินมัดจำ และสถานะชุดว่างแบบเรียลไทม์
- **Authentication & Profile (`register.php`, `login.php`, `profile.php`):** ระบบสมัครสมาชิก เข้าสู่ระบบ และแก้ไขข้อมูลส่วนตัว
- **Online Booking & Payment (`mybookings.php`, `pay.php`, `receipt.php`):** จองวันรับชุด–คืนชุด คำนวณยอดรวมอัตโนมัติ แจ้งชำระเงิน และพิมพ์ใบเสร็จรับเงินออนไลน์

### 🛠️ Admin Back-Office (ฝั่งผู้ดูแลระบบ / พนักงาน `admin/`)
- **Costume & Inventory Management (`costumes.php`):** ระบบ CRUD ข้อมูลชุดเช่า อัปโหลดรูปภาพ และซิงก์สถานะชุดอัตโนมัติ (`ว่าง` / `ถูกจอง` / `ซ่อมแซม`)
- **Booking, Rental & Return Workflow (`bookings.php`, `rentals.php`, `returns.php`):** อนุมัติรายการจอง บันทึกการรับชุด–คืนชุด ตรวจสอบสภาพชุด และคำนวณค่าปรับกรณีคืนล่าช้าหรือชำรุด (`tb_fine`)
- **Payments, Members & Analytics (`payments.php`, `customers.php`, `members.php`, `reports.php`):** ตรวจสอบยอดชำระเงิน จัดการข้อมูลลูกค้า/พนักงาน และดูรายงานสรุปรายได้

### 🔒 Security & Engineering Highlights
- **PDO Prepared Statements:** ป้องกัน SQL Injection ในทุกคำสั่งคิวรีผ่านฟังก์ชัน Wrapper `q($sql, $args)`
- **CSRF Protection:** สร้างและตรวจสอบ Token แบบสุ่ม (`random_bytes(16)` + `hash_equals()`) ในทุกฟอร์ม `POST`
- **XSS Output Escaping & Role Guard:** กรองการแสดงผลด้วย `htmlspecialchars(..., ENT_QUOTES, 'UTF-8')` และแยกสิทธิ์ Session ระหว่างลูกค้ากับผู้ดูแลระบบ

---

## 🗄️ Database Schema (ER Diagram) | โครงสร้างฐานข้อมูล 7 ตาราง

```mermaid
erDiagram
    tb_member ||--o{ tb_booking : "places"
    tb_costume ||--o{ tb_booking : "reserved_in"
    tb_employee ||--o{ tb_booking : "approves"
    tb_booking ||--o{ tb_payment : "paid_via"
    tb_employee ||--o{ tb_payment : "verifies"
    tb_booking ||--o| tb_return : "returned_as"
    tb_employee ||--o{ tb_return : "inspects"
    tb_return ||--o{ tb_fine : "incurs"

    tb_member {
        CHAR(10) member_id PK
        VARCHAR fname
        VARCHAR lname
        VARCHAR phone
        VARCHAR email UK
        VARCHAR status
    }
    tb_employee {
        CHAR(10) emp_id PK
        VARCHAR fname
        VARCHAR lname
        VARCHAR position
        VARCHAR username UK
    }
    tb_costume {
        CHAR(10) costume_id PK
        VARCHAR costume_name
        VARCHAR category
        VARCHAR size
        DECIMAL rental_price
        DECIMAL deposit_price
        VARCHAR status
    }
    tb_booking {
        CHAR(10) booking_id PK
        CHAR(10) member_id FK
        CHAR(10) costume_id FK
        CHAR(10) emp_id FK
        DATE rent_date
        DATE due_return_date
        VARCHAR status
        DECIMAL total_amount
    }
    tb_payment {
        CHAR(10) payment_id PK
        CHAR(10) booking_id FK
        DATETIME payment_date
        DECIMAL amount
        VARCHAR payment_method
        VARCHAR receipt_no
    }
    tb_return {
        CHAR(10) return_id PK
        CHAR(10) booking_id FK
        CHAR(10) emp_id FK
        DATE return_date
        VARCHAR condition
    }
    tb_fine {
        CHAR(10) fine_id PK
        CHAR(10) return_id FK
        VARCHAR fine_reason
        DECIMAL fine_amount
        VARCHAR paid_status
    }
```

---

## 📂 Project Structure | โครงสร้างไฟล์

```text
Costume-Rental-Management-System/
├── 📁 admin/                   # ระบบหลังบ้านสำหรับพนักงานและผู้ดูแลระบบ
│   ├── index.php               # หน้าหลักผู้ดูแลระบบ
│   ├── login.php / logout.php  # ระบบเข้าสู่ระบบพนักงาน
│   ├── costumes.php            # จัดการสต็อกชุดเช่าและอัปโหลดรูปภาพ
│   ├── bookings.php            # จัดการรายการจองชุด
│   ├── rentals.php             # บันทึกการส่งมอบ/กำลังเช่า
│   ├── returns.php             # บันทึกการคืนชุด ตรวจสภาพ และคิดค่าปรับ
│   ├── payments.php            # ตรวจสอบและบันทึกการชำระเงิน
│   ├── customers.php           # จัดการข้อมูลลูกค้า
│   ├── members.php             # จัดการบัญชีสมาชิก/พนักงาน
│   └── reports.php             # รายงานสรุปยอดเช่าและรายได้
├── 📁 includes/                # โมดูลกลางที่ใช้ร่วมกันทั้งระบบ
│   ├── config.php              # ตั้งค่า PDO, CSRF Token, Role Guard & Helper Functions
│   ├── header.php              # ส่วนหัวเว็บไซต์และแถบเมนูนำทาง
│   └── footer.php              # ส่วนท้ายเว็บไซต์
├── 📁 uploads/                 # โฟลเดอร์จัดเก็บรูปภาพชุดเช่า
├── index.php                   # หน้าแรกแสดงแค็ตตาล็อกชุดเช่า
├── costume.php                 # หน้ารายละเอียดชุดและการทำรายการจอง
├── register.php / login.php    # สมัครสมาชิกและเข้าสู่ระบบลูกค้า
├── profile.php                 # จัดการข้อมูลส่วนตัวสมาชิก
├── mybookings.php              # ประวัติการจองและสถานะการเช่าของลูกค้า
├── pay.php                     # หน้าแจ้งชำระเงินค่าเช่า/มัดจำ
├── receipt.php                 # หน้าแสดงและพิมพ์ใบเสร็จรับเงิน
└── database.sql                # สคริปต์สร้างฐานข้อมูล MySQL (costume_rental_db)
```

---

## 🚀 Getting Started | วิธีติดตั้งและรันโปรเจกต์ (XAMPP)

1. ติดตั้ง **[XAMPP](https://www.apachefriends.org/)** และเปิดใช้งาน **Apache** กับ **MySQL**
2. โคลนหรือวางโฟลเดอร์โปรเจกต์ไว้ใน `C:\xampp\htdocs\Costume-Rental-Management-System`
   ```bash
   git clone https://github.com/pingmypoo/Costume-Rental-Management-System.git
   ```
3. เปิด **phpMyAdmin** (`http://localhost/phpmyadmin`) แล้ว Import ไฟล์ **`database.sql`** (ระบบจะสร้างฐานข้อมูล `costume_rental_db` พร้อมตารางทั้งหมดให้อัตโนมัติ)
4. ตรวจสอบค่าการเชื่อมต่อฐานข้อมูลใน `includes/config.php` (ค่าเริ่มต้น: `host=localhost`, `dbname=costume_rental_db`, `user=root`, `password=""`)
5. เปิดใช้งานผ่านเบราว์เซอร์:
   - **หน้าลูกค้า:** `http://localhost/Costume-Rental-Management-System/`
   - **หน้าผู้ดูแลระบบ:** `http://localhost/Costume-Rental-Management-System/admin/`

---

## 👨‍💻 Author | ผู้พัฒนา

**Chatmongkhon Kan (ฉัตรมงคล คาน)**  
🎓 B.Sc. in Information Technology — Udon Thani Rajabhat University (UDRU)

<p>
  <a href="https://pingmypoo.github.io" target="_blank">
    <img src="https://img.shields.io/badge/Portfolio-pingmypoo.github.io-10b981?style=flat-square&logo=google-chrome&logoColor=white" alt="Portfolio" />
  </a>
  <a href="https://github.com/pingmypoo" target="_blank">
    <img src="https://img.shields.io/badge/GitHub-@pingmypoo-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" />
  </a>
  <a href="mailto:Chatmongkhon.kan@gmail.com">
    <img src="https://img.shields.io/badge/Email-Chatmongkhon.kan%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>
