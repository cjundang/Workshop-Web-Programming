# **บทที่ 4 การพัฒนา Backend และ Web API ด้วย Google Apps Script และ Google Sheets**

## **Serverless Backend Development and CRUD Operations**

**Module 4 | Web Application Development with Generative AI**

| รายการ         | รายละเอียด                                             |
| -------------- | ------------------------------------------------------ |
| กลุ่มเป้าหมาย  | นักเรียนชั้นมัธยมศึกษาปีที่ 4                          |
| ระยะเวลา       | 90 นาที                                                |
| ความรู้พื้นฐาน | Python, HTML, CSS, Bootstrap, JavaScript และ Fetch API |
| กรณีศึกษา      | Student Management System V4                           |
| รูปแบบการเรียน | Concept Learning + Live Coding                         |
| Frontend       | HTML, CSS, Bootstrap, JavaScript                       |
| Backend        | Google Apps Script                                     |
| Data Storage   | Google Sheets                                          |
| ผลลัพธ์        | Web Application ที่จัดเก็บข้อมูลได้จริง                |

เนื้อหาบทนี้เรียบเรียงจากไฟล์ `module-4.md` โดยรักษาแนวคิดหลักเรื่อง Serverless, Google Apps Script, Google Sheets, CRUD และการ Deploy เป็น Web App พร้อมขยายเนื้อหาด้านการเชื่อมต่อ Frontend เพื่อให้ต่อเนื่องจากบทที่ 3 ซึ่งผู้เรียนได้ทดลองใช้งาน Fake JSON API มาแล้ว&#x20;

module-4.md



ความแตกต่างที่สำคัญคือ ในบทที่ 3 ผู้เรียนเป็นผู้เรียกใช้ Web API (API Consumer) แต่ในบทที่ 4 ผู้เรียนจะเป็นทั้งผู้พัฒนาและผู้เรียกใช้ Web API (API Provider and Consumer)

## **โครงสร้างเนื้อหาบทที่ 4**

| หัวข้อ | เนื้อหา                                 | เวลา        |
| ------ | --------------------------------------- | ----------- |
| 4.1    | Introduction to Backend and Serverless  | 5 นาที      |
| 4.2    | Google Sheets as a Database             | 10 นาที     |
| 4.3    | Google Apps Script Fundamentals         | 10 นาที     |
| 4.4    | Reading Data and JSON Response          | 10 นาที     |
| 4.5    | CRUD Operations with Google Sheets      | 15 นาที     |
| 4.6    | Web API Design and Implementation       | 10 นาที     |
| 4.7    | Deploying Google Apps Script as Web App | 10 นาที     |
| 4.8    | Connecting Frontend to Backend          | 15 นาที     |
| 4.9    | Testing, Security and Limitations       | 5 นาที      |
|        | **รวม**                                 | **90 นาที** |

## **วัตถุประสงค์การเรียนรู้**

เมื่อเรียนจบบทนี้ ผู้เรียนสามารถ

1. อธิบายหน้าที่ของ Backend และแนวคิด Serverless Computing
2. ออกแบบโครงสร้างข้อมูลโดยใช้ Google Sheets
3. เขียนโปรแกรม Google Apps Script ด้วยภาษา JavaScript
4. พัฒนาโปรแกรมสำหรับจัดการข้อมูลด้วย CRUD Operations
5. สร้าง Web API ที่รับและส่งข้อมูล JSON
6. Deploy โปรแกรมให้สามารถเรียกใช้งานผ่าน URL
7. เชื่อมต่อ Frontend จากบทที่ 3 เข้ากับ Backend ที่พัฒนาขึ้นเอง
8. ตรวจสอบความถูกต้องของข้อมูลและทดสอบการจัดเก็บข้อมูลอย่างถาวร

# **4.1 Introduction to Backend and Serverless**

## **แนวคิดการพัฒนาระบบส่วนหลัง**

### **4.1.1 จาก Fake API สู่ Backend จริง**

ในบทที่ 3 ผู้เรียนได้พัฒนา Frontend ที่สามารถส่ง HTTP Request ไปยัง JSONPlaceholder และนำ JSON Response มาแสดงผลผ่าน DOM Manipulation อย่างไรก็ตาม การเพิ่ม แก้ไข และลบข้อมูลเป็นเพียงการจำลองการทำงาน ไม่ได้จัดเก็บข้อมูลอย่างถาวร

บทที่ 3

**Fake Backend**

Frontend

HTML + Bootstrap + JS

JSONPlaceholder

Mock Data

ไม่บันทึกการเปลี่ยนแปลงจริง

บทที่ 4

**Real Backend**

Frontend

HTML + Bootstrap + JS

Google Apps Script

Google Sheets

บันทึกข้อมูลอย่างถาวร

Backend คือส่วนของระบบที่รับผิดชอบการประมวลผลคำขอ ตรวจสอบข้อมูล ดำเนินการตามเงื่อนไขทางธุรกิจ ติดต่อแหล่งจัดเก็บข้อมูล และส่งผลลัพธ์กลับไปยัง Frontend

### **4.1.2 Serverless Computing**

โดยทั่วไป การพัฒนา Backend จำเป็นต้องมีเครื่อง Server ระบบปฏิบัติการ Web Server และสภาพแวดล้อมสำหรับรันโปรแกรม

Serverless Computing เป็นแนวทางที่ผู้ให้บริการ Cloud รับผิดชอบการจัดการโครงสร้างพื้นฐานเหล่านี้แทนผู้พัฒนา ทำให้ผู้พัฒนาสามารถมุ่งเน้นการเขียนโปรแกรมได้มากขึ้น

| ประเด็น        | Traditional Server        | Serverless                     |
| -------------- | ------------------------- | ------------------------------ |
| เครื่อง Server | ผู้พัฒนาจัดเตรียม         | Cloud Provider จัดการ          |
| ระบบปฏิบัติการ | ต้องดูแลเอง               | Cloud Provider จัดการ          |
| การรันโปรแกรม  | ต้องจัดเตรียม Runtime     | แพลตฟอร์มจัดเตรียม             |
| การบำรุงรักษา  | มีภาระด้าน Infrastructure | ลดภาระด้าน Infrastructure      |
| ความยืดหยุ่น   | ควบคุมระบบได้มาก          | อยู่ภายใต้ข้อจำกัดของแพลตฟอร์ม |
| ตัวอย่าง       | Python FastAPI บน Ubuntu  | Google Apps Script             |

คำว่า Serverless ไม่ได้หมายความว่าไม่มี Server แต่หมายถึงผู้พัฒนาไม่จำเป็นต้องจัดการ Server ด้วยตนเอง

### **4.1.3 สถาปัตยกรรมระบบเป้าหมาย**

### **Presentation Layer — Frontend**

HTML

CSS

Bootstrap

JavaScript

**HTTP Request**GET / POST

**HTTP Response**JSON

### **Application Layer — Google Apps Script**

doGet()

doPost()

Input Validation

CRUD Functions

SpreadsheetApp

### **Data Layer — Google Sheets**

Create

Read

Update

Delete

สถาปัตยกรรมนี้แบ่งระบบออกเป็นสามส่วนตามหน้าที่ ได้แก่ Presentation Layer, Application Layer และ Data Layer ซึ่งช่วยให้สามารถปรับปรุงแต่ละส่วนได้โดยไม่จำเป็นต้องเขียนระบบทั้งหมดใหม่

# **4.2 Google Sheets as a Database**

## **การใช้ Google Sheets เป็นแหล่งจัดเก็บข้อมูล**

### **4.2.1 แนวคิดพื้นฐานของฐานข้อมูล**

ฐานข้อมูลเป็นระบบที่ใช้จัดเก็บข้อมูลอย่างมีโครงสร้าง เพื่อให้สามารถเพิ่ม อ่าน แก้ไข และลบข้อมูลได้อย่างเป็นระบบ

สำหรับการเรียนรู้เบื้องต้น สามารถใช้ Google Sheets จำลองโครงสร้างของฐานข้อมูลเชิงสัมพันธ์ได้

