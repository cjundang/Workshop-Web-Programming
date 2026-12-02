# **ใบงานที่ 4 : การสร้าง Backend และฐานข้อมูล SQLite ด้วย Generative AI**

**Workshop: Product Management System — ระบบจัดการข้อมูลสินค้า**

ระยะเวลา 60 นาที | ระดับชั้นมัธยมศึกษาปีที่ 4

ใบงานนี้ออกแบบในลักษณะ Guided Workshop โดยให้ผู้เรียนค่อย ๆ เรียนรู้แนวคิดและลงมือปฏิบัติทีละขั้นตอน ตั้งแต่การออกแบบข้อมูล การใช้ Generative AI สร้าง Backend การเปิด Server การทดสอบ CRUD API จนถึงการตรวจสอบข้อมูลในฐานข้อมูล SQLite และทดลองเชื่อมต่อกับหน้าเว็บ

ผู้เรียนไม่จำเป็นต้องเขียน Python Backend ด้วยตนเอง แต่ต้องเข้าใจและสามารถตรวจสอบการทำงานของระบบที่ AI สร้างขึ้นได้

## **1. วัตถุประสงค์การเรียนรู้ (Learning Objectives)**

เมื่อปฏิบัติใบงานเสร็จสิ้น ผู้เรียนสามารถ

1. อธิบายหน้าที่ของ Frontend, Backend และ Database ได้
2. ออกแบบ Data Dictionary สำหรับระบบที่กำหนดได้
3. อธิบาย Primary Key, Foreign Key และความสัมพันธ์ระหว่างตารางได้
4. ใช้ Master Prompt สร้าง Backend ด้วย Python และ FastAPI ได้
5. ติดตั้งและเปิดใช้งาน Backend Server ได้
6. ทดสอบ CRUD ผ่าน Swagger UI ได้
7. ตรวจสอบการจัดเก็บข้อมูลจริงใน SQLite ได้
8. เรียกใช้ Backend ผ่าน JavaScript Fetch API ได้

## **2. กรณีศึกษา (Use Case)**

### **Product Management System**

สมมติว่าโรงเรียนมีร้านค้าจำหน่ายอุปกรณ์การเรียนและต้องการพัฒนาระบบจัดการข้อมูลสินค้า เพื่อใช้บันทึกชื่อสินค้า ราคา จำนวนสินค้าคงเหลือ และประเภทสินค้า

