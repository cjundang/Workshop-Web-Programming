# ใบงานที่ 3 — JavaScript, DOM และ Web API
## Student Management System V3

กลุ่มเป้าหมาย: ม.4 | เวลา 90 นาที | พื้นฐาน Python, HTML, CSS, Bootstrap | คะแนน 20 คะแนน

## 1. กรณีศึกษาและวัตถุประสงค์
พัฒนาระบบจัดการนักเรียนต่อจากบทที่ 2 ให้สามารถโหลด ค้นหา เพิ่ม แก้ไข และลบข้อมูลผ่าน Web API จำลอง โดยใช้ Vanilla JavaScript และ Bootstrap 5 ผู้เรียนจะฝึก DOM, Event, Form, JSON, HTTP, Fetch, async/await และการจัดการข้อผิดพลาด

ใช้ JSONPlaceholder เป็น Fake REST API โดยปรับ schema ชั่วคราวเป็น id, name, email ข้อมูลที่แก้ไขไม่ถูกบันทึกถาวร ใช้ข้อมูลสมมติเท่านั้น

```mermaid
flowchart LR
 A[Bootstrap UI] --> B[DOM and Events]
 B --> C[app.js]
 C --> D[api.js]
 D --> E[JSONPlaceholder]
 E --> D --> C --> A
```

## Step 0 — เตรียมโครงการ (2 นาที)
คัดลอกงานบทที่ 2 เปิดด้วย VS Code และ Live Server สร้างไฟล์ดังนี้

```text
student-management-v3/
  index.html
  style.css
  app.js
  api.js
  images/school.png
```

ตรวจสอบว่า Bootstrap UI เดิมแสดงผลได้ แล้วปรับส่วน main ให้มีองค์ประกอบตามขั้นตอนต่อไป โดยไม่สร้าง ID ซ้ำ

## Step 1 — เชื่อม JavaScript (4 นาที)
เพิ่มก่อนปิด body ใน index.html

```html
<script src="api.js"></script>
<script src="app.js"></script>
```

ใน app.js ทดลอง

```javascript
console.log("Student Management V3");
const student = {id: 1, name: "Anan", email: "anan@example.com"};
console.log(student.name);
```

เปิด DevTools > Console ตรวจสอบผล Object คล้าย Dictionary ใน Python ส่วน Array คล้าย List; const ไม่อนุญาตให้กำหนดตัวแปรใหม่ แต่ Object ยังแก้ property ได้

## Step 2 — DOM Selection and Manipulation (7 นาที)
ปรับหัวข้อเดิมใน HTML

```html
<h1 id="pageTitle">Student Management System</h1>
<p id="pageDescription">Static Web Application</p>
```

เพิ่มใน app.js

```javascript
const title = document.getElementById("pageTitle");
console.log(title.textContent);
title.textContent = "Student Management V3";
title.style.color = "blue";
title.style.fontSize = "32px";
const description = document.querySelector("#pageDescription");
description.textContent = "Dynamic Web Application";
```

DOM คือโครงสร้างต้นไม้ของเอกสารที่ Browser สร้างขึ้น getElementById ค้นหาด้วย ID ส่วน querySelector ใช้ CSS selector และคืน element แรกที่ตรงเงื่อนไข ทดลองเปลี่ยนข้อความและสีโดยไม่แก้ HTML ต้นฉบับ

## Step 3 — Bootstrap Class Manipulation (5 นาที)
เพิ่มใน main

```html
<div id="statusMessage" class="alert alert-info" role="status">Application Ready</div>
```

ทดลองใน app.js

```javascript
const statusMessage = document.getElementById("statusMessage");
statusMessage.classList.remove("alert-info");
statusMessage.classList.add("alert-success");
statusMessage.textContent = "Application initialized";
```

แทนที่คำสั่งทดลองด้วยฟังก์ชันที่ใช้ซ้ำได้

```javascript
function showMessage(message, type) {
    const element = document.getElementById("statusMessage");
    element.className = `alert alert-${type}`;
    element.textContent = message;
}
showMessage("Application Ready", "info");
```

ทดลอง type เป็น info, success, warning, danger สังเกตการเปลี่ยน Bootstrap class

## Step 4 — Event Handling (5 นาที)
เพิ่มปุ่มใน main

```html
<button id="loadButton" type="button" class="btn btn-primary">Load Students</button>
<button id="clearButton" type="button" class="btn btn-secondary">Clear Data</button>
```

