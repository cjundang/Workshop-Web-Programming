# ชั่วโมงที่ 4 : Backend และฐานข้อมูล SQLite ด้วย Generative AI

ต่อยอดจากชั่วโมงที่ 3 ซึ่งเรียนรู้ JSON, Object, Array, Web API และ fetch() โดยเปลี่ยนจาก Public API มาเป็น Backend ของตนเอง ผู้เรียนไม่จำเป็นต้องเขียน Python Backend แต่ต้องออกแบบข้อมูล เปิดระบบ ทดสอบ API และเชื่อมต่อ Frontend ได้

------------------------------------------------------------------------

## 1. แนวคิด Backend ใน Web Application

### 1.1 ความหมายของ Backend

Backend คือส่วนที่ทำงานฝั่ง Server รับ HTTP Request ตรวจสอบข้อมูล ประมวลผล ติดต่อฐานข้อมูล และส่ง HTTP Response กลับไปยัง Client

### 1.2 องค์ประกอบของ Web Application

``` text
Frontend (HTML + CSS + JavaScript)
          ↕ HTTP / JSON
Backend (Python + FastAPI)
          ↕ SQL
Database (SQLite)
```

  องค์ประกอบ     เทคโนโลยี                หน้าที่
  ------------- ----------------------- --------------
  Frontend      HTML, CSS, JavaScript   ติดต่อผู้ใช้
  Backend       Python, FastAPI         ประมวลผลคำขอ
  Database      SQLite                  จัดเก็บข้อมูล
  Web API       HTTP, REST              เชื่อมต่อระบบ
  Data Format   JSON                    แลกเปลี่ยนข้อมูล

### 1.3 ความเชื่อมโยงกับบทเรียนที่ผ่านมา

ชั่วโมงที่ 3:

``` javascript
fetch("https://jsonplaceholder.typicode.com/users")
```

ชั่วโมงที่ 4:

``` javascript
fetch("http://127.0.0.1:8000/employees")
```

หลักการเรียก API เหมือนเดิม แต่เปลี่ยน URL และ Attribute ให้ตรงกับระบบใหม่

------------------------------------------------------------------------

## 2. แนวคิดฐานข้อมูล SQLite

### 2.1 ความหมายของฐานข้อมูล

SQLite เป็นระบบจัดการฐานข้อมูลเชิงสัมพันธ์ที่จัดเก็บข้อมูลในไฟล์ เช่น `database.db` ไม่ต้องติดตั้ง Database Server แยกต่างหาก รองรับ SQL หลายตาราง และความสัมพันธ์ระหว่างตาราง ข้อมูลยังคงอยู่หลังปิดโปรแกรม

### 2.2 เปรียบเทียบระบบ

  คุณสมบัติ              JSONPlaceholder   JSON Server   FastAPI + SQLite
  ------------------- ----------------- ------------- ------------------
  REST API และ JSON   รองรับ             รองรับ         รองรับ
  เพิ่มและแก้ไขข้อมูล      จำลอง             รองรับ         รองรับ
  บันทึกข้อมูลจริง         ไม่ได้              JSON File     SQLite
  ความสัมพันธ์           จำลอง             จำกัด          Foreign Key
  Validation          จำกัด              จำกัด          รองรับ

### 2.3 โครงสร้างข้อมูลแบบตาราง

**Employee**

  emid   name        salary depid
  ------ --------- -------- -------
  1      Alice        25000 1
  2      Bob          28000 2
  3      Charlie      32000 1
  4      David        30000 3
  5      Emma         27000 2

**Department**

  depid   dep_name
  ------- ------------------------
  1       Information Technology
  2       Accounting
  3       Marketing
  4       Human Resources
  5       Administration

ตารางประกอบด้วยแถว (Row) และคอลัมน์ (Column)

------------------------------------------------------------------------

## 3. การออกแบบข้อมูลด้วย Data Dictionary

### 3.1 ความหมาย

