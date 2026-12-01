# ใบงานที่ 5 — Full Stack Web Application
## School Stationery Shop Management System

ชื่อ–สกุล ................................ รหัสนักเรียน ................ วันที่ ................

**ระดับ:** ม.5 | **เวลา:** 60 นาที (กิจกรรมหลัก) | **เทคโนโลยี:** Bootstrap 5, JavaScript Fetch API, Python FastAPI, SQLite

## 1. วัตถุประสงค์และกรณีศึกษา

ร้านค้าอุปกรณ์การเรียนต้องการระบบแสดง เพิ่ม แก้ไข ลบ ค้นหา และกรองสินค้า พร้อมสรุปจำนวนและมูลค่าสินค้าคงเหลือ ผู้เรียนใช้ Backend จากใบงานที่ 4 โดยไม่ต้องเขียน Backend ใหม่ และไม่ใช้ Google Apps Script

เมื่อจบใบงาน ผู้เรียนสามารถอธิบาย Full Stack Architecture, ใช้ Bootstrap สร้าง UI, ส่ง HTTP Request ด้วย Fetch API, จัดการ JSON และ DOM, ทำ CRUD, ตรวจสอบข้อผิดพลาด และทดสอบการบันทึกข้อมูลจริงได้

```text
Browser (HTML + Bootstrap + JavaScript)
          ↕ HTTP / JSON
FastAPI (Python)
          ↕ SQL
SQLite (database.db)
```

## 2. วิธีใช้ใบงาน

- **คัดลอก:** นำโค้ดในกรอบไปวางในไฟล์ที่ระบุเท่านั้น
- **เพิ่ม:** เก็บโค้ดเดิมไว้ แล้วเพิ่มโค้ดใหม่ตามตำแหน่งที่กำหนด
- **แทนที่:** ลบเฉพาะฟังก์ชันหรือส่วนที่ระบุ แล้ววางโค้ดใหม่ ห้ามประกาศซ้ำ
- **ทดสอบ:** บันทึกไฟล์ (Ctrl+S หรือ Cmd+S) แล้ว Refresh Browser ทุกครั้ง
- **Checkpoint:** ตรวจสอบผลก่อนทำขั้นตอนถัดไป

## Step 1 — เตรียม Backend (5 นาที)

ใช้ Data Dictionary จากใบงานที่ 4

```text
Product(pid, name, price, stock, catid)
Category(catid, cat_name)
```

`pid` และ `Category.catid` เป็น Primary Key; `Product.catid` เป็น Foreign Key

| Method | Endpoint | ผลสำเร็จ |
|---|---|---|
| GET | /products | 200, JSON Array |
| GET | /products/{id} | 200, JSON Object |
| POST | /products | 201, JSON Object |
| PUT | /products/{id} | 200, JSON Object |
| DELETE | /products/{id} | 204, ไม่มี body |
| GET | /categories | 200, JSON Array |

**คัดลอกลง Terminal 1** (เปิดจากโฟลเดอร์ project และใช้ Python environment จากใบงานที่ 4)

```bash
cd backend
python -m uvicorn main:app --reload
```

เปิด http://127.0.0.1:8000/docs แล้วทดสอบ GET /products และ GET /categories หากใช้ macOS/Linux ที่ไม่มีคำสั่ง python ให้ใช้ python3 หรือ Python ใน virtual environment

```text
product-management/
├── backend/
│   ├── main.py
│   ├── requirements.txt
│   └── database.db
└── frontend/
    ├── index.html
    └── app.js
```

**Checkpoint:** Backend ทำงานได้ จำนวนสินค้า ........ จำนวนประเภท ........

## Step 2 — สร้างหน้าเว็บ Bootstrap (7 นาที)

Bootstrap ช่วยจัด Layout, Form, Button, Card และ Table โดยไม่ต้องเขียน CSS จำนวนมาก

**คัดลอกทั้งหมด → `frontend/index.html`** (แทนที่ไฟล์เดิมหากมี)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>School Stationery Shop</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light">
  <nav class="navbar navbar-dark bg-primary">
    <div class="container">
      <span class="navbar-brand">School Stationery Shop</span>
    </div>
  </nav>
  <main class="container py-4">
    <h2>Product Management</h2>
    <div id="message" role="status"></div>
    <!-- Dashboard -->
    <!-- Product Form -->
    <!-- Search and Filter -->
    <!-- Product Table -->
  </main>
  <script src="app.js"></script>
