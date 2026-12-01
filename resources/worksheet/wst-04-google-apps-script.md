# ใบงานที่ 4 — Google Apps Script และ Web API

## Workshop 04: Student Management System V4

ระดับ ม.4 | 90 นาที | HTML, Bootstrap, JavaScript, DOM, Fetch API

## 1. กรณีศึกษาและเป้าหมาย

พัฒนาระบบจัดการนักเรียนต่อจากใบงานที่ 3 โดยเปลี่ยน Fake API เป็น Google Apps Script และ Google Sheets เพื่อให้ข้อมูลคงอยู่หลัง Refresh หน้าเว็บ ระบบรองรับ CRUD การค้นหา จำนวนผู้เรียน คะแนนเฉลี่ย การตรวจสอบข้อมูล และการจัดการข้อผิดพลาด ใช้ข้อมูลสมมุติเท่านั้น

| Field | Type | Example |
|---|---|---|
| id | String | S001 |
| name | String | Anan |
| score | Number | 85 |

```mermaid
flowchart TD
 A[Frontend: HTML Bootstrap JavaScript DOM] -->|Fetch GET POST| B[Google Apps Script]
 B -->|JSON Response| A
 B -->|SpreadsheetApp CRUD| C[Google Sheets]
 C --> B
```

## 2. วัตถุประสงค์

อธิบาย Serverless และสถาปัตยกรรม Frontend–Backend–Database; อ่านและแปลงข้อมูลเป็น JSON; พัฒนา CRUD และ Validation; ออกแบบ API Contract; Deploy Web App; เชื่อมต่อ Fetch API; ทดสอบ Persistence และอธิบายข้อจำกัดด้านความปลอดภัย

## Phase 1 — Database Preparation

### Step 0 — เตรียมโครงการ (3 นาที)

คัดลอกโครงการบทที่ 3 เก็บต้นฉบับไว้ แล้วจัดโครงสร้างดังนี้

```text
student-management-v4/
  frontend/
    index.html
    style.css
    api.js
    app.js
  backend/
    Code.gs
  data/
    students.csv
  README.md
```

ใช้ VS Code, Live Server, Browser DevTools, Google Sheets และ Apps Script โดย Code.gs ในเครื่องเป็นสำเนาของโปรแกรมบน Google

### Step 1 — สร้าง Google Sheets (5 นาที)

สร้าง Spreadsheet ชื่อ SchoolDB เปลี่ยนชื่อ Sheet เป็น `data` และกรอกข้อมูลต่อไปนี้

| id | name | score |
|---|---|---:|
| S001 | Anan | 85 |
| S002 | Malee | 92 |
| S003 | Somchai | 76 |
| S004 | Narin | 88 |
| S005 | Suda | 95 |

Spreadsheet เปรียบเสมือน Database, Sheet คือ Table, Column คือ Field และ Row คือ Record โดย id เป็น Unique Identifier ที่โปรแกรมต้องตรวจสอบเอง Google Sheets ไม่ใช่ DBMS เต็มรูปแบบ ทดลองสร้าง Sheet `courses` เพื่อทำความเข้าใจแนวคิดหลายตาราง

### Step 2 — สร้าง Apps Script (4 นาที)

เลือก Extensions → Apps Script ตั้งชื่อ StudentManagementAPI แล้วเขียนใน Code.gs

```javascript
function helloWorld() {
    console.log('Hello Google Apps Script');
}
```

เลือกฟังก์ชัน helloWorld แล้ว Run ตรวจสอบ Execution Log โปรแกรมทำงานบน Server ของ Google ไม่ใช่ Browser จึงใช้ SpreadsheetApp แทน DOM API

## Phase 2 — Backend Programming

### Step 3 — เชื่อมต่อ Spreadsheet (4 นาที)

คัดลอก ID ระหว่าง `/d/` และ `/edit` ใน URL ของ Spreadsheet เพิ่มโค้ดต่อไปนี้ใน Code.gs

```javascript
const SPREADSHEET_ID = 'YOUR_SPREADSHEET_ID';
const SHEET_NAME = 'data';
function getSheet() {
    const sheet = SpreadsheetApp.openById(SPREADSHEET_ID)
        .getSheetByName(SHEET_NAME);
    if (!sheet) throw new Error('Sheet not found');
    return sheet;
}
function testConnection() {
    const sheet = getSheet();
    console.log(sheet.getName());
    console.log(sheet.getLastRow());
}
```

