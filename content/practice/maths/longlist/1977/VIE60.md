---
title: "IMO 1977 LL VIE60"
description: "x0、x1、...と仮定します。 。 。 , xn は整数で、x0 > x1 > \cdot \cdot \cdot > xn です。"
date: "2026-05-29T11:51:44+07:00"
tags: ["imo", "longlist", "mathematics", "olympiad"]
categories: ["mathematics"]
year: 1977
type: "longlist"
origin: "VIE"
weight: 197700060
draft: false
---

#IMO 1977 LL VIE60

 **出身地:** VIE

 ## 問題

 x0、x1、...と仮定します。 。 。 , xn は整数で、x0 > x1 > \cdot \cdot \cdot > xn です。 
数値 |F(x0)|、|F(x1)|、|F(x2)|、... のうちの少なくとも 1 つであることを証明します。 。 。 、
 |F(xn)|、ここで
 F(x) = xn + a1xn−1 + \cdot \cdot \cdot + an、
 ai \inR、i = 1、. 。 。 、ん、
 は n より大きいです!
 2n 。 

## 解決策

 ラグランジュの補間公式により、次のようになります。 
F(x) =
 n
 
 j=0
 F(xj)
 $
 i̸=j(x −xj)
 $
 i̸=j(xi −xj)。 
F(x) の先頭の係数は 1 であるため、次のようになります。 
1 =
 n
 
 j=0
 F(xj)
 $
 i̸=j(xi −xj) 。 
以来

 -
 i̸=j
 (xi −xj)

 =
 j−1
 -
 i=0
 |xi −xj|
 n
 -
 i=j+1
 |xi −xj| \geqj!(n −j)!,

 私たちは持っています
 1\leq
 n
 
 j=0
 |F(xj)|
 $
 i̸=j(xi −xj)

 \leq1
 ん！ 
n
 
 j=0
 n
 j
 
 |F(xj)| \leq2n
 ん！ 最大 |F(xj)|。 
ここで、必要な不等式がすぐに続きます。