| Google Sheets    | Database Concept  |
| ---------------- | ----------------- |
| Spreadsheet File | Database          |
| Sheet Tab        | Table             |
| Column           | Field / Attribute |
| Row              | Record            |
| Header Row       | Column Names      |
| ID               | Record Identifier |
| Cell             | Field Value       |

**SchoolDB**

Spreadsheet File ≈ Database

Sheet: data — Table

Column / Field

Row / Record (ส่วนที่เน้น)

data

Courses

Classrooms

หนึ่ง Spreadsheet สามารถมีหลาย Sheet ซึ่งเปรียบเทียบได้กับฐานข้อมูลที่มีหลายตาราง

### **4.2.2 การออกแบบโครงสร้างข้อมูล**

กำหนดกรณีศึกษา Student Management System ให้มีข้อมูลสาม Field ตามเอกสารต้นฉบับ ได้แก่ `id`, `name` และ `score`&#x20;

module-4.md



| Field | Data Type | Constraint       | ตัวอย่าง |
| ----- | --------- | ---------------- | -------- |
| id    | String    | Required, Unique | S001     |
| name  | String    | Required         | Anan     |
| score | Number    | 0–100            | 85       |

Google Sheets ไม่ได้บังคับข้อกำหนดเหล่านี้เหมือนระบบฐานข้อมูลโดยอัตโนมัติ จึงต้องเขียน Backend เพื่อตรวจสอบความถูกต้องเพิ่มเติม

### **4.2.3 กิจกรรมสร้างฐานข้อมูล**

สร้าง Spreadsheet ชื่อ `SchoolDB` และตั้งชื่อ Sheet เป็น `data`

กรอกข้อมูลดังต่อไปนี้

| id   | name    | score |
| ---- | ------- | ----- |
| S001 | Anan    | 85    |
| S002 | Malee   | 92    |
| S003 | Somchai | 76    |
| S004 | Narin   | 88    |
| S005 | Suda    | 95    |

ควรกำหนดให้แถวแรกเป็น Header และแต่ละแถวถัดไปเป็นข้อมูลนักเรียนหนึ่งคน โดยไม่ใช้ Merge Cells ในบริเวณตารางข้อมูล

### **4.2.4 Spreadsheet ID**

เมื่อเปิด Google Sheets จะพบ URL ที่มีโครงสร้างดังนี้

```
https://docs.google.com/spreadsheets/d/SPREADSHEET_ID/edit
```

ส่วน `SPREADSHEET_ID` เป็นตัวระบุ Spreadsheet ที่ Google Apps Script สามารถใช้เปิดไฟล์เพื่ออ่านหรือแก้ไขข้อมูลได้

# **4.3 Google Apps Script Fundamentals**

## **พื้นฐานการเขียนโปรแกรม Google Apps Script**

### **4.3.1 Google Apps Script คืออะไร**

Google Apps Script เป็นแพลตฟอร์มสำหรับเขียนโปรแกรมด้วย JavaScript บน Google Cloud โดยสามารถเรียกใช้บริการต่าง ๆ ของ Google เช่น Google Sheets, Google Drive และ Google Forms ได้โดยตรง

สำหรับบทนี้จะใช้บริการหลักสองประเภท

| Service          | หน้าที่                                      |
| ---------------- | -------------------------------------------- |
| `SpreadsheetApp` | เข้าถึงและจัดการ Google Sheets               |
| `ContentService` | สร้าง HTTP Response ในรูปแบบข้อความหรือ JSON |

### **4.3.2 การสร้าง Apps Script Project**

เปิด Google Sheets ที่สร้างไว้ แล้วเลือกเมนู

**Extensions → Apps Script**

ตั้งชื่อ Project เป็น `StudentManagementAPI`

ไฟล์หลักที่ใช้เขียนโปรแกรมคือ `Code.gs`

### **4.3.3 โปรแกรมแรก**

```
function helloWorld() {
    console.log("Hello Google Apps Script");
}
```

เลือกฟังก์ชัน `helloWorld` แล้วกด Run

ผลลัพธ์ที่คาดหวังใน Execution Log

```
Hello Google Apps Script
```

JavaScript ใน Google Apps Script ทำงานฝั่ง Server จึงไม่สามารถใช้ `document.getElementById()` เพื่อเข้าถึง DOM ของ Browser ได้โดยตรง

### **4.3.4 การเชื่อมต่อ Google Sheets**

```
const SPREADSHEET_ID = "YOUR_SPREADSHEET_ID";

const SHEET_NAME = "data";

function getSheet() {

    const spreadsheet =
        SpreadsheetApp.openById(SPREADSHEET_ID);

    const sheet =
        spreadsheet.getSheetByName(SHEET_NAME);

    if (!sheet) {
        throw new Error("Sheet not found");
    }

    return sheet;
}
```

อธิบายโปรแกรม

| คำสั่ง              | หน้าที่                                |
| ------------------- | -------------------------------------- |
| `openById()`        | เปิด Spreadsheet จาก ID                |
| `getSheetByName()`  | เลือก Sheet ตามชื่อ                    |
| `throw new Error()` | แจ้งข้อผิดพลาด                         |
| `return sheet`      | ส่ง Sheet Object กลับไปให้ฟังก์ชันอื่น |

การแยก `getSheet()` เป็นฟังก์ชันกลางช่วยลดการเขียนโค้ดซ้ำในทุก CRUD Operation

ตัวอย่างนี้ใช้ `openById()` แทน `getActiveSpreadsheet()` ในเอกสารต้นฉบับ เพื่อให้สามารถระบุ Spreadsheet ได้อย่างชัดเจนเมื่อโปรแกรมทำงานในบริบท Web App

### **4.3.5 การทดสอบการเชื่อมต่อ**

```
function testConnection() {

    const sheet = getSheet();

    console.log(sheet.getName());

    console.log(sheet.getLastRow());
}
```

ผลลัพธ์ที่คาดหวัง

```
data
6
```

จำนวนแถวเท่ากับ 6 เนื่องจากมี Header 1 แถว และข้อมูลนักเรียน 5 แถว

### **4.3.6 ฟังก์ชัน doGet() และ doPost()**

Google Apps Script มีฟังก์ชันพิเศษสำหรับรับ HTTP Request เมื่อ Deploy เป็น Web App ได้แก่ `doGet(e)` และ `doPost(e)` ซึ่งเป็นแนวคิดหลักที่กำหนดไว้ในเอกสารต้นฉบับ&#x20;

module-4.md



### **HTTP Request**

**GET**

doGet(e)

อ่านข้อมูล

**POST**

doPost(e)

รับและประมวลผลข้อมูล

### **ContentService**

สร้าง Response กลับไปยัง Client

ตัวอย่าง Web API อย่างง่าย

```
function doGet(e) {

    return ContentService
        .createTextOutput("Hello Web API");
}
```

เมื่อ Deploy เป็น Web App และเปิด URL ผ่าน Browser จะได้รับข้อความ `Hello Web API`

# **4.4 Reading Data and JSON Response**

## **การอ่านข้อมูลและส่งผลลัพธ์ในรูปแบบ JSON**

### **4.4.1 การอ่านข้อมูลทั้งหมดจาก Google Sheets**

Google Apps Script สามารถอ่านข้อมูลจาก Google Sheets ผ่านฟังก์ชัน `getDataRange()` และ `getValues()` ซึ่งเป็นวิธีการอ่านข้อมูลตามเอกสารต้นฉบับ&#x20;

module-4.md



```
function testReadData() {

    const sheet = getSheet();

    const rows = sheet.getDataRange().getValues();

    console.log(rows);
}
```

ผลลัพธ์ที่ได้มีลักษณะเป็น Two-dimensional Array หรือ Array สองมิติ

```
[
    ["id", "name", "score"],
    ["S001", "Anan", 85],
    ["S002", "Malee", 92],
    ["S003", "Somchai", 76],
    ["S004", "Narin", 88],
    ["S005", "Suda", 95]
]
```

### **4.4.2 การเข้าถึงข้อมูลใน Array สองมิติ**

rows[2][2] = 92

ตัวอย่างการเข้าถึงข้อมูล

```
console.log(rows[0][0]); // id

console.log(rows[1][1]); // Anan

console.log(rows[2][2]); // 92
```