Run testConnection และอนุญาตสิทธิ์ที่จำเป็น ผลที่คาดหวัง: data และ 6 ทดลองเปลี่ยนชื่อ Sheet ให้ผิดแล้วคืนค่าเดิม

### Step 4 — อ่านข้อมูล (5 นาที)

```javascript
function testReadData() {
    const rows = getSheet().getDataRange().getValues();
    console.log(rows);
    console.log(rows[2][1]);
    console.log(rows[2][2]);
}
```

getValues คืน Array สองมิติ เริ่ม index ที่ 0 โดย rows[0] เป็น Header; rows[2][1] คือ Malee และ rows[2][2] คือ 92 ทดลองอ่านข้อมูลคนอื่น

### Step 5 — แปลง Array เป็น Objects (5 นาที)

```javascript
function getStudents() {
    const rows = getSheet().getDataRange().getValues();
    const students = [];
    for (let i = 1; i < rows.length; i++) {
        if (rows[i][0] === '') continue;
        students.push({
            id: String(rows[i][0]),
            name: String(rows[i][1]),
            score: Number(rows[i][2])
        });
    }
    return students;
}
function testStudents() {
    console.log(JSON.stringify(getStudents(), null, 2));
}
```

เริ่ม i=1 เพื่อข้าม Header ผลลัพธ์เป็น Array of Objects เช่น `[{"id":"S001","name":"Anan","score":85}]` ซึ่งเหมาะสำหรับส่งผ่าน API

### Step 6 — Create (5 นาที)

```javascript
function findStudentRow(id) {
    const rows = getSheet().getDataRange().getValues();
    for (let i = 1; i < rows.length; i++) {
        if (String(rows[i][0]) === String(id)) return i + 1;
    }
    return -1;
}
function createStudent(student) {
    if (findStudentRow(student.id) !== -1)
        throw new Error('Student ID already exists');
    getSheet().appendRow([student.id, student.name, student.score]);
    return student;
}
function testCreate() {
    console.log(createStudent({id:'S006', name:'Kanda', score:89}));
}
```

Run testCreate ตรวจสอบแถวใหม่ แล้ว Run ซ้ำ ต้องถูกปฏิเสธเพราะ ID ซ้ำ หมายเลขแถวของ Sheet เริ่มที่ 1 จึงคืน i+1

### Step 7 — Update (5 นาที)

```javascript
function updateStudent(student) {
    const row = findStudentRow(student.id);
    if (row === -1) throw new Error('Student not found');
    getSheet().getRange(row, 2, 1, 2)
        .setValues([[student.name, student.score]]);
    return student;
}
function testUpdate() {
    console.log(updateStudent({id:'S002', name:'Malee', score:98}));
}
```

getRange(row,2,1,2) เลือกหนึ่งแถว สองคอลัมน์ เริ่มที่ B ตรวจสอบคะแนน S002 เปลี่ยนจาก 92 เป็น 98 ทดลอง ID S999 ต้องเกิด Error

### Step 8 — Delete (4 นาที)

```javascript
function deleteStudent(id) {
    const row = findStudentRow(id);
    if (row === -1) throw new Error('Student not found');
    getSheet().deleteRow(row);
    return {id};
}
function testDelete() {
    console.log(deleteStudent('S006'));
}
```

ตรวจสอบว่า S006 หายไป สรุป CRUD: Create=appendRow, Read=getValues, Update=setValues, Delete=deleteRow

## Phase 3 — Web API Development

### Step 9 — Backend Validation (5 นาที)

```javascript
function validateStudent(data) {
    const id = String(data.id ?? '').trim();
    const name = String(data.name ?? '').trim();
    const score = Number(data.score);
    if (!/^S[0-9]{3,6}$/.test(id)) throw new Error('Invalid Student ID');
    if (!name || name.length > 100 || /^[=+\-@]/.test(name))
        throw new Error('Invalid Student Name');
    if (data.score == null || String(data.score).trim() === '' ||
        !Number.isFinite(score) || score < 0 || score > 100)
        throw new Error('Score must be 0-100');
    return {id, name, score};
}
function testValidation() {
    console.log(validateStudent({id:'S007', name:'Kanda', score:150}));
}
```

ทดลองคะแนน 150, -1, ชื่อว่าง และ ID ผิดรูปแบบ Backend ต้องตรวจสอบแม้ผู้ใช้ข้าม HTML Form Validation การปฏิเสธชื่อที่ขึ้นต้นด้วยอักขระสูตรช่วยลดความเสี่ยง Formula Injection

### Step 10 — API Contract และ GET (5 นาที)