Data Dictionary อธิบายโครงสร้างข้อมูล ชื่อตาราง Attribute ชนิดข้อมูล และความสัมพันธ์ ในบทเรียนนี้ใช้รูปแบบย่อเป็นข้อมูลนำเข้าสำหรับ AI

``` text
Employee(emid, name, salary, depid)
Department(depid, dep_name)
```

### 3.2 ชนิดข้อมูล

  Data Type   ความหมาย    ตัวอย่าง
  ----------- ----------- ----------
  INTEGER     จำนวนเต็ม    1
  REAL        จำนวนจริง    25000.50
  TEXT        ข้อความ      Alice
  BLOB        ข้อมูลไบนารี   ไฟล์

  Table        Attribute   Type      Constraint        ความหมาย
  ------------ ----------- --------- ----------------- -----------
  Employee     emid        INTEGER   PK                รหัสพนักงาน
  Employee     name        TEXT      NOT NULL          ชื่อ
  Employee     salary      REAL      NOT NULL, \>= 0   เงินเดือน
  Employee     depid       INTEGER   FK, NOT NULL      รหัสแผนก
  Department   depid       INTEGER   PK                รหัสแผนก
  Department   dep_name    TEXT      NOT NULL          ชื่อแผนก

### 3.3 Primary Key และ Foreign Key

Primary Key ใช้ระบุข้อมูลแต่ละรายการให้แตกต่างกัน Foreign Key ใช้อ้างอิงข้อมูลในอีกตารางหนึ่ง

``` mermaid
erDiagram
    DEPARTMENT ||--o{ EMPLOYEE : contains
    DEPARTMENT {
        int depid PK
        string dep_name
    }
    EMPLOYEE {
        int emid PK
        string name
        float salary
        int depid FK
    }
```

แผนกหนึ่งมีพนักงานได้หลายคน (One-to-Many) ผู้เรียนไม่ต้องเขียน SQL แต่ต้องเข้าใจความสัมพันธ์

------------------------------------------------------------------------

## 4. แนวคิด CRUD และ REST API

### 4.1 CRUD และ HTTP Method

  CRUD     HTTP Method   SQL      ตัวอย่าง
  -------- ------------- -------- -----------
  Create   POST          INSERT   เพิ่มพนักงาน
  Read     GET           SELECT   อ่านข้อมูล
  Update   PUT           UPDATE   แก้ไขข้อมูล
  Delete   DELETE        DELETE   ลบข้อมูล

### 4.2 API Endpoint

  Method   Endpoint         ความหมาย
  -------- ---------------- -----------
  GET      /employees       อ่านทั้งหมด
  GET      /employees/1     อ่านตามรหัส
  POST     /employees       เพิ่ม
  PUT      /employees/1     แก้ไข
  DELETE   /employees/1     ลบ
  GET      /departments     อ่านทั้งหมด
  GET      /departments/1   อ่านตามรหัส
  POST     /departments     เพิ่ม
  PUT      /departments/1   แก้ไข
  DELETE   /departments/1   ลบ

### 4.3 HTTP Status Code

  Code                        ความหมาย
  --------------------------- -------------------------
  200 OK                      สำเร็จ
  201 Created                 เพิ่มสำเร็จ
  204 No Content              สำเร็จ ไม่มี Response Body
  404 Not Found               ไม่พบข้อมูล
  409 Conflict                ข้อมูลขัดแย้ง
  422 Unprocessable Content   ข้อมูลไม่ผ่าน Validation
  500 Internal Server Error   Server ผิดพลาด

------------------------------------------------------------------------

## 5. การสร้าง Backend ด้วย Generative AI

### 5.1 แนวคิด

Data Dictionary → Master Prompt → Generative AI → FastAPI → SQLite

ผู้เรียนรับผิดชอบการกำหนดข้อมูลและตรวจสอบผลลัพธ์ ไม่ใช่การเขียน Python Backend เอง

### 5.2 Master Prompt พร้อมคัดลอก

