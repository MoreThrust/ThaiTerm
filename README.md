# ThaiTerm

ทำให้ Windows Terminal, PowerShell และ cmd แสดงภาษาไทยถูกต้อง

**[ดาวน์โหลด ThaiTerm-Setup.exe](https://github.com/MoreThrust/ThaiTerm/releases/latest/download/ThaiTerm-Setup.exe)**

![ThaiTerm](screenshot.png)

## แก้อะไรบ้าง

- สระและวรรณยุกต์เลื่อนตำแหน่ง
- เคอร์เซอร์เยื้องเมื่อพิมพ์ไทยใน PowerShell 5.1 และ 7
- ข้อความไทยอ่านไม่ออก (ตั้งค่าเป็น UTF-8)
- หน้าต่างแบบเก่าแสดงไทยไม่ครบ (ตั้ง Windows Terminal เป็นค่าเริ่มต้น)

## ติดตั้ง

1. ดาวน์โหลดแล้วเปิด `ThaiTerm-Setup.exe`
2. กด **ติดตั้ง** และยอมรับเมื่อ Windows ขอสิทธิ์ลงฟอนต์
3. ปิดหน้าต่างเทอร์มินัลเดิมแล้วเปิดใหม่

ไฟล์ยังไม่มีลายเซ็นดิจิทัล Windows อาจแจ้งเตือนตอนเปิดครั้งแรก ให้กด **More info** แล้ว **Run anyway**

ถอนการติดตั้งได้จากโปรแกรมเดียวกัน ค่าเดิมจะถูกคืนให้

## ข้อควรรู้

- ทดสอบบน Windows 10 22H2 แล้ว ยังไม่ได้ทดสอบบน Windows 11
- cmd จะใช้ UTF-8 ไฟล์ .bat หรือโปรแกรมเก่าที่ใช้รหัส TIS-620 อาจแสดงผลเพี้ยน

## เครดิตและสัญญาอนุญาต

พัฒนาโดย MoreThrust Lab

- ฟอนต์ ThaiTerm Mono ดัดแปลงจาก [Tlwg Mono 0.7.4](https://github.com/tlwg/fonts-tlwg) — GPL v2 หรือใหม่กว่า พร้อมข้อยกเว้นสำหรับฟอนต์
- PSReadLine 2.4.5 รุ่นแก้ไข จาก [PowerShell/PSReadLine](https://github.com/PowerShell/PSReadLine) — BSD 2-Clause

สัญญาอนุญาตฉบับเต็มและต้นฉบับของฟอนต์รวมอยู่ในไฟล์โปรแกรม บันทึกออกมาได้จากหน้าเครดิต
