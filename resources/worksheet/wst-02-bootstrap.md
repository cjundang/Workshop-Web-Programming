# ใบงานที่ 2 — Bootstrap และ Generative AI
## Student Management System V2

กลุ่มเป้าหมาย: ม.4 | เวลา 60 นาที | พื้นฐาน HTML และ CSS จากใบงานที่ 1

## 1. กรณีศึกษาและวัตถุประสงค์

ปรับปรุงระบบจัดการข้อมูลนักเรียนเดิมให้เป็น Responsive Dashboard ด้วย Bootstrap 5 แล้วใช้ ChatGPT ช่วยปรับปรุง UI โดยรักษาโครงสร้างข้อมูล `id`, `name`, `classroom`, `score` เพื่อพัฒนาต่อในบทที่ 3 ผู้เรียนจะเข้าใจ CDN, Grid, Components, Utilities, Prompt Engineering และการตรวจสอบผลลัพธ์จาก AI ระบบนี้ยังไม่บันทึก ค้นหา หรือแก้ไขข้อมูลจริง

| ID | Name | Classroom | Score |
|---|---|---|---:|
| S001 | Anan | M4/1 | 85 |
| S002 | Malee | M4/2 | 92 |
| S003 | Somchai | M4/1 | 76 |

เป้าหมาย: Navbar → Dashboard Cards → Alert → Registration Form → Search และ Student Table → Footer

## 2. แผนปฏิบัติ

| Step | กิจกรรม | นาที |
|---|---|---:|
| 0 | เตรียมโครงการ | 3 |
| 1 | Bootstrap CDN | 4 |
| 2 | Navbar | 4 |
| 3 | Grid | 5 |
| 4 | Dashboard Cards | 5 |
| 5 | Form | 6 |
| 6 | Table | 5 |
| 7 | Search, Alert, Footer | 4 |
| 8 | Prompt Engineering | 6 |
| 9 | AI Generation | 6 |
| 10 | Customization | 7 |
| 11 | Testing | 5 |
| | รวม | 60 |

## Step 0 — เตรียมโครงการ (3 นาที)

คัดลอกโครงการ V1 เป็น `v2-bootstrap` เก็บต้นฉบับไว้ และล้าง CSS ในสำเนาเพื่อป้องกันกฎเดิมทับ Bootstrap เปิดด้วย VS Code และ Live Server เพื่อให้ทุกคนมีจุดเริ่มต้นเดียวกัน สามารถแทนที่ index.html ด้วยโครงสร้างต่อไปนี้ แล้วเติมแต่ละส่วนตามขั้นตอน

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Student Management</title>
  <!-- Bootstrap CSS -->
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <!-- Navbar -->
  <main class="container my-4">
    <!-- Dashboard -->
    <!-- Alert -->
    <!-- Registration -->
    <!-- Records -->
  </main>
  <!-- Footer -->
  <!-- Bootstrap JS -->
</body>
</html>
```

Checkpoint: เปิดหน้าเว็บได้และมีสำเนา V1 แยกจาก V2

## Step 1 — Bootstrap CDN (4 นาที)

CSS Framework คือชุดกฎ CSS และองค์ประกอบสำเร็จรูป ช่วยลดการเขียน CSS ซ้ำ CDN ให้เบราว์เซอร์ดาวน์โหลดไลบรารีผ่านเครือข่าย เพิ่ม CSS ก่อน style.css และ JS Bundle ก่อนปิด body

```html
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
```
```html
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
```

ทดลองเพิ่มปุ่มชั่วคราวใน main แล้วเปลี่ยน `btn-primary` เป็น `btn-success`, `btn-warning`, `btn-danger` ก่อนลบปุ่มทดลอง

```html
<button type="button" class="btn btn-primary">Save Student</button>
```

`btn` คือ Component Class ส่วน `btn-primary` กำหนดรูปแบบสี CSS จัดรูปแบบ ส่วน JS Bundle รองรับ Collapse และ Modal โดยยังไม่ต้องเขียน JavaScript เอง

Checkpoint: ปุ่มเปลี่ยนรูปแบบได้ด้วย Class

## Step 2 — Navbar (4 นาที)

แทนที่ comment Navbar ด้วยโค้ดนี้

```html
<nav class="navbar navbar-expand-md navbar-dark bg-dark">
  <div class="container">
    <a class="navbar-brand" href="#home">Student Management</a>
    <button class="navbar-toggler" type="button" data-bs-toggle="collapse"
      data-bs-target="#mainMenu" aria-controls="mainMenu" aria-expanded="false"
      aria-label="Toggle navigation">
      <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse" id="mainMenu">
      <ul class="navbar-nav ms-auto">
        <li class="nav-item"><a class="nav-link" href="#home">Home</a></li>
        <li class="nav-item"><a class="nav-link" href="#registration">Registration</a></li>
        <li class="nav-item"><a class="nav-link" href="#students">Students</a></li>
      </ul>
    </div>
  </div>
