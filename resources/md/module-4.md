# **ชั่วโมงที่ 4 : Backend และฐานข้อมูล SQLite ด้วย Generative AI**


ในชั่วโมงที่ 4 จะต่อยอดจากความรู้ดังกล่าว โดยเปลี่ยนจากการใช้ Public API มาเป็นการสร้าง Backend ของตนเองด้วย Generative AI โดยใช้ Python, FastAPI และ SQLite ผู้เรียนไม่จำเป็นต้องเขียนโปรแกรม Backend ด้วยตนเอง แต่ต้องสามารถออกแบบข้อมูล เปิดใช้งาน Backend ทดสอบ API และเชื่อมต่อกับ Frontend ได้

## **1. แนวคิด Backend ใน Web Application**

### **1.1 ความหมายของ Backend**

Backend คือส่วนของระบบ Web Application ที่ทำงานอยู่ฝั่ง Server มีหน้าที่รับคำขอจาก Client ประมวลผล ตรวจสอบข้อมูล ติดต่อฐานข้อมูล และส่งผลลัพธ์กลับไปยัง Client

หน้าที่สำคัญของ Backend ได้แก่

- รับ HTTP Request จาก Frontend
- ตรวจสอบความถูกต้องของข้อมูล
- เพิ่ม อ่าน แก้ไข และลบข้อมูล
- ติดต่อฐานข้อมูล
- ส่ง HTTP Response กลับไปยัง Frontend

Backend ไม่ใช่ส่วนที่ผู้ใช้งานมองเห็นโดยตรง แต่เป็นส่วนที่ทำให้ Web Application สามารถจัดการข้อมูลได้จริง

### **1.2 องค์ประกอบของ Web Application**

**Frontend**\
HTML + CSS + JavaScript

แสดงผลและรับข้อมูลจากผู้ใช้

HTTP Request / Response — JSON

**Backend**\
Python + FastAPI

รับคำขอและประมวลผลข้อมูล

SQL — Read / Write

**Database**\
SQLite

จัดเก็บข้อมูลอย่างถาวร

| องค์ประกอบ  | เทคโนโลยี             | หน้าที่                        |
| ----------- | --------------------- | ------------------------------ |
| Frontend    | HTML, CSS, JavaScript | ติดต่อกับผู้ใช้                |
| Backend     | Python, FastAPI       | ประมวลผลคำขอ                   |
| Database    | SQLite                | จัดเก็บข้อมูล                  |
| Web API     | HTTP, REST            | เชื่อมต่อ Frontend และ Backend |
| Data Format | JSON                  | แลกเปลี่ยนข้อมูล               |

### **1.3 ความเชื่อมโยงกับบทเรียนที่ผ่านมา**

ในชั่วโมงที่ 3 ผู้เรียนเรียกข้อมูลจาก Public API ด้วยคำสั่ง

```
fetch("https://jsonplaceholder.typicode.com/users")
```

ในชั่วโมงนี้ ผู้เรียนจะเรียกข้อมูลจาก Backend ที่สร้างขึ้นเอง

```
fetch("http://127.0.0.1:8000/employees")
```

หลักการทำงานของ JavaScript ยังคงเหมือนเดิม แต่เปลี่ยนแหล่งข้อมูลจาก Public API มาเป็น Local API ที่สามารถจัดการและบันทึกข้อมูลลงฐานข้อมูลของตนเองได้

## **2. แนวคิดฐานข้อมูล SQLite**

### **2.1 ความหมายของฐานข้อมูล**

ฐานข้อมูล (Database) คือระบบที่ใช้จัดเก็บข้อมูลอย่างเป็นระบบ เพื่อให้สามารถเพิ่ม ค้นหา แก้ไข และลบข้อมูลได้อย่างมีประสิทธิภาพ

SQLite เป็นระบบจัดการฐานข้อมูลเชิงสัมพันธ์ (Relational Database Management System) ที่จัดเก็บข้อมูลไว้ในไฟล์ โดยไม่จำเป็นต้องติดตั้ง Database Server แยกต่างหาก

