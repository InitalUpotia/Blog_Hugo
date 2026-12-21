---
date: '2026-12-20T21:20:00+08:00'
draft: true
title: 'Luogu Log5'
author: 'iNITAL'
tags: ['洛谷']
# pinned: true            # 首页“置顶文章”
# featured: true          # 首页“精选文章”
groups: ['算法']          # 标签组；具体映射见 data/tag_groups.yaml
# columns: ['iNITAL 的垃圾站']
# cover:
#   image: "cover.webp"
#   alt: ""
#   caption: ""

---

## 【LGR-327-Div.4】洛谷入门赛 #55 

这次的真就入门赛了，基本都是`入门`的难度，可能就最后一题有`普及-`的水平。

也是轻松 AK 了，看了下，AK 的人怎么说也有 400+ 了，可见其难度。

还是觉得洛谷的基础赛更适合我现在的体质吧~

有几道过于简单的题就不写小标题了。

[P18386 [入门赛 #55] 永远的朋友](https://www.luogu.com.cn/problem/P18386)

[P18387 [入门赛 #55] 教室的布置](https://www.luogu.com.cn/problem/P18387)

### [P18388 [入门赛 #55] 特殊的子串](https://www.luogu.com.cn/problem/P18388)

Bonus 中写了，赛后可以挑战下 $2 \leq |S| \leq 10^6$，本来就用了`lower_bound`，应该能轻松通过。

### [P18389 [入门赛 #55] 拼豆的图纸](www.luogu.com.cn/problem/P18389)

Bonus 中说挑战不使用递推，我寻思怎么可能不递推？

后来突然想通了，就是不依赖前项推出的意思。类似于把数列的递推式化为通项吧。虽然两者复杂度上一样，但是思考一下还有点意思。

### [P18390 [入门赛 #55] 偶然的相遇](https://www.luogu.com.cn/problem/P18390)

典到不能再典的结构体排序题了。

### [P18391 [入门赛 #55] 除了好结局，你还想要些什么？](https://www.luogu.com.cn/problem/P18391)

二分答案，不过数据给的很小，`check()`直接写暴力估计也能轻松通过。