> คัดลอกข้อความในกรอบต่อไปนี้ไปใช้กับ Generative AI

``` text
# Simple Backend Generator

คุณคือ Backend Developer ที่เชี่ยวชาญ Python, FastAPI และ SQLite
จงสร้าง REST API สำหรับ Web Application ที่พัฒนาด้วย HTML, CSS และ JavaScript โดยผู้ใช้งานเป็นนักเรียนที่เคยเรียน JSON และ Fetch API แต่ยังไม่เคยเขียน Backend

## Input Data Dictionary
Employee(emid, name, salary, depid)
Department(depid, dep_name)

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
17. ใช้ CORS รองรับ http://localhost:5500 และ http://127.0.0.1:5500
18. รองรับ Swagger UI ที่ /docs
19. ไม่ต้องสร้าง Authentication หรือ Frontend
20. ไม่ต้องใช้ ORM หรือ Docker
21. ใช้ FastAPI Lifespan สำหรับเตรียมฐานข้อมูล
22. ป้องกันการลบข้อมูลที่ยังถูกอ้างอิง และส่ง HTTP 409
23. กำหนดให้ Primary Key แบบจำนวนเต็มสร้างโดยระบบ และไม่อนุญาตให้แก้ไขผ่าน PUT

## Project Structure
backend/
├── main.py
├── requirements.txt
└── README.md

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
อธิบายเป็นภาษาไทยสำหรับผู้เรียนระดับเริ่มต้น ไม่ต้องอธิบาย Python ทุกบรรทัด และไม่กล่าวอ้างว่าโปรแกรมผ่านการทดสอบหากไม่ได้รันจริง
```

### 5.3 โครงสร้างไฟล์

  ไฟล์                หน้าที่
  ------------------ ------------------------
  main.py            Backend และ REST API
  requirements.txt   Python Dependencies
  README.md          คู่มือ
  database.db        ฐานข้อมูลที่สร้างเมื่อเปิดระบบ

------------------------------------------------------------------------

## 6. กิจกรรมปฏิบัติ : สร้างและเปิดใช้งาน Backend

### 6.1 กรณีศึกษา Employee Management System

ระบบจัดการพนักงานและแผนก รองรับ CRUD และจัดเก็บข้อมูลจริงใน SQLite

### 6.2 ขั้นตอนที่ 1 : กำหนด Data Dictionary

นำ Data Dictionary ในหัวข้อ 3 ไปใส่ใน Master Prompt แล้วให้ AI สร้าง Backend

### 6.3 ขั้นตอนที่ 2 : เตรียม Project

``` text
employee-management/
├── backend/
│   ├── main.py
│   ├── requirements.txt
│   └── README.md
└── frontend/
    └── index.html
```

เปิดโฟลเดอร์ด้วย Visual Studio Code

### 6.4 ขั้นตอนที่ 3 : ติดตั้ง Python Library

``` bash
python --version
cd backend
python -m venv .venv
```

Windows PowerShell:

``` powershell
.\.venv\Scripts\Activate.ps1
```

macOS และ Linux (ใช้ python3 หากไม่มีคำสั่ง python):

``` bash
source .venv/bin/activate
```

``` bash
python -m pip install -r requirements.txt
```

FastAPI ใช้สร้าง API, Uvicorn เปิด Server, Pydantic ตรวจสอบข้อมูล และ sqlite3 เป็นไลบรารีมาตรฐานของ Python สำหรับ SQLite

### 6.5 ขั้นตอนที่ 4 : เปิด Backend Server

``` bash
python -m uvicorn main:app --reload
```

ตัวอย่างข้อความที่คาดว่าจะได้รับ:

``` text
INFO: Application startup complete.
INFO: Uvicorn running on http://127.0.0.1:8000
```

-   API: http://127.0.0.1:8000/employees
-   Swagger UI: http://127.0.0.1:8000/docs

127.0.0.1 คือ IP ของเครื่องตนเอง, 8000 คือ Port และ /employees คือ Endpoint

------------------------------------------------------------------------