| Action | Method | Parameters |
|---|---|---|
| list | GET | action |
| get | GET | action,id |
| create | POST | action,id,name,score |
| update | POST | action,id,name,score |
| delete | POST | action,id |

ใช้ Action-based API เพราะ Apps Script Web App มี doGet และ doPost

```javascript
function jsonResponse(data) {
    return ContentService.createTextOutput(JSON.stringify(data))
        .setMimeType(ContentService.MimeType.JSON);
}
function getStudentById(id) {
    const student = getStudents().find(s => s.id === String(id));
    if (!student) throw new Error('Student not found');
    return student;
}
function doGet(e) {
    try {
        const params = e?.parameter || {};
        const action = params.action || 'list';
        let data;
        if (action === 'list') data = getStudents();
        else if (action === 'get') data = getStudentById(params.id);
        else throw new Error('Invalid action');
        return jsonResponse({success:true,message:'Data loaded',data});
    } catch (error) {
        return jsonResponse({success:false,message:error.message,data:null});
    }
}
```

ตัวอย่าง Response: `{"success":true,"message":"Data loaded","data":[{"id":"S001","name":"Anan","score":85}]}`

### Step 11 — POST และ Error Handling (7 นาที)

```javascript
function doPost(e) {
    const lock = LockService.getScriptLock();
    try {
        lock.waitLock(10000);
        const body = JSON.parse(e.postData.contents);
        let result;
        switch (body.action) {
            case 'create':
                result = createStudent(validateStudent(body)); break;
            case 'update':
                result = updateStudent(validateStudent(body)); break;
            case 'delete': {
                const id = String(body.id ?? '').trim();
                if (!/^S[0-9]{3,6}$/.test(id)) throw new Error('Invalid Student ID');
                result = deleteStudent(id); break;
            }
            default: throw new Error('Invalid action');
        }
        SpreadsheetApp.flush();
        return jsonResponse({success:true,message:'Operation completed',data:result});
    } catch (error) {
        return jsonResponse({success:false,message:error.message,data:null});
    } finally {
        if (lock.hasLock()) lock.releaseLock();
    }
}
```

JSON.parse แปลง Request Body เป็น Object; switch เลือก CRUD; try/catch จัดการข้อผิดพลาด; LockService ลดปัญหาการเขียนพร้อมกันผ่าน Script; flush นำการเปลี่ยนแปลงที่ค้างไปใช้; finally คืน Lock

## Phase 4 — Deployment and Integration

### Step 12 — Deploy Web App (7 นาที)

1. Deploy → New deployment → Web app
2. Description: Student Management API; Execute as: Me
3. Who has access: Anyone เฉพาะข้อมูลสมมุติและเมื่อบัญชีอนุญาต
4. Deploy และอนุญาตสิทธิ์ที่จำเป็น
5. คัดลอก URL ลงท้าย `/exec`

ทดสอบ URL ด้วย `?action=list`, `?action=get&id=S001`, `?action=get&id=S999`, `?action=unknown` ตรวจสอบ JSON และ success หลังแก้โค้ดให้เลือก Manage deployments → Edit → New version → Deploy

### Step 13 — เชื่อมต่อ Fetch API (7 นาที)

แทนที่ frontend/api.js ด้วยโค้ดต่อไปนี้

```javascript
const API_URL = 'YOUR_GOOGLE_APPS_SCRIPT_WEB_APP_URL';
async function requestAPI(url, options = {}) {
    const response = await fetch(url, options);
    if (!response.ok) throw new Error('HTTP Error: ' + response.status);
    const result = await response.json();
    if (!result.success) throw new Error(result.message);
    return result.data;
}
async function getStudents() {
    return requestAPI(`${API_URL}?action=list`);
}
async function getStudentById(id) {
    return requestAPI(`${API_URL}?action=get&id=${encodeURIComponent(id)}`);
}
async function postAPI(action, data) {
    return requestAPI(API_URL, {
        method:'POST',
        headers:{'Content-Type':'text/plain;charset=UTF-8'},
        body:JSON.stringify({...data, action})
    });
}
async function createStudent(student) { return postAPI('create', student); }
async function updateStudent(id, student) { return postAPI('update', {...student,id}); }
async function deleteStudentAPI(id) { return postAPI('delete', {id}); }
```

text/plain ช่วยหลีกเลี่ยง CORS preflight สำหรับ request นี้ แต่ไม่รับประกันว่า Deployment จะอนุญาตให้ Browser อ่าน Response ทดสอบใน Console: `getStudents().then(console.log).catch(console.error)`