[▷ Best SQLite Course Online](https://images.openai.com/static-rsc-4/JskisXVPtbHvr9eyITeToJGKT2k8O37y_IhEKqM8XMxlIw2iSIp8W_ZaDOsNwpabAdTQCQrsv0d-fqRBSrB4KhB_FU-4h-NuSg4ooJW4EaL4MJMgARdpIXF4XA3hoJQNUJcmbU_ZnF80mwXV7O0WbYNNnaA7tnNvtIKRzgeTEiY?purpose=inline)

**SQLite**

ฐานข้อมูลขนาดเล็กที่เหมาะสำหรับการเรียนรู้ การพัฒนาโปรแกรมต้นแบบ และ Web Application ขนาดเล็ก

คุณสมบัติสำคัญของ SQLite

- ไม่จำเป็นต้องเปิด Database Server
- จัดเก็บฐานข้อมูลในรูปแบบไฟล์ เช่น `database.db`
- รองรับคำสั่ง SQL
- รองรับหลายตารางและความสัมพันธ์ระหว่างตาราง
- ข้อมูลยังคงอยู่หลังจากปิดโปรแกรม

### **2.2 เปรียบเทียบ Fake JSON API, JSON Server และ SQLite Backend**

| คุณสมบัติ                   | JSONPlaceholder | JSON Server | FastAPI + SQLite |
| --------------------------- | --------------- | ----------- | ---------------- |
| เรียกข้อมูลผ่าน API         | ได้             | ได้         | ได้              |
| ส่งข้อมูลแบบ JSON           | ได้             | ได้         | ได้              |
| เพิ่มและแก้ไขข้อมูล         | จำลอง           | ได้         | ได้              |
| บันทึกข้อมูลจริง            | ไม่ได้          | JSON File   | SQLite           |
| ความสัมพันธ์ระหว่างตาราง    | ข้อมูลจำลอง     | จำกัด       | รองรับ           |
| ตรวจสอบความถูกต้องของข้อมูล | จำกัด           | จำกัด       | รองรับ           |
| กำหนด API เอง               | ไม่ได้          | จำกัด       | ได้              |

ข้อแตกต่างสำคัญคือ เมื่อเพิ่มข้อมูลผ่าน JSONPlaceholder ระบบจะจำลองผลลัพธ์ของการเพิ่มข้อมูล แต่เมื่อเพิ่มข้อมูลผ่าน FastAPI ที่เชื่อมต่อ SQLite ข้อมูลจะถูกบันทึกลงฐานข้อมูลจริง

### **2.3 โครงสร้างข้อมูลแบบตาราง**

ตัวอย่างตาราง Employee

| emid | name    | salary | depid |
| ---- | ------- | ------ | ----- |
| 1    | Alice   | 25000  | 1     |
| 2    | Bob     | 28000  | 2     |
| 3    | Charlie | 32000  | 1     |
| 4    | David   | 30000  | 3     |
| 5    | Emma    | 27000  | 2     |

ตัวอย่างตาราง Department

| depid | dep_name               |
| ----- | ---------------------- |
| 1     | Information Technology |
| 2     | Accounting             |
| 3     | Marketing              |
| 4     | Human Resources        |
| 5     | Administration         |

ข้อมูลในฐานข้อมูลถูกจัดเก็บในรูปแบบตาราง (Table) ประกอบด้วยแถว (Row) และคอลัมน์ (Column)

## **3. การออกแบบข้อมูลด้วย Data Dictionary**

### **3.1 ความหมายของ Data Dictionary**

Data Dictionary คือเอกสารที่อธิบายโครงสร้างข้อมูลของระบบ เช่น ชื่อตาราง ชื่อ Attribute ชนิดข้อมูล และความสัมพันธ์ระหว่างข้อมูล

ในบทเรียนนี้จะใช้ Data Dictionary แบบย่อ เพื่อเป็นข้อมูลนำเข้าสำหรับ Generative AI

ตัวอย่าง

```
Employee(emid, name, salary, depid)
Department(depid, dep_name)
```

จากตัวอย่าง ระบบประกอบด้วยสองตาราง ได้แก่ Employee และ Department

### **3.2 ชนิดข้อมูล (Data Type)**

ชนิดข้อมูลที่ใช้บ่อยในการสร้างฐานข้อมูล SQLite

| Data Type | ความหมาย     | ตัวอย่าง         |
| --------- | ------------ | ---------------- |
| INTEGER   | จำนวนเต็ม    | 1, 20, 100       |
| REAL      | จำนวนจริง    | 25.50, 35000.75  |
| TEXT      | ข้อความ      | Alice, Marketing |
| BLOB      | ข้อมูลไบนารี | รูปภาพหรือไฟล์   |

ตัวอย่าง Data Dictionary ฉบับสมบูรณ์

**Employee**

| Attribute | Data Type | ความหมาย    |
| --------- | --------- | ----------- |
| emid      | INTEGER   | รหัสพนักงาน |
| name      | TEXT      | ชื่อพนักงาน |
| salary    | REAL      | เงินเดือน   |
| depid     | INTEGER   | รหัสแผนก    |

**Department**

| Attribute | Data Type | ความหมาย |
| --------- | --------- | -------- |
| depid     | INTEGER   | รหัสแผนก |
| dep_name  | TEXT      | ชื่อแผนก |

### **3.3 Primary Key และ Foreign Key**

Primary Key (PK) คือ Attribute ที่ใช้ระบุข้อมูลแต่ละรายการให้แตกต่างกัน

Foreign Key (FK) คือ Attribute ที่ใช้อ้างอิงข้อมูลในอีกตารางหนึ่ง

Department.depid เป็น Primary Key และ Employee.depid เป็น Foreign Key

จากตัวอย่าง แผนกหนึ่งสามารถมีพนักงานได้หลายคน เรียกว่าความสัมพันธ์แบบ One-to-Many

ผู้เรียนไม่จำเป็นต้องเขียนคำสั่ง SQL สำหรับสร้างความสัมพันธ์ แต่ต้องเข้าใจว่าข้อมูลทั้งสองตารางเชื่อมโยงกันอย่างไร

## **4. แนวคิด CRUD และ REST API**

### **4.1 ความหมายของ CRUD**

CRUD คือการดำเนินการพื้นฐานสำหรับจัดการข้อมูลในฐานข้อมูล ประกอบด้วย Create, Read, Update และ Delete

## **Create**

เพิ่มข้อมูลใหม่

HTTP POST · SQL INSERT

## **Read**

อ่านข้อมูล

HTTP GET · SQL SELECT

## **Update**

แก้ไขข้อมูล

HTTP PUT · SQL UPDATE

## **Delete**

ลบข้อมูล

HTTP DELETE · SQL DELETE

### **4.2 ความสัมพันธ์ระหว่าง CRUD, HTTP และ SQL**

| CRUD   | HTTP Method | SQL    | ตัวอย่าง           |
| ------ | ----------- | ------ | ------------------ |
| Create | POST        | INSERT | เพิ่มพนักงาน       |
| Read   | GET         | SELECT | อ่านรายชื่อพนักงาน |
| Update | PUT         | UPDATE | แก้ไขเงินเดือน     |
| Delete | DELETE      | DELETE | ลบพนักงาน          |

### **4.3 ตัวอย่าง API Endpoint**

API Endpoint คือ URL ที่กำหนดไว้สำหรับเรียกใช้งานข้อมูลหรือบริการจาก Backend

| Method | Endpoint         | ความหมาย           |
| ------ | ---------------- | ------------------ |
| GET    | `/employees`     | อ่านพนักงานทั้งหมด |
| GET    | `/employees/1`   | อ่านพนักงานรหัส 1  |
| POST   | `/employees`     | เพิ่มพนักงาน       |
| PUT    | `/employees/1`   | แก้ไขพนักงานรหัส 1 |
| DELETE | `/employees/1`   | ลบพนักงานรหัส 1    |
| GET    | `/departments`   | อ่านแผนกทั้งหมด    |
| GET    | `/departments/1` | อ่านแผนกรหัส 1     |
| POST   | `/departments`   | เพิ่มแผนก          |
| PUT    | `/departments/1` | แก้ไขแผนกรหัส 1    |
| DELETE | `/departments/1` | ลบแผนกรหัส 1       |

### **4.4 HTTP Status Code**

HTTP Status Code คือรหัสที่ Server ใช้แจ้งผลการประมวลผลคำขอ

| Status Code               | ความหมาย                             |
| ------------------------- | ------------------------------------ |
| 200 OK                    | ดำเนินการสำเร็จ                      |
| 201 Created               | เพิ่มข้อมูลสำเร็จ                    |
| 204 No Content            | ดำเนินการสำเร็จโดยไม่มีข้อมูลส่งกลับ |
| 404 Not Found             | ไม่พบข้อมูล                          |
| 409 Conflict              | ข้อมูลขัดแย้งกับข้อกำหนด             |
| 422 Unprocessable Content | ข้อมูลไม่ผ่านการตรวจสอบ              |
| 500 Internal Server Error | Server ทำงานผิดพลาด                  |

## **5. การสร้าง Backend ด้วย Generative AI**

### **5.1 แนวคิดการใช้ AI สร้าง Backend**

ผู้เรียนไม่จำเป็นต้องเขียน Python Backend ด้วยตนเอง แต่สามารถใช้ Generative AI สร้างโปรแกรมจากข้อกำหนดที่ออกแบบไว้

**Data Dictionary**

กำหนดโครงสร้างข้อมูล

**Master Prompt**

กำหนดเทคโนโลยีและข้อกำหนด

**Generative AI**

สร้าง Source Code

**Python + FastAPI**

เปิดบริการ Web API

**SQLite**

จัดเก็บข้อมูลจริง

สิ่งที่ผู้เรียนต้องรับผิดชอบคือการกำหนดข้อมูลนำเข้าและตรวจสอบผลลัพธ์ที่ AI สร้างขึ้น ไม่ใช่เพียงคัดลอกโปรแกรมโดยไม่เข้าใจการทำงาน

### **5.2 Master Prompt สำหรับสร้าง Backend**

ให้ผู้เรียนคัดลอก Prompt ต่อไปนี้ไปใช้กับ Generative AI

# Simple Backend Generator

คุณคือ Backend Developer ที่เชี่ยวชาญ Python, FastAPI และ SQLite

จงสร้าง REST API สำหรับ Web Application ที่พัฒนาด้วย HTML, CSS และ JavaScript โดยผู้ใช้งานเป็นนักเรียนที่เคยเรียน JSON และ Fetch API แต่ยังไม่เคยเขียน Backend

## Input Data Dictionary

```
Employee(emid, name, salary, depid)
Department(depid, dep_name)
```

## Requirements

1. ใช้ Python, FastAPI, sqlite3, Pydantic และ Uvicorn
2. วิเคราะห์ Data Type, Primary Key และ Foreign Key
3. สร้างฐานข้อมูล SQLite ชื่อ database.db โดยอัตโนมัติ
4. สร้างข้อมูลตัวอย่างอย่างน้อย 5 รายการต่อตารางเมื่อสร้างฐานข้อมูลครั้งแรก
5. ห้ามลบหรือเพิ่มข้อมูลตัวอย่างซ้ำเมื่อเปิดโปรแกรมใหม่
6. สร้าง CRUD API ให้ครบทุกตาราง
7. รองรับ GET, POST, PUT และ DELETE
8. ใช้ชื่อ Endpoint ตัวพิมพ์เล็กและรูปพหูพจน์
9. GET ข้อมูลทั้งหมดต้องส่งกลับเป็น JSON Array
10. GET ข้อมูลหนึ่งรายการต้องส่งกลับเป็น JSON Object
11. POST และ PUT ต้องส่งข้อมูลรายการที่บันทึกสำเร็จกลับมา
12. DELETE สำเร็จให้ส่ง HTTP 204 โดยไม่มี Response Body
13. ตรวจสอบข้อมูลด้วย Pydantic
14. เปิดใช้งาน Foreign Key ทุก Database Connection
15. ใช้ Parameterized SQL Query เพื่อป้องกัน SQL Injection
16. ปิด Database Connection หลังใช้งาน
17. ใช้ CORS รองรับ localhost และ 127.0.0.1 ที่ Port 5500
18. รองรับ Swagger UI ที่ /docs
19. ไม่ต้องสร้าง Authentication หรือ Frontend
20. ไม่ต้องใช้ ORM หรือ Docker
21. ใช้ FastAPI Lifespan สำหรับเตรียมฐานข้อมูล
22. ป้องกันการลบข้อมูลที่ยังถูกอ้างอิง และส่ง HTTP 409
23. กำหนดให้ Primary Key แบบจำนวนเต็มสร้างโดยระบบ และไม่อนุญาตให้แก้ไขผ่าน PUT

## Project Structure

```
backend/
├── main.py
├── requirements.txt
└── README.md
```

รวม Backend ไว้ใน main.py เพียงไฟล์เดียว

## Output

- Data Dictionary ฉบับสมบูรณ์
- Source Code ทุกไฟล์
- ตาราง API Endpoints
- ตัวอย่าง JSON Request และ Response
- วิธีติดตั้งและรันโปรแกรม
- วิธีทดสอบผ่าน Swagger UI
- สมมติฐานที่ใช้ในการออกแบบฐานข้อมูล

สร้างโปรแกรมให้สมบูรณ์พร้อมรัน และรวบรวมเป็น backend.zip สำหรับดาวน์โหลดหากสามารถสร้างไฟล์ได้

อธิบายเป็นภาษาไทยที่เหมาะสำหรับผู้เรียนระดับเริ่มต้น ไม่ต้องอธิบาย Python ทุกบรรทัด และไม่กล่าวอ้างว่าโปรแกรมผ่านการทดสอบหากไม่ได้รันจริง

### **5.3 โครงสร้างไฟล์ที่ได้รับจาก AI**

```
backend/
├── main.py
├── requirements.txt
├── README.md
└── database.db
```

| ไฟล์               | หน้าที่                                   |
| ------------------ | ----------------------------------------- |
| `main.py`          | โปรแกรม Backend และ REST API              |
| `requirements.txt` | รายชื่อ Python Library ที่ต้องติดตั้ง     |
| `README.md`        | คู่มือการใช้งาน                           |
| `database.db`      | ฐานข้อมูลที่ถูกสร้างเมื่อเปิดระบบครั้งแรก |

ผู้เรียนต้องเข้าใจหน้าที่ของแต่ละไฟล์ แต่ไม่จำเป็นต้องจดจำ Source Code ภายใน `main.py`

## **6. กิจกรรมปฏิบัติ : สร้างและเปิดใช้งาน Backend**

### **6.1 กรณีศึกษา : Employee Management System**

กำหนดให้ผู้เรียนสร้าง Backend สำหรับระบบจัดการข้อมูลพนักงาน โดยระบบต้องสามารถจัดการข้อมูลพนักงานและแผนกได้

ความสามารถของระบบ ได้แก่

- แสดงรายชื่อพนักงาน
- เพิ่มข้อมูลพนักงาน
- แก้ไขข้อมูลพนักงาน
- ลบข้อมูลพนักงาน
- แสดงข้อมูลแผนก
- จัดเก็บข้อมูลลง SQLite

### **6.2 ขั้นตอนที่ 1 : กำหนด Data Dictionary**

```
Employee(emid, name, salary, depid)
Department(depid, dep_name)
```

นำ Data Dictionary ไปใส่ใน Master Prompt จากหัวข้อที่ 5 แล้วให้ Generative AI สร้าง Backend

### **6.3 ขั้นตอนที่ 2 : เตรียม Project**

สร้างโฟลเดอร์ชื่อ `employee-management` และนำไฟล์ Backend ที่ได้รับจาก AI มาจัดเก็บ

```
employee-management/
├── backend/
│   ├── main.py
│   ├── requirements.txt
│   └── README.md
└── frontend/
    └── index.html
```

เปิดโฟลเดอร์ด้วย Visual Studio Code

### **6.4 ขั้นตอนที่ 3 : ติดตั้ง Python Library**

เปิด Terminal ใน Visual Studio Code

ตรวจสอบการติดตั้ง Python

```
python --version
```

เข้าสู่โฟลเดอร์ Backend

```
cd backend
```

สร้าง Virtual Environment

```
python -m venv .venv
```

สำหรับ Windows PowerShell

```
.\.venv\Scripts\Activate.ps1
```

สำหรับ macOS และ Linux

```
source .venv/bin/activate
```

ติดตั้ง Library ที่จำเป็น

```
python -m pip install -r requirements.txt
```

Library ที่ใช้ในบทเรียนนี้

| Library  | หน้าที่                                    |
| -------- | ------------------------------------------ |
| FastAPI  | สร้าง Web API                              |
| Uvicorn  | เปิด Web Server                            |
| Pydantic | ตรวจสอบข้อมูล                              |
| sqlite3  | ติดต่อฐานข้อมูล SQLite ซึ่งมีอยู่ใน Python |

### **6.5 ขั้นตอนที่ 4 : เปิด Backend Server**

```
python -m uvicorn main:app --reload
```

ตัวอย่างข้อความที่คาดว่าจะปรากฏใน Terminal

Terminal — Uvicorn

INFO:     Started server process

INFO:     Waiting for application startup.

INFO:     Application startup complete.

INFO:     Uvicorn running on [http://127.0.0.1:8000](http://127.0.0.1:8000?utm_source=chatgpt.com)

เมื่อ Server ทำงานแล้ว ผู้เรียนสามารถเรียก API ผ่าน URL

```
http://127.0.0.1:8000/employees
```

และสามารถเปิดเอกสาร API ได้ที่

```
http://127.0.0.1:8000/docs
```

ความหมายของ URL

http\://

127.0.0.1

:8000

/employees

http\://

Protocol สำหรับสื่อสาร

127.0.0.1

IP Address ของเครื่องตนเอง

8000

Port ของ Backend Server

/employees

API Endpoint

## **7. กิจกรรมปฏิบัติ : ทดสอบ Web API ด้วย Swagger UI**

### **7.1 ความหมายของ Swagger UI**

Swagger UI คือเครื่องมือสำหรับแสดงรายละเอียดและทดสอบ Web API ผ่าน Web Browser โดยไม่จำเป็นต้องเขียน JavaScript

FastAPI สามารถสร้าง Swagger UI จากโครงสร้างของ API โดยอัตโนมัติ

เปิด Web Browser แล้วเข้าสู่

```
http://127.0.0.1:8000/docs
```

[Medium](https://images.openai.com/static-rsc-4/TY7UIzwM2L0e5oQ4m6Nfr_esLUVPw_7y89iJvCEi1lRANNDhOk76D1dpAKgSDQkT_CP0Qyeg-k8pg4uSZCFrGpGNTwMr0nFn3dFV3YFB7UTjt953cncley0WlUUFAFvlgUyWkOzy-AcjD0STAjhaKZMajOndG81dCRH26v9uqe0?purpose=inline)

[medium.com](https://medium.com/%40suganthi2496/fastapi-crud-operations-simplified-from-setup-to-implementation-c2d0b3449199?utm_source=chatgpt.com)

ตัวอย่างลักษณะหน้าจอ Swagger UI โดย Endpoint จริงขึ้นอยู่กับโปรแกรมที่ AI สร้างขึ้น

### **7.2 ตัวอย่างที่ 1 : อ่านข้อมูลทั้งหมด (GET)**

เลือก Endpoint

```
GET /employees
```

ขั้นตอนการทดลอง

1. เลือก GET `/employees`
2. กด Try it out
3. กด Execute
4. ตรวจสอบ Response Body
5. ตรวจสอบ HTTP Status Code

ตัวอย่าง JSON Response

```
[
    {
        "emid": 1,
        "name": "Alice",
        "salary": 25000,
        "depid": 1
    },
    {
        "emid": 2,
        "name": "Bob",
        "salary": 28000,
        "depid": 2
    }
]
```

ข้อมูลที่ได้รับเป็น JSON Array ซึ่งมีลักษณะเดียวกับข้อมูลที่ผู้เรียนได้รับจาก Public API ในชั่วโมงที่ 3

### **7.3 ตัวอย่างที่ 2 : เพิ่มข้อมูล (POST)**

เลือก Endpoint

```
POST /employees
```

กำหนด Request Body

```
{
    "name": "Frank",
    "salary": 29000,
    "depid": 1
}
```

ตัวอย่าง Response

```
{
    "emid": 6,
    "name": "Frank",
    "salary": 29000,
    "depid": 1
}
```

HTTP Status Code ที่คาดหวัง

```
201 Created
```

สังเกตว่าไม่จำเป็นต้องกำหนด `emid` เนื่องจาก Backend ถูกกำหนดให้สร้างรหัสพนักงานโดยอัตโนมัติ

### **7.4 ตัวอย่างที่ 3 : แก้ไขข้อมูล (PUT)**

เลือก Endpoint

```
PUT /employees/6
```

กำหนด Request Body

```
{
    "name": "Frank",
    "salary": 35000,
    "depid": 1
}
```

ตัวอย่าง Response

```
{
    "emid": 6,
    "name": "Frank",
    "salary": 35000,
    "depid": 1
}
```

ข้อมูลเงินเดือนถูกเปลี่ยนจาก 29,000 เป็น 35,000

### **7.5 ตัวอย่างที่ 4 : ลบข้อมูล (DELETE)**

เลือก Endpoint

```
DELETE /employees/6
```

HTTP Status Code ที่คาดหวัง

```
204 No Content
```

ทดลองเรียก `GET /employees` อีกครั้งเพื่อตรวจสอบว่าข้อมูลถูกลบออกแล้ว

### **7.6 ทดลองการทำงานของ CRUD**

ตัวอย่างต่อไปนี้เป็นระบบจำลองสำหรับทำความเข้าใจการเปลี่ยนแปลงข้อมูลเมื่อเรียกใช้ HTTP Method แต่ละประเภท

**CRUD API Simulator**

ระบบจำลอง

GETPOSTPUTDELETE

GET /employees



Execute Request

**Response**

200 OK

[\
&#x20; {\
&#x20;   "emid": 1,\
&#x20;   "name": "Alice",\
&#x20;   "salary": 25000,\
&#x20;   "depid": 1\
&#x20; },\
&#x20; {\
&#x20;   "emid": 2,\
&#x20;   "name": "Bob",\
&#x20;   "salary": 28000,\
&#x20;   "depid": 2\
&#x20; },\
&#x20; {\
&#x20;   "emid": 3,\
&#x20;   "name": "Charlie",\
&#x20;   "salary": 32000,\
&#x20;   "depid": 1\
&#x20; },\
&#x20; {\
&#x20;   "emid": 4,\
&#x20;   "name": "David",\
&#x20;   "salary": 30000,\
&#x20;   "depid": 3\
&#x20; },\
&#x20; {\
&#x20;   "emid": 5,\
&#x20;   "name": "Emma",\
&#x20;   "salary": 27000,\
&#x20;   "depid": 2\
&#x20; }\
]

**Database Table: Employee**

| emid | name    | salary | depid |
| ---- | ------- | ------ | ----- |
| 1    | Alice   | 25,000 | 1     |
| 2    | Bob     | 28,000 | 2     |
| 3    | Charlie | 32,000 | 1     |
| 4    | David   | 30,000 | 3     |
| 5    | Emma    | 27,000 | 2     |

จำนวนข้อมูล: 5 รายการ

Reset

ระบบจำลองนี้ใช้สำหรับทำความเข้าใจ CRUD เท่านั้น ไม่ได้เชื่อมต่อกับ SQLite จริง ผู้เรียนต้องทดสอบโปรแกรมที่สร้างขึ้นผ่าน Swagger UI อีกครั้ง

## **8. กิจกรรมปฏิบัติ : เชื่อมต่อ Frontend กับ Backend**

### **8.1 การอ่านข้อมูลด้วย fetch()**

จากความรู้ในชั่วโมงที่ 3 ผู้เรียนสามารถเรียก API ด้วยคำสั่ง `fetch()` ได้แล้ว

```
fetch("http://127.0.0.1:8000/employees")
    .then(response => response.json())
    .then(data => {
        console.log(data);
    });
```

สิ่งที่เปลี่ยนแปลงจากบทเรียนเดิมคือ URL ของ Web API เท่านั้นในส่วนของการเรียกข้อมูล ส่วนชื่อ Attribute ต้องปรับให้ตรงกับข้อมูลของระบบใหม่

### **8.2 ตัวอย่างโปรแกรมแสดงข้อมูลพนักงาน**

สร้างไฟล์ `index.html` ภายในโฟลเดอร์ `frontend`

```
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Employee Management</title>
</head>
<body>

<h2>Employee Management</h2>

<button onclick="loadData()">
    Load Employees
</button>

<table border="1">
    <thead>
        <tr>
            <th>ID</th>
            <th>Name</th>
            <th>Salary</th>
            <th>Department ID</th>
        </tr>
    </thead>

    <tbody id="employeeTable">
    </tbody>
</table>

<script>
const API_URL = "http://127.0.0.1:8000";

function loadData() {
    fetch(API_URL + "/employees")
        .then(response => {
            if (!response.ok) {
                throw new Error("Cannot load data");
            }

            return response.json();
        })
        .then(data => {
            let table = document.getElementById(
                "employeeTable"
            );

            table.innerHTML = "";

            for (let i = 0; i < data.length; i++) {
                let employee = data[i];
                let row = table.insertRow();

                row.insertCell().textContent =
                    employee.emid;

                row.insertCell().textContent =
                    employee.name;

                row.insertCell().textContent =
                    employee.salary;

                row.insertCell().textContent =
                    employee.depid;
            }
        })
        .catch(error => {
            alert(error.message);
        });
}
</script>

</body>
</html>
```

### **8.3 การอธิบายโปรแกรม**

ส่วนที่ 1 : กำหนด URL ของ Backend

```
const API_URL = "http://127.0.0.1:8000";
```

ส่วนนี้ช่วยให้สามารถเปลี่ยนตำแหน่งของ Backend ได้จากตัวแปรเพียงตัวเดียว

ส่วนที่ 2 : เรียก Web API

```
fetch(API_URL + "/employees")
```

JavaScript ส่ง HTTP GET Request ไปยัง Backend เพื่อขอข้อมูลพนักงานทั้งหมด

ส่วนที่ 3 : ตรวจสอบผลการทำงาน

```
if (!response.ok) {
    throw new Error("Cannot load data");
}
```

ตรวจสอบว่า Server สามารถประมวลผลคำขอได้สำเร็จหรือไม่

ส่วนที่ 4 : แปลง JSON Response

```
return response.json();
```

แปลงข้อมูล JSON ที่ได้รับจาก Backend เป็น JavaScript Array หรือ Object

ส่วนที่ 5 : แสดงข้อมูลบนหน้าเว็บ

```
let row = table.insertRow();

row.insertCell().textContent =
    employee.name;
```

สร้างแถวและเซลล์ในตารางด้วย DOM Manipulation แล้วนำข้อมูลจาก API มาแสดงผล

### **8.4 ผลลัพธ์ที่คาดว่าจะได้รับ**

127.0.0.1:5500/index.html

# **Employee Management**

Load Employees

| **ID** | **Name** | **Salary** | **Department ID** |
| ------ | -------- | ---------- | ----------------- |

กด Load Employees เพื่อทดลองแสดงข้อมูล

ตัวอย่างข้างต้นจำลองผลลัพธ์ของหน้าเว็บ เมื่อใช้งานจริง JavaScript จะต้องดึงข้อมูลจาก Backend ที่กำลังทำงานอยู่

### **8.5 การเปิดใช้งาน Frontend และ Backend พร้อมกัน**

**Backend**

python -m uvicorn main:app --reload

Port 8000

**Frontend**

python -m http.server 5500

Port 5500

**Web Browser**

[http://127.0.0.1:5500](http://127.0.0.1:5500?utm_source=chatgpt.com)

ให้เปิด Terminal สองหน้าต่าง โดยหน้าต่างแรกใช้เปิด Backend จากโฟลเดอร์ `backend` และหน้าต่างที่สองใช้เปิด Frontend จากโฟลเดอร์ `frontend`

หากติดตั้ง Live Server ใน Visual Studio Code แล้ว สามารถใช้ Live Server แทนคำสั่ง `python -m http.server 5500` ได้

## **9. การตรวจสอบข้อมูลในฐานข้อมูล SQLite**

### **9.1 การเปิดฐานข้อมูล**

ผู้เรียนสามารถใช้โปรแกรม DB Browser for SQLite เพื่อเปิดดูข้อมูลที่ถูกจัดเก็บในฐานข้อมูลจริง

[Creating A Migration | Learn Razor Pages](https://images.openai.com/static-rsc-4/21dbJwqdz-cOlv7a3JrDSPTh4LPXoL_vfELuya2FtPMiu6W51jHV7Cbh7lVFwC-oq1y_4E_M_R-34OLDKFnz96mvOP2ciNl50VeQpK94JnyAy_Qi5JsW95arVqOMgq-pJMaETVUz3sJah-g4ACOqM49cDTdHl2RkMkY67HrJQ80?purpose=inline)

[learnrazorpages.com](https://www.learnrazorpages.com/razor-pages/tutorial/bakery/migration?utm_source=chatgpt.com)

ดาวน์โหลดโปรแกรมได้จาก [DB Browser for SQLite](https://sqlitebrowser.org/?utm_source=chatgpt.com)

ขั้นตอนการตรวจสอบข้อมูล

1. เปิดโปรแกรม DB Browser for SQLite
2. เลือก Open Database
3. เลือกไฟล์ `database.db`
4. เลือก Browse Data
5. เลือกตาราง Employee
6. ตรวจสอบข้อมูลที่จัดเก็บ

### **9.2 การทดลองความคงอยู่ของข้อมูล (Data Persistence)**

ให้ผู้เรียนทดลองเพิ่มพนักงานใหม่ผ่าน Swagger UI จากนั้นปิด Backend Server และเปิดใหม่อีกครั้ง

**POST /employees**

เพิ่มข้อมูลพนักงานใหม่

**database.db**

ข้อมูลถูกบันทึกลงไฟล์

Stop Server

Start Server

**GET /employees**

ข้อมูลที่เพิ่มไว้ยังคงอยู่

การที่ข้อมูลยังคงอยู่แม้โปรแกรมหยุดทำงาน เรียกว่า Data Persistence ซึ่งเป็นคุณสมบัติสำคัญของระบบฐานข้อมูล

## **10. แนวทางการสาธิตเพิ่มเติมในชั้นเรียน**

ให้ผู้เรียนทดลองปรับปรุงระบบ Employee Management ดังนี้

**กิจกรรมทดลอง**

0/9 กิจกรรม

เรียก GET /departments ผ่าน Swagger UI

เพิ่มพนักงานใหม่จำนวน 2 คน

แก้ไขเงินเดือนของพนักงานหนึ่งคน

ทดลองเพิ่มพนักงานโดยใช้ depid ที่ไม่มีอยู่จริง

ทดลองลบแผนกที่ยังมีพนักงานสังกัดอยู่

แสดงข้อมูลแผนกบนหน้าเว็บด้วย fetch()

เพิ่มการแสดงจำนวนพนักงานทั้งหมดบนหน้าเว็บ

ตรวจสอบข้อมูลที่เปลี่ยนแปลงด้วย DB Browser for SQLite

ปิดและเปิด Backend ใหม่เพื่อตรวจสอบ Data Persistence

กิจกรรมเหล่านี้มีวัตถุประสงค์เพื่อให้ผู้เรียนเข้าใจพฤติกรรมของ Backend และฐานข้อมูล โดยไม่จำเป็นต้องแก้ไข Source Code ของ Python

## **11. สรุปท้ายชั่วโมง**

ในชั่วโมงนี้ ผู้เรียนได้เรียนรู้ว่า

- Backend คือส่วนที่รับคำขอและประมวลผลข้อมูลจาก Frontend
- SQLite เป็นฐานข้อมูลที่สามารถจัดเก็บข้อมูลในรูปแบบไฟล์
- Data Dictionary ใช้กำหนดโครงสร้างข้อมูลของระบบ
- Primary Key และ Foreign Key ใช้ระบุและเชื่อมโยงข้อมูลระหว่างตาราง
- CRUD คือการเพิ่ม อ่าน แก้ไข และลบข้อมูล
- Generative AI สามารถสร้าง Backend จาก Data Dictionary และ Master Prompt
- FastAPI สามารถสร้าง REST API และ Swagger UI
- JavaScript สามารถเรียก Backend ด้วย `fetch()` เช่นเดียวกับการเรียก Public API
- ข้อมูลที่บันทึกลง SQLite สามารถคงอยู่หลังจากปิดโปรแกรม

## **12. แผนการจัดการเรียนการสอน 60 นาที**

| เวลา          | เนื้อหาและกิจกรรม                        | ระยะเวลา    |
| ------------- | ---------------------------------------- | ----------- |
| นาทีที่ 0–5   | ทบทวน JSON และ Web API                   | 5 นาที      |
| นาทีที่ 5–10  | แนวคิด Frontend, Backend และ Database    | 5 นาที      |
| นาทีที่ 10–20 | SQLite, Data Dictionary, PK, FK และ CRUD | 10 นาที     |
| นาทีที่ 20–30 | ใช้ Master Prompt สร้าง Backend          | 10 นาที     |
| นาทีที่ 30–40 | ติดตั้งและเปิด Backend                   | 10 นาที     |
| นาทีที่ 40–50 | ทดสอบ CRUD ผ่าน Swagger UI               | 10 นาที     |
| นาทีที่ 50–55 | เชื่อมต่อ Frontend ด้วย Fetch API        | 5 นาที      |
| นาทีที่ 55–60 | ตรวจสอบ Data Persistence และสรุป         | 5 นาที      |
| **รวม**       |                                          | **60 นาที** |

## **13. ความเชื่อมโยงระหว่างชั่วโมงที่ 1–5**

## **1**

HTML และ CSS

สร้างโครงสร้างและจัดรูปแบบหน้าเว็บ

## **2**

JavaScript และ DOM

เพิ่มการโต้ตอบและเปลี่ยนแปลงหน้าเว็บ

## **3**

JSON และ Web API

ดึงข้อมูลจาก Public API

## **4**

**AI-generated Backend และ SQLite**

สร้าง API ของตนเองและจัดเก็บข้อมูลจริง

## **5**

Full Stack Web Application

พัฒนา Frontend สำหรับจัดการข้อมูล CRUD อย่างสมบูรณ์

**ข้อกำหนดในการออกแบบบทเรียน:** เนื้อหานี้ใช้โครงสร้างการอธิบาย แนวคิด ตัวอย่างโปรแกรม กิจกรรมปฏิบัติ และการสรุปท้ายชั่วโมงตาม `module-3.md` โดยเพิ่มเนื้อหา Backend และ SQLite ตามที่ได้กำหนดร่วมกัน ส่วนหัวข้อชั่วโมงที่ 5 เป็นแนวทางเสนอสำหรับการต่อยอด

