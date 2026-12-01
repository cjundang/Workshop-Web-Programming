# ใบงานที่ 1 — การพัฒนาเว็บเพจด้วย HTML และ CSS
## Workshop 01: Student Management System

กลุ่มเป้าหมาย: นักเรียน ม.4 ที่ผ่าน Python Programming | เวลา 60 นาที | เครื่องมือ VS Code, Live Server, Browser

## 1. กรณีศึกษาและวัตถุประสงค์

พัฒนาหน้าเว็บจัดการข้อมูลนักเรียนหนึ่งชิ้นแบบ Incremental Development ตั้งแต่ HTML เปล่าจนเป็น Responsive UI โดยใช้ข้อมูลสมมติ ได้แก่ id, name, classroom, score ผู้เรียนจะเข้าใจ HTML สำหรับโครงสร้าง CSS สำหรับการนำเสนอ และ JavaScript สำหรับพฤติกรรม (ศึกษาในบทถัดไป) ส่วน Backend รับคำขอและจัดการข้อมูล และ Database จัดเก็บข้อมูลอย่างถาวร บทนี้ยังไม่มีการบันทึกข้อมูลจริง

ผลลัพธ์: Header พร้อมรูปภาพ, Navigation, Welcome, Dashboard, Registration Form, Student Table และ Footer รองรับมือถือและคอมพิวเตอร์

## Step 0 — เตรียมสภาพแวดล้อม (3 นาที)

```text
student-management/
├── index.html
├── style.css
└── images/
    └── school.png
```

เตรียมรูปภาพสมมติชื่อ school.png เปิดโฟลเดอร์ด้วย VS Code และเปิด index.html ผ่าน Live Server (ติดตั้ง plugin) ทุกขั้นตอนให้บันทึกไฟล์และตรวจสอบผลก่อนดำเนินการต่อ

## Step 1 — HTML Document (4 นาที)

เขียนไฟล์ index.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Student Management System</title>
</head>
<body>
    <h1>Student Management System</h1>
    <p>Welcome to our school information system.</p>
</body>
</html>
```

DOCTYPE ระบุ HTML สมัยใหม่; head เก็บข้อมูลเกี่ยวกับเอกสาร; body เก็บเนื้อหาที่แสดง; charset รองรับภาษาไทย; viewport กำหนดพื้นที่แสดงผลตามอุปกรณ์; title แสดงบนแท็บ; h1 เป็นหัวข้อหลัก และ p เป็นย่อหน้า

**ทดลอง:** เปลี่ยน title และ h1 ให้ต่างกัน สังเกตตำแหน่งที่แสดงผล

**Checkpoint:** เปิดหน้าเว็บได้และอธิบาย head กับ body ได้

## Step 2 — Semantic HTML (4 นาที)

แทนที่ body เดิมด้วยโค้ดต่อไปนี้

```html
<body>
    <header>
        <h1>Student Management</h1>
        <p>School Information System</p>
    </header>
    <main>
        <section id="home">
            <h2>Welcome</h2>
            <p>This website is used to manage student information.</p>
        </section>
        <section id="registration">
            <h2>Student Registration</h2>
        </section>
        <section id="students">
            <h2>Student List</h2>
        </section>
    </main>
    <footer><p>Web Development Workshop</p></footer>
</body>
```

header คือส่วนหัว main คือเนื้อหาหลัก section คือกลุ่มเนื้อหา footer คือส่วนท้าย id ระบุองค์ประกอบเฉพาะและไม่ควรซ้ำกัน h2 เป็นหัวข้อย่อยของ h1

**Checkpoint:** มีโครงสร้างครบทั้งสาม Section

## Step 3 — Image, Link and List (5 นาที)

เพิ่มก่อน h1 ใน header:

```html
<img src="images/school.png" alt="School Logo" width="80">
```

เพิ่มหลัง header ก่อน main:

```html
<nav>
    <a href="#home">Home</a>
    <a href="#registration">Registration</a>
    <a href="#students">Student List</a>
</nav>
```

เพิ่มใน section home หลังย่อหน้า:

```html
<h3>System Features</h3>
<ul>
    <li>Register student information</li>
    <li>Display student records</li>
    <li>Manage classroom information</li>
</ul>
<h3>How to Use</h3>
<ol>
    <li>Enter student information.</li>
    <li>Check the information.</li>
    <li>Click the Save button (available in a later module).</li>
