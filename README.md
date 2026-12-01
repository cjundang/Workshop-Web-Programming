[ลงชื่อ](https://docs.google.com/spreadsheets/d/1GEUGpVWLn6DbL4Xoxrw1khMeboztI5X1I2knWpWb5z8/edit?usp=sharing)

# การพัฒนาเว็บแอปพลิเคชันเบื้องต้น (Introduction to Web Application Development)



## 1. ข้อมูลทั่วไปของหลักสูตร

### ชื่อหลักสูตร
การพัฒนาเว็บแอปพลิเคชันเบื้องต้น (Introduction to Web Application Development)

### กลุ่มเป้าหมาย
นักเรียนชั้นมัธยมศึกษาปีที่ 4 ที่มีพื้นฐานการเขียนโปรแกรมภาษา Python

### ระยะเวลาอบรม
รวม 5 ชั่วโมง (อบรมเชิงปฏิบัติการ)

### รูปแบบการอบรม
บรรยายสั้น + ลงมือปฏิบัติ (Hands-on Practice)  
ไม่มีการทำโปรเจกต์ปลายคอร์ส เน้นการฝึกเป็นช่วง ๆ ตามหัวข้อ

---

## 2. วัตถุประสงค์ของหลักสูตร (Learning Objectives)

เมื่อสิ้นสุดการอบรม ผู้เรียนสามารถ

1. อธิบายโครงสร้างพื้นฐานของ Web Application ได้  
2. สร้างหน้าเว็บด้วย HTML และตกแต่งด้วย CSS ผ่าน Bootstrap ได้  
3. ใช้ JavaScript พื้นฐานในการควบคุมพฤติกรรมของหน้าเว็บ  
   จัดการข้อมูลรูปแบบ JSON และเชื่อมต่อ Web API เบื้องต้น  
4. ใช้ Google Apps Script เพื่อทำ CRUD กับ Google Sheets  
5. เชื่อมต่อหน้าเว็บกับ Google Sheets เพื่อบันทึกและเรียกดูข้อมูลได้  

---

## 3. โครงสร้างเนื้อหาหลักสูตร

### [ชั่วโมงที่ 1-2 : พื้นฐาน Web Application และ Bootstrap](resources/md/module-1.md)

ผู้เรียนจะได้เรียนรู้แนวคิดของ Web Application และโครงสร้างการทำงานแบบ Client–Server ในเชิงอธิบาย เพื่อให้เข้าใจบทบาทของเว็บเบราว์เซอร์และฝั่งประมวลผล จากนั้นศึกษาพื้นฐาน HTML สำหรับสร้างโครงสร้างหน้าเว็บ เช่น `<html>`, `<head>`, `<body>`, form, input, button และ table รวมถึง CSS เบื้องต้นสำหรับการตกแต่งหน้าเว็บ ปิดท้ายด้วยการใช้ Bootstrap เพื่อจัด Layout ด้วย Grid System และใช้งาน Component พื้นฐาน พร้อมกิจกรรมสร้างหน้าเว็บฟอร์มอย่างง่าย

[Worksheet 01](resources/worksheet/wst-01-html-css.md)

[Worksheet 02](/resources/worksheet/wst-02-bootstrap.md)

---

### [ชั่วโมงที่ 3 : JSON และ Web API](resources/md/module-3.md)

ผู้เรียนจะได้เข้าใจแนวคิดของ JSON ในฐานะรูปแบบข้อมูลมาตรฐานของ Web Application ศึกษาโครงสร้าง Object และ Array ใน JavaScript การแปลงข้อมูล JSON และแนวคิด Web API จากนั้นฝึกเรียกใช้ Web API ด้วย `fetch()` ทดลองอ่านข้อมูล JSON จาก API สาธารณะ และแสดงผลข้อมูลบนหน้าเว็บ

[Worksheet 03](/resources/worksheet/wst-03-javascript-webapi.md)

---

### [ชั่วโมงที่ 4 : Backend และฐานข้อมูล SQLite ด้วย Generative AI](resources/md/module-4.md)

ชั่วโมงที่ 4 แนะนำแนวคิด Backend และการเชื่อมโยงกับ Frontend, Database และ JSON ผู้เรียนจะเข้าใจหน้าที่ของฝั่ง Server การรับคำขอ การประมวลผล และการตอบกลับ พร้อมฐานข้อมูล SQLite ที่เก็บข้อมูลถาวรในไฟล์ เนื้อหาอธิบาย Data Dictionary, Data Type, Primary Key, Foreign Key และความสัมพันธ์ระหว่างข้อมูล จากนั้นเชื่อม CRUD กับ HTTP Method และ SQL พร้อม HTTP Status Code การใช้ Generative AI สร้าง FastAPI จาก Data Dictionary และ Master Prompt ช่วยให้ผู้เรียนไม่ต้องเขียนทุกบรรทัดเอง แต่ต้องติดตั้ง Library, เปิด Server ทดสอบด้วย Swagger UI และเชื่อม Frontend ด้วย fetch() กิจกรรมพนักงานและแผนก รวมถึงการตรวจสอบข้อมูลใน DB Browser สร้างประสบการณ์จริงและเข้าใจ Data Persistence ครบวงจร

[Worksheet 04](/resources/worksheet/wst-04-fastapi.md)

---

### [ชั่วโมงที่ 5 : Full Stack Web Application ด้วย Bootstrap และ Fetch API](resources/md/module-5.md)

ชั่วโมงที่ 5 สอนการพัฒนา Full Stack Web Application โดยเชื่อม Frontend ที่ทำด้วย HTML Bootstrap และ JavaScript เข้ากับ Backend FastAPI และฐานข้อมูล SQLite ผู้เรียนเข้าใจ API Contract แล้วใช้ Fetch API พร้อม async await เพื่อส่งข้อมูล JSON และจัดการ CRUD ผ่าน GET POST PUT และ DELETE นอกจากนี้ต้องสร้างฟอร์ม แสดงข้อมูลในตาราง โหลดรายชื่อแผนก แก้ไข ลบข้อมูล และแสดงผลสำเร็จหรือข้อผิดพลาดด้วย Bootstrap Alert โดยตรวจสอบ response.ok และใช้ try catch ได้อย่างถูกต้อง เรียนรู้การทำงานร่วมกันของ User Interface REST API และฐานข้อมูล การทดสอบด้วย Developer Tools การแก้ปัญหา CORS และการตรวจสอบ SQLite ท้ายบทสามารถนำแนวคิดไปสร้างระบบอื่น เช่น ระบบนักเรียน สินค้า หรือห้องสมุด ผู้สอนควรเน้นการสังเกตผลลัพธ์จริง การออกแบบข้อมูลที่ถูกต้อง การตรวจสอบสถานะคำขอ และการทบทวนภาพรวมทั้งหลักสูตรอย่างเป็นระบบ กิจกรรมควรให้ผู้เรียนทดลองใช้ปุ่มแต่ละปุ่ม ตรวจคำขอใน Network ดูค่าที่บันทึกในฐานข้อมูล แล้วสรุปความเชื่อมโยงระหว่างหน้าจอ เซิร์ฟเวอร์ และข้อมูลอย่างชัดเจน อบรมจบ ผู้เรียนควรรู้วิธีวิเคราะห์ปัญหา ทดสอบการทำงานจริง และนำโครงสร้างเดียวกันไปประยุกต์กับโครงการอื่นต่อได้ สิ่งสำคัญคือเข้าใจหลักการ สามารถวินิจฉัยข้อผิดพลาด และพัฒนาให้ระบบใช้งานได้อย่างมั่นคงต่อไป ท้ายสุดผู้เรียนควรกล้าสร้างโครงการเป็นของตนเองและทบทวนความรู้ทั้งหมดอย่างมีเหตุผล และสนับสนุนให้ทดลองปรับแต่งระบบ เพื่อพัฒนาทักษะต่อเนื่องในอนาคต

[Worksheet 05](/resources/worksheet/wst-05-fullstackweb.md)