ข้อควรสังเกตคือ Array ของ JavaScript เริ่มต้น Index ที่ 0 แต่หมายเลขแถวและคอลัมน์ของ Google Sheets เริ่มต้นที่ 1

| ข้อมูล | Array Index  | Google Sheets Cell |
| ------ | ------------ | ------------------ |
| S001   | `rows[1][0]` | A2                 |
| Anan   | `rows[1][1]` | B2                 |
| 85     | `rows[1][2]` | C2                 |
| 92     | `rows[2][2]` | C3                 |

### **4.4.3 การแปลง Array เป็น Array of Objects**

ข้อมูลที่อ่านจาก Google Sheets ยังไม่เหมาะสมกับการนำไปใช้ใน Frontend เท่ากับ Array of Objects เนื่องจากต้องอ้างอิงข้อมูลผ่านหมายเลข Index

จึงควรแปลงข้อมูลให้อยู่ในรูปแบบที่สามารถอ้างอิงผ่านชื่อ Property ได้

```
function getStudents() {

    const sheet = getSheet();

    const rows = sheet.getDataRange().getValues();

    const students = [];

    for (let i = 1; i < rows.length; i++) {

        if (rows[i][0] === "") {
            continue;
        }

        const student = {
            id: String(rows[i][0]),
            name: String(rows[i][1]),
            score: Number(rows[i][2])
        };

        students.push(student);
    }

    return students;
}
```

การเริ่มต้น Loop ที่ `i = 1` มีวัตถุประสงค์เพื่อข้าม Header Row ซึ่งไม่ใช่ข้อมูลนักเรียน

ผลลัพธ์ที่ได้

```
[
    {
        "id": "S001",
        "name": "Anan",
        "score": 85
    },
    {
        "id": "S002",
        "name": "Malee",
        "score": 92
    }
]
```

### **Google Sheets**

S001 | Anan | 85

getValues()

Array

`["S001", "Anan", 85]`

Data Transformation

JavaScript Object

{\
&#x20; "id": "S001",\
&#x20; "name": "Anan",\
&#x20; "score": 85\
}

JSON.stringify()

### **JSON Response**

ส่งข้อมูลกลับไปยัง Frontend

### **4.4.4 การสร้าง JSON Response**

สร้างฟังก์ชันกลางสำหรับส่งข้อมูลกลับไปยัง Client

```
function jsonResponse(data) {

    return ContentService
        .createTextOutput(JSON.stringify(data))
        .setMimeType(ContentService.MimeType.JSON);
}
```

อธิบายคำสั่งสำคัญ

| คำสั่ง               | หน้าที่                               |
| -------------------- | ------------------------------------- |
| `JSON.stringify()`   | แปลง JavaScript Object เป็น JSON Text |
| `createTextOutput()` | สร้าง Response                        |
| `setMimeType()`      | กำหนดประเภทข้อมูล                     |
| `MimeType.JSON`      | ระบุว่า Response เป็น JSON            |

จากนั้นปรับปรุง `doGet()` ให้สามารถส่งข้อมูลนักเรียนได้

```
function doGet(e) {

    const students = getStudents();

    return jsonResponse(students);
}
```

เมื่อเรียก Web API จะได้รับข้อมูลจาก Google Sheets ในรูปแบบ JSON โดยไม่จำเป็นต้องเขียนข้อมูลนักเรียนไว้ภายใน HTML หรือ JavaScript ของ Frontend อีกต่อไป

# **4.5 CRUD Operations with Google Sheets**

## **การเพิ่ม อ่าน แก้ไข และลบข้อมูล**

CRUD เป็นแนวคิดพื้นฐานของการพัฒนาระบบจัดการข้อมูล ประกอบด้วย Create, Read, Update และ Delete ตามที่กำหนดไว้ในเอกสารต้นฉบับ&#x20;

module-4.md



# **C**

**Create**

เพิ่มข้อมูลนักเรียน

appendRow()

# **R**

**Read**

อ่านข้อมูลนักเรียน

getValues()

# **U**

**Update**

แก้ไขข้อมูลนักเรียน

setValues()

# **D**

**Delete**

ลบข้อมูลนักเรียน

deleteRow()

## **4.5.1 การค้นหาข้อมูลจาก ID**

ก่อนพัฒนา Update และ Delete จำเป็นต้องมีวิธีค้นหาว่าข้อมูลนักเรียนที่ต้องการอยู่ในแถวใดของ Google Sheets

```
function findStudentRow(id) {

    const sheet = getSheet();

    const rows = sheet.getDataRange().getValues();

    for (let i = 1; i < rows.length; i++) {

        if (String(rows[i][0]) === String(id)) {

            return i + 1;
        }
    }

    return -1;
}
```

หากค้นพบ ID ฟังก์ชันจะส่งหมายเลขแถวของ Google Sheets กลับมา หากไม่พบจะส่ง `-1`

### **ทดลองค้นหาข้อมูลด้วย ID**

Student ID

| **Row** | **ID**   | **Name**    | **Score** |
| ------- | -------- | ----------- | --------- |
| 2       | S001     | Anan        | 85        |
| 3       | S002     | Malee       | 92        |
| **4**   | **S003** | **Somchai** | **76**    |
| 5       | S004     | Narin       | 88        |
| 6       | S005     | Suda        | 95        |

findStudentRow("S003")\
Return: 4

พบข้อมูลในแถวที่ 4 ของ Google Sheets

## **4.5.2 Create — การเพิ่มข้อมูล**

ใช้ฟังก์ชัน `appendRow()` เพื่อเพิ่มข้อมูลต่อท้ายตาราง

```
function createStudent(student) {

    const sheet = getSheet();

    if (findStudentRow(student.id) !== -1) {

        throw new Error("Student ID already exists");
    }

    sheet.appendRow([
        student.id,
        student.name,
        student.score
    ]);

    return student;
}
```

### **การทดสอบ**

```
function testCreate() {

    const student = {
        id: "S006",
        name: "Kanda",
        score: 89
    };

    const result = createStudent(student);

    console.log(result);
}
```

Before Create

| **ID** | **Name** | **Score** |
| ------ | -------- | --------- |
| S004   | Narin    | 88        |
| S005   | Suda     | 95        |

After Create

| **ID** | **Name** | **Score** |
| ------ | -------- | --------- |
| S004   | Narin    | 88        |
| S005   | Suda     | 95        |
| S006   | Kanda    | 89        |

ข้อสำคัญคือการตรวจสอบ ID ซ้ำก่อนเพิ่มข้อมูล เนื่องจาก Google Sheets ไม่ได้กำหนด Primary Key ให้อัตโนมัติ

## **4.5.3 Read — การอ่านข้อมูล**

ใช้ฟังก์ชัน `getStudents()` ที่พัฒนาขึ้นในหัวข้อ 4.4 เพื่ออ่านข้อมูลทั้งหมด

```
function testRead() {

    const students = getStudents();

    console.log(students);

    console.log(students.length);
}
```

นอกจากนี้ยังสามารถสร้างฟังก์ชันอ่านข้อมูลเฉพาะนักเรียนหนึ่งคนได้

```
function getStudentById(id) {

    const students = getStudents();

    const student = students.find(
        s => s.id === String(id)
    );

    if (!student) {

        throw new Error("Student not found");
    }

    return student;
}
```

ตัวอย่าง

```
function testReadById() {

    console.log(getStudentById("S002"));
}
```

ผลลัพธ์

```
{
    "id": "S002",
    "name": "Malee",
    "score": 92
}
```

## **4.5.4 Update — การแก้ไขข้อมูล**

การแก้ไขข้อมูลประกอบด้วยการค้นหา Record จาก ID และเขียนข้อมูลใหม่ลงในตำแหน่งเดิม

```
function updateStudent(student) {

    const sheet = getSheet();

    const row = findStudentRow(student.id);

    if (row === -1) {

        throw new Error("Student not found");
    }

    sheet.getRange(row, 2, 1, 2)
        .setValues([
            [student.name, student.score]
        ]);

    return student;
}
```