### Step 14 — เชื่อมต่อ DOM และ CRUD (9 นาที)

#### 14.1 HTML

ปรับ UI เดิมให้มีองค์ประกอบต่อไปนี้โดยไม่สร้าง ID ซ้ำ ลบคอลัมน์ classroom หากยังมีจากบทก่อนหน้า

```html
<div id="messageBox" role="status" aria-live="polite"></div>
<p>Total Students: <span id="totalStudents">0</span></p>
<p>Average Score: <span id="averageScore">0.00</span></p>
<form id="studentForm">
  <label for="studentId" class="form-label">Student ID</label>
  <input id="studentId" class="form-control" pattern="S[0-9]{3,6}" required>
  <label for="studentName" class="form-label">Student Name</label>
  <input id="studentName" class="form-control" maxlength="100" required>
  <label for="score" class="form-label">Score</label>
  <input id="score" type="number" class="form-control" min="0" max="100" step="any" required>
  <button id="saveButton" type="submit" class="btn btn-primary">Save Student</button>
  <button type="reset" class="btn btn-secondary">Clear</button>
</form>
<input id="searchInput" class="form-control mb-3" placeholder="Search students" aria-label="Search students">
<button id="loadButton" type="button" class="btn btn-outline-primary">Reload Data</button>
<div class="table-responsive">
  <table class="table table-striped">
    <thead><tr><th>ID</th><th>Name</th><th>Score</th><th>Actions</th></tr></thead>
    <tbody id="studentTable"></tbody>
  </table>
</div>
<!-- วางก่อนปิด body -->
<script src="api.js"></script>
<script src="app.js"></script>
```

#### 14.2 State และข้อความ

แทนที่ app.js เดิม แล้วเพิ่มแต่ละส่วนตามลำดับ

```javascript
let students = [];
let editingId = null;
let busy = false;
const form = document.getElementById('studentForm');
function showMessage(message, type) {
    const box = document.getElementById('messageBox');
    box.className = 'alert alert-' + type;
    box.textContent = message;
}
```

#### 14.3 อ่าน Form

```javascript
function readForm() {
    return {
        id:document.getElementById('studentId').value.trim(),
        name:document.getElementById('studentName').value.trim(),
        score:Number(document.getElementById('score').value)
    };
}
```

#### 14.4 Dynamic Table

```javascript
function renderTable(data) {
    const tbody = document.getElementById('studentTable');
    tbody.replaceChildren();
    data.forEach(student => {
        const row = document.createElement('tr');
        [student.id, student.name, student.score].forEach(value => {
            const cell = document.createElement('td');
            cell.textContent = value;
            row.appendChild(cell);
        });
        const actions = document.createElement('td');
        const editButton = document.createElement('button');
        editButton.type = 'button';
        editButton.textContent = 'Edit';
        editButton.className = 'btn btn-warning btn-sm me-2';
        editButton.onclick = () => editStudent(student.id);
        const deleteButton = document.createElement('button');
        deleteButton.type = 'button';
        deleteButton.textContent = 'Delete';
        deleteButton.className = 'btn btn-danger btn-sm';
        deleteButton.onclick = () => removeStudent(student.id);
        actions.append(editButton, deleteButton);
        row.appendChild(actions);
        tbody.appendChild(row);
    });
}
```

ใช้ textContent เพื่อแสดงข้อมูลเป็นข้อความแทนการแทรก HTML ที่ไม่ได้ตรวจสอบ

#### 14.5 Dashboard และ Search

```javascript
function updateDashboard() {
    const total = students.length;
    const sum = students.reduce((acc,s) => acc + s.score, 0);
    document.getElementById('totalStudents').textContent = total;
    document.getElementById('averageScore').textContent = (total ? sum/total : 0).toFixed(2);
}
function searchStudents() {
    const keyword = document.getElementById('searchInput').value.trim().toLowerCase();
    renderTable(students.filter(s => s.id.toLowerCase().includes(keyword) || s.name.toLowerCase().includes(keyword)));
}
function refreshUI() { updateDashboard(); searchStudents(); }
```

#### 14.6 โหลดข้อมูลจริง

```javascript
async function loadStudents() {
    students = await getStudents();
    refreshUI();
}
```

#### 14.7 บันทึกและแก้ไข