เพิ่มใน app.js

```javascript
document.getElementById("loadButton").addEventListener("click", function () {
    showMessage("Load button clicked", "success");
});
document.getElementById("clearButton").addEventListener("click", function () {
    showMessage("Data cleared", "info");
});
```

Checkpoint: Button → Click Event → Function → DOM Update

## Step 5 — Dynamic Table Rendering (10 นาที)
แทนที่ตารางเดิมด้วย

```html
<div class="table-responsive">
<table class="table table-striped table-hover">
<thead class="table-primary"><tr><th>ID</th><th>Name</th><th>Email</th></tr></thead>
<tbody id="studentTable"></tbody>
</table>
</div>
```

เพิ่มใน app.js

```javascript
let students = [
    {id: 1, name: "Anan", email: "anan@example.com"},
    {id: 2, name: "Malee", email: "malee@example.com"},
    {id: 3, name: "Somchai", email: "somchai@example.com"}
];
```

ทดลองสร้าง DOM Node

```javascript
const table = document.getElementById("studentTable");
const row = document.createElement("tr");
const cell = document.createElement("td");
cell.textContent = "1";
row.appendChild(cell);
table.appendChild(row);
```

ลบโค้ดทดลองสร้างแถว แล้วแทนด้วย

```javascript
function renderTable(data) {
    const table = document.getElementById("studentTable");
    table.replaceChildren();
    for (const student of data) {
        const row = document.createElement("tr");
        for (const value of [student.id, student.name, student.email]) {
            const cell = document.createElement("td");
            cell.textContent = value;
            row.appendChild(cell);
        }
        table.appendChild(row);
    }
}
renderTable(students);
```

replaceChildren ล้างแถวเดิม; for...of วนข้อมูล; createElement สร้าง node; appendChild เชื่อม node เข้าต้นไม้ DOM; textContent แสดงข้อมูลเป็นข้อความแทนการตีความ HTML ทดลองเพิ่ม Object ที่สี่แล้วเรียก renderTable ใหม่

## Step 6 — HTML Form (8 นาที)
แทนที่ Form เดิมด้วย

```html
<form id="studentForm">
  <div class="mb-3">
    <label for="studentName" class="form-label">Student Name</label>
    <input id="studentName" name="name" class="form-control" required>
  </div>
  <div class="mb-3">
    <label for="studentEmail" class="form-label">Email</label>
    <input id="studentEmail" name="email" type="email" class="form-control" required>
  </div>
  <button id="saveButton" type="submit" class="btn btn-success">Add Student</button>
  <button id="resetFormButton" type="reset" class="btn btn-secondary">Clear Form</button>
</form>
```

เพิ่มใน app.js

```javascript
function readForm() {
    return {
        name: document.getElementById("studentName").value.trim(),
        email: document.getElementById("studentEmail").value.trim()
    };
}
const form = document.getElementById("studentForm");
form.addEventListener("submit", function (event) {
    event.preventDefault();
    console.log(readForm());
    showMessage("Form submitted", "success");
});
```

preventDefault ป้องกันการ submit แบบปกติที่ทำให้หน้าโหลดใหม่ value อ่านค่าจาก input; trim ตัดช่องว่างหัวท้าย ทดลองกรอก Narin และ narin@example.com ตรวจสอบ Object ใน Console


ต้องการ อ่านข้อมูลจาก form แล้วป้อนในตาราง 
```JavaScript
const form = document.getElementById("studentForm");
form.addEventListener("submit", function (event) {
  event.preventDefault();

  const n = readForm();
  console.log(n);
  const nextId = Math.max(...students.map(s => s.id)) + 1;
  students.push({ id: nextId, name: n.name, email: n.email });
  renderTable(students);

  showMessage("Form submitted", "success");
});

```

## Step 7 — JSON Serialization (5 นาที)
ทดลองใน Console

```javascript
const example = {name: "Narin", email: "narin@example.com"};
const jsonText = JSON.stringify(example);
console.log(jsonText, typeof jsonText);
const object = JSON.parse(jsonText);
console.log(object.name, typeof object);
```

JSON.stringify แปลง Object เป็นข้อความ JSON; JSON.parse แปลงกลับเป็น Object ทดลองเพิ่ม classroom แล้วสังเกตผล

## Step 8 — สำรวจ Web API (5 นาที)
เปิด https://jsonplaceholder.typicode.com/users และ https://jsonplaceholder.typicode.com/users/1