คำสั่ง `getRange(row, 2, 1, 2)` หมายถึง เริ่มต้นจากแถวที่ค้นพบ คอลัมน์ที่ 2 จำนวน 1 แถว และจำนวน 2 คอลัมน์

getRange(3, 2, 1, 2) → B3:C3

ทดสอบการแก้ไขคะแนนของนักเรียน S002

```
function testUpdate() {

    const student = {
        id: "S002",
        name: "Malee",
        score: 98
    };

    console.log(updateStudent(student));
}
```

ผลลัพธ์คือคะแนนของ Malee เปลี่ยนจาก 92 เป็น 98 โดยไม่สร้างแถวใหม่

## **4.5.5 Delete — การลบข้อมูล**

```
function deleteStudent(id) {

    const sheet = getSheet();

    const row = findStudentRow(id);

    if (row === -1) {

        throw new Error("Student not found");
    }

    sheet.deleteRow(row);

    return {
        id: id
    };
}
```

ทดสอบการลบข้อมูล

```
function testDelete() {

    console.log(deleteStudent("S006"));
}
```

เมื่อรันโปรแกรม แถวที่มี ID เป็น S006 จะถูกลบออกจาก Google Sheets จริง

### **4.5.6 สาธิตการทำงานของ CRUD**

### **Google Sheets CRUD Simulator**

ทดลองการเพิ่ม อ่าน แก้ไข และลบข้อมูล

CreateReadUpdateDelete

Student ID

Student Name

Score (0–100)

Execute CREATEReset Data

**SchoolDB / data**

3 records

| **Row** | **id** | **name** | **score** |
| ------- | ------ | -------- | --------- |
| 2       | S001   | Anan     | 85        |
| 3       | S002   | Malee    | 92        |
| 4       | S003   | Somchai  | 76        |

ตัวอย่างนี้จำลองการทำงานของ Google Sheets ภายในหน้าสนทนา ไม่ได้เชื่อมต่อหรือแก้ไข Spreadsheet จริง

# **4.6 Web API Design and Implementation**

## **การออกแบบและพัฒนา Web API**

### **4.6.1 API Contract**

API Contract เป็นข้อตกลงระหว่าง Frontend และ Backend ว่าจะสื่อสารกันด้วย URL, HTTP Method, Request Data และ Response Format อย่างไร

ในบทที่ 3 ผู้เรียนได้ใช้ REST API ที่รองรับ GET, POST, PUT และ DELETE แต่ Google Apps Script Web App ใช้ `doGet()` และ `doPost()` เป็น HTTP Entry Points หลัก

ดังนั้นจึงกำหนดให้ใช้ตัวแปร `action` สำหรับระบุการดำเนินการที่ต้องการ

| Operation | HTTP Method | Action | Backend Function   |
| --------- | ----------- | ------ | ------------------ |
| Read All  | GET         | list   | `getStudents()`    |
| Read One  | GET         | get    | `getStudentById()` |
| Create    | POST        | create | `createStudent()`  |
| Update    | POST        | update | `updateStudent()`  |
| Delete    | POST        | delete | `deleteStudent()`  |

รูปแบบนี้เป็น Action-based Web API ไม่ใช่ REST API แบบ Resource-oriented อย่างสมบูรณ์ แต่เหมาะสำหรับการเรียนรู้และข้อจำกัดของ Google Apps Script

### **4.6.2 รูปแบบ Request**

**Read All**

```
GET /exec?action=list
```

**Read One**

```
GET /exec?action=get&id=S001
```

**Create — POST Request Body**

```
{
    "action": "create",
    "id": "S006",
    "name": "Kanda",
    "score": 89
}
```

**Update — POST Request Body**

```
{
    "action": "update",
    "id": "S002",
    "name": "Malee",
    "score": 98
}
```

**Delete — POST Request Body**

```
{
    "action": "delete",
    "id": "S003"
}
```

### **4.6.3 การออกแบบ Response Format**

กำหนดให้ทุก API Operation ส่งผลลัพธ์ในรูปแบบเดียวกัน เพื่อให้ Frontend สามารถตรวจสอบผลการทำงานได้ง่าย

กรณีสำเร็จ

```
{
    "success": true,
    "message": "Student created",
    "data": {
        "id": "S006",
        "name": "Kanda",
        "score": 89
    }
}
```

กรณีผิดพลาด

```
{
    "success": false,
    "message": "Student ID already exists",
    "data": null
}
```

| Property | ความหมาย             |
| -------- | -------------------- |
| success  | ผลการดำเนินการ       |
| message  | ข้อความอธิบายผลลัพธ์ |
| data     | ข้อมูลที่ส่งกลับ     |

### **4.6.4 การตรวจสอบความถูกต้องของข้อมูล**

แม้ Frontend จะมี HTML Form Validation แต่ Backend ต้องตรวจสอบข้อมูลซ้ำ เนื่องจาก Client สามารถส่ง HTTP Request โดยไม่ผ่าน Form ได้

```
function validateStudent(data) {

    const id = String(data.id ?? "").trim();

    const name = String(data.name ?? "").trim();

    const score = Number(data.score);

    if (!/^S[0-9]{3,6}$/.test(id)) {

        throw new Error("Invalid Student ID");
    }

    if (!name || name.length > 100) {

        throw new Error("Invalid Student Name");
    }

    if (/^[=+\-@]/.test(name)) {

        throw new Error("Invalid name prefix");
    }

    if (
        data.score === null ||
        data.score === undefined ||
        String(data.score).trim() === "" ||
        !Number.isFinite(score) ||
        score < 0 ||
        score > 100
    ) {

        throw new Error("Score must be 0-100");
    }

    return {
        id: id,
        name: name,
        score: score
    };
}
```

การตรวจสอบอักขระเริ่มต้นของชื่อเป็นมาตรการเบื้องต้นเพื่อลดความเสี่ยงจากการนำข้อมูลที่มีลักษณะเป็นสูตรไปเขียนลงใน Spreadsheet

### **Backend Validation Playground**

Student ID

Name

Score

Validation Passed

ทดลองเปลี่ยน Score เป็น 120 หรือลบชื่อออก แล้วสังเกตผลการตรวจสอบ

### **4.6.5 การพัฒนา doGet()**

แทนที่ฟังก์ชัน `doGet()` เดิมด้วยโปรแกรมต่อไปนี้

```
function doGet(e) {

    try {

        const params = e?.parameter || {};

        const action = params.action || "list";

        if (action === "list") {

            return jsonResponse({
                success: true,
                message: "Students loaded",
                data: getStudents()
            });
        }

        if (action === "get") {

            return jsonResponse({
                success: true,
                message: "Student found",
                data: getStudentById(params.id)
            });
        }

        throw new Error("Invalid action");

    } catch (error) {

        return jsonResponse({
            success: false,
            message: error.message,
            data: null
        });
    }
}
```

### **4.6.6 การพัฒนา doPost()**

ฟังก์ชัน `doPost()` จะรับข้อมูล JSON จาก Frontend แล้วเลือกฟังก์ชันที่ต้องดำเนินการตามค่า `action`

```
function doPost(e) {

    const lock = LockService.getScriptLock();

    try {

        lock.waitLock(10000);

        const body = JSON.parse(
            e.postData.contents
        );

        let result;
        let message;

        switch (body.action) {

            case "create":

                result = createStudent(
                    validateStudent(body)
                );

                message = "Student created";

                break;

            case "update":

                result = updateStudent(
                    validateStudent(body)
                );

                message = "Student updated";

                break;

            case "delete":

                const id = String(body.id ?? "").trim();

                if (!/^S[0-9]{3,6}$/.test(id)) {
                    throw new Error("Invalid Student ID");
                }

                result = deleteStudent(id);

                message = "Student deleted";

                break;

            default:

                throw new Error("Invalid action");
        }

        SpreadsheetApp.flush();

        return jsonResponse({
            success: true,
            message: message,
            data: result
        });

    } catch (error) {

        return jsonResponse({
            success: false,
            message: error.message,
            data: null
        });

    } finally {

        if (lock.hasLock()) {
            lock.releaseLock();
        }
    }
}
```