## 7. กิจกรรมปฏิบัติ : ทดสอบ Web API ด้วย Swagger UI

### 7.1 Swagger UI

เปิด http://127.0.0.1:8000/docs เลือก Endpoint กด Try it out แล้ว Execute ตรวจสอบ Response Body และ Status Code

### 7.2 อ่านข้อมูล (GET)

`GET /employees`

ตัวอย่างบางส่วนของ JSON Response:

``` json
[
  {"emid": 1, "name": "Alice", "salary": 25000, "depid": 1},
  {"emid": 2, "name": "Bob", "salary": 28000, "depid": 2}
]
```

### 7.3 เพิ่มข้อมูล (POST)

`POST /employees`

``` json
{"name": "Frank", "salary": 29000, "depid": 1}
```

ตัวอย่าง Response (201 Created):

``` json
{"emid": 6, "name": "Frank", "salary": 29000, "depid": 1}
```

ระบบสร้าง emid โดยอัตโนมัติ ให้ใช้รหัสที่ได้รับจริงในขั้นตอนต่อไป

### 7.4 แก้ไขข้อมูล (PUT)

`PUT /employees/6`

``` json
{"name": "Frank", "salary": 35000, "depid": 1}
```

ตัวอย่าง Response (200 OK):

``` json
{"emid": 6, "name": "Frank", "salary": 35000, "depid": 1}
```

### 7.5 ลบข้อมูล (DELETE)

`DELETE /employees/6`

คาดหวัง 204 No Content แล้วเรียก GET /employees เพื่อตรวจสอบว่าข้อมูลถูกลบ

------------------------------------------------------------------------

## 8. กิจกรรมปฏิบัติ : เชื่อมต่อ Frontend กับ Backend

### 8.1 การอ่านข้อมูลด้วย fetch()

``` javascript
fetch("http://127.0.0.1:8000/employees")
    .then(response => response.json())
    .then(data => console.log(data));
```

### 8.2 ตัวอย่างโปรแกรมแสดงข้อมูลพนักงาน

สร้างไฟล์ frontend/index.html

``` html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Employee Management</title>
</head>
<body>
<h2>Employee Management</h2>
<button onclick="loadData()">Load Employees</button>
<table border="1">
    <thead>
        <tr><th>ID</th><th>Name</th><th>Salary</th><th>Department ID</th></tr>
    </thead>
    <tbody id="employeeTable"></tbody>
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
            let table = document.getElementById("employeeTable");
            table.innerHTML = "";
            for (let i = 0; i < data.length; i++) {
                let employee = data[i];
                let row = table.insertRow();
                row.insertCell().textContent = employee.emid;
                row.insertCell().textContent = employee.name;
                row.insertCell().textContent = employee.salary;
                row.insertCell().textContent = employee.depid;
            }
        })
        .catch(error => alert(error.message));
}
</script>
</body>
</html>
```

### 8.3 การอธิบายโปรแกรม

-   `API_URL` กำหนดตำแหน่ง Backend
-   `fetch()` ส่ง HTTP GET Request
-   `response.ok` ตรวจสอบผลการทำงาน
-   `response.json()` แปลง JSON เป็น JavaScript Object หรือ Array
-   `insertRow()` และ `insertCell()` สร้างตารางด้วย DOM Manipulation
-   `textContent` แสดงข้อมูลเป็นข้อความ
-   `catch()` จัดการข้อผิดพลาด

### 8.4 ผลลัพธ์ที่คาดว่าจะได้รับ

เมื่อกด Load Employees จะปรากฏตารางข้อมูลพนักงานจาก SQLite ผ่าน API เช่นข้อมูล 5 รายการในหัวข้อ 2.3

### 8.5 เปิด Frontend และ Backend พร้อมกัน

Terminal 1 (backend):

``` bash
python -m uvicorn main:app --reload
```

Terminal 2 (frontend):

``` bash
python -m http.server 5500 --bind 127.0.0.1
```