[Papereria La Plaça - Ajuntament de Sant Feliu de Codines](https://images.openai.com/static-rsc-4/899AiVYn-983wyGVKJZnheXj4Ia79KoT-wyLiaQBR16-kYHWFQS2fc3bE12tlAoFFwfw0BWnR2NQheIGuXT3JbaPGUam8p-fuClrLyRZSpTvgGhKfF9mhOJSeCEB1aYKFNOkts63TTqS4fThPVhIHPcLEGf17iHC6RBvaWy_IU4?purpose=inline)

**ร้านค้าอุปกรณ์การเรียน**

ผู้ดูแลร้านค้าต้องการจัดการข้อมูลสินค้าโดยไม่ต้องบันทึกลงสมุดหรือไฟล์แยกกัน

Use Case Diagram — ระบบจัดการข้อมูลสินค้า

ระบบต้องสามารถแสดงรายการสินค้า เพิ่มสินค้า แก้ไขราคาและจำนวนสินค้า ลบสินค้า และจัดเก็บข้อมูลลงฐานข้อมูลได้อย่างถาวร

### **ผลลัพธ์ที่ต้องการเมื่อสิ้นสุดใบงาน**

## **Product Management System**

Product List — Data from SQLite

Load Products

| ID | Product  | Price | Stock | Category   |
| -- | -------- | ----- | ----- | ---------- |
| 1  | Pencil   | 5     | 100   | Stationery |
| 2  | Notebook | 25    | 50    | Paper      |
| 3  | Eraser   | 10    | 80    | Stationery |
| 4  | Ruler    | 15    | 40    | Tools      |
| 5  | Pen      | 12    | 60    | Stationery |

ตัวอย่างหน้าเว็บที่ดึงข้อมูลจาก Backend ที่ผู้เรียนสร้างขึ้นเอง

ในใบงานนี้จะจัดการ CRUD ผ่าน Swagger UI ก่อน ส่วนการสร้างหน้าเว็บที่มี Form และปุ่มเพิ่ม แก้ไข และลบข้อมูล จะเป็นเนื้อหาต่อยอดในชั่วโมงที่ 5

## **3. เครื่องมือที่ใช้ในการปฏิบัติงาน**

| เครื่องมือ            | วัตถุประสงค์                    |
| --------------------- | ------------------------------- |
| Generative AI         | สร้าง Backend จาก Master Prompt |
| Python 3              | รันโปรแกรม Backend              |
| FastAPI               | ให้บริการ REST API              |
| SQLite                | จัดเก็บข้อมูลสินค้า             |
| Visual Studio Code    | จัดการไฟล์และเขียน Frontend     |
| Swagger UI            | ทดสอบ API                       |
| DB Browser for SQLite | ตรวจสอบข้อมูลในฐานข้อมูล        |
| Web Browser           | แสดงผลหน้าเว็บ                  |

## **Step 1 : ทำความเข้าใจสถาปัตยกรรมของระบบ (5 นาที)**

### **ความรู้ก่อนลงมือปฏิบัติ**

ในชั่วโมงที่ผ่านมา ผู้เรียนใช้ `fetch()` เพื่อดึงข้อมูลจาก Public API แต่ในใบงานนี้ผู้เรียนจะสร้าง API ของตนเอง และสามารถเปลี่ยนแปลงข้อมูลในฐานข้อมูลได้จริง

**Frontend**\
HTML + JavaScript

Fetch API / JSON

**Backend**\
Python + FastAPI

SQL / CRUD

**Database**\
SQLite

### **กิจกรรมที่ 1.1 : วิเคราะห์หน้าที่ขององค์ประกอบ**

ให้ผู้เรียนเติมคำตอบลงในตาราง

| กิจกรรม                                      | Frontend / Backend / Database |
| -------------------------------------------- | ----------------------------- |
| แสดงรายชื่อสินค้าบนหน้าเว็บ                  | ........................      |
| ตรวจสอบว่าราคาสินค้าถูกต้องหรือไม่ก่อนบันทึก | ........................      |
| จัดเก็บข้อมูลสินค้าอย่างถาวร                 | ........................      |
| รับข้อมูลจากผู้ใช้ผ่าน Form                  | ........................      |
| รับ HTTP Request และส่ง JSON Response        | ........................      |

### **กิจกรรมที่ 1.2 : คำถามตรวจสอบความเข้าใจ**

หากผู้ใช้ปิดหน้าเว็บ ข้อมูลสินค้าที่บันทึกไว้ควรหายไปหรือไม่ เพราะเหตุใด

คำตอบ: ....................................................................

**Checkpoint 1:** ผู้เรียนสามารถอธิบายหน้าที่ของ Frontend, Backend และ Database ได้ก่อนดำเนินการขั้นตอนถัดไป

## **Step 2 : ออกแบบ Data Dictionary (5 นาที)**

### **ความรู้ก่อนลงมือปฏิบัติ**

ก่อนสร้าง Backend ต้องกำหนดว่าระบบจะจัดเก็บข้อมูลอะไรบ้าง การกำหนดโครงสร้างข้อมูลนี้เรียกว่า Data Dictionary

ระบบจัดการสินค้าประกอบด้วยสองตาราง

```
Product(pid, name, price, stock, catid)
Category(catid, cat_name)
```

### **2.1 ตาราง Product**

| Attribute | Data Type | Key | ความหมาย           |
| --------- | --------- | --- | ------------------ |
| pid       | INTEGER   | PK  | รหัสสินค้า         |
| name      | TEXT      | —   | ชื่อสินค้า         |
| price     | REAL      | —   | ราคาสินค้า         |
| stock     | INTEGER   | —   | จำนวนสินค้าคงเหลือ |
| catid     | INTEGER   | FK  | รหัสประเภทสินค้า   |

### **2.2 ตาราง Category**

| Attribute | Data Type | Key | ความหมาย         |
| --------- | --------- | --- | ---------------- |
| catid     | INTEGER   | PK  | รหัสประเภทสินค้า |
| cat_name  | TEXT      | —   | ชื่อประเภทสินค้า |

### **2.3 ความสัมพันธ์ระหว่างตาราง**

สินค้าหนึ่งรายการอยู่ในประเภทสินค้าหนึ่งประเภท แต่ประเภทสินค้าหนึ่งประเภทสามารถมีสินค้าได้หลายรายการ

### **กิจกรรมที่ 2.1 : วิเคราะห์ข้อมูลตัวอย่าง**

**Category**

| catid | cat_name     |
| ----- | ------------ |
| 1     | Stationery   |
| 2     | Paper        |
| 3     | Tools        |
| 4     | Art Supplies |
| 5     | Accessories  |

**Product**

| pid | name     | price | stock | catid |
| --- | -------- | ----- | ----- | ----- |
| 1   | Pencil   | 5     | 100   | 1     |
| 2   | Notebook | 25    | 50    | 2     |
| 3   | Eraser   | 10    | 80    | 1     |
| 4   | Ruler    | 15    | 40    | 3     |
| 5   | Pen      | 12    | 60    | 1     |

ให้ผู้เรียนตอบคำถามต่อไปนี้

| คำถาม                                  | คำตอบ            |
| -------------------------------------- | ---------------- |
| Pencil อยู่ในประเภทใด                  | ................ |
| Category รหัส 1 มีสินค้ากี่รายการ      | ................ |
| Primary Key ของ Product คืออะไร        | ................ |
| Foreign Key ของ Product คืออะไร        | ................ |
| หากกำหนด catid เป็น 99 จะเกิดปัญหาอะไร | ................ |

**Checkpoint 2:** ผู้เรียนมี Data Dictionary และเข้าใจความสัมพันธ์ของข้อมูลทั้งสองตาราง

## **Step 3 : สร้าง Backend ด้วย Generative AI (7 นาที)**

### **ความรู้ก่อนลงมือปฏิบัติ**

Generative AI สามารถสร้างโปรแกรมจากข้อกำหนดที่ผู้ใช้ระบุได้ หากกำหนดโครงสร้างข้อมูล เทคโนโลยี และผลลัพธ์ที่ต้องการอย่างชัดเจน AI จะสามารถสร้าง Backend ที่เหมาะสมกับระบบได้

**Data Dictionary**

What to store

**Master Prompt**

How to build

**Generative AI**

Backend Code Generation

main.py

requirements.txt

README.md

### **กิจกรรมที่ 3.1 : ใช้ Master Prompt**

ให้ผู้เรียนคัดลอก Prompt ต่อไปนี้ไปยัง Generative AI




# MASTER PROMPT: Backend Generator

คุณคือ Backend Developer ที่เชี่ยวชาญ Python, FastAPI และ SQLite

จงสร้าง Backend สำหรับระบบ Product Management System โดยผู้ใช้งานเป็นนักเรียนระดับมัธยมศึกษาที่เคยเรียน HTML, JavaScript, JSON และ Fetch API แต่ไม่เคยเขียน Backend

## Data Dictionary

```
Product(pid, name, price, stock, catid)
Category(catid, cat_name)
```

## Database Requirements

- ใช้ SQLite และ Python sqlite3
- สร้างไฟล์ database.db โดยอัตโนมัติ
- กำหนด pid และ catid ของตาราง Category เป็น Primary Key แบบจำนวนเต็มที่ระบบสร้างให้
- กำหนด Product.catid เป็น Foreign Key ที่อ้างอิง Category.catid
- กำหนด price เป็น REAL และต้องไม่ติดลบ
- กำหนด stock เป็น INTEGER และต้องไม่ติดลบ
- กำหนด name และ cat_name เป็น TEXT ที่ไม่ว่าง
- เปิดใช้งาน Foreign Key Constraint ทุก Connection
- ใช้ Parameterized SQL Query
- ใช้ Transaction และปิด Database Connection หลังใช้งาน
- ใช้ FastAPI Lifespan สำหรับเตรียมฐานข้อมูล
- ห้ามลบข้อมูลเดิมเมื่อเปิดโปรแกรมใหม่
- ห้ามเพิ่มข้อมูลตัวอย่างซ้ำเมื่อเปิดโปรแกรมใหม่

## Initial Data

Category:

| catid | cat_name     |
| ----- | ------------ |
| 1     | Stationery   |
| 2     | Paper        |
| 3     | Tools        |
| 4     | Art Supplies |
| 5     | Accessories  |

Product:

| pid | name     | price | stock | catid |
| --- | -------- | ----- | ----- | ----- |
| 1   | Pencil   | 5     | 100   | 1     |
| 2   | Notebook | 25    | 50    | 2     |
| 3   | Eraser   | 10    | 80    | 1     |
| 4   | Ruler    | 15    | 40    | 3     |
| 5   | Pen      | 12    | 60    | 1     |

## REST API Requirements

สร้าง CRUD API ให้ครบทั้ง Product และ Category

Product API:

- GET /products
- GET /products/{id}
- POST /products
- PUT /products/{id}
- DELETE /products/{id}

Category API:

- GET /categories
- GET /categories/{id}
- POST /categories
- PUT /categories/{id}
- DELETE /categories/{id}

GET ข้อมูลทั้งหมดต้องส่งกลับเป็น JSON Array

GET ข้อมูลหนึ่งรายการต้องส่งกลับเป็น JSON Object

POST และ PUT รับข้อมูล JSON และส่งข้อมูลที่บันทึกสำเร็จกลับมา

POST ไม่ต้องรับ Primary Key จากผู้ใช้

PUT ต้องรับข้อมูลทุก Attribute ที่แก้ไขได้ โดยไม่แก้ไข Primary Key

DELETE สำเร็จส่ง HTTP 204 โดยไม่มี Response Body

ใช้ Pydantic ตรวจสอบข้อมูล

รองรับ HTTP Status Code 200, 201, 204, 404, 409 และ 422

หาก Foreign Key ไม่ถูกต้อง หรือมีการลบ Category ที่ยังมี Product อ้างอิงอยู่ ให้ส่ง HTTP 409

## Frontend Integration

กำหนด CORS ให้รองรับ

- [http://localhost:5500](http://localhost:5500)
- [http://127.0.0.1:5500](http://127.0.0.1:5500)

รองรับ GET, POST, PUT และ DELETE

## Project Structure

```
backend/
├── main.py
├── requirements.txt
└── README.md
```

รวม Backend ไว้ใน main.py เพียงไฟล์เดียว

ใช้ FastAPI, Pydantic, Uvicorn และ sqlite3

ไม่ใช้ ORM, Docker, Authentication, Google Apps Script หรือ Google Sheets

ไม่ต้องสร้าง Frontend

## Output Requirements

1. Data Dictionary ฉบับสมบูรณ์
2. Source Code ของ main.py
3. requirements.txt
4. README.md
5. ตาราง API Endpoint
6. ตัวอย่าง JSON Request และ Response
7. วิธีติดตั้งและรัน Backend
8. วิธีทดสอบผ่าน Swagger UI

รวบรวมไฟล์เป็น backend.zip พร้อมดาวน์โหลดหากสามารถสร้างไฟล์ได้

อธิบายเป็นภาษาไทยที่เหมาะกับผู้เรียนระดับเริ่มต้น

ตรวจสอบความสอดคล้องของ Database Schema และ API ก่อนส่งมอบ และไม่กล่าวอ้างว่าผ่านการทดสอบหากไม่ได้รันโปรแกรมจริง

### **กิจกรรมที่ 3.2 : ตรวจสอบผลลัพธ์จาก AI**

**ตรวจสอบไฟล์และผลลัพธ์**

0/5

main.py — โปรแกรม Backend

requirements.txt — รายชื่อ Library

README.md — คู่มือการใช้งาน

Data Dictionary — โครงสร้างข้อมูล

API Endpoint — รายการบริการ Web API

### **กิจกรรมที่ 3.3 : วิเคราะห์ Source Code เบื้องต้น**

เปิดไฟล์ `main.py` แล้วค้นหาคำสำคัญต่อไปนี้ โดยไม่จำเป็นต้องแก้ไขโปรแกรม

| คำสำคัญที่ค้นหา | หน้าที่               |
| --------------- | --------------------- |
| `FastAPI`       | สร้าง Web API         |
| `sqlite3`       | ติดต่อฐานข้อมูล       |
| `BaseModel`     | กำหนดและตรวจสอบข้อมูล |
| `CREATE TABLE`  | สร้างตาราง            |
| `@app.get`      | อ่านข้อมูล            |
| `@app.post`     | เพิ่มข้อมูล           |
| `@app.put`      | แก้ไขข้อมูล           |
| `@app.delete`   | ลบข้อมูล              |

**Checkpoint 3:** ผู้เรียนได้รับ Source Code ของ Backend และสามารถระบุส่วนประกอบสำคัญของโปรแกรมได้

## **Step 4 : ติดตั้งและเปิด Backend Server (8 นาที)**

### **4.1 สร้างโฟลเดอร์ Project**

สร้างโฟลเดอร์ชื่อ `product-management` แล้วนำไฟล์ที่ได้รับจาก AI มาจัดเก็บตามโครงสร้างดังนี้

```
product-management/
│
├── backend/
│   ├── main.py
│   ├── requirements.txt
│   └── README.md
│
└── frontend/
```

เปิดโฟลเดอร์ `product-management` ด้วย Visual Studio Code

### **4.2 ตรวจสอบ Python**

เปิด Terminal แล้วพิมพ์คำสั่ง

```
python --version
```

ตัวอย่างผลลัพธ์

```
Python 3.12.0
```

หากเครื่อง macOS หรือ Linux ไม่รู้จักคำสั่ง `python` ให้ทดลองใช้ `python3`

### **4.3 สร้าง Python Environment**

เข้าสู่โฟลเดอร์ Backend

```
cd backend
```

สร้าง Virtual Environment

```
python -m venv .venv
```

เปิดใช้งาน Environment สำหรับ Windows PowerShell

```
.\.venv\Scripts\Activate.ps1
```

สำหรับ macOS และ Linux

```
source .venv/bin/activate
```

Virtual Environment ช่วยแยก Library ของแต่ละ Project ออกจากกัน

### **4.4 ติดตั้ง Library**

```
python -m pip install -r requirements.txt
```

### **4.5 เปิด Backend Server**

```
python -m uvicorn main:app --reload
```

ผลลัพธ์ที่คาดหวัง

Terminal — Backend Server

$ python -m uvicorn main:app --reload

INFO: Started server process

INFO: Application startup complete.

INFO: Uvicorn running on [http://127.0.0.1:8000](http://127.0.0.1:8000?utm_source=chatgpt.com)

ขณะทำกิจกรรมต่อไป ห้ามปิด Terminal นี้ เนื่องจาก Backend ต้องเปิดทำงานอยู่ตลอดเวลา

### **4.6 ตรวจสอบฐานข้อมูล**

ตรวจสอบโฟลเดอร์ `backend` อีกครั้ง

```
backend/
├── main.py
├── requirements.txt
├── README.md
└── database.db
```

ไฟล์ `database.db` ควรถูกสร้างขึ้นโดยอัตโนมัติเมื่อ Backend เริ่มทำงานครั้งแรก

### **กิจกรรมที่ 4.1 : บันทึกผลการทดลอง**

| รายการ                        | ผลการทดลอง       |
| ----------------------------- | ---------------- |
| Python Version                | ................ |
| ติดตั้ง Library สำเร็จหรือไม่ | ................ |
| Backend IP Address            | ................ |
| Backend Port                  | ................ |
| พบไฟล์ database.db หรือไม่    | ................ |

**Checkpoint 4:** Backend Server ทำงานสำเร็จและมีไฟล์ฐานข้อมูล SQLite

## **Step 5 : ทำความเข้าใจและทดสอบ REST API (5 นาที)**

### **ความรู้ก่อนลงมือปฏิบัติ**

REST API เป็นช่องทางที่ทำให้ Frontend สามารถร้องขอให้ Backend จัดการข้อมูลได้ โดยใช้ HTTP Method ที่แตกต่างกันตามวัตถุประสงค์

## **Create**

**POST**

SQL INSERT

## **Read**

**GET**

SQL SELECT

## **Update**

**PUT**

SQL UPDATE

## **Delete**

**DELETE**

SQL DELETE

### **5.1 เปิด Swagger UI**

เปิด Web Browser แล้วเข้าสู่

```
http://127.0.0.1:8000/docs
```

[Medium](https://images.openai.com/static-rsc-4/TY7UIzwM2L0e5oQ4m6Nfr_esLUVPw_7y89iJvCEi1lRANNDhOk76D1dpAKgSDQkT_CP0Qyeg-k8pg4uSZCFrGpGNTwMr0nFn3dFV3YFB7UTjt953cncley0WlUUFAFvlgUyWkOzy-AcjD0STAjhaKZMajOndG81dCRH26v9uqe0?purpose=inline)

[medium.com](https://medium.com/%40suganthi2496/fastapi-crud-operations-simplified-from-setup-to-implementation-c2d0b3449199?utm_source=chatgpt.com)

Swagger UI ช่วยให้ผู้เรียนทดลองส่ง HTTP Request ได้โดยไม่ต้องเขียน Frontend

### **5.2 ศึกษา API Endpoint**

| Method | Endpoint        | หน้าที่                 |
| ------ | --------------- | ----------------------- |
| GET    | `/products`     | อ่านสินค้าทั้งหมด       |
| GET    | `/products/1`   | อ่านสินค้ารหัส 1        |
| POST   | `/products`     | เพิ่มสินค้า             |
| PUT    | `/products/1`   | แก้ไขสินค้ารหัส 1       |
| DELETE | `/products/1`   | ลบสินค้ารหัส 1          |
| GET    | `/categories`   | อ่านประเภทสินค้าทั้งหมด |
| GET    | `/categories/1` | อ่านประเภทสินค้ารหัส 1  |
| POST   | `/categories`   | เพิ่มประเภทสินค้า       |
| PUT    | `/categories/1` | แก้ไขประเภทสินค้า       |
| DELETE | `/categories/1` | ลบประเภทสินค้า          |

### **กิจกรรมที่ 5.1 : อ่านข้อมูลสินค้าทั้งหมด**

ดำเนินการใน Swagger UI ดังนี้

1. เลือก `GET /products`
2. กด **Try it out**
3. กด **Execute**
4. ตรวจสอบ Response Body และ Response Code

ตัวอย่าง JSON Response บางส่วน

```
[
    {
        "pid": 1,
        "name": "Pencil",
        "price": 5,
        "stock": 100,
        "catid": 1
    },
    {
        "pid": 2,
        "name": "Notebook",
        "price": 25,
        "stock": 50,
        "catid": 2
    }
]
```

### **กิจกรรมที่ 5.2 : อ่านข้อมูลสินค้าเพียงรายการเดียว**

ทดลองเรียก

```
GET /products/1
```

ตัวอย่างผลลัพธ์

```
{
    "pid": 1,
    "name": "Pencil",
    "price": 5,
    "stock": 100,
    "catid": 1
}
```

### **กิจกรรมที่ 5.3 : เปรียบเทียบผลลัพธ์**

| รายการ                 | GET /products | GET /products/1 |
| ---------------------- | ------------- | --------------- |
| จำนวนรายการ            | ............  | ............    |
| JSON Array หรือ Object | ............  | ............    |
| HTTP Status Code       | ............  | ............    |

**Checkpoint 5:** ผู้เรียนสามารถเรียก API และแยกความแตกต่างระหว่าง JSON Array และ JSON Object ได้

## **Step 6 : ทดลองเพิ่ม แก้ไข และลบข้อมูล (10 นาที)**

ในขั้นตอนนี้ผู้เรียนจะทดลองเปลี่ยนแปลงข้อมูลในฐานข้อมูลจริงผ่าน Swagger UI โดยยังไม่ต้องสร้างหน้าเว็บ

### **6.1 Create — เพิ่มสินค้าใหม่**

เลือก Endpoint

```
POST /products
```

กำหนด Request Body ดังนี้

```
{
    "name": "Calculator",
    "price": 150,
    "stock": 20,
    "catid": 5
}
```

กด Execute

ตัวอย่าง Response ที่คาดหวัง

```
{
    "pid": 6,
    "name": "Calculator",
    "price": 150,
    "stock": 20,
    "catid": 5
}
```

HTTP Status Code ที่คาดหวัง

```
201 Created
```

ให้จดค่า `pid` ที่ Backend ส่งกลับมา เนื่องจากรหัสจริงอาจไม่ใช่ 6 หากเคยเพิ่มข้อมูลมาก่อน

### **6.2 Read — ตรวจสอบข้อมูลที่เพิ่ม**

ทดลองเรียก

```
GET /products
```

ตรวจสอบว่ามีสินค้า Calculator เพิ่มเข้ามาในรายการหรือไม่

### **6.3 Update — แก้ไขข้อมูลสินค้า**

สมมติว่าร้านค้าต้องการปรับราคา Calculator จาก 150 บาท เป็น 180 บาท และเพิ่มจำนวนสินค้าคงเหลือเป็น 30 ชิ้น

เลือก Endpoint

```
PUT /products/6
```

ให้เปลี่ยนเลข 6 เป็นรหัสสินค้าจริงที่ได้รับจากขั้นตอนก่อนหน้า

กำหนด Request Body

```
{
    "name": "Calculator",
    "price": 180,
    "stock": 30,
    "catid": 5
}
```

กด Execute แล้วทดลองอ่านข้อมูลอีกครั้ง

Before Update

Price

# **150 บาท**

Stock

# **20**

PUT /products/6

After Update

Price

# **180 บาท**

Stock

# **30**

### **6.4 Delete — ลบข้อมูลสินค้า**

เลือก Endpoint

```
DELETE /products/6
```

ใช้รหัสสินค้าจริงที่ได้รับจาก POST

HTTP Status Code ที่คาดหวัง

```
204 No Content
```

ทดลองเรียก `GET /products` อีกครั้งเพื่อตรวจสอบว่าสินค้า Calculator ถูกลบแล้ว

### **6.5 ทดลองจำลองการทำงานของ CRUD**

ผู้เรียนสามารถใช้ตัวอย่างจำลองด้านล่างเพื่อทบทวนผลของ HTTP Method แต่ละประเภทได้

**Product API Simulator**

GETPOSTPUTDELETE

**GET /products**



Execute Request

**Server Response**

200 OK

[\
&#x20; {\
&#x20;   "pid": 1,\
&#x20;   "name": "Pencil",\
&#x20;   "price": 5,\
&#x20;   "stock": 100,\
&#x20;   "catid": 1\
&#x20; },\
&#x20; {\
&#x20;   "pid": 2,\
&#x20;   "name": "Notebook",\
&#x20;   "price": 25,\
&#x20;   "stock": 50,\
&#x20;   "catid": 2\
&#x20; },\
&#x20; {\
&#x20;   "pid": 3,\
&#x20;   "name": "Eraser",\
&#x20;   "price": 10,\
&#x20;   "stock": 80,\
&#x20;   "catid": 1\
&#x20; },\
&#x20; {\
&#x20;   "pid": 4,\
&#x20;   "name": "Ruler",\
&#x20;   "price": 15,\
&#x20;   "stock": 40,\
&#x20;   "catid": 3\
&#x20; },\
&#x20; {\
&#x20;   "pid": 5,\
&#x20;   "name": "Pen",\
&#x20;   "price": 12,\
&#x20;   "stock": 60,\
&#x20;   "catid": 1\
&#x20; }\
]

**Product Table**

| pid | name     | price | stock | catid |
| --- | -------- | ----- | ----- | ----- |
| 1   | Pencil   | 5     | 100   | 1     |
| 2   | Notebook | 25    | 50    | 2     |
| 3   | Eraser   | 10    | 80    | 1     |
| 4   | Ruler    | 15    | 40    | 3     |
| 5   | Pen      | 12    | 60    | 1     |

จำนวนสินค้า: 5 รายการ

Reset

ระบบจำลองเพื่อการเรียนรู้ ไม่ได้เชื่อมต่อ Backend หรือ SQLite จริง

### **กิจกรรมที่ 6.1 : บันทึกผลการทดลองจริง**

| การทดลอง           | HTTP Method | Status Code ที่ได้รับ | จำนวนสินค้า |
| ------------------ | ----------- | --------------------- | ----------- |
| อ่านข้อมูลครั้งแรก | GET         | ........              | ........    |
| เพิ่ม Calculator   | POST        | ........              | ........    |
| แก้ไข Calculator   | PUT         | ........              | ........    |
| ลบ Calculator      | DELETE      | ........              | ........    |
| อ่านข้อมูลอีกครั้ง | GET         | ........              | ........    |

**Checkpoint 6:** ผู้เรียนสามารถจัดการข้อมูลแบบ CRUD ผ่าน Web API ได้ครบทั้งสี่ Operation

## **Step 7 : ทดสอบความถูกต้องของข้อมูลและ Error Handling (5 นาที)**

### **ความรู้ก่อนลงมือปฏิบัติ**

Backend ที่ดีไม่ควรอนุญาตให้ผู้ใช้บันทึกข้อมูลที่ไม่ถูกต้อง การตรวจสอบข้อมูลก่อนบันทึกเรียกว่า Data Validation

### **7.1 ทดลองเพิ่มสินค้าที่มีราคาติดลบ**

เรียก `POST /products`

```
{
    "name": "Invalid Product",
    "price": -100,
    "stock": 20,
    "catid": 1
}
```

ผลที่คาดหวัง: Backend ปฏิเสธคำขอและส่ง HTTP 422

### **7.2 ทดลองเพิ่มสินค้าที่ไม่มีประเภทสินค้า**

```
{
    "name": "New Product",
    "price": 100,
    "stock": 20,
    "catid": 99
}
```

ผลที่คาดหวัง: Backend ปฏิเสธคำขอและส่ง HTTP 409 ตาม API Contract ที่กำหนดใน Master Prompt

### **7.3 ทดลองอ่านสินค้าที่ไม่มีอยู่จริง**

```
GET /products/99999
```

ผลที่คาดหวัง: HTTP 404 Not Found

### **7.4 ทดลองลบประเภทสินค้าที่มีสินค้าอ้างอิง**

```
DELETE /categories/1
```

เนื่องจาก Category รหัส 1 ยังมีสินค้า Pencil, Eraser และ Pen อ้างอิงอยู่ ระบบจึงไม่ควรอนุญาตให้ลบ

ผลที่คาดหวัง: HTTP 409 Conflict

### **กิจกรรมที่ 7.1 : บันทึกผลการตรวจสอบ**

| Test Case                 | Expected Status | Actual Status | Pass/Fail |
| ------------------------- | --------------- | ------------- | --------- |
| ราคาติดลบ                 | 422             | ........      | ........  |
| Foreign Key ไม่ถูกต้อง    | 409             | ........      | ........  |
| ไม่พบสินค้า               | 404             | ........      | ........  |
| ลบ Category ที่ถูกอ้างอิง | 409             | ........      | ........  |

หากผลลัพธ์ไม่ตรงตามที่กำหนด ให้ผู้เรียนแจ้ง AI เพื่อแก้ไข Backend โดยใช้ Prompt ต่อไปนี้

ตรวจสอบ Backend ที่สร้างขึ้นก่อนหน้านี้ โดยพบว่าผลการทดสอบไม่ตรงตาม API Contract

Test Case:\
[ระบุกรณีทดสอบ]

Expected Result:\
[ระบุผลที่คาดหวัง]

Actual Result:\
[ระบุผลที่ได้รับ]

จงวิเคราะห์สาเหตุและแก้ไข Source Code โดยคง Database Schema และ API Endpoint เดิมไว้ ห้ามลบฐานข้อมูลเดิม และอธิบายวิธีทดสอบซ้ำ

**Checkpoint 7:** ผู้เรียนเข้าใจว่า Backend มีหน้าที่ตรวจสอบข้อมูล ไม่ใช่เพียงรับและบันทึกข้อมูลทุกอย่างที่ผู้ใช้ส่งมา

## **Step 8 : ตรวจสอบฐานข้อมูล SQLite และ Data Persistence (5 นาที)**

### **ความรู้ก่อนลงมือปฏิบัติ**

Data Persistence คือความสามารถในการรักษาข้อมูลให้คงอยู่ แม้โปรแกรมจะหยุดทำงานหรือถูกเปิดใหม่

### **8.1 เพิ่มข้อมูลสำหรับทดสอบ**

เรียก `POST /products`

```
{
    "name": "Drawing Book",
    "price": 45,
    "stock": 25,
    "catid": 4
}
```

จดรหัสสินค้าที่ได้รับ แล้วไม่ต้องลบสินค้ารายการนี้

### **8.2 เปิดฐานข้อมูลด้วย DB Browser for SQLite**

ดาวน์โหลดเครื่องมือจาก [sqlitebrowser.org](https://sqlitebrowser.org/?utm_source=chatgpt.com)

[Creating A Migration | Learn Razor Pages](https://images.openai.com/static-rsc-4/21dbJwqdz-cOlv7a3JrDSPTh4LPXoL_vfELuya2FtPMiu6W51jHV7Cbh7lVFwC-oq1y_4E_M_R-34OLDKFnz96mvOP2ciNl50VeQpK94JnyAy_Qi5JsW95arVqOMgq-pJMaETVUz3sJah-g4ACOqM49cDTdHl2RkMkY67HrJQ80?purpose=inline)

[learnrazorpages.com](https://www.learnrazorpages.com/razor-pages/tutorial/bakery/migration?utm_source=chatgpt.com)

เปิดโปรแกรม เลือก Open Database แล้วเลือกไฟล์ `database.db` จากนั้นเลือกแท็บ Browse Data และตาราง Product

ตรวจสอบว่ามีข้อมูล Drawing Book อยู่จริง โดยไม่แก้ไขฐานข้อมูลผ่าน DB Browser ในกิจกรรมนี้

### **8.3 ทดลองปิดและเปิด Backend ใหม่**

กลับไปยัง Terminal ที่เปิด Backend อยู่ แล้วกด

```
Ctrl + C
```

เปิด Backend ใหม่

```
python -m uvicorn main:app --reload
```

ทดลองเรียก `GET /products` อีกครั้ง

**POST /products**

บันทึก Drawing Book

**database.db**

ข้อมูลถูกจัดเก็บอย่างถาวร

Stop Server

Start Server

**GET /products**

Drawing Book ยังคงอยู่ในฐานข้อมูล

### **กิจกรรมที่ 8.1 : บันทึกผลการทดลอง**

| รายการตรวจสอบ                        | ผลการทดลอง       |
| ------------------------------------ | ---------------- |
| พบ Drawing Book ใน SQLite หรือไม่    | ................ |
| จำนวนสินค้าก่อนปิด Server            | ................ |
| จำนวนสินค้าหลังเปิด Server ใหม่      | ................ |
| ข้อมูล Drawing Book ยังคงอยู่หรือไม่ | ................ |
| มีข้อมูลตัวอย่างเพิ่มซ้ำหรือไม่      | ................ |

**คำถาม:** หากใช้ JSONPlaceholder แทน FastAPI และ SQLite จะสามารถทดสอบ Data Persistence ในลักษณะเดียวกันได้หรือไม่ เพราะเหตุใด

คำตอบ: ....................................................................

**Checkpoint 8:** ผู้เรียนสามารถยืนยันได้ว่าข้อมูลถูกจัดเก็บลงฐานข้อมูลจริงและยังคงอยู่หลังจากเปิด Server ใหม่

## **Step 9 : เชื่อมต่อ Backend กับหน้าเว็บด้วย Fetch API (8 นาที)**

ขั้นตอนสุดท้ายจะนำความรู้จากชั่วโมงที่ 3 กลับมาใช้งาน โดยเปลี่ยนจากการเรียก Public API เป็น API ที่ผู้เรียนสร้างขึ้นเอง

### **9.1 สร้างไฟล์ index.html**

สร้างไฟล์ `index.html` ภายในโฟลเดอร์ `frontend`

```
product-management/
├── backend/
│   ├── main.py
│   ├── requirements.txt
│   └── database.db
│
└── frontend/
    └── index.html
```

### **9.2 สร้างโครงสร้างหน้าเว็บ**

เริ่มต้นจาก HTML พื้นฐาน

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Product Management</title>
</head>
<body>

    <h1>Product Management System</h1>

    <button onclick="loadProducts()">
        Load Products
    </button>

    <table border="1">
        <thead>
            <tr>
                <th>ID</th>
                <th>Product</th>
                <th>Price</th>
                <th>Stock</th>
                <th>Category ID</th>
            </tr>
        </thead>

        <tbody id="productTable"></tbody>
    </table>

    <p id="message"></p>

    <script>

        // JavaScript Code

    </script>

</body>
</html>
```

### **9.3 เพิ่ม JavaScript สำหรับเรียก Web API**

ภายในส่วน `script` ให้เพิ่มคำสั่งต่อไปนี้

```
const API_URL = "http://127.0.0.1:8000";

function loadProducts() {

    fetch(API_URL + "/products")

        .then(response => {

            if (!response.ok) {
                throw new Error(
                    "HTTP Error: " + response.status
                );
            }

            return response.json();
        })

        .then(data => {

            console.log(data);

        })

        .catch(error => {

            document.getElementById("message")
                .textContent = error.message;

        });
}
```

### **อธิบายโปรแกรม**

| คำสั่ง            | หน้าที่                                     |
| ----------------- | ------------------------------------------- |
| `API_URL`         | กำหนดตำแหน่ง Backend                        |
| `fetch()`         | ส่ง HTTP Request                            |
| `response.ok`     | ตรวจสอบความสำเร็จ                           |
| `response.json()` | แปลง JSON เป็น JavaScript Object หรือ Array |
| `console.log()`   | แสดงข้อมูลใน Console                        |
| `catch()`         | จัดการข้อผิดพลาด                            |

### **9.4 เปิด Frontend Server**

เปิด Terminal ใหม่ โดยไม่ปิด Backend Server

เข้าสู่โฟลเดอร์ `frontend` แล้วรัน

```
python -m http.server 5500 --bind 127.0.0.1
```

เปิด Web Browser ที่

```
http://127.0.0.1:5500
```

กด Load Products แล้วเปิด Developer Tools ในแท็บ Console เพื่อตรวจสอบข้อมูล

### **9.5 แสดงข้อมูลใน HTML Table**

เมื่อสามารถอ่านข้อมูลจาก Backend ได้แล้ว ให้เปลี่ยนส่วน

```
.then(data => {

    console.log(data);

})
```

เป็น

```
.then(data => {

    const table = document.getElementById(
        "productTable"
    );

    table.innerHTML = "";

    data.forEach(product => {

        const row = table.insertRow();

        row.insertCell().textContent =
            product.pid;

        row.insertCell().textContent =
            product.name;

        row.insertCell().textContent =
            product.price;

        row.insertCell().textContent =
            product.stock;

        row.insertCell().textContent =
            product.catid;

    });

    document.getElementById("message")
        .textContent = "Total Products: " + data.length;

})
```

### **9.6 ปรับปรุงหน้าเว็บด้วย Bootstrap**

เพิ่มคำสั่งต่อไปนี้ในส่วน `head`

```
<link
    href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
    rel="stylesheet">
```

ปรับปรุง HTML Element ทีละส่วน

```
<body class="container py-4">
```

```
<button class="btn btn-primary mb-3"
        onclick="loadProducts()">
    Load Products
</button>
```

```
<table class="table table-striped table-bordered">
```

ผู้เรียนจะเห็นว่าการเพิ่ม Bootstrap เปลี่ยนรูปแบบการแสดงผล แต่ไม่ได้เปลี่ยนวิธีการเรียก Web API

### **9.7 ผลลัพธ์ที่คาดหวัง**

[http://127.0.0.1:5500](http://127.0.0.1:5500?utm_source=chatgpt.com)

# **Product Management System**

Load Products

| ID | Product | Price | Stock | Category ID |
| -- | ------- | ----- | ----- | ----------- |

Click Load Products to retrieve dataตัวอย่างจำลองผลลัพธ์ของ Frontend

### **9.8 การแก้ไขปัญหาเบื้องต้น**

| ปัญหา               | แนวทางตรวจสอบ                           |
| ------------------- | --------------------------------------- |
| Failed to fetch     | ตรวจสอบว่า Backend เปิดอยู่หรือไม่      |
| HTTP 404            | ตรวจสอบ URL และ Endpoint                |
| CORS Error          | ตรวจสอบ CORS ใน Backend                 |
| ตารางไม่แสดงข้อมูล  | ตรวจสอบ Console และชื่อ Attribute       |
| Bootstrap ไม่แสดงผล | ตรวจสอบ CDN และการเชื่อมต่ออินเทอร์เน็ต |

หากพบ CORS Error ให้แจ้ง AI ว่า Frontend ทำงานที่ `http://127.0.0.1:5500` และต้องการให้ Backend อนุญาต Origin ดังกล่าว

**Checkpoint 9:** ผู้เรียนสามารถแสดงข้อมูลจากฐานข้อมูล SQLite ผ่าน Backend บนหน้าเว็บของตนเองได้สำเร็จ

## **4. สรุปกระบวนการพัฒนาระบบ**

## **01**

**System Analysis**

วิเคราะห์ระบบจัดการสินค้า

## **02**

**Data Dictionary**

ออกแบบ Product และ Category

## **03**

**AI Code Generation**

สร้าง Backend ด้วย Master Prompt

## **04**

**Backend Deployment**

ติดตั้งและเปิด FastAPI Server

## **05**

**API Testing**

อ่านข้อมูลผ่าน Swagger UI

## **06**

**CRUD Operations**

เพิ่ม อ่าน แก้ไข และลบข้อมูล

## **07**

**Data Validation**

ตรวจสอบข้อมูลและข้อผิดพลาด

## **08**

**Data Persistence**

ตรวจสอบข้อมูลใน SQLite

## **09**

**Frontend Integration**

แสดงข้อมูลผ่าน Fetch API

**Working Web Application**

Frontend + Backend + SQLite Database

## **5. คำถามท้ายใบงาน (Reflection)**

ให้ผู้เรียนตอบคำถามด้วยความเข้าใจของตนเอง

| ข้อ | คำถาม                                                                               |
| --- | ----------------------------------------------------------------------------------- |
| 1   | Backend แตกต่างจาก Frontend อย่างไร                                                 |
| 2   | SQLite แตกต่างจาก Fake JSON API อย่างไร                                             |
| 3   | Data Dictionary มีความสำคัญต่อการสร้าง Backend ด้วย AI อย่างไร                      |
| 4   | Primary Key และ Foreign Key มีหน้าที่แตกต่างกันอย่างไร                              |
| 5   | หากต้องการแก้ไขราคาสินค้า ควรใช้ HTTP Method ใด                                     |
| 6   | เหตุใด Backend จึงไม่ควรอนุญาตให้บันทึกราคาติดลบ                                    |
| 7   | เพราะเหตุใดจึงไม่สามารถลบ Category ที่ยังมี Product อ้างอิงอยู่                     |
| 8   | Swagger UI มีประโยชน์ต่อการพัฒนา Frontend อย่างไร                                   |
| 9   | จะตรวจสอบได้อย่างไรว่าข้อมูลถูกบันทึกลงฐานข้อมูลจริง                                |
| 10  | หากต้องการเปลี่ยนจากระบบจัดการสินค้าเป็นระบบจัดการหนังสือ ต้องปรับเปลี่ยนส่วนใดบ้าง |

## **6. สิ่งที่ต้องส่ง (Submission)**

ให้ผู้เรียนรวบรวมผลการปฏิบัติงานเป็นไฟล์ ZIP โดยใช้รหัสนักเรียนเป็นส่วนหนึ่งของชื่อไฟล์

```
worksheet-04-studentid.zip
│
├── backend/
│   ├── main.py
│   ├── requirements.txt
│   ├── README.md
│   └── database.db
│
├── frontend/
│   └── index.html
│
├── screenshots/
│   ├── 01-backend-running.png
│   ├── 02-swagger-ui.png
│   ├── 03-create-product.png
│   ├── 04-update-product.png
│   ├── 05-delete-product.png
│   ├── 06-validation-error.png
│   ├── 07-sqlite-database.png
│   └── 08-frontend-result.png
│
└── answers.md
```

ไม่ต้องส่งโฟลเดอร์ `.venv` เนื่องจากสามารถติดตั้ง Library ใหม่จาก `requirements.txt` ได้

### **Submission Checklist**

**ตรวจสอบก่อนส่งงาน**

0/8

Data Dictionary และคำตอบท้ายใบงาน

Backend Source Code

หลักฐานการเปิด Backend Server

หลักฐานการทดสอบ GET, POST, PUT และ DELETE

หลักฐานการทดสอบ Data Validation

ไฟล์ database.db และหลักฐาน Data Persistence

Frontend ที่แสดงข้อมูลจาก API ได้

รวบรวมไฟล์ทั้งหมดเป็น ZIP

## **7. เกณฑ์การประเมินผล (Assessment Rubric)**

| รายการประเมิน                             | คะแนน   |
| ----------------------------------------- | ------- |
| ความเข้าใจ Frontend, Backend และ Database | 10      |
| การออกแบบ Data Dictionary และความสัมพันธ์ | 10      |
| การใช้ Master Prompt สร้าง Backend        | 10      |
| การติดตั้งและเปิด Backend Server          | 10      |
| การทดสอบ CRUD ผ่าน Swagger UI             | 20      |
| การทดสอบ Validation และ Error Handling    | 10      |
| การตรวจสอบ SQLite และ Data Persistence    | 10      |
| การเชื่อมต่อ Frontend ด้วย Fetch API      | 15      |
| การตอบคำถามและความสมบูรณ์ของงาน           | 5       |
| **รวม**                                   | **100** |

## **8. แผนการดำเนินกิจกรรม**

**Workshop Timeline**

## **60 นาที**

5

5

7

8

5

10

5

5

8

2

Step 1

System Architecture

5 นาที

Step 2

Data Dictionary

5 นาที

Step 3

AI Backend Generation

7 นาที

Step 4

Installation & Running

8 นาที

Step 5

API Testing

5 นาที

Step 6

CRUD Operations

10 นาที

Step 7

Data Validation

5 นาที

Step 8

Data Persistence

5 นาที

Step 9

Frontend Integration

8 นาที

Summary

สรุปผลการเรียนรู้

2 นาที

## **9. การตรวจสอบความครอบคลุมบทที่ 4 (Content Mapping)**

| เนื้อหาบทที่ 4                         | กิจกรรมในใบงาน |
| -------------------------------------- | -------------- |
| แนวคิด Backend                         | Step 1         |
| Frontend–Backend–Database Architecture | Step 1         |
| Fake JSON API และฐานข้อมูลจริง         | Step 1, 8      |
| SQLite Database                        | Step 2, 4, 8   |
| Data Dictionary                        | Step 2         |
| Data Type                              | Step 2         |
| Primary Key และ Foreign Key            | Step 2, 7      |
| One-to-Many Relationship               | Step 2         |
| Generative AI และ Master Prompt        | Step 3         |
| Python และ FastAPI                     | Step 3, 4      |
| การติดตั้งและเปิด Server               | Step 4         |
| REST API และ HTTP Method               | Step 5, 6      |
| JSON Array และ JSON Object             | Step 5         |
| Swagger UI                             | Step 5, 6, 7   |
| CRUD                                   | Step 6         |
| HTTP Status Code                       | Step 5, 6, 7   |
| Data Validation                        | Step 7         |
| Error Handling                         | Step 7, 9      |
| Data Persistence                       | Step 8         |
| DB Browser for SQLite                  | Step 8         |
| JavaScript Fetch API                   | Step 9         |
| CORS                                   | Step 3, 9      |
| Frontend Integration                   | Step 9         |