</body>
</html>
```

**คัดลอกทั้งหมด → `frontend/app.js`**

```javascript
console.log("Application started");
```

**คัดลอกลง Terminal 2** (เปิดจากโฟลเดอร์ project โดยไม่ปิด Terminal 1)

```bash
cd frontend
python -m http.server 5500 --bind 127.0.0.1
```

เปิด http://127.0.0.1:5500

**Checkpoint:** เห็น Navbar สีน้ำเงินและหัวข้อ Product Management

## Step 3 — อ่านข้อมูลและแสดงตาราง (7 นาที)

Fetch API ส่ง GET Request; `await` รอผลใน async function; `response.json()` แปลง JSON เป็นข้อมูล JavaScript

**แทนที่ทั้งหมด → `app.js`**

```javascript
const API_URL = "http://127.0.0.1:8000";
let products = [];
let categories = [];

async function loadProducts() {
  const response = await fetch(API_URL + "/products");
  if (!response.ok) throw new Error("HTTP " + response.status);
  products = await response.json();
  console.log(products);
}

loadProducts();
```

เปิด Developer Tools > Console ตรวจสอบ JSON Array

**เพิ่ม → `index.html` แทนที่ `<!-- Product Table -->`**

```html
<div class="card shadow-sm">
  <div class="card-header">Product List</div>
  <div class="card-body table-responsive">
    <table class="table table-striped align-middle">
      <thead class="table-dark">
        <tr><th>ID</th><th>Name</th><th>Price</th><th>Stock</th><th>Category</th><th>Action</th></tr>
      </thead>
      <tbody id="productTable"></tbody>
    </table>
  </div>
</div>
```

**เพิ่ม → `app.js` ก่อน `loadProducts();`**

```javascript
function renderProducts(items) {
  const table = document.getElementById("productTable");
  table.innerHTML = "";
  items.forEach(product => {
    const row = table.insertRow();
    row.insertCell().textContent = product.pid;
    row.insertCell().textContent = product.name;
    row.insertCell().textContent = product.price;
    row.insertCell().textContent = product.stock;
    row.insertCell().textContent = product.catid;
    row.insertCell();
  });
}
```

**แทนที่เฉพาะ `console.log(products);` ใน `loadProducts()`**

```javascript
renderProducts(products);
```

**Checkpoint:** ตารางแสดงข้อมูลจริงจาก Backend ไม่ใช่ข้อมูลที่เขียนคงที่ใน HTML

## Step 4 — สร้าง Form และ Dynamic Dropdown (6 นาที)

Form รับข้อมูลจากผู้ใช้ ส่วน Dropdown โหลด Category จากฐานข้อมูลเพื่อให้เลือก Foreign Key ที่ถูกต้อง

**เพิ่ม → `index.html` แทนที่ `<!-- Product Form -->`**

```html
<div class="card shadow-sm mb-4">
  <div class="card-header">Product Form</div>
  <div class="card-body">
    <form id="productForm">
      <input type="hidden" id="pid">
      <div class="row g-3">
        <div class="col-md-6">
          <label for="name" class="form-label">Product Name</label>
          <input id="name" class="form-control" required>
        </div>
        <div class="col-md-3">
          <label for="price" class="form-label">Price (THB)</label>
          <input id="price" type="number" min="0" step="0.01" class="form-control" required>
        </div>
        <div class="col-md-3">
          <label for="stock" class="form-label">Stock</label>
          <input id="stock" type="number" min="0" step="1" class="form-control" required>
        </div>
        <div class="col-md-6">
          <label for="catid" class="form-label">Category</label>
          <select id="catid" class="form-select" required></select>
        </div>
      </div>
      <div class="mt-3">
        <button id="saveButton" type="submit" class="btn btn-primary">Add Product</button>
        <button id="clearButton" type="button" class="btn btn-secondary">Clear</button>
      </div>
    </form>
  </div>