</nav>
```

`navbar-expand-md` ขยายเมนูตั้งแต่ 768px, `ms-auto` ดันเมนูไปด้านท้าย, `data-bs-target` ต้องตรงกับ ID ของส่วนที่เปิดปิด ทดลองเปลี่ยน `bg-dark` เป็น `bg-primary` และย่อหน้าจอ

Checkpoint: เมนูเปิดปิดบนมือถือได้ ลิงก์จะทำงานครบเมื่อสร้าง Section ในขั้นต่อไป

## Step 3 — Grid System (5 นาที)

Bootstrap ใช้ Grid 12 คอลัมน์ โดย `container` กำหนดพื้นที่, `row` จัดแถว และ `col` กำหนดสัดส่วน ทดลองเพิ่มใน main แล้วลบออกหลังทดลอง

```html
<div class="row g-3">
  <div class="col-12 col-md-4"><div class="bg-primary text-white p-3">Column 1</div></div>
  <div class="col-12 col-md-8"><div class="bg-success text-white p-3">Column 2</div></div>
</div>
```

บนมือถือทั้งสองส่วนกว้าง 100% ตั้งแต่ 768px แบ่งเป็น 4:8 ทดลอง 6:6 และ 3:9

| Breakpoint | ความกว้างขั้นต่ำ (px) |
|---|---:|
| xs | 0 |
| sm | 576 |
| md | 768 |
| lg | 992 |
| xl | 1200 |
| xxl | 1400 |

Checkpoint: อธิบาย Mobile-first และ Grid ได้

## Step 4 — Dashboard Cards (5 นาที)

แทนที่ comment Dashboard ด้วยโค้ดนี้

```html
<section id="home" class="mb-4">
  <h2>Dashboard</h2>
  <p class="text-muted">Overview of student information</p>
  <div class="row g-3">
    <div class="col-12 col-md-4">
      <div class="card shadow-sm h-100"><div class="card-body">
        <h6 class="text-muted">Total Students</h6><h2 class="text-primary">3</h2>
      </div></div>
    </div>
    <div class="col-12 col-md-4">
      <div class="card shadow-sm h-100"><div class="card-body">
        <h6 class="text-muted">Classrooms</h6><h2 class="text-success">2</h2>
      </div></div>
    </div>
    <div class="col-12 col-md-4">
      <div class="card shadow-sm h-100"><div class="card-body">
        <h6 class="text-muted">Average Score</h6><h2 class="text-danger">84.33</h2>
      </div></div>
    </div>
  </div>