| Method | Endpoint | หน้าที่ |
|---|---|---|
| GET | /users | อ่านทั้งหมด |
| GET | /users/1 | อ่านรายบุคคล |
| POST | /users | สร้าง |
| PUT | /users/1 | แทนที่ |
| DELETE | /users/1 | ลบ |

ทดลอง ID 2, 3, 9999 ตรวจสอบ Network และ Status Code เช่น 200, 404; POST สำเร็จมักได้ 201

## Step 9 — Fetch API: GET (10 นาที)
เขียน api.js

```javascript
const API_URL = "https://jsonplaceholder.typicode.com/users";
async function requestAPI(url, options = {}) {
    const response = await fetch(url, options);
    if (!response.ok) throw new Error("HTTP Error: " + response.status);
    if (response.status === 204) return null;
    return await response.json();
}
async function getStudents() {
    return await requestAPI(API_URL);
}
```

แทนที่ Array เดิมด้วย `let students = [];` และเพิ่มฟังก์ชันใน app.js

```javascript
async function loadStudents() {
    const button = document.getElementById("loadButton");
    button.disabled = true;
    showMessage("Loading data...", "warning");
    try {
        students = await getStudents();
        renderTable(students);
        showMessage("Loaded " + students.length + " records", "success");
    } catch (error) {
        showMessage(error.message, "danger");
    } finally {
        button.disabled = false;
    }
}
```

ลบ listener ทั้งสองจาก Step 4 แล้วแทนด้วย

```javascript
document.getElementById("loadButton").addEventListener("click", loadStudents);
document.getElementById("clearButton").addEventListener("click", function () {
    students = [];
    renderTable(students);
    showMessage("Data cleared", "info");
});
```

async ประกาศ asynchronous function; await รอ Promise; fetch ส่ง HTTP request; response.ok ตรวจสอบสถานะ 2xx; response.json อ่าน JSON; try/catch/finally จัดการข้อผิดพลาดและคืนสถานะปุ่ม คาดว่าจะโหลดข้อมูลมาตรฐาน 10 รายการ

## Step 10 — Dashboard and Search (5 นาที)
เพิ่มหรือแทนที่ Dashboard และช่องค้นหาเดิม

```html
<div class="card shadow-sm mb-3"><div class="card-body">
<h5>Total Students</h5><h2 id="totalStudents" class="text-primary">0</h2>
</div></div>
<input id="searchInput" type="search" class="form-control mb-3" placeholder="Search student...">
```

เพิ่มใน app.js

```javascript
function updateDashboard() {
    document.getElementById("totalStudents").textContent = students.length;
}
function searchStudents() {
    const keyword = document.getElementById("searchInput").value.trim().toLowerCase();
    const result = students.filter(student =>
        student.name.toLowerCase().includes(keyword) ||
        student.email.toLowerCase().includes(keyword));
    renderTable(result);
}
function refreshUI() {
    updateDashboard();
    searchStudents();
}
document.getElementById("searchInput").addEventListener("input", searchStudents);
```

เปลี่ยน renderTable(students) ใน loadStudents และ Clear listener เป็น refreshUI() ทดลองค้นหา Graham; Dashboard แสดงจำนวนทั้งหมด ไม่ใช่จำนวนที่ค้นพบ

## Step 11 — POST API (7 นาที)
เพิ่มใน api.js

```javascript
async function createStudent(student) {
    return await requestAPI(API_URL, {
        method: "POST",
        headers: {"Content-Type": "application/json"},
        body: JSON.stringify(student)
    });
}
```

ลบ Submit listener เดิมจาก Step 6 แล้วแทนด้วย

```javascript
let nextLocalId = -1;
form.addEventListener("submit", async function (event) {
    event.preventDefault();
    const student = readForm();
    if (!student.name || !student.email) {
        showMessage("Please complete the form", "danger");
        return;
    }
    const button = document.getElementById("saveButton");
    button.disabled = true;
    try {
        const result = await createStudent(student);
        console.log(result);
        students.push({...result, id: nextLocalId--});
        refreshUI();
        form.reset();
        showMessage("POST successful (simulated)", "success");
    } catch (error) {
        showMessage(error.message, "danger");
    } finally {
        button.disabled = false;
    }
});
```

POST ส่ง JSON ใน body พร้อม Content-Type; API จำลองอาจคืน ID ซ้ำ จึงใช้ ID ติดลบสำหรับข้อมูลชั่วคราวใน Frontend ตรวจสอบ POST และ 201 ใน Network