</div>
```

**เพิ่ม → `app.js` ก่อนคำสั่ง `loadProducts();` ท้ายไฟล์**

```javascript
async function loadCategories() {
  const response = await fetch(API_URL + "/categories");
  if (!response.ok) throw new Error("HTTP " + response.status);
  categories = await response.json();
  const select = document.getElementById("catid");
  select.innerHTML = '<option value="">Select category</option>';
  categories.forEach(category => {
    const option = document.createElement("option");
    option.value = category.catid;
    option.textContent = category.cat_name;
    select.appendChild(option);
  });
}

function getCategoryName(catid) {
  const category = categories.find(c => c.catid === catid);
  return category ? category.cat_name : "Unknown";
}
```

**แทนที่ใน `renderProducts()`** บรรทัด `row.insertCell().textContent = product.catid;` ด้วย

```javascript
row.insertCell().textContent = getCategoryName(product.catid);
```

**แทนที่คำสั่ง `loadProducts();` ท้ายไฟล์** ด้วย

```javascript
async function initialize() {
  await loadCategories();
  await loadProducts();
}
initialize();
```

**Checkpoint:** Dropdown มีชื่อประเภทสินค้า และตารางแสดงชื่อประเภทแทนรหัส

## Step 5 — เพิ่มสินค้า (Create / POST) (6 นาที)

ข้อมูลจาก Input เป็น String จึงแปลงตัวเลขด้วย Number() และแปลง Object เป็น JSON ด้วย JSON.stringify()

**เพิ่ม → `app.js` ก่อน `initialize();` ท้ายไฟล์**

```javascript
function getFormData() {
  return {
    name: document.getElementById("name").value.trim(),
    price: Number(document.getElementById("price").value),
    stock: Number(document.getElementById("stock").value),
    catid: Number(document.getElementById("catid").value)
  };
}

async function createProduct(product) {
  const response = await fetch(API_URL + "/products", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(product)
  });
  if (!response.ok) throw new Error("HTTP " + response.status);
  return await response.json();
}

document.getElementById("productForm").addEventListener("submit", async event => {
  event.preventDefault();
  try {
    await createProduct(getFormData());
    event.target.reset();
    await loadProducts();
  } catch (error) {
    alert(error.message);
  }
});
```

`preventDefault()` ป้องกันการส่ง Form แบบปกติและ Refresh หน้าเว็บ

**ทดลอง:** เพิ่ม Calculator ราคา 150 จำนวน 20 ประเภท Accessories (หรือประเภทที่มีจริง)

**Checkpoint:** Calculator ปรากฏในตาราง จด pid จริง ........ และ HTTP Status ........ (คาดหวัง 201)

## Step 6 — แก้ไขสินค้า (Update / PUT) (6 นาที)

ใช้ Form เดิม โดย Hidden Input `pid` ว่างหมายถึง Create และมีค่าหมายถึง Update

**แทนที่คำสั่ง `row.insertCell();` บรรทัดสุดท้ายใน `renderProducts()`**

```javascript
const actionCell = row.insertCell();
const editButton = document.createElement("button");
editButton.textContent = "Edit";
editButton.className = "btn btn-warning btn-sm me-2";
editButton.addEventListener("click", () => editProduct(product.pid));
actionCell.appendChild(editButton);
```

**เพิ่ม → `app.js` ก่อน `initialize();`**

```javascript
async function editProduct(id) {
  try {
    const response = await fetch(API_URL + "/products/" + id);
    if (!response.ok) throw new Error("HTTP " + response.status);
    const product = await response.json();
    for (const field of ["pid", "name", "price", "stock", "catid"]) {
      document.getElementById(field).value = product[field];
    }
    document.getElementById("saveButton").textContent = "Update Product";
  } catch (error) {
    alert(error.message);
  }
}

async function updateProduct(id, product) {
  const response = await fetch(API_URL + "/products/" + id, {
    method: "PUT",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(product)
  });
  if (!response.ok) throw new Error("HTTP " + response.status);
  return await response.json();
}

