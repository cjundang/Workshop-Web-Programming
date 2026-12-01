# **ชั่วโมงที่ 5 : Full Stack Web Application ด้วย Bootstrap และ Fetch API**

## **1. ภาพรวมการทำงานของ Full Stack Web Application**

### **1.1 ความหมายของ Full Stack Web Application**

Full Stack Web Application คือระบบเว็บที่ประกอบด้วยส่วนติดต่อผู้ใช้ ส่วนประมวลผล และส่วนจัดเก็บข้อมูล ซึ่งทำงานร่วมกันเป็นระบบเดียว

**Frontend**\
HTML + Bootstrap + JavaScript

Form · Table · Button · User Interface

Fetch API — HTTP / JSON

**Backend**\
Python + FastAPI

REST API · Validation · CRUD

SQL — INSERT / SELECT / UPDATE / DELETE

**Database**\
SQLite — database.db

Employee · Department

### **1.2 เทคโนโลยีที่ใช้ในการพัฒนา**

| เทคโนโลยี        | หน้าที่                           |
| ---------------- | --------------------------------- |
| HTML             | กำหนดโครงสร้างหน้าเว็บ            |
| Bootstrap 5      | จัดรูปแบบและออกแบบ User Interface |
| JavaScript       | ควบคุมพฤติกรรมของหน้าเว็บ         |
| DOM              | อ่านและเปลี่ยนแปลงองค์ประกอบ HTML |
| Fetch API        | ติดต่อกับ Backend                 |
| JSON             | แลกเปลี่ยนข้อมูล                  |
| Python + FastAPI | ให้บริการ REST API                |
| SQLite           | จัดเก็บข้อมูลจริง                 |
| Generative AI    | สร้าง Backend จาก Data Dictionary |

ในบทเรียนนี้ผู้เรียนจะพัฒนา Frontend ด้วยตนเอง และนำ Backend ที่สร้างด้วย Generative AI จากชั่วโมงที่ 4 มาใช้งาน โดยไม่ต้องเขียน Backend ใหม่

### **1.3 กระบวนการทำงานของระบบ**

เมื่อผู้ใช้เพิ่มข้อมูลพนักงานผ่านหน้าเว็บ ระบบจะทำงานตามลำดับดังนี้

Sequence Diagram: การส่งข้อมูลจาก Frontend ไปบันทึกใน SQLite

## **2. การเตรียม Backend และ API Endpoint**

### **2.1 โครงสร้างฐานข้อมูล**

ใช้ Data Dictionary จากชั่วโมงที่ 4

```
Employee(emid, name, salary, depid)
Department(depid, dep_name)
```

ตาราง Employee ใช้จัดเก็บข้อมูลพนักงาน ส่วนตาราง Department ใช้จัดเก็บข้อมูลแผนก โดยเชื่อมโยงกันผ่าน `depid`

### **2.2 โครงสร้าง Project**

```
employee-management/
│
├── backend/
│   ├── main.py
│   ├── requirements.txt
│   ├── README.md
│   └── database.db
│
└── frontend/
    ├── index.html
    └── app.js
```

| ไฟล์        | หน้าที่                              |
| ----------- | ------------------------------------ |
| main.py     | Backend และ REST API ที่สร้างด้วย AI |
| database.db | ฐานข้อมูล SQLite                     |
| index.html  | โครงสร้างหน้าเว็บและ Bootstrap       |
| app.js      | JavaScript สำหรับจัดการ CRUD         |

### **2.3 การเปิด Backend**

เปิด Terminal แล้วเข้าสู่โฟลเดอร์ `backend` โดยใช้ Python Environment ที่ติดตั้งไว้ในชั่วโมงที่ 4

```
cd backend
python -m uvicorn main:app --reload
```

Backend จะทำงานที่

```
http://127.0.0.1:8000
```

ตรวจสอบ API ผ่าน Swagger UI ที่

```
http://127.0.0.1:8000/docs
```

### **2.4 API Contract**

ก่อนเริ่มพัฒนา Frontend ผู้เรียนต้องทราบว่า Backend มี Endpoint อะไรบ้าง รับข้อมูลรูปแบบใด และส่งข้อมูลรูปแบบใดกลับมา

| HTTP Method | Endpoint          | การทำงาน           |
| ----------- | ----------------- | ------------------ |
| GET         | `/employees`      | อ่านพนักงานทั้งหมด |
| GET         | `/employees/{id}` | อ่านพนักงานตามรหัส |
| POST        | `/employees`      | เพิ่มพนักงาน       |
| PUT         | `/employees/{id}` | แก้ไขพนักงาน       |
| DELETE      | `/employees/{id}` | ลบพนักงาน          |
| GET         | `/departments`    | อ่านรายชื่อแผนก    |

ตัวอย่าง JSON Response จาก `GET /employees`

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

ตัวอย่าง JSON Response จาก `GET /departments`

```
[
    {
        "depid": 1,
        "dep_name": "Information Technology"
    },
    {
        "depid": 2,
        "dep_name": "Accounting"
    }
]
```

API Contract ทำหน้าที่เป็นข้อตกลงระหว่าง Frontend และ Backend ทั้งสองส่วนสามารถพัฒนาแยกกันได้ ตราบใดที่ยังใช้ข้อตกลงเดียวกัน

## **3. การออกแบบ Frontend ด้วย Bootstrap**

### **3.1 ความหมายของ Bootstrap**