```javascript
form.addEventListener('submit', async event => {
    event.preventDefault();
    if (busy) return;
    const student = readForm();
    const button = document.getElementById('saveButton');
    busy = true;
    button.disabled = true;
    try {
        if (editingId === null) await createStudent(student);
        else await updateStudent(editingId, student);
        form.reset();
        try {
            await loadStudents();
            showMessage('Student saved successfully','success');
        } catch (error) { showMessage('Saved, but reload failed','warning'); }
    } catch (error) { showMessage(error.message,'danger'); }
    finally { busy = false; button.disabled = false; }
});
```

#### 14.8 Edit Mode และ Reset

```javascript
function editStudent(id) {
    if (busy) return;
    const student = students.find(s => s.id === id);
    if (!student) return;
    editingId = id;
    const idInput = document.getElementById('studentId');
    idInput.value = student.id;
    idInput.readOnly = true;
    document.getElementById('studentName').value = student.name;
    document.getElementById('score').value = student.score;
    document.getElementById('saveButton').textContent = 'Update Student';
}
form.addEventListener('reset', () => {
    editingId = null;
    document.getElementById('studentId').readOnly = false;
    document.getElementById('saveButton').textContent = 'Save Student';
});
```

#### 14.9 Delete

```javascript
async function removeStudent(id) {
    if (busy || !confirm('Delete student ' + id + '?')) return;
    busy = true;
    try {
        await deleteStudentAPI(id);
        if (editingId === id) form.reset();
        try {
            await loadStudents();
            showMessage('Student deleted','success');
        } catch (error) { showMessage('Deleted, but reload failed','warning'); }
    } catch (error) { showMessage(error.message,'danger'); }
    finally { busy = false; }
}
```

#### 14.10 เริ่มต้นระบบ

```javascript
document.getElementById('searchInput').addEventListener('input', searchStudents);
async function initialize() {
    if (busy) return;
    busy = true;
    try {
        await loadStudents();
        showMessage('Students loaded','success');
    } catch (error) { showMessage(error.message,'danger'); }
    finally { busy = false; }
}
document.getElementById('loadButton').addEventListener('click', initialize);
initialize();
```

ลำดับการทำงาน: Submit → Read Form → POST → Google Sheets → JSON Response → GET list → Refresh DOM

## Phase 5 — Testing and Customization

### Step 15 — End-to-End Testing (6 นาที)

| Test | Expected result | Pass/Fail |
|---|---|---|
| TC01 Read | โหลดข้อมูลจาก Sheet | |
| TC02 Create S006 Kanda 89 | มีแถวใหม่ | |
| TC03 Duplicate ID | ปฏิเสธ ID ซ้ำ | |
| TC04 Update S006 เป็น 95 | คะแนนเปลี่ยน | |
| TC05 Search | พบ S006 หรือ Kanda | |
| TC06 Refresh | ยังพบ S006 | |
| TC07 Delete | S006 หายจาก Sheet | |
| TC08 Invalid score | ปฏิเสธ 120 และ -1 | |
| TC09 Empty name | ปฏิเสธชื่อว่าง | |
| TC10 Unknown ID | GET S999 คืน success:false | |
| TC11 Network error | แสดงข้อความเมื่อ URL ผิด | |
| TC12 Final reload | ไม่พบ S006 | |

ทดสอบ TC08–09 ที่ Backend โดยตรงด้วย ตรวจสอบ DevTools Network: URL, Method, Payload, JSON Response, success, Redirect และ GET หลังการบันทึก หากการตอบกลับล้มเหลวอาจยังมีการบันทึกสำเร็จแล้ว ให้ตรวจสอบ Sheet ก่อนลองซ้ำ

### Step 16 — Customization และ Security (4 นาที)

เลือกอย่างน้อยหนึ่งงาน: เพิ่มคะแนนสูงสุด, กรองคะแนนตั้งแต่ 80, เรียงคะแนนมากไปน้อย หรือกำหนดคะแนนจำนวนเต็มทั้ง Frontend และ Backend

ตัวอย่างเพิ่ม `<h2 id="highestScore">0</h2>` ใน Dashboard และเพิ่มใน updateDashboard:

```javascript
const highest = students.length ? Math.max(...students.map(s => s.score)) : 0;
document.getElementById('highestScore').textContent = highest;
```

| ความเสี่ยง | แนวทางจัดการ |
|---|---|
| Public API | Authentication และจำกัดสิทธิ์ |
| Unauthorized access | Authorization |
| Invalid data | Backend Validation |
| Duplicate ID | ตรวจสอบ ID ซ้ำ |
| Concurrent write | LockService |
| Formula injection | ตรวจสอบข้อความก่อนบันทึก |
| XSS | textContent |
| Personal data | ใช้ข้อมูลสมมุติเท่านั้น |