</section>
```

ค่าคะแนนเฉลี่ย = (85+92+76)/3 = 84.33 เป็นค่าคงที่ในบทนี้

| Utility | ความหมาย |
|---|---|
| mb-4 | Margin bottom 1.5rem |
| g-3 | Grid gutter 1rem |
| shadow-sm | เงาขนาดเล็ก |
| h-100 | ความสูง 100% |
| text-muted | สีข้อความรอง |
| p-3 | Padding 1rem |

Spacing ใช้ m=margin, p=padding, t=top, b=bottom, s=start, e=end, x=แนวนอน, y=แนวตั้ง ขนาด 0–5 เท่ากับ 0, .25, .5, 1, 1.5, 3rem ตามลำดับ ทดลองเปลี่ยน g-3 เป็น g-4 และ shadow-sm เป็น shadow

Checkpoint: Card สามใบเรียงแนวตั้งบนมือถือและสามคอลัมน์บน Desktop

## Step 5 — Registration Form (6 นาที)

แทนที่ comment Registration ด้วยโค้ดนี้

```html
<section id="registration" class="card shadow-sm mb-4">
  <div class="card-header bg-primary text-white"><h5 class="mb-0">Student Registration</h5></div>
  <div class="card-body">
    <form id="studentForm">
      <div class="row g-3">
        <div class="col-12 col-md-6">
          <label for="studentId" class="form-label">Student ID</label>
          <input type="text" id="studentId" name="id" class="form-control" placeholder="S004" required>
        </div>
        <div class="col-12 col-md-6">
          <label for="studentName" class="form-label">Student Name</label>
          <input type="text" id="studentName" name="name" class="form-control" minlength="2" required>
        </div>
        <div class="col-12 col-md-6">
          <label for="classroom" class="form-label">Classroom</label>
          <select id="classroom" name="classroom" class="form-select">
            <option value="M4/1">M4/1</option><option value="M4/2">M4/2</option><option value="M4/3">M4/3</option>
          </select>
        </div>
        <div class="col-12 col-md-6">
          <label for="score" class="form-label">Score</label>
          <input type="number" id="score" name="score" class="form-control" min="0" max="100" required>
        </div>
        <div class="col-12">
          <button type="button" id="saveButton" class="btn btn-primary">Add Student</button>
          <button type="reset" class="btn btn-outline-secondary">Clear</button>
        </div>
      </div>
    </form>
  </div>
</section>
```

`form-control` ใช้กับ input, `form-select` ใช้กับ select, `form-label` ใช้กับ label รักษา id/name เพื่อเชื่อม JavaScript ในบทถัดไป ปุ่ม Add เป็น type=button จึงยังไม่บันทึกหรือเรียก native submit validation ส่วน Clear คืนค่าเริ่มต้นของฟอร์ม ทดลองเปลี่ยน col-md-6 เป็น col-md-3 แล้วเปลี่ยนกลับ

Checkpoint: มี 4 Fields และ Clear ทำงาน

## Step 6 — Student Table (5 นาที)

แทนที่ comment Records ด้วยโค้ดนี้

```html
<section id="students" class="card shadow-sm mb-4">
  <div class="card-header"><h5 class="mb-0">Student Records</h5></div>
  <div class="card-body">
    <!-- Search -->
    <div class="table-responsive">
      <table class="table table-striped table-hover align-middle">
        <thead class="table-dark">
          <tr><th scope="col">ID</th><th scope="col">Name</th><th scope="col">Classroom</th><th scope="col">Score</th><th scope="col">Actions</th></tr>
        </thead>
        <tbody id="studentTable">
          <tr><td>S001</td><td>Anan</td><td>M4/1</td><td>85</td><td><button type="button" class="btn btn-warning btn-sm">Edit</button> <button type="button" class="btn btn-danger btn-sm">Delete</button></td></tr>
          <tr><td>S002</td><td>Malee</td><td>M4/2</td><td>92</td><td><button type="button" class="btn btn-warning btn-sm">Edit</button> <button type="button" class="btn btn-danger btn-sm">Delete</button></td></tr>
          <tr><td>S003</td><td>Somchai</td><td>M4/1</td><td>76</td><td><button type="button" class="btn btn-warning btn-sm">Edit</button> <button type="button" class="btn btn-danger btn-sm">Delete</button></td></tr>
        </tbody>
      </table>
    </div>
  </div>