Bootstrap คือ CSS Framework ที่ช่วยให้สามารถออกแบบหน้าเว็บได้รวดเร็ว โดยมีรูปแบบสำเร็จรูปสำหรับองค์ประกอบที่ใช้บ่อย เช่น Button, Form, Table, Card และ Grid Layout

ผู้เรียนไม่จำเป็นต้องเขียน CSS สำหรับทุกองค์ประกอบด้วยตนเอง แต่สามารถกำหนด CSS Class ของ Bootstrap ให้กับ HTML Element ได้

### **3.2 การนำ Bootstrap มาใช้งาน**

เพิ่ม Bootstrap CSS ภายในส่วน `head` ของ HTML

```
<link
    href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
    rel="stylesheet">
```

ตัวอย่างนี้ใช้ Bootstrap ผ่าน CDN จึงต้องเชื่อมต่ออินเทอร์เน็ตเพื่อโหลด CSS หรือเตรียมไฟล์ Bootstrap ไว้ในเครื่องหากต้องการใช้งานแบบ Offline

### **3.3 Bootstrap Components ที่ใช้ในบทเรียน**

Bootstrap Button

Save

Add

Edit

Delete

Bootstrap Form

Employee Name

Enter employee name

Department

Information Technology

Bootstrap Alert

Employee saved successfully.

Cannot connect to backend server.

| Bootstrap Class       | หน้าที่                                        |
| --------------------- | ---------------------------------------------- |
| `container`           | กำหนดพื้นที่เนื้อหา                            |
| `row`                 | สร้างแถวใน Grid Layout                         |
| `col-md-6`            | กำหนดความกว้างครึ่งหนึ่งบนหน้าจอขนาดกลางขึ้นไป |
| `card`                | จัดกลุ่มเนื้อหา                                |
| `form-control`        | จัดรูปแบบ Input                                |
| `form-select`         | จัดรูปแบบ Dropdown                             |
| `btn btn-primary`     | สร้างปุ่มหลัก                                  |
| `btn btn-warning`     | สร้างปุ่มแก้ไข                                 |
| `btn btn-danger`      | สร้างปุ่มลบ                                    |
| `table table-striped` | สร้างตารางแบบสลับสี                            |
| `alert alert-success` | แสดงข้อความสำเร็จ                              |
| `alert alert-danger`  | แสดงข้อความผิดพลาด                             |

### **3.4 การออกแบบ User Interface**

ระบบ Employee Management ประกอบด้วยสองส่วนหลัก ได้แก่ แบบฟอร์มจัดการข้อมูลพนักงาน และตารางแสดงรายชื่อพนักงาน

## **Employee Management System**

**Employee Form**

Employee Name

Enter name

Salary

0.00

Department

Select department

Save Employee

Clear

**Employee List**

| ID | Name    | Salary | Dept. | Action |
| -- | ------- | ------ | ----- | ------ |
| 1  | Alice   | 25,000 | IT    |        |
| 2  | Bob     | 28,000 | ACC   |        |
| 3  | Charlie | 32,000 | IT    |        |

ตัวอย่างการออกแบบหน้าเว็บด้วย Bootstrap Components

## **4. การอ่านข้อมูลจาก Backend (Read)**

### **4.1 การใช้ Fetch API**

กำหนดตำแหน่งของ Backend ไว้ในไฟล์ `app.js`

```
const API_URL = "http://127.0.0.1:8000";
```

อ่านข้อมูลพนักงานทั้งหมด

```
fetch(API_URL + "/employees")
    .then(response => response.json())
    .then(data => {
        console.log(data);
    });
```

รูปแบบการทำงานเหมือนกับการเรียก Public API ในชั่วโมงที่ 3

### **4.2 การใช้ async และ await**

`async` และ `await` ช่วยให้การเขียนโปรแกรมแบบ Asynchronous อ่านได้ง่ายขึ้น โดยเฉพาะเมื่อมีการเรียก API หลายครั้ง

```
async function loadEmployees() {
    const response = await fetch(
        API_URL + "/employees"
    );

    const employees = await response.json();

    console.log(employees);
}
```

`await` ทำหน้าที่รอผลลัพธ์ของ Promise ภายในฟังก์ชัน โดยไม่หยุดการทำงานทั้งหมดของหน้าเว็บ

### **4.3 การแสดงข้อมูลใน Bootstrap Table**

กำหนดพื้นที่แสดงข้อมูลใน HTML

```
<table class="table table-striped">
    <thead>
        <tr>
            <th>ID</th>
            <th>Name</th>
            <th>Salary</th>
            <th>Department</th>
        </tr>
    </thead>

    <tbody id="employeeTable"></tbody>
</table>
```

นำข้อมูลจาก API มาแสดงด้วย JavaScript

```
function renderEmployees(employees) {
    const table = document.getElementById(
        "employeeTable"
    );

    table.innerHTML = "";

    employees.forEach(employee => {
        const row = table.insertRow();

        row.insertCell().textContent = employee.emid;
        row.insertCell().textContent = employee.name;
        row.insertCell().textContent = employee.salary;
        row.insertCell().textContent = employee.depid;
    });
}
```

การใช้ `textContent` ช่วยป้องกันไม่ให้ข้อความจากฐานข้อมูลถูกตีความเป็น HTML หรือ JavaScript ที่ไม่พึงประสงค์

## **5. การรับข้อมูลจาก Bootstrap Form**