function clearForm() {
  document.getElementById("productForm").reset();
  document.getElementById("pid").value = "";
  document.getElementById("saveButton").textContent = "Add Product";
}
document.getElementById("clearButton").addEventListener("click", clearForm);
```

**แทนที่ Submit Event เดิมจาก Step 5 ทั้งชุด** (ห้ามเพิ่ม Event ซ้ำ)

```javascript
document.getElementById("productForm").addEventListener("submit", async event => {
  event.preventDefault();
  const id = document.getElementById("pid").value;
  try {
    if (id) await updateProduct(id, getFormData());
    else await createProduct(getFormData());
    clearForm();
    await loadProducts();
  } catch (error) {
    alert(error.message);
  }
});
```

**ทดลอง:** กด Edit ที่ Calculator เปลี่ยนราคาเป็น 180 และจำนวนเป็น 30 แล้วกด Update Product

**Checkpoint:** ข้อมูลเปลี่ยน แต่ pid เดิม จำนวนรายการไม่เพิ่ม

## Step 7 — ลบสินค้า (Delete / DELETE) (4 นาที)

**เพิ่มใน `renderProducts()` ต่อจาก `actionCell.appendChild(editButton);`**

```javascript
const deleteButton = document.createElement("button");
deleteButton.textContent = "Delete";
deleteButton.className = "btn btn-danger btn-sm";
deleteButton.addEventListener("click", () => deleteProduct(product.pid));
actionCell.appendChild(deleteButton);
```

**เพิ่ม → `app.js` ก่อน `initialize();`**

```javascript
async function deleteProduct(id) {
  if (!confirm("Delete this product?")) return;
  try {
    const response = await fetch(API_URL + "/products/" + id, {
      method: "DELETE"
    });
    if (!response.ok) throw new Error("HTTP " + response.status);
    if (document.getElementById("pid").value === String(id)) clearForm();
    await loadProducts();
  } catch (error) {
    alert(error.message);
  }
}
```

DELETE สำเร็จส่ง 204 ไม่มี Response Body จึงไม่เรียก response.json()

**ทดลอง:** กด Delete ที่ Calculator แล้ว Cancel ก่อน จากนั้นกด Delete และ OK

**Checkpoint:** Cancel ไม่เปลี่ยนข้อมูล; OK ลบสินค้าออกจริง

## Step 8 — API Helper, Validation และ Error Handling (5 นาที)

ลดโค้ดซ้ำด้วยฟังก์ชันกลาง ตรวจสอบ HTTP Status และแสดง Bootstrap Alert

**เพิ่ม → `app.js` ก่อน `initialize();`**

```javascript
async function apiRequest(path, options = {}) {
  const response = await fetch(API_URL + path, options);
  if (!response.ok) throw new Error("HTTP Error: " + response.status);
  if (response.status === 204) return null;
  return await response.json();
}

function showMessage(message, type = "success") {
  const element = document.getElementById("message");
  element.className = "alert alert-" + type;
  element.textContent = message;
}
```

**แทนที่ฟังก์ชัน `loadProducts`, `createProduct`, `updateProduct` เดิมทีละฟังก์ชัน**

```javascript
async function loadProducts() {
  products = await apiRequest("/products");
  renderProducts(products);
}

async function createProduct(product) {
  return apiRequest("/products", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(product)
  });
}

