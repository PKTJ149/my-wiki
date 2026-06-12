---
title: Component Collection Checklist
version: 6
type: skill
layer: Component to Semantic
---

#Component Collection Checklist

Master Mapping Guide: Component Layer to Semantic Layer

1. Action & Interaction Components

Buttons & Button Group
☐ button/bg/[primary, secondary, danger] → sys/color/bg/...
☐ button/text/[primary, secondary, danger] → sys/color/text/...
☐ button/radius → sys/radius/md
☐ button-group/border → sys/color/border/subtle

Toggles & Selection
☐ checkbox/bg/selected → sys/color/bg/brand
☐ radio/bg/selected → sys/color/bg/brand
☐ switch/bg/on → sys/color/bg/brand
☐ switch/bg/off → sys/color/bg/muted
☐ toggle-group/bg → sys/color/bg/subtle

2. Data Display & Navigation

Table (thscore3 Optimized)
☐ table/header/bg → sys/color/bg/subtle
☐ table/row/bg/hover → sys/op/action/hover
☐ table/border → sys/color/border/subtle
☐ table/cell/text → sys/color/text/primary

Tabs & Navigation
☐ tabs/item/text/active → sys/color/text/primary
☐ tabs/indicator → sys/color/bg/brand
☐ navigation/bg → sys/color/bg/subtle

Badges, Chips & Progress
☐ badge/bg/[success, error, warning] → sys/color/bg/...-subtle
☐ chips/bg → sys/color/bg/subtle
☐ progress/track → sys/color/bg/muted
☐ progress/indicator → sys/color/bg/brand

3. Containers & Overlays

Cards & Surfaces
☐ card/bg → sys/color/bg/default
☐ card/shadow → sys/shadow/low
☐ hover-card/shadow → sys/shadow/mid

Modals & Tooltips
☐ modal/bg → sys/color/bg/default
☐ modal/overlay → sys/op/overlay
☐ tooltip/bg → sys/color/text/primary (Dark)

สถาปัตยกรรม Table: ใน Figma ให้สร้าง Row เป็น Component โดยใส่ Layer เปล่าไว้ หลังสุดเพื่อผูกค่า sys/op/action/hover เมื่อเปลี่ยน Mode ข้อมูลจะสลับสีอัตโนมัติทั้ง ตาราง

Design System Master Checklist V6.0 | Build for Professional Scale