### **5.1 การสร้าง Form**

```
<form id="employeeForm">

    <div class="mb-3">
        <label for="name" class="form-label">
            Employee Name
        </label>

        <input type="text"
               id="name"
               class="form-control"
               required>
    </div>

    <div class="mb-3">
        <label for="salary" class="form-label">
            Salary
        </label>

        <input type="number"
               id="salary"
               class="form-control"
               min="0"
               step="0.01"
               required>
    </div>

    <div class="mb-3">
        <label for="depid" class="form-label">
            Department
        </label>

        <select id="depid"
                class="form-select"
                required>
        </select>
    </div>

    <button type="submit" class="btn btn-primary">
        Save Employee
    </button>

</form>
```

### **5.2 การอ่านข้อมูลจาก Form**

```
const employee = {
    name: document.getElementById("name").value.trim(),

    salary: Number(
        document.getElementById("salary").value
    ),

    depid: Number(
        document.getElementById("depid").value
    )
};
```

ข้อมูลที่อ่านจาก HTML Input โดยใช้ `.value` จะเป็น String ดังนั้นจึงต้องใช้ `Number()` เพื่อแปลงเงินเดือนและรหัสแผนกให้เป็นตัวเลข

### **5.3 การโหลดข้อมูล Department ลงใน Dropdown**

แทนที่จะกำหนดชื่อแผนกไว้ใน HTML โดยตรง ให้ดึงข้อมูลจาก Backend

```
async function loadDepartments() {
    const response = await fetch(
        API_URL + "/departments"
    );

    if (!response.ok) {
        throw new Error("Cannot load departments");
    }

    const departments = await response.json();

    const select = document.getElementById("depid");

    select.innerHTML = "";

    departments.forEach(department => {
        const option = document.createElement("option");

        option.value = department.depid;
        option.textContent = department.dep_name;

        select.appendChild(option);
    });
}
```

**Department API**

[\
&#x20; {\
&#x20;   "depid": 1,\
&#x20;   "dep_name": "IT"\
&#x20; },\
&#x20; {\
&#x20;   "depid": 2,\
&#x20;   "dep_name": "Accounting"\
&#x20; },\
&#x20; {\
&#x20;   "depid": 3,\
&#x20;   "dep_name": "Marketing"\
&#x20; }\
]

**Bootstrap Form**

Department

IT

IT

Accounting

Marketing

ผู้ใช้เลือกชื่อแผนก แต่ข้อมูลที่ส่งไปยัง Backend คือ depid

## **6. การเพิ่ม แก้ไข และลบข้อมูลด้วย Fetch API**

### **6.1 การเพิ่มข้อมูล (Create)**

ใช้ HTTP POST เพื่อส่งข้อมูลพนักงานใหม่ไปยัง Backend

```
async function createEmployee(employee) {
    const response = await fetch(
        API_URL + "/employees",
        {
            method: "POST",

            headers: {
                "Content-Type": "application/json"
            },

            body: JSON.stringify(employee)
        }
    );

    if (!response.ok) {
        throw new Error("Cannot create employee");
    }

    return await response.json();
}
```

ตัวอย่างข้อมูลที่ส่งไปยัง Backend

```
{
    "name": "David",
    "salary": 30000,
    "depid": 1
}
```

Backend จะสร้าง `emid` โดยอัตโนมัติ และบันทึกข้อมูลลง SQLite

### **6.2 การแก้ไขข้อมูล (Update)**

ใช้ HTTP PUT เพื่อแก้ไขข้อมูลตาม Primary Key

```
async function updateEmployee(id, employee) {
    const response = await fetch(
        API_URL + "/employees/" + id,
        {
            method: "PUT",

            headers: {
                "Content-Type": "application/json"
            },

            body: JSON.stringify(employee)
        }
    );

    if (!response.ok) {
        throw new Error("Cannot update employee");
    }

    return await response.json();
}
```

ตัวอย่างการเรียกใช้งาน

```
updateEmployee(1, {
    name: "Alice",
    salary: 35000,
    depid: 2
});
```

### **6.3 การลบข้อมูล (Delete)**

ใช้ HTTP DELETE เพื่อลบข้อมูลตาม Primary Key

```
async function deleteEmployee(id) {
    const response = await fetch(
        API_URL + "/employees/" + id,
        {
            method: "DELETE"
        }
    );

    if (!response.ok) {
        throw new Error("Cannot delete employee");
    }
}
```

หาก Backend ส่ง HTTP 204 No Content กลับมา ไม่ต้องเรียก `response.json()` เนื่องจากไม่มี Response Body

### **6.4 สรุปความแตกต่างของ Fetch API สำหรับ CRUD**

| Operation | Method | URL            | JSON Body |
| --------- | ------ | -------------- | --------- |
| Read All  | GET    | `/employees`   | ไม่ต้อง   |
| Read One  | GET    | `/employees/1` | ไม่ต้อง   |
| Create    | POST   | `/employees`   | ต้องมี    |
| Update    | PUT    | `/employees/1` | ต้องมี    |
| Delete    | DELETE | `/employees/1` | ไม่ต้อง   |

## **7. การจัดการข้อผิดพลาด (Error Handling)**

### **7.1 ความจำเป็นของ Error Handling**

