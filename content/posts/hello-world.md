---
date : '2026-10-09T18:01:41+08:00'
draft : false
title : 'Hello World'
tags: ["测试"]
author: "iNITAL"
math: true
cover:
    image: "image-for-test/test1.webp"
    alt: "A sample cover image"
    caption: "~ 八千代镇楼 ~"
description: '用于测试 Markdown 渲染的示例文章，覆盖表格、代码块、脚注、KaTeX 公式、Mermaid 图表、图片，以及网易云音乐和 Bilibili 短代码。'
keywords: ['Markdown 测试', '短代码', 'KaTeX', 'Mermaid', 'Hugo', 'PaperMod']
---

## 基础格式

这是一个测试markdown性能的文件。

**粗体**，*斜体*，~~删除~~，^上标^，~下标~，==高亮==，++插入++

- 无序列表
- ——

1. 有序列表
2. ——

## 表格

|   A   |   B   |   C   |
| ---- | ---- | ---- |
|   1   |   2   |   3   |

## 代码

~~~cpp
#include <iostream>

int main (){
    std::cout<<"Hello World!\n";
    return 0; 
}
~~~

行内代码：`printf("Hello World!\n");`

## 脚注

脚注[^1]

## 公式
整行公式

$$
E = mc^2
$$

~~行内公式经过测试似乎不行~~ 更新：2026-11-08 支持行内公式：$A ^ 2 = B ^ 2 + C ^ 2$

## Mermaid图表

~~暂时不考虑弄。~~ 更新：2026-11-11 支持 mermaid 图表

```mermaid
flowchart LR
  A[开始] --> B{判断}
  B -- 是 --> C[结束]
  B -- 否 --> D[继续]
```

## 图片

~~暂时不知道为什么文中图片引用不了。~~

## 网易云音乐

{{< netease-cloud-music id=22805132 type=song height=80 width=500 title="Masquerade" >}}

## Bilibili

{{< bilibili "BV1uhYueJErx" >}}

## 折叠框

{{< collapse summary="点击展开代码" >}}

```python
print("hello")
```

公式：$E = mc^2$

{{< /collapse >}}


[^1]: 定义脚注