</section>
```

`table-striped` สลับสีแถว, `table-hover` เน้นแถวเมื่อชี้, `table-responsive` ให้เลื่อนแนวนอน, `align-middle` จัดกึ่งกลางแนวตั้ง, `btn-sm` ปุ่มเล็ก ทดลองเพิ่ม table-bordered แล้วเปรียบเทียบ

Checkpoint: ข้อมูลครบสามรายการ ปุ่ม Edit/Delete เป็น UI เท่านั้น

## Step 7 — Search, Alert และ Footer (4 นาที)

แทนที่ comment Search ภายใน card-body ของตาราง

```html
<div class="input-group mb-3">
  <input type="search" id="searchInput" class="form-control" aria-label="Search students" placeholder="Search student...">
  <button type="button" id="searchButton" class="btn btn-primary">Search</button>
</div>
```

แทนที่ comment Alert หลัง Dashboard

```html
<div class="alert alert-info" role="alert">Welcome to the Student Management System.</div>
```

ทดลอง alert-success, alert-warning, alert-danger แล้วคืนค่า info ไม่แสดงข้อความว่าบันทึกสำเร็จเมื่อยังไม่มีการบันทึกจริง

แทนที่ comment Footer

```html
<footer class="bg-dark text-white text-center py-3 mt-4">Student Management System | Bootstrap 5</footer>
```

Checkpoint: UI ครบทุกองค์ประกอบก่อนใช้ AI

## Step 8 — Prompt Engineering (6 นาที)

Prompt ที่ดีระบุ Role, Context, Task, Format, Constraints (RCTFC) ไม่ใช่เพียง “สร้างเว็บสวย ๆ” แนบ index.html และ style.css ที่สร้างเอง แล้วใช้คำสั่งต่อไปนี้

```text
Role: คุณเป็น Frontend Developer เชี่ยวชาญ HTML5, CSS3, Bootstrap 5 และการสอนผู้เริ่มต้น
Context: ฉันเป็นนักเรียน ม.4 พัฒนา Student Management System จากไฟล์ที่แนบ
Task: ปรับปรุงเป็น Modern Academic Dashboard สีน้ำเงิน ขาว เทา รองรับ Desktop และ Mobile มี Navbar, Dashboard Cards, Registration Form, Table, Search, Add/Edit/Delete Buttons, Alert และ Footer
Data: id, name, classroom, score (0–100) รักษาข้อมูลสมมติ 3 รายการเดิม
Constraints: Bootstrap 5.3.3 CDN และ Bundle, Custom CSS เท่าที่จำเป็น, ไม่ใช้ React/Vue/Angular/Tailwind, ไม่เพิ่ม CRUD, Search Logic หรือ Backend, ไม่เปลี่ยนชื่อ Field หรือ ID ได้แก่ studentForm, studentId, studentName, classroom, score, studentTable, saveButton, searchInput, searchButton รักษา section home, registration, students และข้อมูลสรุปแบบ static ไม่แสดงผลสำเร็จที่ไม่ได้เกิดขึ้นจริง
Format: อธิบายแนวทาง แสดง index.html และ style.css ฉบับสมบูรณ์ อธิบาย Class สำคัญ ความแตกต่างจากต้นฉบับ แนวทางปรับแต่ง และ Checklist
```

Checkpoint: อธิบายองค์ประกอบ RCTFC ได้ครบ

## Step 9 — AI-assisted Generation (6 นาที)

คัดลอก v2-bootstrap เป็น v2-bootstrap-ai เก็บ Prompt ใน prompt.md นำผลลัพธ์จาก AI ไปใส่ไฟล์สำเนา เปิด Live Server ตรวจสอบและปรับ Prompt หากจำเป็น

| ประเด็น | ก่อนใช้ AI | หลังใช้ AI |
|---|---|---|
| Navbar | | |
| Dashboard | | |
| Form/Table | | |
| Responsive | | |
| จำนวนบรรทัด CSS | | |
| สิ่งที่เข้าใจเพิ่ม | | |

ตัวอย่าง Refinement Prompt:

```text
ปรับเฉพาะ Dashboard ให้มี 3 คอลัมน์บน Desktop และ 1 บน Mobile ปรับระยะห่าง Form ให้เหมาะสม ทำ Table ให้เลื่อนแนวนอนได้ ลด CSS ซ้ำซ้อน รักษา ID/Name เดิม ไม่เพิ่ม CRUD แสดงเฉพาะส่วนที่แก้ไขพร้อมตำแหน่งและเหตุผล
```

Checkpoint: อธิบายสิ่งที่ AI เปลี่ยนแปลงอย่างน้อย 3 รายการ

## Step 10 — Manual Customization (7 นาที)

เพิ่มใน style.css ของเวอร์ชัน AI โดยตรวจสอบกฎเดิมที่อาจขัดแย้ง

```css
:root {
  --school-primary: #002b66;
  --school-secondary: #0066cc;
  --school-background: #f1f5f9;
}
body { background-color: var(--school-background); }
.school-navbar { background-color: var(--school-primary); }
.school-card-header { background-color: var(--school-secondary); color: white; }
.card { --bs-card-border-radius: 12px; }
```

นำ bg-dark ออกจาก Navbar และเพิ่ม school-navbar; นำ bg-primary ออกจาก Form Header และเพิ่ม school-card-header เพื่อหลีกเลี่ยง Utility ที่ใช้ !important

เลือกปรับแต่งเองอย่างน้อย 3 รายการ: สี Theme, จำนวนคอลัมน์, ระยะห่าง Grid, รูปแบบ Table, ขนาดปุ่ม, เงา Card, Breakpoint หรือ Form Layout บันทึกก่อน/หลังและเหตุผลใน customization.md

Checkpoint: อธิบายผลของการแก้ไขด้วยตนเองได้

## Step 11 — Testing and Validation (5 นาที)

เปิด Developer Tools ทดสอบ 375px, 768px, 1280px

- [ ] CSS และ JS Bundle โหลดสำเร็จ
- [ ] Navbar เปิดปิดบนมือถือและลิงก์ถูกต้อง
- [ ] Dashboard แสดง 3, 2, 84.33
- [ ] Grid ตอบสนองตาม Breakpoint
- [ ] Form มี 4 Fields และ ID/Name เดิม
- [ ] Clear คืนค่าเริ่มต้น
- [ ] Table มี 3 แถวและเลื่อนแนวนอนได้
- [ ] Search และ CRUD แสดงครบแต่ยังไม่ทำงานจริง
- [ ] Alert ไม่อ้างว่าบันทึกสำเร็จ
- [ ] Custom CSS โหลดถูกต้อง ไม่มี Framework นอกเหนือจากที่กำหนด
- [ ] อธิบายโค้ด AI และแก้ไขเองอย่างน้อย 3 รายการ

| ปัญหา | วิธีตรวจสอบ |
|---|---|
| Bootstrap ไม่โหลด | Network และ CDN URL |
| Navbar ไม่เปิด | Bundle และ target/id |
| Grid ผิด | container/row/col |
| Table ล้น | table-responsive |
| สีไม่ตรง | CSS specificity และ !important |
| AI เปลี่ยน Field | ตรวจโค้ดและปรับ Constraints |

## 3. กิจกรรมเสริม — Modal (นอกเวลา 60 นาที)

เปลี่ยนปุ่ม Edit ของ S001 เป็นปุ่มต่อไปนี้

```html
<button type="button" class="btn btn-warning btn-sm" data-bs-toggle="modal" data-bs-target="#editModal">Edit</button>
```

เพิ่มก่อน Bootstrap Script

```html
<div class="modal fade" id="editModal" tabindex="-1" aria-labelledby="editModalTitle" aria-hidden="true">
  <div class="modal-dialog"><div class="modal-content">
    <div class="modal-header"><h5 class="modal-title" id="editModalTitle">Edit Student</h5><button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button></div>
    <div class="modal-body"><label for="editName" class="form-label">Student Name</label><input id="editName" class="form-control" value="Anan"></div>
    <div class="modal-footer"><button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Cancel</button><button type="button" class="btn btn-primary">Update</button></div>
  </div></div>