ในการพัฒนา Web Application อาจเกิดข้อผิดพลาดระหว่าง Frontend และ Backend เช่น Backend ไม่ได้เปิดทำงาน ข้อมูลไม่ถูกต้อง ไม่พบข้อมูลที่ต้องการแก้ไข หรือฐานข้อมูลไม่อนุญาตให้ดำเนินการตามคำขอ

JavaScript จึงต้องตรวจสอบผลลัพธ์ก่อนนำข้อมูลไปใช้งาน

### **7.2 การใช้ try และ catch**

```
async function loadData() {
    try {
        const response = await fetch(
            API_URL + "/employees"
        );

        if (!response.ok) {
            throw new Error(
                "HTTP Error: " + response.status
            );
        }

        const data = await response.json();

        console.log(data);

    } catch (error) {
        console.log(error.message);
    }
}
```

ข้อสังเกตสำคัญคือ `fetch()` ไม่ได้สร้าง Exception โดยอัตโนมัติเมื่อ Server ส่ง HTTP 404 หรือ 500 จึงต้องตรวจสอบ `response.ok` เพิ่มเติม

### **7.3 การแสดงข้อความด้วย Bootstrap Alert**

กำหนดพื้นที่แสดงข้อความใน HTML

```
<div id="message"></div>
```

สร้างฟังก์ชันสำหรับแสดงข้อความ

```
function showMessage(message, type) {
    const element = document.getElementById("message");

    element.className = "alert alert-" + type;
    element.textContent = message;
}
```

ตัวอย่างการเรียกใช้งาน

```
showMessage("Saved successfully", "success");
```

```
showMessage("Cannot connect to server", "danger");
```

Saved successfully

Cannot connect to server

## **8. กิจกรรมปฏิบัติ : พัฒนา Full Stack Employee Management System**

กิจกรรมนี้จะนำความรู้จากชั่วโมงที่ 1–4 มาประยุกต์ใช้ร่วมกัน เพื่อสร้าง Web Application ที่สามารถจัดการข้อมูลพนักงานได้จริง

### **8.1 ความสามารถของระบบ**

ระบบที่พัฒนาจะต้องสามารถดำเนินการดังต่อไปนี้

- แสดงรายชื่อพนักงานจากฐานข้อมูล
- แสดงชื่อแผนกแทนรหัสแผนก
- โหลดข้อมูลแผนกลงใน Dropdown
- เพิ่มข้อมูลพนักงาน
- แก้ไขข้อมูลพนักงาน
- ลบข้อมูลพนักงาน
- แสดงข้อความแจ้งผลการทำงาน
- ปรับปรุงตารางโดยไม่ต้อง Refresh หน้าเว็บ
- จัดเก็บข้อมูลอย่างถาวรใน SQLite

### **8.2 สร้างไฟล์ index.html**

ไฟล์นี้ทำหน้าที่กำหนดโครงสร้างและรูปแบบของ User Interface โดยใช้ Bootstrap

```

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">

    <meta name="viewport"
          content="width=device-width, initial-scale=1">

    <title>Employee Management</title>

    <link
        href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
        rel="stylesheet">
</head>

<body class="bg-light">

<nav class="navbar navbar-dark bg-primary">
    <div class="container">
        <span class="navbar-brand">
            Employee Management System
        </span>
    </div>
</nav>

<main class="container py-4">

    <div id="message"></div>

    <!-- Employee Form -->

    <div class="card shadow-sm mb-4">

        <div class="card-header">
            Employee Form
        </div>

        <div class="card-body">

            <form id="employeeForm">

                <input type="hidden" id="emid">

                <div class="row g-3">

                    <div class="col-md-4">
                        <label for="name" class="form-label">
                            Employee Name
                        </label>

                        <input type="text"
                               id="name"
                               class="form-control"
                               required>
                    </div>

                    <div class="col-md-4">
                        <label for="salary" class="form-label">
                            Salary
                        </label>

                        <input type="number"
                               id="salary"
                               class="form-control"
                               min="0"
                               step="0.01"
                               required>
                    </div>

                    <div class="col-md-4">
                        <label for="depid" class="form-label">
                            Department
                        </label>

                        <select id="depid"
                                class="form-select"
                                required>
                        </select>
                    </div>

                </div>

                <div class="mt-3">

                    <button type="submit"
                            id="saveButton"
                            class="btn btn-primary">
                        Save Employee
                    </button>

                    <button type="button"
                            id="clearButton"
                            class="btn btn-secondary">
                        Clear
                    </button>

                </div>

            </form>

        </div>

    </div>

    <!-- Employee Table -->

    <div class="card shadow-sm">

        <div class="card-header
                    d-flex
                    justify-content-between
                    align-items-center">

            <span>Employee List</span>

            <button id="reloadButton"
                    class="btn btn-outline-primary btn-sm">
                Reload
            </button>

        </div>

        <div class="card-body">

            <p id="employeeCount"></p>

            <div class="table-responsive">

                <table class="table
                              table-striped
                              table-hover
                              align-middle">

                    <thead class="table-dark">
                        <tr>
                            <th>ID</th>
                            <th>Name</th>
                            <th>Salary</th>
                            <th>Department</th>
                            <th>Action</th>
                        </tr>
                    </thead>

                    <tbody id="employeeTable">
                    </tbody>

                </table>

            </div>

        </div>

    </div>

</main>

<script src="app.js"></script>

</body>
</html>

```

### **8.3 การอธิบายโครงสร้าง HTML**