async function updateProduct(id, product) {
  return apiRequest("/products/" + id, {
    method: "PUT",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(product)
  });
}
```

**แทนที่สามบรรทัดแรกภายใน `loadCategories()`** (ตั้งแต่ const response ถึง categories = ...) ด้วย

```javascript
categories = await apiRequest("/categories");
```

**แทนที่สามบรรทัดแรกภายใน try ของ `editProduct()`** (ตั้งแต่ const response ถึง const product) ด้วย

```javascript
const product = await apiRequest("/products/" + id);
```

และเปลี่ยน `alert(error.message);` ในฟังก์ชันนี้เป็น `showMessage(error.message, "danger");`

**แทนที่ฟังก์ชัน `deleteProduct()` ทั้งหมด**

```javascript
async function deleteProduct(id) {
  if (!confirm("Delete this product?")) return;
  try {
    await apiRequest("/products/" + id, { method: "DELETE" });
    if (document.getElementById("pid").value === String(id)) clearForm();
    try {
      await loadProducts();
      showMessage("Product deleted successfully");
    } catch (error) {
      showMessage("Deleted, but cannot reload list", "warning");
    }
  } catch (error) {
    showMessage(error.message, "danger");
  }
}
```

**แทนที่ Submit Event เดิมทั้งชุด**

```javascript
document.getElementById("productForm").addEventListener("submit", async event => {
  event.preventDefault();
  const id = document.getElementById("pid").value;
  const product = getFormData();
  if (!product.name || !Number.isFinite(product.price) || product.price < 0 ||
      !Number.isInteger(product.stock) || product.stock < 0 ||
      !categories.some(c => c.catid === product.catid)) {
    showMessage("Invalid product data", "danger");
    return;
  }
  const button = document.getElementById("saveButton");
  button.disabled = true;
  try {
    if (id) await updateProduct(id, product);
    else await createProduct(product);
    clearForm();
    try {
      await loadProducts();
      showMessage("Product saved successfully");
    } catch (error) {
      showMessage("Saved, but cannot reload list", "warning");
    }
  } catch (error) {
    showMessage(error.message, "danger");
  } finally {
    button.disabled = false;
  }
});
```

**แทนที่ฟังก์ชัน `initialize()` เดิม** (คงคำสั่ง `initialize();` ท้ายไฟล์)

```javascript
async function initialize() {
  try {
    await loadCategories();
    await loadProducts();
  } catch (error) {
    showMessage("Cannot load application: " + error.message, "danger");
  }
}
```

**Checkpoint:** ทดลองราคาติดลบ ชื่อว่าง และปิด Backend แล้ว Refresh; ระบบปฏิเสธข้อมูลหรือแสดงข้อความผิดพลาด เปิด Backend ใหม่ก่อนทำขั้นถัดไป

> Frontend Validation ไม่สามารถทดแทน Backend Validation ได้ เพราะผู้ใช้สามารถส่ง Request โดยไม่ผ่าน Form

## Step 9 — Search และ Filter (4 นาที)

**เพิ่ม → `index.html` แทนที่ `<!-- Search and Filter -->`**

```html
<div class="row g-3 mb-3">
  <div class="col-md-6">
    <label for="search" class="form-label">Search</label>
    <input id="search" class="form-control" placeholder="Search product name">
  </div>
  <div class="col-md-6">
    <label for="filterCategory" class="form-label">Category filter</label>
    <select id="filterCategory" class="form-select">
      <option value="all">All Categories</option>
    </select>
  </div>
</div>
```

**เพิ่ม → `app.js` ก่อน `initialize();`**

```javascript
function loadCategoryFilter() {
  const select = document.getElementById("filterCategory");
  select.innerHTML = '<option value="all">All Categories</option>';
  categories.forEach(category => {
    const option = document.createElement("option");
    option.value = category.catid;
    option.textContent = category.cat_name;
    select.appendChild(option);
  });
}

function filterProducts() {
  const keyword = document.getElementById("search").value.toLowerCase().trim();
  const category = document.getElementById("filterCategory").value;
  const results = products.filter(product =>
    product.name.toLowerCase().includes(keyword) &&
    (category === "all" || product.catid === Number(category))
  );
  renderProducts(results);
}

document.getElementById("search").addEventListener("input", filterProducts);
document.getElementById("filterCategory").addEventListener("change", filterProducts);
```

**เพิ่มใน `initialize()` หลัง `await loadCategories();`**

```javascript
loadCategoryFilter();
```

**แทนที่ `renderProducts(products);` ภายใน `loadProducts()` ด้วย**

```javascript
filterProducts();
```

**Checkpoint:** ค้นหา `pen` และเลือก Stationery; แสดงเฉพาะรายการตรงเงื่อนไข การกรองไม่ลบข้อมูลจาก SQLite

## Step 10 — Dashboard (4 นาที)

มูลค่าสินค้าคงเหลือ = ผลรวมของ (ราคาต่อหน่วย × จำนวนคงเหลือ) ของสินค้าทุกชนิด

**เพิ่ม → `index.html` แทนที่ `<!-- Dashboard -->`**

```html
<div class="row g-3 mb-4">
  <div class="col-md-3 col-6"><div class="card shadow-sm"><div class="card-body">
    <p>Total Products</p><h3 id="totalProducts">0</h3>
  </div></div></div>
  <div class="col-md-3 col-6"><div class="card shadow-sm"><div class="card-body">
    <p>Categories</p><h3 id="totalCategories">0</h3>
  </div></div></div>
  <div class="col-md-3 col-6"><div class="card shadow-sm"><div class="card-body">
    <p>Total Stock</p><h3 id="totalStock">0</h3>
  </div></div></div>
  <div class="col-md-3 col-6"><div class="card shadow-sm"><div class="card-body">
    <p>Inventory Value</p><h3 id="totalValue">0</h3>
  </div></div></div>