</ol>
```

src ระบุเส้นทางรูปภาพแบบสัมพัทธ์ alt อธิบายรูปภาพ href ที่ขึ้นต้นด้วย # เชื่อมไปยัง id ในหน้าเดียวกัน ul เป็นรายการไม่เรียงลำดับ ol เป็นรายการเรียงลำดับ li เป็นสมาชิกของรายการ

**ทดลอง:** เปลี่ยน src ให้ผิดแล้วแก้กลับ ทดลองคลิกเมนูทุกลิงก์

## Step 4 — HTML Table (5 นาที)

เพิ่มหลัง h2 ใน section students:

```html
<div class="table-wrapper">
    <table>
        <thead>
            <tr><th scope="col">ID</th><th scope="col">Name</th><th scope="col">Classroom</th><th scope="col">Score</th></tr>
        </thead>
        <tbody id="studentTable">
            <tr><td>S001</td><td>Anan</td><td>M4/1</td><td>85</td></tr>
            <tr><td>S002</td><td>Malee</td><td>M4/2</td><td>92</td></tr>
            <tr><td>S003</td><td>Somchai</td><td>M4/1</td><td>76</td></tr>
        </tbody>
    </table>
</div>
```

table คือโครงสร้างตาราง thead คือหัวตาราง tbody คือข้อมูล tr คือแถว th คือเซลล์หัวตาราง td คือเซลล์ข้อมูล หนึ่งแถวแทนนักเรียนหนึ่งคน ซึ่งจะเชื่อมโยงกับแนวคิด Record ใน Google Sheets ภายหลัง

**ทดลอง:** เพิ่มแถวที่สี่แล้วนำออกเพื่อให้ข้อมูลตรงกับ Dashboard ในขั้นต่อไป

## Step 5 — HTML Form (8 นาที)

เพิ่มหลัง h2 ใน section registration:

```html
<form id="studentForm">
    <div class="form-group">
        <label for="studentId">Student ID</label>
        <input type="text" id="studentId" name="id" placeholder="S004" required>
    </div>
    <div class="form-group">
        <label for="studentName">Student Name</label>
        <input type="text" id="studentName" name="name" minlength="2" required>
    </div>
    <div class="form-group">
        <label for="classroom">Classroom</label>
        <select id="classroom" name="classroom">
            <option value="M4/1">M4/1</option>
            <option value="M4/2">M4/2</option>
            <option value="M4/3">M4/3</option>
        </select>
    </div>
    <div class="form-group">
        <label for="score">Score</label>
        <input type="number" id="score" name="score" min="0" max="100" required>
    </div>
    <div class="actions">
        <button type="button" class="btn btn-primary">Save Student</button>
        <button type="reset" class="btn btn-secondary">Clear</button>
    </div>
</form>
```

| Attribute | หน้าที่ |
|---|---|
| id | ตัวระบุเฉพาะ |
| name | ชื่อข้อมูลเมื่อส่งฟอร์ม |
| for | เชื่อม label กับ id ของ input |
| type | ประเภทช่องรับข้อมูลหรือปุ่ม |
| required | ต้องกรอกข้อมูล |
| min, max | ช่วงค่าตัวเลข |
| minlength | ความยาวขั้นต่ำ |
| placeholder | ข้อความแนะนำ |
| class | กลุ่มสำหรับ CSS |

**ทดลอง:** เปลี่ยน Save เป็น type="submit" ทดลองส่งฟอร์มว่างหรือคะแนน 120 เพื่อดู HTML Validation แล้วเปลี่ยนกลับเป็น type="button" ก่อนกรอกข้อมูลที่ผ่านเงื่อนไข เพื่อไม่ให้ส่งข้อมูลผ่าน URL ปุ่ม Clear ล้างฟอร์มกลับสู่ค่าเริ่มต้น ส่วน Save ยังไม่บันทึกข้อมูล

## Step 6 — CSS และ Selectors (7 นาที)

ทดลอง Inline CSS โดยแก้ h1 เป็น `<h1 style="color: blue;">Student Management</h1>` แล้วนำ style ออก ทดลอง Internal CSS โดยเพิ่มใน head:

```html
<style>
    h1 { color: blue; }
    h2 { color: green; }