| ส่วนประกอบ          | หน้าที่                      |
| ------------------- | ---------------------------- |
| Navbar              | แสดงชื่อระบบ                 |
| Employee Form       | รับข้อมูลจากผู้ใช้           |
| Hidden Input `emid` | เก็บรหัสพนักงานที่กำลังแก้ไข |
| Department Select   | แสดงรายชื่อแผนก              |
| Save Button         | เพิ่มหรือแก้ไขข้อมูล         |
| Clear Button        | ล้างข้อมูลในฟอร์ม            |
| Employee Table      | แสดงข้อมูลจาก API            |
| Reload Button       | โหลดข้อมูลใหม่               |
| Message             | แสดงผลสำเร็จหรือข้อผิดพลาด   |

การใช้ `input type="hidden"` ช่วยให้สามารถใช้ Form เดียวกันสำหรับการเพิ่มและแก้ไขข้อมูล โดยตรวจสอบว่ามีรหัสพนักงานอยู่หรือไม่

### **8.4 สร้างไฟล์ app.js**

ไฟล์นี้ทำหน้าที่ควบคุมการทำงานของ Frontend และติดต่อกับ Backend ผ่าน Fetch API

```

// ==========================================
// 1. Configuration
// ==========================================

const API_URL = "http://127.0.0.1:8000";

let departments = [];
let employees = [];

const form = document.getElementById("employeeForm");


// ==========================================
// 2. API Request
// ==========================================

async function apiRequest(path, options = {}) {

    const response = await fetch(
        API_URL + path,
        options
    );

    if (!response.ok) {
        throw new Error(
            "HTTP Error: " + response.status
        );
    }

    if (response.status === 204) {
        return null;
    }

    return await response.json();
}


// ==========================================
// 3. Show Message
// ==========================================

function showMessage(message, type = "success") {

    const element = document.getElementById("message");

    element.className = "alert alert-" + type;
    element.textContent = message;
}


// ==========================================
// 4. Load Departments
// ==========================================

async function loadDepartments() {

    departments = await apiRequest("/departments");

    const select = document.getElementById("depid");

    select.innerHTML = "";

    const placeholder = document.createElement("option");

    placeholder.value = "";
    placeholder.textContent = "Select department";

    select.appendChild(placeholder);

    departments.forEach(department => {

        const option = document.createElement("option");

        option.value = department.depid;
        option.textContent = department.dep_name;

        select.appendChild(option);

    });
}


// ==========================================
// 5. Find Department Name
// ==========================================

function getDepartmentName(depid) {

    const department = departments.find(
        item => item.depid === depid
    );

    return department
        ? department.dep_name
        : "Unknown";
}


// ==========================================
// 6. Load Employees
// ==========================================

async function loadEmployees() {

    employees = await apiRequest("/employees");

    renderEmployees();
}


// ==========================================
// 7. Render Employee Table
// ==========================================

function renderEmployees() {

    const table = document.getElementById(
        "employeeTable"
    );

    table.innerHTML = "";

    employees.forEach(employee => {

        const row = table.insertRow();

        row.insertCell().textContent =
            employee.emid;

        row.insertCell().textContent =
            employee.name;

        row.insertCell().textContent =
            employee.salary.toLocaleString();

        row.insertCell().textContent =
            getDepartmentName(employee.depid);

        const actionCell = row.insertCell();

        // Edit Button

        const editButton = document.createElement("button");

        editButton.textContent = "Edit";
        editButton.className = "btn btn-warning btn-sm me-2";

        editButton.addEventListener("click", () => {
            editEmployee(employee.emid);
        });

        // Delete Button

        const deleteButton = document.createElement("button");

        deleteButton.textContent = "Delete";
        deleteButton.className = "btn btn-danger btn-sm";

        deleteButton.addEventListener("click", () => {
            deleteEmployee(employee.emid);
        });

        actionCell.appendChild(editButton);
        actionCell.appendChild(deleteButton);

    });

    document.getElementById("employeeCount").textContent =
        "Total Employees: " + employees.length;
}


// ==========================================
// 8. Create or Update Employee
// ==========================================

form.addEventListener("submit", async event => {

    event.preventDefault();

    const id = document.getElementById("emid").value;

    const employee = {

        name: document.getElementById("name").value.trim(),

        salary: Number(
            document.getElementById("salary").value
        ),

        depid: Number(
            document.getElementById("depid").value
        )
    };

    if (
        !employee.name ||
        !Number.isFinite(employee.salary) ||
        employee.salary < 0 ||
        !departments.some(d => d.depid === employee.depid)
    ) {
        showMessage("Invalid employee data", "danger");
        return;
    }

    const saveButton = document.getElementById("saveButton");

    saveButton.disabled = true;

    try {

        const method = id ? "PUT" : "POST";

        const path = id
            ? "/employees/" + id
            : "/employees";

        await apiRequest(path, {

            method: method,

            headers: {
                "Content-Type": "application/json"
            },

            body: JSON.stringify(employee)

        });

        clearForm();

        try {
            await loadEmployees();
            showMessage("Employee saved successfully");
        } catch (error) {
            showMessage(
                "Saved, but cannot reload data",
                "warning"
            );
        }

    } catch (error) {

        showMessage(error.message, "danger");

    } finally {

        saveButton.disabled = false;
    }

});


// ==========================================
// 9. Edit Employee
// ==========================================

async function editEmployee(id) {

    try {

        const employee = await apiRequest(
            "/employees/" + id
        );

        document.getElementById("emid").value =
            employee.emid;

        document.getElementById("name").value =
            employee.name;

        document.getElementById("salary").value =
            employee.salary;

        document.getElementById("depid").value =
            employee.depid;

        document.getElementById("saveButton").textContent =
            "Update Employee";

    } catch (error) {

        showMessage(error.message, "danger");

    }
}


// ==========================================
// 10. Delete Employee
// ==========================================

async function deleteEmployee(id) {

    const confirmed = confirm(
        "Do you want to delete this employee?"
    );

    if (!confirmed) {
        return;
    }

    try {

        await apiRequest(
            "/employees/" + id,
            { method: "DELETE" }
        );

        if (document.getElementById("emid").value === String(id)) {
            clearForm();
        }

        try {
            await loadEmployees();
            showMessage("Employee deleted successfully");
        } catch (error) {
            showMessage(
                "Deleted, but cannot reload data",
                "warning"
            );
        }

    } catch (error) {

        showMessage(error.message, "danger");

    }
}


// ==========================================
// 11. Clear Form
// ==========================================

function clearForm() {

    form.reset();

    document.getElementById("emid").value = "";

    document.getElementById("saveButton").textContent =
        "Save Employee";
}


// ==========================================
// 12. Button Events
// ==========================================

document.getElementById("clearButton")
    .addEventListener("click", clearForm);

document.getElementById("reloadButton")
    .addEventListener("click", initialize);


// ==========================================
// 13. Initialize Application
// ==========================================

async function initialize() {

    try {

        await loadDepartments();
        await loadEmployees();

        document.getElementById("message").className = "";
        document.getElementById("message").textContent = "";

    } catch (error) {

        showMessage(
            "Cannot load application: " + error.message,
            "danger"
        );

    }
}

initialize();

```