## Step 12 — PUT API (7 นาที)
เพิ่มใน api.js

```javascript
async function updateStudent(id, student) {
    return await requestAPI(`${API_URL}/${id}`, {
        method: "PUT",
        headers: {"Content-Type": "application/json"},
        body: JSON.stringify(student)
    });
}
```

เพิ่ม `<th>Actions</th>` ในหัวตาราง และเพิ่มใน renderTable ก่อน table.appendChild(row)

```javascript
const actionCell = document.createElement("td");
const editButton = document.createElement("button");
editButton.type = "button";
editButton.className = "btn btn-warning btn-sm me-2";
editButton.textContent = "Edit";
editButton.addEventListener("click", () => editStudent(student.id));
actionCell.appendChild(editButton);
row.appendChild(actionCell);
```

เพิ่มใน app.js

```javascript
let editingId = null;
function editStudent(id) {
    const student = students.find(s => s.id === id);
    if (!student) return;
    editingId = id;
    document.getElementById("studentName").value = student.name;
    document.getElementById("studentEmail").value = student.email;
    document.getElementById("saveButton").textContent = "Update Student";
    showMessage("Editing student " + id, "info");
}
form.addEventListener("reset", function () {
    editingId = null;
    document.getElementById("saveButton").textContent = "Add Student";
});
```

ภายใน try ของ Submit listener แทนที่สามคำสั่ง createStudent, console.log และ students.push ด้วย

```javascript
if (editingId === null) {
    const result = await createStudent(student);
    console.log(result);
    students.push({...result, id: nextLocalId--});
} else {
    const index = students.findIndex(s => s.id === editingId);
    if (index === -1) throw new Error("Student not found");
    const updated = {...students[index], ...student};
    if (editingId > 0) await updateStudent(editingId, updated);
    students[index] = updated;
}
```

เปลี่ยนข้อความสำเร็จเป็น `showMessage("Student saved (simulated)", "success");` เพิ่ม `form.reset();` หลังโหลดข้อมูลสำเร็จและหลัง Clear Data เพื่อยกเลิกโหมดแก้ไขเดิม ทดลองแก้ข้อมูล ID 1 ตรวจสอบ PUT ใน Network; ID ติดลบแก้เฉพาะในหน่วยความจำ

## Step 13 — DELETE API (5 นาที)
เพิ่มใน api.js

```javascript
async function deleteStudentAPI(id) {
    return await requestAPI(`${API_URL}/${id}`, {method: "DELETE"});
}
```

เพิ่มใน app.js

```javascript
async function removeStudent(id) {
    if (!confirm("Do you want to delete this student?")) return;
    try {
        if (id > 0) await deleteStudentAPI(id);
        students = students.filter(student => student.id !== id);
        if (editingId === id) form.reset();
        refreshUI();
        showMessage("Student deleted (simulated)", "success");
    } catch (error) {
        showMessage(error.message, "danger");
    }
}
```

เพิ่มใน renderTable ก่อน row.appendChild(actionCell)

```javascript
const deleteButton = document.createElement("button");
deleteButton.type = "button";
deleteButton.className = "btn btn-danger btn-sm";
deleteButton.textContent = "Delete";
deleteButton.addEventListener("click", () => removeStudent(student.id));
actionCell.appendChild(deleteButton);
```

ทดลองลบข้อมูลเดิม ตรวจสอบ DELETE และจำนวนข้อมูลลดลง

## Step 14 — Testing and Network Inspection (5 นาที)
เปิด DevTools > Network > Fetch/XHR ทดสอบทีละรายการ รอแต่ละ request เสร็จก่อนเริ่มรายการถัดไป

| ID | กรณีทดสอบ | ผลที่คาดหวัง | ผลจริง |
|---|---|---|---|
| TC01 | Load | GET 200 และ 10 รายการ | |
| TC02 | Search | ข้อมูลตรงคำค้น | |
| TC03 | Add | POST 201 และแถวชั่วคราว | |
| TC04 | Edit ID เดิม | PUT 200 และข้อมูลเปลี่ยน | |
| TC05 | Delete ID เดิม | DELETE สำเร็จและจำนวนลดลง | |
| TC06 | Empty form | ไม่ส่ง request | |
| TC07 | Invalid email | Browser ปฏิเสธ | |
| TC08 | Invalid URL | แสดง error | |
| TC09 | Clear | ตารางว่าง จำนวน 0 | |
| TC10 | Reload | ได้ข้อมูลต้นฉบับ | |