</style>
```

สังเกตผลแล้วนำ style ออก จากนั้นเชื่อม External CSS ใน head:

```html
<link rel="stylesheet" href="style.css">
```

เขียน style.css:

```css
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background-color: #f1f5f9;
    color: #102a43;
    line-height: 1.5;
}
h1 { color: #002b66; }
h2 { color: #0066cc; }
.card { background-color: white; }
#registration { background-color: lightyellow; }
```

เพิ่ม class="card" ให้ section ทั้งสาม เช่น `<section id="home" class="card">` โดยคง id เดิมไว้

Element Selector เลือกตามชื่อแท็ก Class Selector ใช้จุดนำหน้า ID Selector ใช้ # นำหน้า ในกฎปกติที่มี origin และ importance เดียวกัน ID มี specificity สูงกว่า Class และ Element

**ทดลอง:** เพิ่ม `section { background-color: lightblue; }` สังเกตสี registration แล้วนำกฎ section และ #registration ที่ใช้ทดลองออก

## Step 7 — CSS Box Model (7 นาที)

เพิ่มที่ต้น style.css:

```css
* { box-sizing: border-box; }
```

แก้ `<main>` เป็น `<main class="container">` แล้วแทนที่กฎ .card เดิมและเพิ่มกฎอื่น:

```css
.container {
    max-width: 1000px;
    margin: 20px auto;
    padding: 0 15px;
}
.card {
    background-color: white;
    padding: 20px;
    margin-bottom: 20px;
    border: 1px solid #dce3eb;
    border-radius: 10px;
    box-shadow: 0 2px 6px rgba(0,0,0,0.08);
}
header {
    background-color: #002b66;
    color: white;
    padding: 20px;
    text-align: center;
}
header h1 { color: white; margin: 0; }
footer { padding: 20px; text-align: center; color: #64748b; }
```

Box Model ประกอบด้วย Content → Padding → Border → Margin โดย padding คือพื้นที่ภายในขอบ margin คือพื้นที่ภายนอก border คือขอบ เมื่อใช้ border-box ความกว้างที่กำหนดจะรวม padding และ border แต่ไม่รวม margin

**ทดลอง:** เปลี่ยน padding จาก 20px เป็น 40px สังเกตผลแล้วคืนค่า ตรวจสอบ Box Model ใน Inspect

## Step 8 — Flexbox และ UI Components (7 นาที)

เพิ่ม CSS สำหรับเมนู:

```css
nav {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 20px;
    padding: 12px;
    background-color: #00458f;
}
nav a { color: white; text-decoration: none; }
nav a:hover { text-decoration: underline; }
```

เพิ่ม HTML หลัง section home ก่อน section registration:

```html
<div class="dashboard">
    <div class="card summary">
        <h3>Total Students</h3><p class="number">3</p>
    </div>
    <div class="card summary">
        <h3>Average Score</h3><p class="number">84.33</p>
    </div>
</div>
```

เพิ่ม CSS:

```css
.dashboard { display: flex; flex-wrap: wrap; gap: 15px; }
.summary { flex: 1 1 200px; }
.number { font-size: 32px; font-weight: bold; color: #0066cc; margin: 0; }
.form-group { margin-bottom: 15px; }
label { display: block; font-weight: bold; margin-bottom: 5px; }
input, select {
    width: 100%; padding: 10px; border: 1px solid #cbd5e1;
    border-radius: 5px; font-size: 16px;
}
.btn { padding: 10px 18px; border: none; border-radius: 5px; font-size: 16px; cursor: pointer; }
.btn-primary { background-color: #0066cc; color: white; }
.btn-secondary { background-color: #64748b; color: white; }
.btn-primary:hover { background-color: #004c99; }
.btn-secondary:hover { background-color: #475569; }
.actions { display: flex; flex-wrap: wrap; gap: 10px; }
.table-wrapper { overflow-x: auto; }
table { width: 100%; border-collapse: collapse; }
th, td { padding: 12px; text-align: left; border-bottom: 1px solid #e2e8f0; }
th { background-color: #dceeff; color: #002b66; }
tbody tr:nth-child(even) { background-color: #f8fafc; }
tbody tr:hover { background-color: #eaf4ff; }
```

Flexbox จัดวางสมาชิกตามแนวแกน flex-wrap อนุญาตให้ขึ้นบรรทัดใหม่ gap กำหนดช่องว่าง flex: 1 1 200px อนุญาตให้ขยายและหดจากขนาดพื้นฐาน 200px; :hover และ :nth-child เป็น pseudo-class; .btn เป็นคลาสร่วม ส่วน .btn-primary และ .btn-secondary เป็นรูปแบบเฉพาะ แนวคิดนี้นำไปใช้ต่อกับ Bootstrap ได้

Dashboard แสดงค่าคงที่ 3 และ 84.33 จาก (85+92+76)/3 ยังไม่ได้คำนวณอัตโนมัติ

**Checkpoint:** เมนู Card ฟอร์ม ปุ่ม และตารางมีรูปแบบครบถ้วน

## Step 9 — Responsive Design (5 นาที)

เพิ่มท้าย style.css:

```css
@media (min-width: 768px) {
    #studentForm {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 15px;
    }
    .form-group { margin-bottom: 0; }
    .actions { grid-column: 1 / -1; }
}
```

Media Query กำหนดเงื่อนไขตามความกว้าง viewport ตั้งแต่ 768px ใช้ Grid สองคอลัมน์เท่ากัน ปุ่มครอบคลุมทุกคอลัมน์ ต่ำกว่า 768px ฟอร์มแสดงตามลำดับปกติหนึ่งคอลัมน์

**ทดลอง:** เปิด Inspect → Device Toolbar ทดสอบ 375px, 768px, 1280px บันทึกภาพมือถือและคอมพิวเตอร์

## Step 10 — Testing, Debugging and Customization (5 นาที)

- [ ] เปิดผ่าน Live Server และชื่อแท็บถูกต้อง
- [ ] รูปภาพและลิงก์ทำงาน
- [ ] ul และ ol แสดงถูกต้อง
- [ ] ตารางมี 4 คอลัมน์ 3 รายการ
- [ ] ฟอร์มรับข้อมูลและ Clear ทำงาน
- [ ] ทดลอง Validation แล้ว
- [ ] External CSS เชื่อมต่อถูกต้อง
- [ ] Card และ Dashboard แสดงถูกต้อง
- [ ] รองรับมือถือและคอมพิวเตอร์
- [ ] ตรวจสอบด้วย Developer Tools

| ปัญหา | จุดตรวจสอบ |
|---|---|
| รูปไม่แสดง | src และตำแหน่งไฟล์ |
| ลิงก์ไม่ทำงาน | href และ id |
| CSS ไม่แสดง | link และชื่อไฟล์ |
| Card ไม่มีรูปแบบ | class และ selector |
| Input ล้น | box-sizing |
| Form ไม่แบ่งคอลัมน์ | viewport และ media query |
| Save ไม่บันทึก | ยังไม่มี JavaScript/Backend |

**Customization Challenge:** ปรับอย่างน้อยสามรายการ เช่น สี header, border-radius และ padding พร้อมอธิบายผลของแต่ละ property

## Content Mapping

| เนื้อหา | ขั้นตอน |
|---|---|
| Python to Web, Architecture, HTML/CSS/JS | บทนำ |
| Development Environment | 0 |
| HTML Document, Element, Attribute | 1–5 |
| Semantic HTML, Text, Image, Link | 2–3 |
| List, Table | 3–4 |
| Form, Validation | 5 |
| Inline/Internal/External CSS, Selectors, Cascading | 6 |
| CSS Properties, Box Model | 6–8 |
| Flexbox, Components | 8 |
| Responsive Design | 9 |
| Testing, Debugging, Customization | 10 |
| Reflection, Assessment | ท้ายใบงาน |

## คำถามท้ายใบงาน

1. HTML และ CSS มีหน้าที่ต่างกันอย่างไร?
2. เหตุใดควรแยก index.html และ style.css?
3. id, class และ name แตกต่างกันอย่างไร?
4. เหตุใด label จึงควรเชื่อมกับ input?
5. thead และ tbody ต่างกันอย่างไร?
6. Margin และ Padding ต่างกันอย่างไร?
7. เหตุใดจึงแยก btn และ btn-primary?
8. Flexbox ช่วยจัดวางองค์ประกอบอย่างไร?
9. Media Query ส่งผลต่อมือถืออย่างไร?
10. เพราะเหตุใด Save ยังไม่บันทึกข้อมูล?

## สิ่งที่ต้องส่ง

```text
wst-01-studentid.zip
└── student-management/
    ├── index.html
    ├── style.css
    ├── images/school.png
    └── report/
        ├── desktop.png
        ├── mobile.png
        └── reflection.md
```

## เกณฑ์ประเมิน (20 คะแนน)

| รายการ | คะแนน |
|---|---:|
| HTML Document และ Semantic Structure | 2 |
| Text, Image, Link, List | 2 |
| Table | 2 |
| Form และ Validation | 3 |
| CSS Selector และ External CSS | 2 |
| Box Model และ Components | 3 |
| Flexbox และ Responsive Design | 2 |
| Testing และ Customization | 2 |
| Reflection | 2 |
| รวม | 20 |

## การพัฒนาต่อ

M1 HTML + CSS → M2 Bootstrap + Generative AI → M3 JavaScript + Fake JSON → M4 Google Apps Script + Google Sheets โดยคง Use Case และชื่อฟิลด์เดิม

## หมายเหตุสำหรับผู้สอน

เวลาแต่ละขั้นรวม 60 นาที เป็นแผนที่ค่อนข้างหนาแน่น ควรเตรียมรูปภาพและ Starter Code ล่วงหน้า ให้คำถามท้ายใบงานเป็นงานหลังเรียน เกณฑ์คะแนนเป็นข้อเสนอ โค้ดยังไม่ได้ทดสอบใน Browser จริง ใช้ข้อมูลสมมติเท่านั้น
