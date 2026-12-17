# Lab L4 · answers.md (TH)

ชื่อ-สกุล: นางสาวนพมาศ ปานเพชร
รหัสนักศึกษา: 67113084
ลิงก์ repo: https://github.com/PlxyNoppamas/lab04_navigation.git

## Q1 · Story สู่โค้ด
แต่ละหน้าจอและลูกศร ตอบ story ข้อไหน? เลือกลูกศรหนึ่งเส้นบนแผนผัง แล้วชี้บรรทัด push/pop ที่ตรงกันในโค้ดของคุณ
**ตอบ** S1 เพราะเป็นหน้าที่แสดงรายการ task ทั้งหมดและเป็นจุดเริ่มของทุกลูกศร AddScreen ตอบ S2 (เพิ่ม task) และ DetailScreen ตอบ S3 (เปิด task แล้วกด Mark done) ส่วน S4 ตอบด้วยปุ่ม back ที่ pop กลับโดยไม่มีค่า (null) ทำให้ลิสต์ของ Home ไม่หาย
เลือก S2 (Home → Add → Home) ใน `home_screen.dart` ฟังก์ชัน `_openAdd` บรรทัด 18–21 คือ `Navigator.push` ที่เปิด AddScreen (ตรงกับ push บนลูกศร) และใน `add_screen.dart` บรรทัด 14 คือ `Navigator.pop(context, Task(t))` ที่ส่ง Task กลับ (ตรงกับ pop(Task) บนลูกศร)

## Q2 · การไหลของข้อมูล
ทำไม Detail รับ Task ทาง constructor และ Home `await` ผลลัพธ์ แทนที่หน้าจออื่นจะแก้ลิสต์ของ Home เอง? ถ้าผู้ใช้กด back ค่าที่ได้คืออะไร และโค้ดคุณรับมืออย่างไร?
**ตอบ** Detail รับ Task ทาง constructor เพราะมันต้องรู้ว่าตัวเองกำลังแสดง task ไหน การส่งเข้าไปตรงๆ ทำให้ Detail ไม่ต้องรู้จักหรือเข้าถึงลิสต์ของ Home Home เป็นเจ้าของ `_tasks` และเป็นที่เดียวที่แก้ลิสต์ ด้วยการ `await Navigator.push` รอผลที่ส่งกลับมา แล้วค่อย `setState` เอง ถ้าหน้าอื่นแก้ลิสต์เอง ข้อมูลจะถูกแก้จากหลายที่ ตามหาบั๊กยาก และ Home ก็ไม่รู้ว่าต้องวาดหน้าใหม่เมื่อไร

ถ้าผู้ใช้กด back ค่าที่ได้คือ `null` โค้ดรับมือด้วย `if (!mounted || task == null) return;` ใน `_openAdd`  และ `if (!mounted || done != true) return;` ใน `_openDetail` จึงไม่เพิ่ม task ไม่แก้สถานะ และไม่ crash ลิสต์จึงเหมือนเดิม

## Q3 · Lifecycle
log ของคุณแสดงลำดับอะไร (วาง log จริง) เพราะอะไร และแอปจริงควรบันทึกอะไรใน `onPause`?
**ตอบ** log จริงจาก Debug Console:
```
I/flutter ( 5321): Detail: initState
I/flutter ( 5321): App: paused
I/flutter ( 5321): Detail: dispose
```

log แสดงลำดับ initState → paused → dispose เพราะ `initState` ทำงานครั้งเดียวตอนที่ push เปิดหน้า Detail พอกดปุ่ม Home แอปไปอยู่เบื้องหลัง `AppLifecycleListener` ก็เรียก `onPause` จึงขึ้น `App: paused` และ `dispose` ทำงานครั้งเดียวตอนกด back ที่ pop หน้า Detail ออกจากสแตก

ในแอปจริง `onPause` ควรใช้บันทึกข้อมูลที่ผู้ใช้ทำค้างไว้และยังไม่ได้เซฟ เช่น รายการ task ล่าสุดหรือข้อความที่พิมพ์ค้างอยู่ ลงที่เก็บข้อมูลถาวร (เช่น shared_preferences) เพราะเมื่อแอปอยู่เบื้องหลัง ระบบอาจปิดแอปเพื่อคืนหน่วยความจำได้โดยไม่แจ้งเตือน ข้อมูลที่ไม่ได้เซฟไว้ก็จะหายไป

## ตารางทดสอบ

| กรณี | การกระทำ | ผลที่คาดหวัง | ผลจริง |
|---|---|---|---|
| ปกติ | กด + → พิมพ์ "Lab report" → Enter | แถวใหม่ "Lab report" สถานะ Open | กลับหน้า Home เห็นแถว "Lab report" ใต้ชื่อเขียนว่า Open |
| ขอบเขต | กด + → พิมพ์แต่ช่องว่าง → Enter | อยู่หน้า Add ไม่มีอะไรเพิ่ม | ยังอยู่หน้า Add ไม่มี task เพิ่มในลิสต์ |
| ล้มเหลว | กด + → กดลูกศร back โดยไม่พิมพ์ | กลับ Home ลิสต์ไม่เปลี่ยน ไม่ crash | กลับ Home ลิสต์เหมือนเดิม ไม่ crash |
| ปกติ | แตะแถว → กด Mark done | แถวนั้นแสดง Done | กลับ Home แถวที่แตะเปลี่ยนจาก Open เป็น Done |
| Lifecycle | เปิดแถว → กดปุ่ม Home → เปิดแอปอีกครั้ง → กด back | initState → paused → dispose | log ขึ้นตามลำดับ initState, paused, dispose |

## การใช้ AI
(ใช้ AI ไหม ตัวไหน ใช้ทำอะไร · ไม่ใช้ เขียนว่า “ไม่ใช้”)
ใช้ Claude ช่วยอธิบายขั้นตอนการทำและตรวจสอบผลลัพธ์
---