`LockService` ช่วยลดปัญหาที่เกิดจากการที่หลาย Request พยายามแก้ไขข้อมูลพร้อมกันผ่าน Script เดียวกัน เช่น การตรวจสอบ ID ซ้ำแล้วเพิ่มข้อมูลพร้อมกัน

### **4.6.7 กระบวนการทำงานของ Backend**

HTTP POST Request

doPost(e)

JSON.parse(e.postData.contents)

Action Routing + Validation

Create

Update

Delete

Google Sheets

jsonResponse(result)

JSON Response to Frontend

# **4.7 Deploying Google Apps Script as Web App**

## **การเผยแพร่ Backend ให้สามารถเรียกใช้งานได้**

โปรแกรม Google Apps Script ที่เขียนเสร็จแล้วจะยังไม่สามารถเรียกผ่าน Web API URL จาก Frontend ได้ จนกว่าจะ Deploy เป็น Web App

### **4.7.1 ขั้นตอนการ Deploy**

[Fetching data from Google Sheets using Apps Script | by Niranjanhebli | Medium](https://images.openai.com/static-rsc-4/TOZawH5XEM4duF2j9va6yk620zB-OjwcmN3xkKDlN0C--6znjKki-5z6Yeo0aGsvHf0c25jtp3A_cpAZQGmaFG-78mCkutNS8xLdcDzY31E5lkdOggyZ1UwCscoIqwLHGkK_kv03hAJhFdGsGkhBQe35hKzuHBT0JeBoUgGUnG4?purpose=inline)

**Step 1 — New Deployment**

เลือก Deploy → New deployment จากหน้า Apps Script Editor

[JP’s Projects - Automation with Google Apps Script](https://images.openai.com/static-rsc-4/nzMi-VBqD1K2tlAkxzqJmWPaTqCH49sx2bg330j6y5ktdrISdHm-wppEyxCWjGmUKJxKbu8ThTcm-yzE19oXy2tKHXMmxuEYV_ze0s8MwZcnfBB0W_G__4-zZhHxjoc_HzFazDMe6iwrZoPDJOanXRF553hKFK_J1rnaNDVGsw0?purpose=inline)

**Step 2 — Deployment Type**

เลือกประเภท Web app และกำหนด Description เป็น Student Management API

[Report: How to Run Google Apps Script · GitHub](https://images.openai.com/static-rsc-4/OpeUPAR8eBE8ZdAtTtx1OxfwkcQaWn1hcCupyVeLMhR0roX_Kf5r2bmOE5Wkl-UMP0kQxeN6mDqdsw5L-VDOr9SQwZOF8GNt_lVi4m32czl7lNxZVDxPQL6g5Klx-Nnu8KJtY8uDVeSw-xV7sizJOcFshRLEGxxFYpLHvk8yxXo?purpose=inline)

**Step 3 — Access Configuration**

Execute as: Me

Who has access: Anyone (เฉพาะระบบทดลองที่ใช้ข้อมูลสมมุติ และบัญชีอนุญาตให้ตั้งค่านี้)

[How To Track Link Clicks With Apps Script And Google Sheets](https://images.openai.com/static-rsc-4/xMzLVMcHWBhbCxv9UKl4KIPkptNLWWR7zsFbZWuaptrKg-UkPYCtF4TCb_WM_tikMVvsWq_aOdMMNzcAFYQAzpqa-87HahdTC8N3mIoNGrqj4BAfvHuAAEEjzjK7f5zXuOvyVSP84Nkjlgl3LLFs1SnCMSbCtjlkX6YkpsLT2vQ?purpose=inline)

**Step 4 — Deploy and Copy URL**

กด Deploy อนุญาตสิทธิ์ที่จำเป็น และคัดลอก Web App URL

ขั้นตอนดังกล่าวสอดคล้องกับแนวทางการ Deploy ในเอกสารต้นฉบับ&#x20;

module-4.md



### **4.7.2 Web App URL**

หลังจาก Deploy จะได้รับ URL ที่มีโครงสร้างลักษณะดังนี้

```
https://script.google.com/macros/s/DEPLOYMENT_ID/exec
```

URL นี้จะทำหน้าที่เป็น API Endpoint ของระบบ

### **4.7.3 การทดสอบ Read API ผ่าน Browser**

นำ Web App URL ไปเปิดใน Browser โดยเพิ่ม Query Parameter

```
https://script.google.com/macros/s/DEPLOYMENT_ID/exec?action=list
```

ผลลัพธ์ที่คาดหวัง

```
{
    "success": true,
    "message": "Students loaded",
    "data": [
        {
            "id": "S001",
            "name": "Anan",
            "score": 85
        },
        {
            "id": "S002",
            "name": "Malee",
            "score": 98
        }
    ]
}
```

ทดลองอ่านข้อมูลเฉพาะรายการ

```
/exec?action=get&id=S001
```

ทดลองกรณีไม่พบข้อมูล

```
/exec?action=get&id=S999
```

ผลลัพธ์ที่คาดหวัง

```
{
    "success": false,
    "message": "Student not found",
    "data": null
}
```

### **4.7.4 การปรับปรุงโปรแกรมหลัง Deploy**

เมื่อแก้ไข Source Code ใน Apps Script แล้ว ต้องปรับ Deployment ให้ใช้ Version ใหม่ด้วย

```
Deploy
    → Manage deployments
    → Edit
    → New version
    → Deploy
```

การแก้ไข Deployment เดิมโดยเลือก Version ใหม่ช่วยให้สามารถรักษา Web App URL เดิมไว้ได้ โดยไม่จำเป็นต้องเปลี่ยน URL ใน Frontend ทุกครั้ง

# **4.8 Connecting Frontend to Backend**

## **การเชื่อมต่อเว็บแอปพลิเคชันกับ Google Apps Script**

ในบทที่ 3 ได้แยกโปรแกรม Frontend ออกเป็น `app.js` สำหรับ DOM และ Event Handling และ `api.js` สำหรับการเชื่อมต่อ Web API

การแบ่งหน้าที่ดังกล่าวทำให้สามารถเปลี่ยน Backend โดยไม่จำเป็นต้องพัฒนา Frontend ใหม่ทั้งหมด

Chapter 3 — Before

index.html

app.js

api.js

JSONPlaceholder

Chapter 4 — After

index.html

app.js

api.js (Updated)

Google Apps Script

นำโครงสร้าง Frontend เดิมกลับมาใช้ พร้อมปรับ Schema, Application Logic และ Data Access Layer ให้ตรงกับ Backend ใหม่

### **4.8.1 โครงสร้างโครงการ**

```
student-management-v4/
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   ├── app.js
│   └── api.js
│
├── backend/
│   └── Code.gs
│
├── data/
│   └── students.csv
│
└── README.md
```

### **4.8.2 การปรับปรุง api.js**

กำหนด URL ของ Backend ใหม่

```
const API_URL =
    "YOUR_GOOGLE_APPS_SCRIPT_WEB_APP_URL";
```

สร้างฟังก์ชันกลางสำหรับเรียก API

```
async function requestAPI(url, options = {}) {

    const response = await fetch(url, options);

    if (!response.ok) {

        throw new Error(
            "HTTP Error: " + response.status
        );
    }

    const result = await response.json();

    if (!result.success) {

        throw new Error(result.message);
    }

    return result.data;
}
```

ข้อแตกต่างจากบทที่ 3 คือ Frontend ต้องตรวจสอบทั้ง HTTP Response และ Property `success` ที่ Backend ส่งกลับมา เนื่องจาก `ContentService` ไม่ได้เปิดให้กำหนด HTTP Status Code สำหรับข้อผิดพลาดทางธุรกิจได้โดยตรงเหมือน Web Framework ทั่วไป

### **4.8.3 Read API**

```
async function getStudents() {

    return await requestAPI(
        `${API_URL}?action=list`
    );
}
```

อ่านข้อมูลเฉพาะรายการ

```
async function getStudentById(id) {

    return await requestAPI(
        `${API_URL}?action=get&id=${encodeURIComponent(id)}`
    );
}
```

### **4.8.4 ฟังก์ชันสำหรับส่ง POST Request**

```
async function postAPI(action, data) {

    return await requestAPI(API_URL, {

        method: "POST",

        headers: {
            "Content-Type": "text/plain;charset=UTF-8"
        },

        body: JSON.stringify({
            ...data,
            action: action
        })

    });
}
```

ในตัวอย่างนี้ Request Body ยังคงเป็น JSON Text แต่กำหนด Content-Type เป็น `text/plain` เพื่อให้คำขอเข้าเงื่อนไข Simple Request และหลีกเลี่ยง CORS Preflight ที่อาจเป็นปัญหากับ Google Apps Script Web App

อย่างไรก็ตาม ยังจำเป็นต้องทดสอบการอนุญาต Cross-Origin และ Redirect ของ Deployment จริงด้วย

### **4.8.5 Create, Update และ Delete API**

```
async function createStudent(student) {

    return await postAPI(
        "create",
        student
    );
}
```

```
async function updateStudent(id, student) {

    return await postAPI(
        "update",
        {
            ...student,
            id: id
        }
    );
}
```

```
async function deleteStudentAPI(id) {

    return await postAPI(
        "delete",
        { id: id }
    );
}
```

แม้การทำงานภายใน Backend จะแตกต่างกัน แต่ Frontend ยังคงสามารถเรียกฟังก์ชันด้วยแนวคิดเดียวกับบทที่ 3 ได้

### **4.8.6 การปรับ HTML Form**

เนื่องจากบทที่ 3 ใช้ Schema ของ JSONPlaceholder ซึ่งประกอบด้วย `id`, `name` และ `email` จึงต้องปรับ Form ให้ตรงกับ Schema ใหม่ ได้แก่ `id`, `name` และ `score`

```
<form id="studentForm">

    <div class="mb-3">

        <label for="studentId"
               class="form-label">
            Student ID
        </label>

        <input id="studentId"
               class="form-control"
               placeholder="S006"
               pattern="S[0-9]{3,6}"
               required>

    </div>

    <div class="mb-3">

        <label for="studentName"
               class="form-label">
            Student Name
        </label>

        <input id="studentName"
               class="form-control"
               maxlength="100"
               required>

    </div>

    <div class="mb-3">

        <label for="score"
               class="form-label">
            Score
        </label>

        <input id="score"
               type="number"
               class="form-control"
               min="0"
               max="100"
               step="any"
               required>

    </div>

    <button id="saveButton"
            type="submit"
            class="btn btn-primary">

        Save Student

    </button>

    <button type="reset"
            class="btn btn-secondary">

        Clear

    </button>

</form>
```

ปรับฟังก์ชัน `readForm()` ใน `app.js`

```
function readForm() {

    return {

        id: document
            .getElementById("studentId")
            .value.trim(),

        name: document
            .getElementById("studentName")
            .value.trim(),

        score: Number(
            document.getElementById("score").value
        )
    };
}
```

### **4.8.7 การโหลดข้อมูลจาก Backend**

```
let students = [];

let editingId = null;

async function loadStudents() {

    showMessage("Loading students...", "warning");

    students = await getStudents();

    refreshUI();

    showMessage(
        "Loaded " + students.length + " records",
        "success"
    );
}
```

ใช้ Event Listener สำหรับปุ่ม Load โดยจัดการข้อผิดพลาด

```
document.getElementById("loadButton")
    .addEventListener("click", async function () {

        try {

            await loadStudents();

        } catch (error) {

            showMessage(error.message, "danger");
        }
    });
```

### **4.8.8 การเพิ่มและแก้ไขข้อมูลจาก Form**

```
const form =
    document.getElementById("studentForm");

form.addEventListener("submit", async function (event) {

    event.preventDefault();

    const student = readForm();

    const button =
        document.getElementById("saveButton");

    button.disabled = true;

    try {

        if (editingId === null) {

            await createStudent(student);

        } else {

            await updateStudent(
                editingId,
                student
            );
        }

        form.reset();

    } catch (error) {

        showMessage(error.message, "danger");

        button.disabled = false;

        return;
    }

    try {

        await loadStudents();

        showMessage(
            "Student saved successfully",
            "success"
        );

    } catch (error) {

        showMessage(
            "Saved, but reload failed: " + error.message,
            "warning"
        );

    } finally {

        button.disabled = false;
    }
});
```

จุดสำคัญคือหลังจากเพิ่มหรือแก้ไขข้อมูลสำเร็จ จะเรียก `loadStudents()` เพื่ออ่านข้อมูลจริงจาก Backend อีกครั้ง แทนการแก้ไข Array ในหน่วยความจำเพียงอย่างเดียวเหมือนบทที่ 3

### **4.8.9 การเข้าสู่โหมดแก้ไขข้อมูล**

```
function editStudent(id) {

    const student = students.find(
        s => s.id === id
    );

    if (!student) {
        return;
    }

    editingId = id;

    const idInput =
        document.getElementById("studentId");

    idInput.value = student.id;

    idInput.readOnly = true;

    document.getElementById("studentName")
        .value = student.name;

    document.getElementById("score")
        .value = student.score;

    document.getElementById("saveButton")
        .textContent = "Update Student";
}
```

เมื่อแก้ไขข้อมูล จะไม่อนุญาตให้เปลี่ยน ID เนื่องจาก ID ใช้เป็นตัวระบุ Record

```
form.addEventListener("reset", function () {

    editingId = null;

    document.getElementById("studentId")
        .readOnly = false;

    document.getElementById("saveButton")
        .textContent = "Save Student";
});
```

### **4.8.10 การลบข้อมูล**

```
async function removeStudent(id) {

    if (!confirm("Delete student " + id + "?")) {
        return;
    }

    try {

        await deleteStudentAPI(id);

        if (editingId === id) {
            form.reset();
        }

    } catch (error) {

        showMessage(error.message, "danger");

        return;
    }

    try {

        await loadStudents();

        showMessage(
            "Student deleted successfully",
            "success"
        );

    } catch (error) {

        showMessage(
            "Deleted, but reload failed: " + error.message,
            "warning"
        );
    }
}
```

### **4.8.11 การปรับปรุง Dynamic Table และ Dashboard**

นำฟังก์ชัน `renderTable()` จากบทที่ 3 กลับมาใช้ โดยเปลี่ยนคอลัมน์ Email เป็น Score

```
const values = [
    student.id,
    student.name,
    student.score
];
```

รักษาปุ่ม Edit และ Delete จากบทที่ 3 ไว้ และปรับหัวตารางให้ตรงกับข้อมูลใหม่

```
<thead class="table-primary">
    <tr>
        <th>ID</th>
        <th>Name</th>
        <th>Score</th>
        <th>Actions</th>
    </tr>
</thead>

<tbody id="studentTable"></tbody>
```

ปรับปรุง Dashboard ให้คำนวณคะแนนเฉลี่ยได้

```
function updateDashboard() {

    const total = students.length;

    const sum = students.reduce(
        (acc, student) => acc + student.score,
        0
    );

    const average = total > 0
        ? sum / total
        : 0;

    document.getElementById("totalStudents")
        .textContent = total;

    document.getElementById("averageScore")
        .textContent = average.toFixed(2);
}
```

เพิ่ม Element สำหรับแสดงคะแนนเฉลี่ยใน HTML

```
<div class="card shadow-sm">
    <div class="card-body">
        <h5>Average Score</h5>
        <h2 id="averageScore">0.00</h2>
    </div>
</div>
```

ปรับฟังก์ชันค้นหาไม่ให้อ้างอิง `email` ซึ่งไม่มีอยู่ใน Schema ใหม่

```
function searchStudents() {

    const keyword = document
        .getElementById("searchInput")
        .value.trim().toLowerCase();

    const result = students.filter(student =>

        student.id.toLowerCase().includes(keyword) ||

        student.name.toLowerCase().includes(keyword)
    );

    renderTable(result);
}
```

ฟังก์ชันกลางสำหรับปรับปรุง UI

```
function refreshUI() {

    updateDashboard();

    searchStudents();
}
```

ต้องลบ Event Listener และตัวแปรเดิมที่ซ้ำกับโปรแกรมใหม่ รวมถึงกลไก `nextLocalId` และเงื่อนไข ID ติดลบจากบทที่ 3 เนื่องจากระบบใหม่จัดเก็บข้อมูลจริงแล้ว

## **4.8.12 ผลลัพธ์ของระบบเป้าหมาย**

## **Student Management System V4**

Google Apps Script + Google Sheets

Total Students

# **5**

Average Score

# **87.20**

Highest Score

# **95**

Web ApplicationGoogle SheetsAPI Response

Ready — simulated backend

### **Student Registration**

Student ID

Score

Student Name

Add StudentClear

### **Student Records**

| **ID** | **Name** | **Score** | **Actions** |
| ------ | -------- | --------- | ----------- |
| S001   | Anan     | 85        |             |
| S002   | Malee    | 92        |             |
| S003   | Somchai  | 76        |             |
| S004   | Narin    | 88        |             |
| S005   | Suda     | 95        |             |

Interactive Prototype — จำลอง Frontend, Google Sheets และ API Response เพื่อการเรียนรู้ ไม่ได้จัดเก็บข้อมูลใน Google Sheets จริง

ผู้เรียนสามารถทดลองเพิ่มข้อมูลนักเรียน แก้ไขคะแนน และลบข้อมูล จากนั้นสลับไปยังแท็บ Google Sheets เพื่อสังเกตความสัมพันธ์ระหว่าง Frontend กับ Data Layer และแท็บ API Response เพื่อศึกษารูปแบบข้อมูลที่แลกเปลี่ยนระหว่างระบบ

# **4.9 Testing, Security and Limitations**

## **การทดสอบ ความปลอดภัย และข้อจำกัดของระบบ**

### **4.9.1 การทดสอบระบบแบบ End-to-End**

การทดสอบระบบในบทนี้ต้องตรวจสอบทั้ง Frontend, Web API และ Google Sheets เพื่อยืนยันว่าข้อมูลถูกจัดเก็บจริง

Frontend

UI Testing

Web API

API Testing

Sheets

Data Testing

End-to-End Testing ตรวจสอบความถูกต้องตลอดเส้นทางการทำงาน

### **4.9.2 Test Cases**

### **System Testing Checklist**

### **0/10**

TC01 — Read Data

โหลดข้อมูลจาก Google Sheets ได้

TC02 — Create Student

เพิ่มแถวใหม่ใน Google Sheets

TC03 — Duplicate ID

ปฏิเสธการเพิ่ม ID ซ้ำ

TC04 — Update Student

แก้ไขข้อมูลในแถวเดิม

TC05 — Delete Student

ลบแถวที่ระบุ

TC06 — Invalid Score

ปฏิเสธคะแนน -1 หรือ 120

TC07 — Empty Name

ปฏิเสธชื่อที่เป็นค่าว่าง

TC08 — Unknown ID

แจ้งข้อผิดพลาดเมื่อไม่พบข้อมูล

TC09 — Persistence Test

Refresh Browser แล้วยังคงพบข้อมูลที่บันทึก

TC10 — Network Failure

แสดง Error เมื่อเชื่อมต่อ API ไม่สำเร็จ

### **4.9.3 Persistence Test**

Persistence Test เป็นการทดสอบว่าข้อมูลยังคงอยู่หลังจากปิดโปรแกรมหรือเริ่มต้นการทำงานใหม่หรือไม่

| ขั้นตอน | การดำเนินการ                     | ผลลัพธ์ที่คาดหวัง                |
| ------- | -------------------------------- | -------------------------------- |
| 1       | เพิ่มนักเรียน S006 ผ่าน Frontend | พบข้อมูลในตาราง                  |
| 2       | เปิด Google Sheets               | พบแถว S006                       |
| 3       | Refresh Browser                  | โหลดข้อมูล S006 ได้              |
| 4       | ปิดและเปิด Browser ใหม่          | ยังคงพบข้อมูล S006 เมื่อโหลด API |
| 5       | แก้ไขคะแนน S006                  | คะแนนใน Google Sheets เปลี่ยน    |
| 6       | ลบ S006                          | แถวถูกลบจาก Google Sheets        |
| 7       | Refresh Browser                  | ไม่พบข้อมูล S006                 |

การทดสอบนี้เป็นหลักฐานสำคัญที่แสดงความแตกต่างระหว่าง Fake API ในบทที่ 3 กับ Backend ที่จัดเก็บข้อมูลจริงในบทที่ 4

### **4.9.4 ความปลอดภัยของ Web API**

แม้ระบบจะสามารถทำงานได้ครบ CRUD แต่ไม่ได้หมายความว่าพร้อมนำไปใช้งานจริงในโรงเรียน

| ประเด็น                       | ความเสี่ยง                      | แนวทางป้องกัน             |
| ----------------------------- | ------------------------------- | ------------------------- |
| Public API                    | บุคคลภายนอกสามารถเรียก API      | Authentication            |
| Unauthorized CRUD             | ผู้ไม่มีสิทธิ์สามารถแก้ไขข้อมูล | Authorization             |
| Invalid Input                 | ข้อมูลผิดรูปแบบ                 | Backend Validation        |
| Duplicate ID                  | ข้อมูลซ้ำ                       | Unique ID Checking        |
| Concurrent Requests           | การเขียนข้อมูลพร้อมกัน          | LockService               |
| Spreadsheet Formula Injection | ข้อมูลถูกตีความเป็นสูตร         | Input Validation          |
| Personal Data                 | ข้อมูลนักเรียนรั่วไหล           | ใช้ข้อมูลสมมุติในการทดลอง |

**ข้อควรระวัง:** การ Deploy แบบ Execute as Me และ Anyone อาจทำให้บุคคลที่เข้าถึง URL สามารถดำเนินการกับ Spreadsheet ภายใต้สิทธิ์ของเจ้าของ Script ได้ จึงไม่ควรนำข้อมูลส่วนบุคคลของนักเรียนจริงมาใช้ในใบงานนี้ และควรยกเลิก Deployment สาธารณะหลังจบกิจกรรมหากไม่จำเป็นต้องใช้งานต่อ

### **4.9.5 ข้อจำกัดของ Google Sheets ในฐานะฐานข้อมูล**

Google Sheets เหมาะสำหรับการเรียนรู้ การสร้าง Prototype และระบบขนาดเล็ก แต่ไม่สามารถทดแทน Database Management System ได้ในทุกกรณี

| คุณสมบัติ         | Google Sheets                     | Relational Database    |
| ----------------- | --------------------------------- | ---------------------- |
| การเริ่มต้นใช้งาน | ง่าย                              | ต้องตั้งค่าระบบ        |
| การจัดเก็บข้อมูล  | ตาราง Spreadsheet                 | Database Table         |
| Primary Key       | ตรวจสอบด้วยโปรแกรม                | รองรับ Constraint      |
| Foreign Key       | ไม่บังคับอัตโนมัติ                | รองรับ                 |
| SQL Query         | ไม่รองรับ SQL แบบ DBMS โดยตรง     | รองรับ                 |
| Transaction       | ไม่มี Transaction แบบ DBMS ทั่วไป | รองรับ                 |
| Concurrent Access | มีข้อจำกัด                        | ออกแบบมาเพื่อรองรับ    |
| Scalability       | เหมาะกับงานขนาดเล็ก               | รองรับระบบขนาดใหญ่กว่า |
| ตัวอย่าง          | Google Sheets                     | PostgreSQL, MySQL      |

ผู้เรียนควรเข้าใจว่า Google Sheets เป็นเครื่องมือสำหรับเรียนรู้แนวคิดการจัดเก็บข้อมูลและ Backend Development ก่อนก้าวไปสู่ระบบฐานข้อมูลและ Web Framework ที่มีความซับซ้อนมากขึ้น

# **4.10 การวิเคราะห์กระบวนการทำงานของระบบ**

## **ตัวอย่าง Use Case: เพิ่มข้อมูลนักเรียน**

เมื่อผู้ใช้กรอกข้อมูลนักเรียนและกดปุ่ม Save Student ระบบจะดำเนินการตามลำดับดังนี้

Sequence Diagram — Create Student (ย่อขั้นตอนการอ่าน Sheets ใน GET list)

กระบวนการนี้แสดงให้เห็นว่าการเพิ่มข้อมูลหนึ่งรายการเกี่ยวข้องกับหลายองค์ประกอบ ตั้งแต่ Event Handling ใน Frontend การส่ง HTTP Request การตรวจสอบข้อมูลใน Backend การบันทึกข้อมูลลง Google Sheets จนถึงการอ่านข้อมูลกลับมาแสดงผลผ่าน DOM

# **4.11 แผนการจัดทำสไลด์บทที่ 4**

กำหนดจำนวน 12 สไลด์ โดยใช้หมายเลขต่อเนื่องจากบทที่ 3

| Slide | Title                           | เนื้อหาสำคัญ                         |
| ----- | ------------------------------- | ------------------------------------ |
| 29    | From Fake API to Real Backend   | Mock Data และ Persistent Data        |
| 30    | Serverless Computing            | แนวคิด Serverless และ Cloud          |
| 31    | Google Sheets as Database       | Database, Table, Field, Record       |
| 32    | Google Apps Script Fundamentals | Project, Code.gs, Services           |
| 33    | Reading Google Sheets           | SpreadsheetApp และ Array             |
| 34    | Data Transformation and JSON    | Array of Objects และ JSON Response   |
| 35    | CRUD Operations                 | Create, Read, Update, Delete         |
| 36    | Backend Validation              | ID, Data Type, Score, Error          |
| 37    | Web API Design                  | doGet, doPost, Action Routing        |
| 38    | Deploy as Web App               | Deployment, Permission, URL          |
| 39    | Frontend–Backend Integration    | Fetch API และ Data Access Layer      |
| 40    | Testing and Security            | Persistence, Validation, Limitations |

# **4.12 แผนการสาธิต Live Coding**

| Step | กิจกรรม                    | ผลลัพธ์                               |
| ---- | -------------------------- | ------------------------------------- |
| 01   | Create Google Sheets       | สร้างแหล่งจัดเก็บข้อมูล               |
| 02   | Create Apps Script Project | สร้าง Backend Project                 |
| 03   | Connect Spreadsheet        | เข้าถึง Sheet จากโปรแกรม              |
| 04   | Read Sheet Data            | อ่าน Array สองมิติ                    |
| 05   | Transform Data             | สร้าง Array of Objects                |
| 06   | Create JSON Response       | ส่งข้อมูลรูปแบบ JSON                  |
| 07   | Implement Create           | เพิ่มแถวใหม่                          |
| 08   | Implement Update           | แก้ไขข้อมูล                           |
| 09   | Implement Delete           | ลบข้อมูล                              |
| 10   | Implement Validation       | ตรวจสอบความถูกต้อง                    |
| 11   | Implement Web API          | สร้าง doGet และ doPost                |
| 12   | Deploy Web App             | ได้ API Endpoint                      |
| 13   | Connect Frontend           | เปลี่ยนจาก Fake API เป็น Backend จริง |
| 14   | Test CRUD and Persistence  | ตรวจสอบการจัดเก็บข้อมูล               |

# **4.13 คำถามทบทวนท้ายบท**

| ข้อ | คำถาม                                                                          |
| --- | ------------------------------------------------------------------------------ |
| 1   | Backend มีหน้าที่แตกต่างจาก Frontend อย่างไร                                   |
| 2   | Serverless หมายความว่าไม่มี Server ใช่หรือไม่ เพราะเหตุใด                      |
| 3   | Google Apps Script ทำหน้าที่อะไรในระบบ                                         |
| 4   | Spreadsheet, Sheet, Column และ Row เปรียบเทียบกับองค์ประกอบของฐานข้อมูลอย่างไร |
| 5   | `getValues()` ส่งข้อมูลกลับมาในรูปแบบใด                                        |
| 6   | เพราะเหตุใดจึงต้องแปลง Array เป็น Array of Objects                             |
| 7   | `doGet()` และ `doPost()` แตกต่างกันอย่างไร                                     |
| 8   | CRUD ประกอบด้วยการดำเนินการใดบ้าง                                              |
| 9   | `appendRow()` และ `setValues()` แตกต่างกันอย่างไร                              |
| 10  | เพราะเหตุใดจึงต้องตรวจสอบ ID ซ้ำ                                               |
| 11  | เพราะเหตุใด Backend จึงต้องตรวจสอบข้อมูล แม้ Frontend จะตรวจสอบแล้ว            |
| 12  | API Contract มีความสำคัญอย่างไร                                                |
| 13  | เหตุใดจึงใช้ POST สำหรับ Update และ Delete ใน Google Apps Script               |
| 14  | การ Deploy Web App มีวัตถุประสงค์อะไร                                          |
| 15  | Persistence Test แตกต่างจากการทดสอบ UI อย่างไร                                 |
| 16  | Google Sheets มีข้อจำกัดอย่างไรเมื่อเปรียบเทียบกับ DBMS                        |
| 17  | การเปิด Web API แบบ Anyone มีความเสี่ยงอย่างไร                                 |
| 18  | หากเปลี่ยน Backend เป็น Python FastAPI ควรปรับปรุงโปรแกรมส่วนใด                |

# **4.14 สรุปองค์ความรู้ตลอดหลักสูตร**

### **M1**

**HTML + CSS**

สร้างโครงสร้างและรูปแบบหน้าเว็บ

Learning Outcome

Static Web Page

### **M2**

**Bootstrap + Generative AI**

สร้างและปรับแต่งส่วนติดต่อผู้ใช้งาน

Learning Outcome

Responsive Web UI

### **M3**

**JavaScript + DOM + Fake JSON**

ควบคุม UI และเรียกใช้งาน Web API

Learning Outcome

Dynamic Web Application

### **M4**

**Google Apps Script + Google Sheets**

สร้าง Backend และจัดเก็บข้อมูลจริง

Learning Outcome

Full-stack Web Application Prototype

| Technology         | หน้าที่ในระบบ                       |
| ------------------ | ----------------------------------- |
| HTML               | สร้างโครงสร้างหน้าเว็บ              |
| CSS                | กำหนดรูปแบบการแสดงผล                |
| Bootstrap          | สร้าง Responsive User Interface     |
| Generative AI      | ช่วยสร้าง อธิบาย และปรับปรุงโปรแกรม |
| JavaScript         | ควบคุมพฤติกรรมของ Frontend          |
| DOM                | เข้าถึงและเปลี่ยนแปลงหน้าเว็บ       |
| Fetch API          | ส่ง HTTP Request                    |
| JSON               | รูปแบบข้อมูลสำหรับแลกเปลี่ยน        |
| Google Apps Script | Backend และ Web API                 |
| Google Sheets      | Persistent Data Storage             |

**ผลลัพธ์สุดท้ายของหลักสูตร** คือผู้เรียนสามารถพัฒนาเว็บแอปพลิเคชันต้นแบบแบบ Full-stack ได้หนึ่งระบบ ตั้งแต่การออกแบบหน้าเว็บ การสร้าง User Interface การเขียนโปรแกรมควบคุม DOM การสื่อสารผ่านเครือข่าย การพัฒนา Backend ไปจนถึงการจัดเก็บข้อมูลอย่างถาวร

## **เอกสารอ้างอิงสำหรับศึกษาเพิ่มเติม**

| แหล่งข้อมูล                                                                                                   | เนื้อหา                     |
| ------------------------------------------------------------------------------------------------------------- | --------------------------- |
| [Google Apps Script Documentation](https://developers.google.com/apps-script?utm_source=chatgpt.com)          | พื้นฐาน Google Apps Script  |
| [Google Apps Script Web Apps](https://developers.google.com/apps-script/guides/web?utm_source=chatgpt.com)    | การสร้างและ Deploy Web App  |
| [Spreadsheet Service](https://developers.google.com/apps-script/reference/spreadsheet?utm_source=chatgpt.com) | การจัดการ Google Sheets     |
| [Content Service](https://developers.google.com/apps-script/reference/content?utm_source=chatgpt.com)         | การสร้าง Response           |
| [Lock Service](https://developers.google.com/apps-script/reference/lock?utm_source=chatgpt.com)               | การจัดการ Concurrent Access |
| [MDN Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API?utm_source=chatgpt.com)            | การเชื่อมต่อ Web API        |