### **8.5 การอธิบายโปรแกรม JavaScript**

| Function              | หน้าที่                                 |
| --------------------- | --------------------------------------- |
| `apiRequest()`        | ติดต่อ Backend และตรวจสอบ HTTP Response |
| `showMessage()`       | แสดงข้อความด้วย Bootstrap Alert         |
| `loadDepartments()`   | โหลดรายชื่อแผนกลงใน Dropdown            |
| `getDepartmentName()` | ค้นหาชื่อแผนกจากรหัสแผนก                |
| `loadEmployees()`     | อ่านข้อมูลพนักงานจาก Backend            |
| `renderEmployees()`   | สร้างตารางและปุ่ม Edit/Delete           |
| `editEmployee()`      | โหลดข้อมูลพนักงานเข้าสู่ Form           |
| `deleteEmployee()`    | ส่ง DELETE Request                      |
| `clearForm()`         | ล้างข้อมูลและกลับสู่โหมดเพิ่มข้อมูล     |
| `initialize()`        | เตรียมข้อมูลเมื่อเปิดหน้าเว็บ           |

### **8.6 การใช้ Form เดียวสำหรับ Create และ Update**

โปรแกรมสามารถตรวจสอบว่าผู้ใช้กำลังเพิ่มหรือแก้ไขข้อมูลจากค่าของ `emid`

ส่วนสำคัญของโปรแกรมคือ

```
const method = id ? "PUT" : "POST";

const path = id
    ? "/employees/" + id
    : "/employees";
```

หากไม่มีรหัสพนักงาน โปรแกรมจะส่ง POST Request เพื่อเพิ่มข้อมูล แต่หากมีรหัสพนักงาน โปรแกรมจะส่ง PUT Request เพื่อแก้ไขข้อมูลเดิม

## **9. ตัวอย่างผลลัพธ์ของ Full Stack Web Application**

ตัวอย่างต่อไปนี้เป็นระบบจำลอง User Interface ของโปรแกรมที่พัฒนาขึ้น ผู้เรียนสามารถทดลองเพิ่ม แก้ไข และลบข้อมูล เพื่อทำความเข้าใจพฤติกรรมของระบบก่อนนำไปใช้งานจริง

## **Employee Management**

Bootstrap + Fetch API + FastAPI + SQLite

**Employee Form**

Employee Name

Salary

DepartmentInformation Technology

Save Employee

Clear

**Employee List**

&#x20;Reload

Total Employees: 5

| ID | Name / Department                 | Salary | Action |
| -- | --------------------------------- | ------ | ------ |
| 1  | Alice<br>Information Technology   | 25,000 |        |
| 2  | Bob<br>Accounting                 | 28,000 |        |
| 3  | Charlie<br>Information Technology | 32,000 |        |
| 4  | David<br>Marketing                | 30,000 |        |
| 5  | Emma<br>Accounting                | 27,000 |        |

API Request Monitor

GET /employees

HTTP 200 OK

Interactive Simulation — ไม่ได้เชื่อมต่อ SQLite จริง

Reset

ให้สังเกต API Request Monitor เมื่อกดปุ่มแต่ละประเภท เพื่อทำความเข้าใจความสัมพันธ์ระหว่าง User Interface, HTTP Method และ CRUD Operation

## **10. การเปิดใช้งาน Full Stack Web Application**

### **10.1 เปิด Backend Server**

Terminal ที่ 1

```
cd employee-management/backend

python -m uvicorn main:app --reload
```

### **10.2 เปิด Frontend Server**

Terminal ที่ 2

```
cd employee-management/frontend

python -m http.server 5500 --bind 127.0.0.1
```

