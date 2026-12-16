# Lab L4 · answers.md (TH)

ชื่อ-สกุล: ณัฐปภัสร์ ปุริมายะตา
รหัสนักศึกษา: 67118901
ลิงก์ repo: https://github.com/barbecuei/lab04_navigation

## ตาราง Story → หน้าจอ → Route

| Story | หน้าจอ (Screen) | Route / ข้อมูลที่ส่ง |
|---|---|---|
| S1: See my task list | HomeScreen | (start screen) |
| S2: Add a task | AddScreen | `push`, `pop(Task)` |
| S3: Open a task, mark it done | DetailScreen | `push(task)`, `pop(true)` |
| S4: Going back never loses my list | HomeScreen | back button = `pop(null)`, list kept |

## Q1 · Story สู่โค้ด
- **HomeScreen** ตอบ story **S1** (แสดงรายการ task ทั้งหมด) และ **S4** (เมื่อกดปุ่ม back กลับมาข้อมูลในลิสต์ `_tasks` ยังคงอยู่ครบ) ส่วน **AddScreen** กับลูกศรไป-กลับตอบ **S2** (เพิ่ม task ใหม่) และ **DetailScreen** กับลูกศรไป-กลับตอบ **S3** (เปิดดูรายละเอียดและกดทำเครื่องหมายว่าเสร็จแล้ว)
- ตัวอย่างลูกศร **S2 (Add → Home)** ในไฟล์ `lib/screens/add_screen.dart` บรรทัดที่ 14 ใช้คำสั่ง `Navigator.pop(context, Task(t));` เพื่อส่งอ็อบเจกต์ `Task` ใหม่กลับไปยังไฟล์ `lib/screens/home_screen.dart` ที่รอรับผลลัพธ์อยู่ในฟังก์ชัน `_openAdd()` บรรทัดที่ 16 (`final task = await Navigator.push(...);`)

## Q2 · การไหลของข้อมูล
- การให้ `DetailScreen` รับ `Task` ทาง constructor และให้ `HomeScreen` เป็นฝ่าย `await` รอรับผลลัพธ์กลับมาอัปเดต `_tasks` เอง ช่วยให้ `HomeScreen` จัดการ state ได้จากจุดเดียว (Single Source of Truth) โดยหน้าจอลูกไม่ต้องเข้าถึงหรือแก้ข้อมูลของหน้าจอแม่โดยตรง ทำให้โค้ดแยกส่วนชัดเจนและลดโอกาสเกิดบั๊ก
- หากผู้ใช้กดปุ่ม back ค่าที่ได้กลับมาจาก `Navigator.push` จะเป็น `null` ซึ่งโค้ดรับมือด้วยการตรวจสอบ `if (!mounted || task == null) return;` (ใน `_openAdd`) และ `if (!mounted || done != true) return;` (ใน `_openDetail`) เพื่อหยุดการทำงานทันทีโดยไม่แก้ไขลิสต์เดิมและไม่เกิด error

## Q3 · Lifecycle
```text
I/flutter (18007): Detail: initState
I/flutter (18007): App: paused
I/flutter (18007): Detail: dispose

## การใช้ AI
ใช้ Gemini ช่วยอธิบายโครงสร้างโค้ด Flutter ตามสไลด์ Lab T4 การส่งข้อมูลผ่าน Navigator.push/pop และการทำงานของ AppLifecycleListener จากนั้นนำโค้ดมาเขียนทีละขั้น รันทดสอบบน Emulator จริง