ทดลองเปลี่ยน API_URL เป็น https://jsonplaceholder.typicode.com/invalid แล้วโหลดใหม่ ตรวจสอบ error จากนั้นคืน URL เดิม

## 4. Customization Challenge
เลือกอย่างน้อย 3 รายการหลังชั้นเรียน: Reload, Search by ID, จำนวนผลค้นหา, No Data Found, Loading Spinner, View Details, Sort by Name, HTTP Status, Responsive Layout, ปรับสี Alert

ตัวอย่าง Prompt: คุณเป็นผู้เชี่ยวชาญ JavaScript ช่วยเพิ่ม Loading Spinner ใน Student Management System ที่ใช้ Bootstrap 5, Vanilla JS และ Fetch API โดยรักษา index.html, style.css, app.js, api.js ระบุตำแหน่งแก้ไข แสดงโค้ด อธิบายภาษาไทยสำหรับ ม.4 และวิธีทดสอบทั้ง Success และ Error ห้ามใช้ React, Vue, Angular หรือ jQuery

## 5. Content Mapping
| เนื้อหา | Step |
|---|---|
| JavaScript for Web | 1 |
| DOM Selection | 2 |
| DOM Manipulation | 2–3, 5 |
| Events and Form | 4, 6 |
| JSON | 7 |
| HTTP and Web API | 8 |
| Fetch and Async | 9 |
| Fake JSON API | 9–10 |
| CRUD and Testing | 11–14 |

## 6. คำถามท้ายใบงาน
1. JavaScript แตกต่างจาก HTML และ CSS อย่างไร
2. DOM คืออะไร
3. getElementById และ querySelector ต่างกันอย่างไร
4. textContent ทำหน้าที่อะไร
5. createElement และ appendChild ทำงานร่วมกันอย่างไร
6. ทำไมต้องใช้ preventDefault
7. Object และ JSON ต่างกันอย่างไร
8. stringify และ parse ทำหน้าที่อะไร
9. async/await มีความสำคัญอย่างไร
10. GET, POST, PUT, DELETE ต่างกันอย่างไร
11. ทำไมต้องตรวจ response.ok
12. ทำไม Reload แล้วข้อมูลเดิมกลับมา
13. การแยก app.js และ api.js มีประโยชน์อย่างไร
14. หากเปลี่ยน Backend จริงต้องแก้ส่วนใด

## 7. สิ่งที่ต้องส่ง
wst-03-studentid.zip ประกอบด้วย index.html, style.css, app.js, api.js, images/school.png และ report/ ที่มี screenshot-ui.png, screenshot-get.png, screenshot-post.png, screenshot-put.png, screenshot-delete.png, screenshot-error.png, test-results.md, reflection.md

## 8. เกณฑ์ประเมิน
| หัวข้อ | คะแนน |
|---|---:|
| JavaScript และโครงสร้างไฟล์ | 1 |
| DOM | 2 |
| Events | 2 |
| Dynamic Table | 2 |
| Form และ JSON | 2 |
| GET | 2 |
| POST | 2 |
| PUT | 2 |
| DELETE | 2 |
| Error Handling and Testing | 1 |
| Customization | 1 |
| Reflection | 1 |
| รวม | 20 |

## 9. การเชื่อมโยงบทที่ 4 และข้อจำกัด
บทที่ 4 จะเปลี่ยนจาก JSONPlaceholder ไปเป็น Google Apps Script และ Google Sheets เพื่อจัดเก็บข้อมูลจริง ต้องปรับ API contract และ schema ให้ตรงกัน ไม่ใช่เพียงเปลี่ยน URL

ใบงานนี้ใช้เวลารวม 90 นาที (ลดช่วงเตรียมโครงการจาก 3 เป็น 2 นาที) ควรเตรียม Starter Code จากบทที่ 2 และทดสอบเครือข่ายก่อนสอน ตัวอย่างยังไม่ได้ทดสอบกับ Browser และ API จริง การทำงานพร้อมกันหลาย request ยังไม่ได้ออกแบบให้ปลอดภัยจาก race condition จึงให้ทดลองทีละรายการ ภาพและตัวอย่าง interactive ในคำตอบเดิมถูกแทนด้วยคำอธิบายและแผนภาพ Markdown

เอกสารอ้างอิง: https://jsonplaceholder.typicode.com/guide/ และ https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API