เปิด http://127.0.0.1:5500/index.html หรือใช้ VS Code Live Server ที่ Port 5500

------------------------------------------------------------------------

## 9. การตรวจสอบข้อมูลใน SQLite

### 9.1 เปิดฐานข้อมูล

ใช้ [DB Browser for SQLite](https://sqlitebrowser.org/) เลือก Open Database → database.db → Browse Data → Employee เพื่อตรวจสอบข้อมูลจริง

### 9.2 Data Persistence

1.  เพิ่มพนักงานผ่าน Swagger UI
2.  ตรวจสอบข้อมูลด้วย GET
3.  ปิด Backend ด้วย Ctrl+C
4.  เปิด Backend ใหม่
5.  เรียก GET อีกครั้งและตรวจสอบว่าข้อมูลยังคงอยู่

Data Persistence คือการที่ข้อมูลยังคงอยู่แม้โปรแกรมหยุดทำงาน

------------------------------------------------------------------------

## 10. แนวทางการสาธิตเพิ่มเติมในชั้นเรียน

-   [ ] เรียก GET /departments
-   [ ] เพิ่มพนักงาน 2 คน
-   [ ] แก้ไขเงินเดือนพนักงาน
-   [ ] ทดลองเพิ่มพนักงานด้วย depid ที่ไม่มีจริง
-   [ ] ทดลองลบแผนกที่ยังมีพนักงานสังกัด
-   [ ] แสดงแผนกบนหน้าเว็บด้วย fetch()
-   [ ] แสดงจำนวนพนักงานทั้งหมด
-   [ ] ตรวจสอบข้อมูลด้วย DB Browser for SQLite
-   [ ] ตรวจสอบ Data Persistence หลังเปิดระบบใหม่

------------------------------------------------------------------------

## 11. สรุปท้ายชั่วโมง

ผู้เรียนเข้าใจ Backend, SQLite, Data Dictionary, Primary Key, Foreign Key, CRUD, REST API และการใช้ Generative AI สร้าง Backend สามารถทดสอบด้วย Swagger UI และเรียก API ด้วย JavaScript fetch() รวมถึงตรวจสอบการจัดเก็บข้อมูลจริงได้

------------------------------------------------------------------------

## 12. แผนการจัดการเรียนการสอน 60 นาที

  เวลา     กิจกรรม                                    นาที
  -------- --------------------------------------- -----
  0--5     ทบทวน JSON และ API                          5
  5--10    Frontend, Backend, Database                 5
  10--20   SQLite, Data Dictionary, PK, FK, CRUD      10
  20--30   ใช้ Master Prompt                           10
  30--40   ติดตั้งและเปิด Backend                         10
  40--50   ทดสอบ Swagger UI                           10
  50--55   เชื่อมต่อ Frontend                             5
  55--60   Data Persistence และสรุป                     5
  รวม                                                 60

## 13. ความเชื่อมโยงระหว่างชั่วโมงที่ 1--5

  ชั่วโมง   เนื้อหา
  ------- ---------------------------------------------------------
  1       HTML และ CSS
  2       JavaScript และ DOM
  3       JSON และ Web API
  4       AI-generated Backend และ SQLite
  5       Full Stack Web Application: Frontend CRUD (แนวทางต่อยอด)

**ข้อกำหนดและข้อจำกัด:** ใช้ Backend แบบไฟล์เดียวสำหรับฝึกในเครื่อง ไม่รวม Authentication หรือ Production Deployment ควรเตรียม Python และเครื่องมือก่อนเรียน พร้อม Backend สำรองที่ผู้สอนตรวจสอบแล้ว ตัวอย่างยังไม่ได้ทดสอบกับ Backend ที่ AI สร้างจริง ค่าเงินเดือนแบบ REAL ใช้เพื่อความง่ายในการสอน ตัวอย่าง ID และข้อมูลอาจแตกต่างจากผลที่ AI สร้าง

**Understand Backend, Generate Backend with AI, and Develop Frontend.**