ระบบนี้ไม่มี Authentication/Authorization ไม่เหมาะกับข้อมูลนักเรียนจริง ยกเลิก Deployment สาธารณะเมื่อจบกิจกรรม

## 3. Content Mapping

| เนื้อหา | Step |
|---|---|
| Backend and Serverless | 0,2,12 |
| Google Sheets as Database | 1 |
| Apps Script Fundamentals | 2–3 |
| Reading Data and JSON | 4–5,10 |
| CRUD | 6–8,10 |
| API Design and Implementation | 9–11 |
| Deployment | 12 |
| Frontend Integration | 13–14 |
| Testing, Security, Limitations | 15–16 |
| System Workflow | 11,14–15 |

## 4. แผนเวลา

| Phase | นาที | สะสม |
|---|---:|---:|
| Database Preparation | 12 | 12 |
| Backend Programming | 28 | 40 |
| Web API Development | 17 | 57 |
| Deployment and Integration | 23 | 80 |
| Testing and Customization | 10 | 90 |
| รวม | 90 | |

## 5. Reflection Questions

1. Fake API ต่างจาก Backend จริงอย่างไร?
2. Serverless Computing คืออะไร?
3. Google Sheets เปรียบเทียบกับฐานข้อมูลอย่างไร?
4. Apps Script ทำงานที่ใด?
5. เหตุใดใช้ openById?
6. getValues คืนข้อมูลรูปแบบใด?
7. เหตุใดข้าม Header?
8. Array of Objects มีข้อดีอย่างไร?
9. CRUD ประกอบด้วยอะไร?
10. เหตุใดตรวจสอบ ID ซ้ำ?
11. doGet และ doPost ต่างกันอย่างไร?
12. เหตุใด Update และ Delete ใช้ POST?
13. JSON.parse ต่างจาก JSON.stringify อย่างไร?
14. Backend Validation สำคัญอย่างไร?
15. LockService ช่วยอะไร?
16. Deploy มีวัตถุประสงค์อะไร?
17. Persistence Test พิสูจน์อะไร?
18. เหตุใดไม่ควรใช้ Public API กับข้อมูลจริง?
19. Sheets มีข้อจำกัดเทียบกับ DBMS อย่างไร?
20. หากเปลี่ยน Backend เป็น FastAPI ต้องปรับส่วนใด?

## 6. Deliverables

ส่ง `wst-04-studentid.zip` ประกอบด้วย frontend/index.html, style.css, app.js, api.js; backend/Code.gs; data/students.csv; report/frontend.png, google-sheets.png, api-response.png, persistence-test.png, test-results.md, reflection.md และ README.md ไม่เผยแพร่ URL ที่ยังเปิดให้แก้ไขข้อมูลใน Repository สาธารณะ

## 7. Assessment Rubric

| รายการ | คะแนน |
|---|---:|
| Google Sheets และ Schema | 2 |
| การเชื่อมต่อและอ่านข้อมูล | 2 |
| JSON Transformation | 2 |
| CRUD | 4 |
| API Contract และ Entry Points | 2 |
| Validation และ Error Handling | 2 |
| Deployment | 1 |
| Frontend Integration | 2 |
| Persistence Testing | 1 |
| Customization | 1 |
| Reflection และ Security | 1 |
| รวม | 20 |

## 8. ข้อเสนอแนะผู้สอน

ใช้ Scaffolded Live Coding: ให้นักเรียนสร้าง Sheet และ Script เอง เขียน getSheet/getStudents และ CRUD พร้อมผู้สอน เตรียม Template สำหรับ Validation, doPost และ app.js ล่วงหน้า เนื่องจาก 90 นาทีมีความหนาแน่นสูง ตรวจสอบสิทธิ์ Workspace, Deployment, CORS และการเชื่อมต่อจริงก่อนสอน โปรแกรมในเอกสารยังไม่ได้ทดสอบกับ Google Apps Script จริง ใช้ Schema สามฟิลด์ตามใบงานบทที่ 4 และปรับ UI เดิมให้สอดคล้องกัน

ผลลัพธ์หลักสูตร: M1 Static Web → M2 Responsive UI → M3 Interactive Web/Fake JSON → M4 Persistent Full-stack Prototype

เอกสารอ้างอิงเพิ่มเติม: https://developers.google.com/apps-script/guides/web และ https://developers.google.com/apps-script/reference/spreadsheet