หรือใช้ Live Server Extension ใน Visual Studio Code

### **10.3 เปิดหน้าเว็บ**

```
http://127.0.0.1:5500
```

**Terminal 1**

Backend Server

python -m uvicorn main:app --reload

Port 8000

**Terminal 2**

Frontend Server

python -m http.server 5500

Port 5500

**Web Browser**

[http://127.0.0.1:5500](http://127.0.0.1:5500?utm_source=chatgpt.com)

### **10.4 การแก้ไขปัญหา CORS**

เนื่องจาก Frontend ทำงานที่ Port 5500 และ Backend ทำงานที่ Port 8000 จึงถือว่าเป็นคนละ Origin

Backend ต้องกำหนด Cross-Origin Resource Sharing (CORS) เพื่ออนุญาตให้ Frontend เรียก API ได้

หากพบข้อผิดพลาดเกี่ยวกับ CORS ให้ตรวจสอบว่า Backend ที่สร้างด้วย AI มีการกำหนดค่าดังต่อไปนี้หรือไม่

```
from fastapi.middleware.cors import CORSMiddlewareapp.add_middleware(    CORSMiddleware,    allow_origins=[        "http://localhost:5500",        "http://127.0.0.1:5500"    ],    allow_methods=["*"],    allow_headers=["*"])
```

ผู้เรียนไม่จำเป็นต้องเขียนส่วนนี้ด้วยตนเอง แต่สามารถแจ้ง Generative AI ให้ตรวจสอบและปรับปรุง Backend ให้รองรับ Frontend ตาม Origin ที่กำหนด

## **11. การทดสอบ Full Stack Web Application**

### **11.1 การทดสอบ Functional Testing**

**System Testing Checklist**

## **0/8**

**Read — เปิดหน้าเว็บและตรวจสอบรายชื่อพนักงาน**

ผลที่คาดหวัง: แสดงข้อมูลจาก SQLite

**Create — เพิ่มพนักงานใหม่**

ผลที่คาดหวัง: มีข้อมูลใหม่ในตาราง

**Update — แก้ไขเงินเดือนพนักงาน**

ผลที่คาดหวัง: แสดงเงินเดือนใหม่

**Delete — ลบพนักงาน**

ผลที่คาดหวัง: ข้อมูลหายจากตาราง

**Validation — กรอกเงินเดือนติดลบ**

ผลที่คาดหวัง: ไม่อนุญาตให้บันทึก

**Relationship — เลือกแผนกจาก Dropdown**

ผลที่คาดหวัง: บันทึก depid ถูกต้อง

**Persistence — ปิดและเปิด Backend ใหม่**

ผลที่คาดหวัง: ข้อมูลเดิมยังคงอยู่

**Error Handling — ปิด Backend แล้วกด Reload**

ผลที่คาดหวัง: แสดงข้อความผิดพลาด

### **11.2 การตรวจสอบ HTTP Request ด้วย Developer Tools**

ผู้เรียนสามารถตรวจสอบการติดต่อระหว่าง Frontend และ Backend ผ่าน Developer Tools ของ Web Browser

[Referenz zu Netzwerkfunktionen  |  Chrome DevTools  |  Chrome for Developers](https://images.openai.com/static-rsc-4/5sujR29pgso5q1-EPpN9mp69t69hyIfQNvGuXsRaryMT3Sx9hrx_fRBuHeTrKqktyy-TskEJ05O2AxdugOIHVfbxaouNeWae3zu6Hb13ABAWBTUW002YQ7gxRCJRnOmD7a4C7n_gOQDlATDSWCP9PJftlJCghD_LFycSBeu51gw?purpose=inline)

[developer.chrome.com](https://developer.chrome.com/docs/devtools/network/reference?hl=de\&utm_source=chatgpt.com)

ขั้นตอนการตรวจสอบ

1. กด F12 เพื่อเปิด Developer Tools
2. เลือกแท็บ Network
3. เลือกตัวกรอง Fetch/XHR
4. ทดลองเพิ่มหรือแก้ไขข้อมูลพนักงาน
5. เลือก Request ที่เกิดขึ้น
6. ตรวจสอบ Method, Request Payload, Status Code และ Response

### **11.3 การตรวจสอบข้อมูลใน SQLite**

เปิดไฟล์ `database.db` ด้วย DB Browser for SQLite แล้วตรวจสอบว่าข้อมูลที่เพิ่ม แก้ไข หรือลบผ่านหน้าเว็บมีผลต่อข้อมูลในฐานข้อมูลจริง

การทดสอบส่วนนี้ช่วยให้ผู้เรียนเข้าใจว่า Frontend ไม่ได้เป็นแหล่งจัดเก็บข้อมูล แต่เป็นส่วนที่ติดต่อกับ Backend เพื่อจัดการข้อมูลในฐานข้อมูล

## **12. แนวทางการทดลองเพิ่มเติมในชั้นเรียน**

### **12.1 เพิ่มระบบค้นหาพนักงาน**

เพิ่ม Input สำหรับค้นหาชื่อพนักงาน

```
<input type="text"
       id="search"
       class="form-control mb-3"
       placeholder="Search employee">
```

แนวคิดการค้นหาข้อมูลด้วย JavaScript

```
const keyword = document
    .getElementById("search")
    .value
    .toLowerCase();

const results = employees.filter(employee =>
    employee.name.toLowerCase().includes(keyword)
);
```

จากนั้นให้ผู้เรียนปรับปรุง `renderEmployees()` ให้สามารถรับ Array ของข้อมูลที่ผ่านการค้นหาแล้วมาแสดงผลได้

### **12.2 เพิ่ม Dashboard สำหรับสรุปข้อมูล**

ผู้เรียนสามารถใช้ Bootstrap Card แสดงข้อมูลสรุปจาก API เช่น จำนวนพนักงาน จำนวนแผนก เงินเดือนเฉลี่ย และเงินเดือนรวม

Total Employees

# **5**

Departments

# **5**

Average Salary

# **28,400**

THB / Month

Total Salary

# **142,000**

THB / Month

ตัวอย่างการคำนวณเงินเดือนรวม

```
const totalSalary = employees.reduce(
    (total, employee) => total + employee.salary,
    0
);
```

ตัวอย่างการคำนวณเงินเดือนเฉลี่ย

```
const averageSalary = employees.length > 0
    ? totalSalary / employees.length
    : 0;
```

### **12.3 เพิ่มการกรองข้อมูลตามแผนก**

```
const filteredEmployees = employees.filter(
    employee => employee.depid === 1
);
```

แนวคิดนี้สามารถนำไปประยุกต์ใช้กับ Dropdown เพื่อให้ผู้ใช้เลือกแสดงพนักงานเฉพาะแผนกที่ต้องการ

## **13. การประยุกต์ใช้กับ Web Application อื่น**

เมื่อผู้เรียนเข้าใจโครงสร้างของ Employee Management System แล้ว สามารถนำแนวคิดเดียวกันไปพัฒนาระบบอื่นได้ โดยเปลี่ยน Data Dictionary สร้าง Backend ใหม่ด้วย Master Prompt และปรับปรุง Frontend ให้เหมาะสมกับข้อมูล

**Student Management System**

```
Student(stid, name, score, classid)
Classroom(classid, class_name)
```

**Product Management System**

```
Product(pid, name, price, stock, catid)
Category(catid, cat_name)
```

**Library Management System**

```
Book(bid, title, author, catid)
Category(catid, cat_name)
```

**Expense Management System**

```
Expense(eid, description, amount, date, catid)
Category(catid, cat_name)
```

ทุกระบบสามารถใช้กระบวนการพัฒนาเดียวกัน ได้แก่ Data Dictionary → AI-generated Backend → Bootstrap Frontend → Fetch API → System Testing

## **14. แผนการจัดการเรียนการสอน 60 นาที**

| เวลา          | เนื้อหาและกิจกรรม                         | ระยะเวลา    |
| ------------- | ----------------------------------------- | ----------- |
| นาทีที่ 0–5   | ทบทวน Backend และ API Contract            | 5 นาที      |
| นาทีที่ 5–15  | ออกแบบ User Interface ด้วย Bootstrap      | 10 นาที     |
| นาทีที่ 15–25 | โหลดข้อมูลพนักงานและแผนกด้วย Fetch API    | 10 นาที     |
| นาทีที่ 25–35 | รับข้อมูลจาก Form และเพิ่มข้อมูลด้วย POST | 10 นาที     |
| นาทีที่ 35–45 | แก้ไขและลบข้อมูลด้วย PUT และ DELETE       | 10 นาที     |
| นาทีที่ 45–55 | ทดสอบ Full Stack และ Error Handling       | 10 นาที     |
| นาทีที่ 55–60 | ตรวจสอบ SQLite และสรุปหลักสูตร            | 5 นาที      |
| **รวม**       |                                           | **60 นาที** |

## **15. สรุปท้ายชั่วโมงและสรุปหลักสูตร**

เมื่อจบชั่วโมงที่ 5 ผู้เรียนสามารถพัฒนา Full Stack Web Application ระดับพื้นฐาน โดยใช้ Bootstrap และ JavaScript เป็น Frontend ใช้ Backend ที่สร้างด้วย Generative AI และใช้ SQLite เป็นฐานข้อมูล

ผู้เรียนจะเข้าใจการทำงานร่วมกันของ HTML, CSS, JavaScript, DOM, JSON, REST API และ Database โดยไม่จำเป็นต้องมีความเชี่ยวชาญในการเขียน Backend

### **ภาพรวมผลลัพธ์การเรียนรู้ตลอดหลักสูตร 5 ชั่วโมง**

## **01**

**HTML และ CSS**

สร้างโครงสร้างและจัดรูปแบบหน้าเว็บ

## **02**

**JavaScript และ DOM**

ควบคุมการทำงานและการแสดงผล

## **03**

**JSON และ Web API**

รับข้อมูลจาก Public API ด้วย Fetch API

## **04**

**Backend และ SQLite**

ใช้ Generative AI สร้าง Backend จาก Data Dictionary

## **05**

**Full Stack Web Application**

สร้าง Bootstrap Frontend และเชื่อมต่อ CRUD API

**Complete Full Stack Web Application**

Frontend + REST API + Persistent Database

**แนวคิดสำคัญของหลักสูตร**

> Understand Backend, Generate Backend with AI, Develop Frontend, and Integrate the Full Stack.

ผู้เรียนไม่จำเป็นต้องจดจำ Source Code ของ Backend แต่ต้องสามารถออกแบบข้อมูล เข้าใจ API Contract ทดสอบการทำงาน และพัฒนา Frontend ที่สามารถจัดการข้อมูลจริงได้อย่างถูกต้อง
