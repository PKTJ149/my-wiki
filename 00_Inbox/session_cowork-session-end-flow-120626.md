

**Last updated:** 12-06-2026

---

## Summary

- PK ต้องการ flow ที่เมื่อพิมพ์ `session end` ใน Claude desktop AI ทุกตัว ให้บันทึก conversation เป็น markdown file อัตโนมัติ
- ตกลง filename format: `session_[topic]_dd-mm-yyyy_[1].md` บันทึกที่ `/Users/martinfranck/Documents/My-vault/PK-Wiki/00_inbox/`
- Logic: ถ้าไฟล์มีอยู่แล้วและไม่เกิน 150,000 chars ให้ append เฉพาะส่วนใหม่ — ถ้าเกินให้สร้างไฟล์ใหม่ [2], [3]
- เนื้อหาในไฟล์: Summary + Full Transcript
- System prompt ถูก merge และ paste ลงใน Cowork แล้ว แต่การทดสอบพบว่า system prompt อย่างเดียวยังไม่พอ — ต้องการ Workflow/Automation setup เพิ่มเติมใน Cowork
- สร้าง markdown documentation ของ flow ทั้งหมดเสร็จแล้ว

---

## Full Transcript

**PK:** hey claude, i need to know about some flow that suit for using cowork or not?

**Claude:** อธิบาย Cowork คืออะไร, flow ที่เหมาะและไม่เหมาะ, ถามว่า PK มี use case อะไรในหัวอยู่แล้วมั้ย

**PK:** when I say "session end" to any AI in claude desktop, I need AI to save all conversation by writing into markdown files and use filesystem extension to go to folder: /Users/martinfranck/Documents/My-vault/PK-Wiki and put the markdown files in folder 00_inbox

**Claude:** ถามคำถาม 3 ข้อ: ทุก session ทุก AI มั้ย / ชื่อไฟล์แบบไหน / structure ยังไง

**PK:** 1. every session every AI, ถ้ากลับมา chat เดิมหลัง session end ให้ append ต่อไม่ต้องบันทึกใหม่ทั้งหมด 2. session_[topic]_date 3. summary + full chat

**Claude:** สรุป flow และถามเพิ่ม 2 ข้อ: ถ้าเปิด chat ใหม่ topic เดิม AI รู้ได้ยังไง / date ในชื่อไฟล์คือวันไหน

**PK:** new chat = always different topic. filename: session_[topic]_dd/mm/yyyy (of latest update). ถ้าไฟล์ยาวเกินให้สร้างไฟล์ใหม่ [2] ไฟล์เดิมเป็น [1] เช่น session_cowork_fundamental_12/06/2026_[1]

**Claude:** ยืนยัน final understanding และถาม threshold ของ "ยาวเกิน"

**PK:** ไม่รู้ว่าควรจะยาวแค่ไหน

**Claude:** กำหนด threshold เป็น 150,000 characters และสรุป final flow ครบทั้งหมด ถามว่าจะเลือก Option A (System Prompt) หรือ Option B (Cowork + Filesystem)

**PK:** b

**Claude:** ถามว่ามี Cowork และ Filesystem extension แล้วมั้ย และใช้ Claude Code แบบไหน

**PK:** yes (ทั้งหมด)

**Claude:** ถามว่า Cowork มี System Prompt อยู่แล้วมั้ย

**PK:** yes — และ paste System Prompt เดิมมาให้

**Claude:** เขียน merged System Prompt พร้อม Session End Protocol section และแนะนำให้ทดสอบโดยพิมพ์ session end

**PK:** where is to put this system prompt?

**Claude:** ยอมรับว่าไม่แน่ใจ UI ของ Cowork แนะนำให้ screenshot มาให้ดู

**PK:** i'm done it (paste แล้ว)

**Claude:** แนะนำให้ทดสอบพิมพ์ session end

**PK:** there's nothing (ไม่มีอะไรเกิดขึ้น)

**Claude:** อธิบายว่า System Prompt อย่างเดียวอาจไม่พอ ต้องการ Workflow/Automation setup ใน Cowork และขอ screenshot

**PK:** ขอให้เขียน flow ทั้งหมดที่คุยกันเป็น markdown file

**Claude:** สร้าง session-end-flow.md ครบทุกอย่าง

**PK:** session end