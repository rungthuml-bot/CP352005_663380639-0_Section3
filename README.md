# CP352005 Computer Networks

Repository สำหรับจัดเก็บและส่งงานรายวิชา **CP352005 Computer Networks** (Assignments, Laboratory, Group Activities และ Certificates)

---

## 👤 ข้อมูลนักศึกษา (Student Information)

> *หมายเหตุ: กรุณากรอกข้อมูลส่วนตัวที่ยังเว้นว่างไว้ให้ครบถ้วน*

- **ชื่อ - นามสกุล:** `<กรอกชื่อ - นามสกุล>`
- **รหัสนักศึกษา:** `663380639-0`
- **กลุ่มเรียน (Section):** `Section 3`
- **อีเมลมหาวิทยาลัย:** `rungthum.l@kkumail.com`
- **GitHub:** `rungthuml-bot`

---

## 📂 โครงสร้าง Repository (Directory Structure)

```text
CP352005_663380639-0_Section3/
├── ASSIGNMENTS/                   # งานการบ้าน / งานที่ได้รับมอบหมาย
│   ├── ASS01/                     # งานการบ้านชุดที่ 1
│   │   └── .gitkeep
│   └── ASS02/                     # งานการบ้านชุดที่ 2
│       └── .gitkeep
├── CERTIFICATE/                   # ใบประกาศนียบัตร / หลักสูตรอบรม
│   └── .gitkeep
├── GROUP_ACTIVITIES/              # กิจกรรมกลุ่มในรายวิชา
│   └── .gitkeep
├── LABORATORY/                    # งานปฏิบัติการในห้องเรียน (Lab)
│   ├── LAB01/                     # ปฏิบัติการที่ 1
│   │   └── .gitkeep
│   └── LAB02/                     # ปฏิบัติการที่ 2
│       └── .gitkeep
├── .gitignore                     # กำหนดไฟล์ที่ไม่ต้องการติดตามใน Git
└── README.md                      # ข้อมูลนักศึกษาและตารางติดตามสถานะการส่งงาน
```

### คำอธิบายโฟลเดอร์
1. **`ASSIGNMENTS/`**: เก็บงานการบ้านหรืองานมอบหมาย แยกตามโฟลเดอร์ย่อย เช่น `ASS01/`, `ASS02/` (เช่น รายงาน `.pdf` หรือไฟล์จำลองเครือข่าย `.pkt`)
2. **`CERTIFICATE/`**: เก็บไฟล์ใบประกาศนียบัตรหรือหลักฐานการอบรมที่เกี่ยวข้องกับรายวิชา
3. **`GROUP_ACTIVITIES/`**: เก็บเอกสารหรือผลงานจากกิจกรรมกลุ่มในชั้นเรียน
4. **`LABORATORY/`**: เก็บผลการทดลองและงานปฏิบัติการประจำสัปดาห์ แยกตามโฟลเดอร์ย่อย เช่น `LAB01/`, `LAB02/`

---

## 📋 ตารางติดตามสถานะการส่งงาน (Submission Tracking)

### 1. การบ้าน (Assignments)
| รหัสงาน | หัวข้องาน | ไฟล์ที่ส่ง | สถานะ | โฟลเดอร์งาน |
| :---: | :--- | :---: | :---: | :---: |
| **ASS01** | - | - | ⚪ Not Started | [ASSIGNMENTS/ASS01/](ASSIGNMENTS/ASS01/) |
| **ASS02** | - | - | ⚪ Not Started | [ASSIGNMENTS/ASS02/](ASSIGNMENTS/ASS02/) |

### 2. งานปฏิบัติการ (Laboratory)
| รหัสแลป | หัวข้อปฏิบัติการ | ไฟล์ที่ส่ง | สถานะ | โฟลเดอร์งาน |
| :---: | :--- | :---: | :---: | :---: |
| **LAB01** | - | - | ⚪ Not Started | [LABORATORY/LAB01/](LABORATORY/LAB01/) |
| **LAB02** | - | - | ⚪ Not Started | [LABORATORY/LAB02/](LABORATORY/LAB02/) |

### 3. กิจกรรมกลุ่ม (Group Activities)
| รายการ | หัวข้อกิจกรรม | ไฟล์ที่ส่ง | สถานะ | โฟลเดอร์งาน |
| :---: | :--- | :---: | :---: | :---: |
| **Activity 1** | - | - | ⚪ Not Started | [GROUP_ACTIVITIES/](GROUP_ACTIVITIES/) |

### 4. ใบประกาศนียบัตร (Certificates)
| ลำดับ | รายชื่อหลักสูตร | สถาบันผู้ออกบัตร | สถานะ | โฟลเดอร์งาน |
| :---: | :--- | :---: | :---: | :---: |
| 1 | - | - | ⚪ Not Started | [CERTIFICATE/](CERTIFICATE/) |

*สัญลักษณ์สถานะ: 🟢 Completed (ส่งแล้ว) | 🟡 In Progress (กำลังดำเนินการ) | ⚪ Not Started (ยังไม่เริ่ม)*

---

## 📝 แนวทางการใช้งานเบื้องต้น

- ตั้งชื่อไฟล์ด้วยภาษาอังกฤษ ตัวเลข และเครื่องหมาย `-` หรือ `_` หลีกเลี่ยงอักขระพิเศษหรือภาษาไทยในชื่อไฟล์
- เมื่อนำไฟล์งานมาวางในโฟลเดอร์ที่เกี่ยวข้องแล้ว สามารถอัปเดตสถานะในตารางด้านบนและบันทึกการเปลี่ยนแปลงด้วยคำสั่ง:

```bash
git status
git add .
git commit -m "Describe your changes"
git push origin main
```

---

**วิทยาลัยการคอมพิวเตอร์ มหาวิทยาลัยขอนแก่น (College of Computing, Khon Kaen University)**
