---
title: Semantic Collection
version: 13
type: Architecture Specification
framework: Tailwind CSS Compliant
---

2. [span_37](start_span)Semantic Collection (V13 - Complete Architecture)[span_37](end_span)

[span_38](start_span)คัมภีร์การผูกตัวแปรเชิงความหมายแบบละเอียด แยก Folder ตามมาตรฐาน Tailwind 100%[span_38](end_span)

[span_39](start_span)Section: Color (By Property Folders)[span_39](end_span)

[span_40](start_span)Folder: color/bg (Backgrounds)[span_40](end_span)

| Semantic Name | Light Binding | Dark Binding |
| :--- | :--- | :--- |
| [span_41](start_span)color/bg/default | colors/white | colors/slate/950 |[span_41](end_span)
| [span_42](start_span)color/bg/subtle | colors/slate/50 | colors/slate/900 |[span_42](end_span)
| [span_43](start_span)color/bg/canvas | colors/slate/100 | colors/black |[span_43](end_span)
| [span_44](start_span)color/bg/muted | colors/slate/200 | colors/slate/800 |[span_44](end_span)
| [span_45](start_span)color/bg/primary | colors/blue/500 | colors/blue/600 |[span_45](end_span)
| [span_46](start_span)color/bg/secondary | colors/slate/200 | colors/slate/800 |[span_46](end_span)
| [span_47](start_span)color/bg/success-subtle | colors/green/50 | colors/green/950 |[span_47](end_span)
| [span_48](start_span)color/bg/error-subtle | colors/red/50 | colors/red/950 |[span_48](end_span)
| [span_49](start_span)color/bg/warning-subtle | colors/yellow/50 | colors/yellow/950 |[span_49](end_span)

[span_50](start_span)Folder: color/text (Typography)[span_50](end_span)

| Semantic Name | Light Binding | Dark Binding |
| :--- | :--- | :--- |
| [span_51](start_span)color/text/primary | colors/slate/900 | colors/slate/50 |[span_51](end_span)
| [span_52](start_span)color/text/secondary | colors/slate/600 | colors/slate/400 |[span_52](end_span)
| [span_53](start_span)color/text/muted | colors/slate/400 | colors/slate/500 |[span_53](end_span)
| [span_54](start_span)color/text/on-primary | colors/white | colors/white |[span_54](end_span)
| [span_55](start_span)color/text/success | colors/green/600 | colors/green/400 |[span_55](end_span)
| [span_56](start_span)color/text/error | colors/red/600 | colors/red/400 |[span_56](end_span)

[span_57](start_span)Folder: color/border (Strokes)[span_57](end_span)

| Semantic Name | Light Binding | Dark Binding |
| :--- | :--- | :--- |
| [span_58](start_span)color/border/default | colors/slate/200 | colors/slate/800 |[span_58](end_span)
| [span_59](start_span)color/border/subtle | colors/slate/100 | colors/slate/900 |[span_59](end_span)
| [span_60](start_span)color/border/primary | colors/blue/500 | colors/blue/400 |[span_60](end_span)

[span_61](start_span)Section: Spacing & Sizing (Folder: spacing)[span_61](end_span)

| Semantic Name | Binding (Primitive) | Semantic Name | Binding (Primitive) |
| :--- | :--- | :--- | :--- |
| [span_62](start_span)spacing/gap/1 | spacing/1 | spacing/p/1 | spacing/1 |[span_62](end_span)
| [span_63](start_span)spacing/gap/2 | spacing/2 | spacing/p/2 | spacing/2 |[span_63](end_span)
| [span_64](start_span)spacing/gap/4 | spacing/4 | spacing/p/4 | spacing/4 |[span_64](end_span)
| [span_65](start_span)spacing/gap/6 | spacing/6 | spacing/p/6 | spacing/6 |[span_65](end_span)
| [span_66](start_span)spacing/gap/8 | spacing/8 | spacing/p/8 | spacing/8 |[span_66](end_span)

[span_67](start_span)Section: Typography Size (Folder: text)[span_67](end_span)

| | | | |
| :--- | :--- | :--- | :--- |
| [span_68](start_span)text/xs font/xs | text/base font/base | text/2xl font/2xl | text/5xl font/5xl |[span_68](end_span)
| [span_69](start_span)text/sm font/sm | text/lg → font/lg | text/3xl font/3xl | text/6xl font/6xl |[span_69](end_span)
| [span_70](start_span)text/base font/base | text/xl font/xl | text/4xl font/4xl | text/8xl font/8xl |[span_70](end_span)

[span_71](start_span)Section: Opacity (Folder: opacity)[span_71](end_span)

| Semantic Name | Binding (Primitive) | Use Case |
| :--- | :--- | :--- |
| opacity/hover | opacity/8 | [span_72](start_span)State layer สําหรับ Hover |[span_72](end_span)
| opacity/press | opacity/12 | [span_73](start_span)State layer สําหรับ Click/Active |[span_73](end_span)
| opacity/disabled | opacity/40 | [span_74](start_span)สถานะปิดการใช้งาน |[span_74](end_span)
| opacity/overlay | opacity/50 | [span_75](start_span)ฉากหลัง Modal |[span_75](end_span)

[span_76](start_span)Section: Rounded (Folder: rounded)[span_76](end_span)

[span_77](start_span)rounded/sm → rounded/sm[span_77](end_span)
[span_78](start_span)rounded/md rounded/md[span_78](end_span)
[span_79](start_span)rounded/lg → rounded/lg[span_79](end_span)
[span_80](start_span)rounded/full rounded/full[span_80](end_span)

[span_81](start_span)Tailwind Design System Architecture-V13.0 Complete Mapping[span_81](end_span)