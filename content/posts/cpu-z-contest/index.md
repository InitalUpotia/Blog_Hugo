---
date: '2026-12-07T00:17:38+08:00'
draft: false
title: 'iNITAL 的垃圾站：全设备 CPU-Z 天梯榜'
author: 'iNITAL'
mermaid: true
tags: ['CPU-Z 天梯榜']
groups: ["技术"]
columns: ['iNITAL 的垃圾站']
# cover:
#   image: "cover.webp"
#   alt: ""
#   caption: ""
---

没有人能拒绝电子斗蛐蛐呢，也就把手头有过的机器的 CPU-Z 跑分都搬出来吧~

## 数据说明

> - 数据取自 CPU-Z 内置基准测试，同项数值越高越好。两张图按本项得分降序排列，设备名后的数字即得分，带 `*` 的为借用他人数据，其余为本人实测。
>
> - Matebook 系列为 HUAWEI 的产品，因名称过长，无法完整显示，故把 HUAWEI 裁去。

## 单核性能

```mermaid
---
config:
  gantt:
    useWidth: 640
    axisFormat: ""
    todayMarker: off
  themeVariables:
    sectionBkgColor: "transparent"
    altSectionBkgColor: "transparent"
    gridColor: "rgba(125,125,125,0.30)"
    taskBkgColor: "#3f7cbf"
    taskBorderColor: "#2f6ba8"
    taskTextColor: "#f2f2f2"
    taskTextDarkColor: "#f2f2f2"
    taskTextLightColor: "#f2f2f2"
---
gantt
    title CPU-Z 单核（降序）
    dateFormat X
    axisFormat ""
    ThinkBook 14+ 2026 · Core Ultra X7 358H — 765 :n1, 0, 765
    MateBook D16 SE 2024 · Core i5-13420H — 696 * :n2, 0, 696
    台式兼容机 · Core i5-12400F — 670 :n3, 0, 670
    IdeaPad Y400 · Core i5-3320M — 287 * :n4, 0, 287
    ThinkPad T430 · Core i7-3632QM — 285 :n5, 0, 285
    ThinkPad T61 · Core 2 Duo T9300 — 226 * :n6, 0, 226
    ThinkPad X1 Tablet Gen1 · Core m7-6Y75 — 220 :n7, 0, 220
    YOGA 3 11 · Core m5-5Y10c — 215 :n8, 0, 215
    IdeaPad Z380 · Core i3-2350M — 188 * :n9, 0, 188
    ThinkPad X200t · Core 2 Duo L9300 — 131 :n10, 0, 131
    ThinkPad X61 · Core 2 Duo T7100 — 72 * :n11, 0, 72
    ThinkPad X61t · Core 2 Duo L7500 — 64 * :n12, 0, 64
    MateBook E 2019 · Snapdragon 850 — 49 :n13, 0, 49
    Samsung NP N148 · Atom N450 — 35 * :n14, 0, 35
```

## 多核性能

```mermaid
---
config:
  gantt:
    useWidth: 640
    axisFormat: ""
    todayMarker: off
  themeVariables:
    sectionBkgColor: "transparent"
    altSectionBkgColor: "transparent"
    gridColor: "rgba(125,125,125,0.30)"
    taskBkgColor: "#3f7cbf"
    taskBorderColor: "#2f6ba8"
    taskTextColor: "#f2f2f2"
    taskTextDarkColor: "#f2f2f2"
    taskTextLightColor: "#f2f2f2"
---
gantt
    title CPU-Z 多核（降序）
    dateFormat X
    axisFormat ""
    ThinkBook 14+ 2026 · Core Ultra X7 358H — 9150 :n1, 0, 9150
    台式兼容机 · Core i5-12400F — 4927 :n2, 0, 4927
    MateBook D16 SE 2024 · Core i5-13420H — 4813 * :n3, 0, 4813
    ThinkPad T430 · Core i7-3632QM — 1353 :n4, 0, 1353
    MateBook E 2019 · Snapdragon 850 — 786 :n5, 0, 786
    IdeaPad Y400 · Core i5-3320M — 775 * :n6, 0, 775
    ThinkPad X1 Tablet Gen1 · Core m7-6Y75 — 647 :n7, 0, 647
    YOGA 3 11 · Core m5-5Y10c — 585 :n8, 0, 585
    IdeaPad Z380 · Core i3-2350M — 505 * :n9, 0, 505
    ThinkPad T61 · Core 2 Duo T9300 — 425 * :n10, 0, 425
    ThinkPad X200t · Core 2 Duo L9300 — 273 :n11, 0, 273
    ThinkPad X61 · Core 2 Duo T7100 — 144 * :n12, 0, 144
    ThinkPad X61t · Core 2 Duo L7500 — 128 * :n13, 0, 128
    Samsung NP N148 · Atom N450 — 73 * :n14, 0, 73
```