</div>
```

Modal เปิดปิดด้วย Data Attributes แต่ Update ยังไม่แก้ไขข้อมูลจริง

## 4. Content Mapping

| เนื้อหาบทที่ 2 | Step |
|---|---|
| 2.1 CSS Framework | 0–1 |
| 2.2 CDN | 1 |
| 2.3 Grid and Responsive | 2–4 |
| 2.4 Components and Utilities | 2–7 |
| 2.5 Prompt Engineering | 8 |
| 2.6 AI Generation | 9 |
| 2.7 Customization and Validation | 10–11 |

## 5. คำถามท้ายใบงาน

1. Bootstrap แตกต่างจาก Custom CSS อย่างไร?
2. CSS และ JS Bundle มีหน้าที่ต่างกันอย่างไร?
3. CDN มีประโยชน์และข้อจำกัดอย่างไร?
4. container, row, col สัมพันธ์กันอย่างไร?
5. col-12 col-md-6 ทำงานอย่างไร?
6. Component และ Utility Class ต่างกันอย่างไร?
7. form-control และ form-select ใช้กับอะไร?
8. table-responsive แก้ปัญหาอะไร?
9. Prompt แบบ RCTFC ประกอบด้วยอะไร?
10. ทำไมต้องตรวจสอบโค้ด AI?
11. ผู้เรียนแก้ไขอะไรด้วยตนเองและเพราะเหตุใด?
12. ทำไมระบบยังไม่สามารถ CRUD จริงได้?

## 6. สิ่งที่ต้องส่ง

```text
wst-02-studentid.zip
├── v2-bootstrap/
│   ├── index.html
│   └── style.css
├── v2-bootstrap-ai/
│   ├── index.html
│   └── style.css
└── report/
    ├── prompt.md
    ├── refinement-prompt.md
    ├── customization.md
    ├── reflection.md
    ├── before-ai.png
    ├── after-ai.png
    ├── desktop.png
    └── mobile.png
