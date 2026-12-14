---
date: '2026-12-11T11:42:10+08:00'
draft: false
math: true
title: 'iNITAL 的后 OIer 生活：Luogu Log3'
author: 'iNITAL'
tags: ['洛谷','算法','前缀和','数学','树形 DP','区间 DP','__int128']
groups: ["技术"]
columns: ['iNITAL 的后 OIer 生活']
cover:
  image: "cover.webp"
  alt: ""
  caption: "~ 帕秋莉镇楼 ~"
---

## [【LGR-320-Div.3】洛谷基础赛 #43 & Kobe OI Round Ⅰ ](https://www.luogu.com.cn/contest/368856)

有一说一，这才是更适合我这种菜鸡的比赛呢。打下来体验和 CSP-J 差不多。（当然，是四年前的 CSP-J）

### [P18194 [Kobe OI Round 1] 密码](https://www.luogu.com.cn/problem/P18194)

非常简单的模拟签到题，不过可以适当优化简化下代码。

### [P18195 [Kobe OI Round 1] 跳格子](https://www.luogu.com.cn/problem/P18195)

写得非常开心的一道题。题目条件可以转化成方程，然后只要有正整数解，那么条件就成立。

需要用到一些同余方面的小知识，毕竟涉及到整除。

### [P18196 [Kobe OI Round 1] 团队发展](https://www.luogu.com.cn/problem/P18196) 

依旧是前缀和的变体，当然，还需要一些数学推理。

{{< collapse summary="~ 推导过程 ~" >}}

先考虑实现前一部分：使得 k 段中，从左到右，每一段平均值都递增。

设一个序列已经分成 $k\geq 2$ 段，段平均值依次为：

$$
m_1<m_2<\cdots < m_p < \cdots <m_{k - 1}<m_k
$$

把 $p$ 左边的段取平均，得到 $\overline{L}$，右边的段也区平均，得到 $\overline{R}$。

因此，条件可等价于：

$$
\overline{L}<m_p<\overline{R}
$$

于是整个序列被分成了 22 段，并且左段平均值小于右段平均值。

这里将 $m_p$ 再合并到 $\overline{R}$ 组成 $\overline{R_p}$，可以得到：

$$
\overline{L}<\overline{R_p} (1 \leq p\leq n - 1)
$$

因此，只要支持，前一部分平均小于后一部分平均，即成立。

另一个条件，倒着判断即可。两个条件都成立的直接输出。

{{< /collapse >}}


不过，这道题似乎要用到`__int128`，用`unsigned long long`会炸掉。

不得不感慨，仰慕`__int128`许久，也终于实实在在用上了。

### [P18197 [Kobe OI Round 1] 括号涂色](https://www.luogu.com.cn/problem/P18197)

感谢写得相当详细，逐步拆分的题解，非常好理解呢（觉得题目出得也不错，最终接就是所有 Subtask 的综合，真正做到了循循善诱，觉得当时还是应该写一下的）。对树形 DP 有了更深的理解（~~骗你的，实际上还是只会建树罢了，顶多加个 DFS~~）。 

不过个人基于题解，加上了快速幂的优化，虽然可有可无就是了（并不是复杂度的关键，这点优化可以忽略）。

依旧不开`long long`见祖宗系列，下次见到有 mod 大数值环节的一律 all in long long 就行了，不差那几个字节。

## [【LGR-318-Div.2】洛谷 12 月月赛 I & b0x_OI Round 1](https://www.luogu.com.cn/contest/362596)

下午考完四级模拟考，还剩两个小时，拼尽全力无法战胜 A 题，然后像是多年前一样，被各路大佬创飞了。（不得不说，这么多年过去，我技术上似乎没有什么长进呢）

### [P18189 Open Window](https://www.luogu.com.cn/problem/P18189)

很容易想到四个方向做前缀和，然后用二分查找，就可以通过。

## 其他

### [P1352 没有上司的舞会](https://www.luogu.com.cn/problem/P1352)

树形 dp 的模板题，还是非常简单的。

看着题解照样子写一遍，差不多就理解树形 dp 是什么一回事了。

### [P1063 [NOIP 2006 提高组] 能量项链](https://www.luogu.com.cn/problem/P1063)

对于区间 dp 的印象，也就多年前写的模板题，合并果子。

这一题和合并果子差不错，就是把加法变成了乘法，然后增加了环。

从题解那里学到一种比较方便的存环的方法（总觉得似曾相识，过去肯定有用到过的来着，怎么这次没想到，还写了个末尾判断来着），即：

```c++
for (int i = 1;i <= n;i ++){
    cin >> a [i];a [i + n] = a [i];
}
```

直接写递推脑子有点转不过来，还是记忆化搜索比较好理解呢~

不得不说，以前的题是真的简单，不像现在的 NOIP 这么丧心病狂，某种程度上来说，我当时初三就 AFO 还算是好事，不然我无法想象我参加 NOIP 2025 时的心情（~~骗你的，实际上 NOIP 都去不成~~）。

### [P3205 [HNOI2010] 合唱队](https://www.luogu.com.cn/problem/P3205)

又是一道区间 dp，不过稍微有点变形。

依旧是记忆化搜索更加好理解呢~

好吧，仔细想了下，自己还是没有完全懂的。

说到区间 dp，自己就很自然地把 $dp[i][j]$ 视为在 $[i,j]$ 区间内的总方案数，然后照着这个去看题解，就觉得好像有道理，却又觉得处处有问题，最后一知半解。

### [P1220 关路灯](https://www.luogu.com.cn/problem/P1220)

真的超级激动好吗！完全不看题解写出的一道区间 dp 的题目！

总之，之前几道题目的积累，还是提供了一定的灵感的，还是靠着记忆化搜索做出来了！

本来还担心会 TLE 的，结果一次通过呢！

很开心！

### [P1005 [NOIP 2007 提高组] 矩阵取数游戏](https://www.luogu.com.cn/problem/P1005)

依旧是区间 dp，依旧是没看题解就写出来的题目~（看来现在基础的模板向区间 dp 应该是没问题了）

第一反应，每行结果是独立的，所以对每行做贪心，然后喜提 WA 10pts。

标签都写了区间 dp，贪心当然过不了的啦！然后速速改为记忆化搜索，然后还需要开`__int128`，然后就 AC 啦！

话说，`__int128`是真的好用哎。

### [P8091 [USACO22JAN] Non-Transitive Dice B](https://www.luogu.com.cn/problem/P8091)

简单的模拟题，写着玩的。

![](cover.mp4 "~ 测试 MP4 动图 ~")