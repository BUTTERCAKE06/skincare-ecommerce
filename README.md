# ระบบร้านค้าออนไลน์สำหรับจำหน่ายสกินแคร์ (Skincare E-Commerce System)

> ระบบร้านค้าออนไลน์สำหรับผลิตภัณฑ์ดูแลผิวพรรณ พัฒนาด้วย HTML, CSS, JavaScript, Node.js และ SQL เพื่อให้ผู้ใช้งานสามารถเลือกซื้อสินค้าได้อย่างสะดวก

---

# รายละเอียดโครงงาน / Project Overview

โครงงานนี้พัฒนาขึ้นเพื่อเป็นแพลตฟอร์มอีคอมเมิร์ซสำหรับจำหน่ายผลิตภัณฑ์สกินแคร์ครบวงจร ตั้งแต่การเลือกดูสินค้า การสั่งซื้อ ไปจนถึงการจัดการออเดอร์สำหรับแอดมินโดยเน้นความง่ายในการใช้งาน

---

# วัตถุประสงค์ / Objectives

- พัฒนาระบบร้านค้าออนไลน์สำหรับผลิตภัณฑ์สกินแคร์ที่ใช้งานได้จริง
- ออกแบบและพัฒนาระบบฐานข้อมูลเชิงสัมพันธ์สำหรับธุรกิจอีคอมเมิร์ซ
- ฝึกทักษะการทำงานร่วมกันด้วยเครื่องมือ SourceTree และ GitHub

---

# ฟีเจอร์หลัก / Key Features
ฝั่งลูกค้า / Customer Features
| ฟีเจอร์ | รายละเอียด |
|---|---|
| สมัครสมาชิก / Register | สร้างบัญชีผู้ใช้ใหม่พร้อมยืนยันข้อมูล |
| เข้าสู่ระบบ / Login | ล็อกอินด้วยอีเมลและรหัสผ่านอย่างปลอดภัย |
| ค้นหาสินค้า / Search | ค้นหาและกรองสินค้าตามหมวดหมู่หรือชื่อสินค้า |
| ตะกร้าสินค้า / Cart | เพิ่ม ลบ และปรับจำนวนสินค้าในตะกร้า |
| สั่งซื้อสินค้า / Checkout | ยืนยันคำสั่งซื้อพร้อมระบุที่อยู่จัดส่ง |
| ติดตามคำสั่งซื้อ / Order Tracking | ตรวจสอบสถานะและประวัติการสั่งซื้อ |

ฝั่งแอดมิน / Admin Features
| ฟีเจอร์ | รายละเอียด |
|---|---|
| จัดการสินค้า / Manage Products | เพิ่ม แก้ไข ลบข้อมูลสินค้าและรูปภาพ |
| จัดการหมวดหมู่ / Categories | สร้างและจัดกลุ่มหมวดหมู่สินค้า |
| จัดการคำสั่งซื้อ / Orders | ดูรายการและอัปเดตสถานะคำสั่งซื้อ |
| จัดการสมาชิก / Members | ดูและจัดการข้อมูลผู้ใช้งานในระบบ |

---

# เทคโนโลยีที่ใช้ / Technologies Used
| หมวดหมู่ | เทคโนโลยี |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Node.js |
| Database | SQL, MySQL |
| Version Control | Git, GitHub, SourceTree |

---

# โครงสร้างโปรเจกต์ / Project Structure
```
skincare-ecommerce/
│
├── index.html             # หน้าแรกของเว็บไซต์ / Homepage
├── login.html             # หน้าเข้าสู่ระบบ / Login page
├── register.html          # หน้าสมัครสมาชิก / Register page
├── products.html          # หน้ารายการสินค้า / Product listing
├── product_detail.html    # หน้ารายละเอียดสินค้า / Product detail
├── cart.html              # หน้าตะกร้าสินค้า / Shopping cart
├── checkout.html          # หน้าชำระเงิน / Checkout page
│
├── admin/                 # ส่วนจัดการระบบหลังบ้าน / Admin panel
│   ├── dashboard.html     # หน้าภาพรวมระบบ / Dashboard
│   ├── products.html      # จัดการสินค้า / Manage products
│   └── orders.html        # จัดการคำสั่งซื้อ / Manage orders
│
├── assets/                # ไฟล์ static / Static files
│   ├── css/               # สไตล์ชีต / Stylesheets
│   ├── js/                # สคริปต์ / Scripts
│   └── images/            # รูปภาพ / Images
│
└── README.md
```

---

## 🏗️ สถาปัตยกรรมของระบบ / System Architecture

ระบบใช้รูปแบบ **3-Tier Architecture** แบ่งออกเป็น 3 ชั้น ดังนี้

The system follows a **3-Tier Architecture** consisting of 3 layers:

```mermaid
graph TD
    A[👤 ลูกค้า / Customer] -->|HTTP Request| C[🌐 Frontend\nHTML, CSS, JavaScript]
    B[🔑 แอดมิน / Admin] -->|HTTP Request| C
    C -->|API Call| D[⚙️ Backend\nNode.js]
    D -->|Query| E[(🗄️ Database\nMySQL / SQL)]
    E -->|Result| D
    D -->|Response| C
```

---

# ฐานข้อมูลที่ใช้ / Database Schema
| ตาราง / Table | หน้าที่ / Description |
|---|---|
| `users` | เก็บข้อมูลผู้ใช้งานและสมาชิก / User accounts |
| `products` | เก็บข้อมูลสินค้าสกินแคร์ / Skincare products |
| `categories` | หมวดหมู่สินค้า / Product categories |
| `cart` | ตะกร้าสินค้าชั่วคราว / Shopping cart items |
| `orders` | คำสั่งซื้อของลูกค้า / Customer orders |
| `order_items` | รายการสินค้าในแต่ละคำสั่งซื้อ / Items per order |
| `payments` | ข้อมูลการชำระเงิน / Payment records |

---