</div>
```

**เพิ่ม → `app.js` ก่อน `initialize();`**

```javascript
function updateDashboard() {
  const totalStock = products.reduce((sum, p) => sum + p.stock, 0);
  const totalValue = products.reduce((sum, p) => sum + p.price * p.stock, 0);
  document.getElementById("totalProducts").textContent = products.length;
  document.getElementById("totalCategories").textContent = categories.length;
  document.getElementById("totalStock").textContent = totalStock.toLocaleString();
  document.getElementById("totalValue").textContent = "฿" + totalValue.toLocaleString("en-US", {
    minimumFractionDigits: 2, maximumFractionDigits: 2
  });
}
```

**แทนที่ `loadProducts()` ทั้งฟังก์ชัน**

```javascript
async function loadProducts() {
  products = await apiRequest("/products");
  filterProducts();
  updateDashboard();
}
```

**Checkpoint:** Dashboard เปลี่ยนหลัง CRUD และแสดงยอดรวมสินค้าทั้งหมด ไม่ใช่เฉพาะผลค้นหา

ตัวอย่างข้อมูลตั้งต้นจากใบงานที่ 4: Pencil 5×100, Notebook 25×50, Eraser 10×80, Ruler 15×40, Pen 12×60 รวม 5 รายการ 330 ชิ้น มูลค่า 3,870 บาท (ผลจริงขึ้นกับฐานข้อมูล)

## Step 11 — System Testing (6 นาที)

เปิด Developer Tools > Network > Fetch/XHR ตรวจสอบ Method, URL, Payload, Status และ Response ขณะทำ CRUD

| Test Case | ผลที่คาดหวัง | ผลจริง / Pass-Fail |
|---|---|---|
| เปิดหน้าเว็บ | GET 200, ตารางแสดงข้อมูล | |
| Dropdown | แสดง Category จาก API | |
| เพิ่มสินค้า | POST 201 | |
| แก้ไขสินค้า | PUT 200, pid เดิม | |
| ยกเลิกการลบ | ข้อมูลไม่เปลี่ยน | |
| ลบสินค้า | DELETE 204 | |
| ราคาติดลบ | ปฏิเสธข้อมูล | |
| ค้นหาและกรอง | แสดงรายการตรงเงื่อนไข | |
| Dashboard | ยอดรวมถูกต้อง | |
| ปิด Backend | แสดง Error | |
| Restart Backend | ข้อมูลที่บันทึกยังอยู่ | |
| ลดขนาดหน้าจอ | UI ยังใช้งานได้ | |

### ตรวจสอบ Data Persistence

เพิ่ม Drawing Book ราคา 45 จำนวน 25 ประเภท Art Supplies (หรือประเภทที่มีจริง) ผ่านหน้าเว็บ เปิด DB Browser for SQLite ตรวจสอบตาราง Product แล้วปิดและเปิด Backend ใหม่ ตรวจสอบว่าข้อมูลยังอยู่

### Troubleshooting

| ปัญหา | วิธีตรวจสอบ |
|---|---|
| Failed to fetch | ตรวจสอบ Backend, URL, Port และ CORS |
| HTTP 404 | ตรวจสอบ Endpoint หรือ pid |
| HTTP 409 | ตรวจสอบ Foreign Key หรือข้อมูลขัดแย้ง |
| HTTP 422 | ตรวจสอบ JSON และชนิดข้อมูล |
| HTTP 500 | ตรวจสอบ Terminal ของ Backend |
| Bootstrap ไม่แสดง | ตรวจสอบ CDN และอินเทอร์เน็ต |
| ข้อมูลซ้ำ | ตรวจสอบ Submit Event และ initialize() ว่ามีเพียงชุดเดียว |

Frontend port 5500 และ Backend port 8000 เป็นคนละ Origin หากพบ CORS Error ให้ตรวจสอบ Backend เดิมว่ามีการตั้งค่าดังนี้ (ไม่ต้องเพิ่มซ้ำ)

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5500", "http://127.0.0.1:5500"],
    allow_methods=["*"],
    allow_headers=["*"]
)
```

