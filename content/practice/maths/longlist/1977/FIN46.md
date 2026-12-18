---
title: "IMO 1977 LL FIN46"
description: "f を実数の集合上で定義された厳密に増加する関数とします。"
date: "2026-05-29T11:51:44+07:00"
tags: ["imo", "longlist", "mathematics", "olympiad"]
categories: ["mathematics"]
year: 1977
type: "longlist"
origin: "FIN"
weight: 197700046
draft: false
---

#IMO 1977 LL FIN46

 **起源:** FIN

 ## 問題

 f を実数の集合上で定義された厳密に増加する関数とします。 
数字。 x 実数と t 正の場合、次のように設定します。 
g(x, t) = f(x + t) −f(x)
 f(x) −f(x −t)。 
不等式があると仮定します
 2−1 < g(x, t) < 2
 x = 0 の場合、すべての正の t と、すべての t \leq|x| に対して成り立ちます。 さもないと。 
それを見せてください
 14−1 < g(x, t) < 14
 すべての実数 x と正の t に対して。 

## 解決策

 t > |x| の場合のみを考慮する必要があります。 一般性を失うことはありません
 x > 0 と仮定します。 
以下から見積もりを取得するには、次のように設定します
 a1 = f
 
 −x + t
 
 −f(−(x + t))、
 a2 = f(0) −f
 
 −x + t
 
 、
 a3 = f
 x + t
 
 −f(0)、
 a4 = f(x + t) −f
 x + t
 
 。 
−(x + t) < x −t かつ x < (x + t)/2 なので、 f(x) −f(x −t) \leq となります。 
a1 + a2 + a3。 2−1 < aj+1/aj < 2 なので、次のようになります。 
g(x, t) >
 a4
 a1 + a2 + a3
 >
 a3/2
 4a3 + 2a3 + a3
 = 14−1。 
上記から推定値を取得するには、次のように設定します。 

b1 = f(0) −f
 
 −x + t
 
 、
 b2 = f
 x + t
 
 −f(0)、
 b3 = f
 2(x + t)
 
 −f
 x + t
 
 、
 b4 = f(x + t) −f
 2(x + t)
 
 。 
t < 2x の場合、x −t < −(x + t)/3 となり、f(x) −f(x −t) \geqb1 となります。 
t \geq2x の場合、(x + t)/3 \leqx となり、f(x) −f(x −t) \geqb2 となります。 以来
 2−1 < bj+1/bj < 2 となります。 
g(x, t) < b2 + b3 + b4
 min{b1, b2} < b2 + 2b2 + 4b2
 b2/2
 = 14。