```

หากไม่ได้ใช้ Refinement Prompt ให้ระบุเหตุผลในไฟล์ดังกล่าว แนบ images/ หากโปรแกรมใช้งานจริง

## 7. เกณฑ์ประเมิน (เสนอ 20 คะแนน)

| ประเด็น | คะแนน |
|---|---:|
| CDN และโครงสร้างโครงการ | 1 |
| Navbar | 2 |
| Grid และ Cards | 3 |
| Form และ Buttons | 2 |
| Table, Search, Alert | 2 |
| Prompt Engineering | 3 |
| AI Output Analysis | 2 |
| Manual Customization | 3 |
| Testing | 1 |
| Reflection | 1 |
| รวม | 20 |

## 8. เตรียมต่อบทที่ 3

รักษา ID studentForm, studentId, studentName, classroom, score, studentTable, saveButton, searchInput, searchButton และชื่อ Field เดิม เพื่อใช้ DOM, Event Handling, Dynamic Table, Fetch และ Fake JSON ในบทที่ 3 ก่อนเชื่อม Google Apps Script และ Google Sheets ในบทที่ 4

## 9. หมายเหตุสำหรับผู้สอน

Manual First, AI Second, Human Validation Last ควรเตรียม Code Snippets, Bootstrap แบบ Local และผลลัพธ์ AI สำรอง เพราะเวลา 60 นาทีค่อนข้างจำกัด ให้ทำรายงานหลังเรียนหากจำเป็น ตัวอย่างนี้ใช้ข้อมูลสมมติเท่านั้น โค้ดยังไม่ได้ทดสอบผ่าน Browser จริง และคะแนนเป็นข้อเสนอ

เอกสารอ้างอิง: https://getbootstrap.com/docs/5.3/getting-started/introduction/