**Checkpoint สุดท้าย:** ระบบทำ CRUD ผ่านหน้าเว็บได้ และข้อมูลถูกจัดเก็บใน SQLite จริง

## 3. คำถามท้ายใบงาน

1. Bootstrap และ JavaScript มีหน้าที่ต่างกันอย่างไร?
2. Fetch API เชื่อม Frontend กับ Backend อย่างไร?
3. GET และ POST ต่างกันอย่างไร?
4. JSON.stringify() มีหน้าที่อะไร?
5. ทำไม PUT และ DELETE ต้องระบุ Primary Key?
6. Hidden Input pid มีประโยชน์อย่างไร?
7. ทำไมต้องตรวจสอบ response.ok?
8. ทำไม HTTP 204 ไม่ต้องเรียก response.json()?
9. การค้นหาด้วย filter() เปลี่ยนข้อมูลในฐานข้อมูลหรือไม่?
10. หากเปลี่ยนเป็นระบบจัดการหนังสือ ต้องแก้ไขส่วนใดบ้าง?

## 4. สิ่งที่ต้องส่ง

```text
worksheet-05-studentid.zip
├── backend/ (main.py, requirements.txt, README.md, database.db)
├── frontend/ (index.html, app.js)
├── screenshots/ (CRUD, search/filter, dashboard, error, network, SQLite)
└── answers.md (คำตอบและผล Test Case)
```

ไม่ต้องส่ง .venv

## 5. เกณฑ์ประเมิน

| รายการ | คะแนน |
|---|---:|
| Backend และ API Contract | 5 |
| Bootstrap UI | 10 |
| Read | 10 |
| Form และ Category | 10 |
| Create | 10 |
| Update | 10 |
| Delete | 10 |
| Validation และ Error Handling | 10 |
| Search และ Filter | 5 |
| Dashboard | 5 |
| Testing และ Persistence | 10 |
| คำตอบและความสมบูรณ์ | 5 |
| **รวม** | **100** |

## 6. Content Mapping และแผนเวลา

| Step | เนื้อหา | นาที |
|---|---|---:|
| 1 | Architecture, API Contract | 5 |
| 2 | Bootstrap, Project Structure, Frontend Server | 7 |
| 3 | GET, JSON, async/await, DOM, Table | 7 |
| 4 | Form, Dynamic Dropdown, Relationship | 6 |
| 5 | POST, Form Event, JSON.stringify | 6 |
| 6 | PUT, Hidden Input, Edit | 6 |
| 7 | DELETE, Confirmation, HTTP 204 | 4 |
| 8 | API Helper, Validation, Alert, Error Handling | 5 |
| 9 | Search, Filter, JavaScript Array | 4 |
| 10 | Dashboard, reduce(), Bootstrap Card | 4 |
| 11 | Network, CORS, Testing, SQLite Persistence | 6 |
| **รวม** | | **60** |

**หมายเหตุสำหรับผู้สอน:** กำหนดเวลาโดยสมมติว่า Backend จากใบงานที่ 4 พร้อมใช้งานแล้ว และผู้เรียนคัดลอกโค้ดทีละส่วน หากต้องการให้ผู้เรียนพิมพ์และวิเคราะห์โค้ดเอง ควรใช้ 90–120 นาที หรือให้ Step 9–10 เป็นกิจกรรมต่อยอด โค้ดอิง API Contract เดิม ยังไม่ได้ทดสอบกับ Backend จริงของผู้เรียน ระบบนี้เป็นตัวอย่าง Localhost สำหรับการเรียนรู้ ไม่รวม Authentication/Authorization และไม่ใช่ระบบ Production
