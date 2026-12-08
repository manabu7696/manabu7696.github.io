---
title: PINN(Physics-Informed Neural Network)簡介
description: 稍微簡單介紹一下PINN是什麼
slug: pinn_introduction
date: 2026-12-08 11:00:00+0800
image: https://i.ibb.co/jPxwN4QD/PINN-001.png
categories:
    - Information Technology
tags:
    - HPC
    - Deep Learning
weight: 1       # You can add weight to some posts to override the default sorting (date descending)
---

## Neural Network (神經網路)

在一開始，我們需要先了解一下 Neural Network 到底是什麼，並且順便了解一下它和 Deep Learning 又有什麼關係。

Deep Learning 所訓練的東西其實就是 Neural Network (神經網路)，只不過由於是 "Deep Learning"，因此它所訓練的神經網路是有"深度"的，換句話說就是不只一層。

對 Neural Network 最基本的理解是它是一個長得像下圖這樣的函數

![Neural Network by Izaak Neutelings on tikz.net](https://i.ibb.co/Wvm980x8/neural-networks-004.png)

而每個神經元 (也就是上圖看到一個一個圓圓的東西) 所作的運算呢，是將上一層的神經元的輸出做線性運算後，通過一個非線性函數 (activation function，激活函數) ，並輸出到下一層。如下圖所示

![Perceptron operation by Izaak Neutelings on tikz.net](https://i.ibb.co/S74N62gG/neural-networks-009.png)

可以注意到線性運算的 $W$ 矩陣及 $b$ 向量並不是函數的輸入，在實務上也並非一組給定的常數，而是一堆未知參數，這使得神經網路具有"彈性"，可以變成任意的函數。而我們通常令這樣的未知參數所形成的向量為 $\theta$ 。

## 物理條件 -- 以 Lid-driven cavity 為例

![Lid-driven cavity by LaminarHurricane on wikipedia](https://i.ibb.co/pjQFSfdf/Lid-driven-cavity-schematic.jpg)

上圖是一個 CFD (Computational Fluid Dynamics) 中常見的題目，其條件為上壁以等速 $U$ 向右移動，其他的邊界固定 (無滑移條件 / No-slip condition，$u=0, v=0$) 。我們希望模擬、計算出在這樣的條件下，裡面的每一點的速度與壓力為何。

我們將透過這個例子探討 PINN 是如何運作的

首先，我們可以使用 Neural Network 作為一個輸入為 $(x, y)$ 坐標並輸出該點的流場速度及壓力 $(u, v, p)$ 的預測函數。

接著我們可以探討我們所預測出來的數值與物理條件的誤差。

### Residual Loss (殘差損失)

由流體力學，我們知道在裡面的流體會符合 Navier-Stokes equations。

令裡面每一點的 $x$ 方向速度為 $u(x, y)$ ， $y$ 方向速度為 $v(x, y)$ ，壓力為 $p(x, y)$

則我們可以寫出以下方程式：

$$\begin{cases}
\frac{\partial u}{\partial x} + \frac{\partial v}{\partial y} = 0\\
u \frac{\partial u}{\partial x} + v \frac{\partial u}{\partial y} = -\frac{\partial p}{\partial x} + \frac{1}{Re} \left( \frac{\partial^2 u}{\partial x^2} + \frac{\partial^2 u}{\partial y^2} \right)\\
u \frac{\partial v}{\partial x} + v \frac{\partial v}{\partial y} = -\frac{\partial p}{\partial y} + \frac{1}{Re} \left( \frac{\partial^2 v}{\partial x^2} + \frac{\partial^2 v}{\partial y^2} \right)
\end{cases}$$

移項一下可以得到：

$$\begin{cases}
\frac{\partial u}{\partial x} + \frac{\partial v}{\partial y} = 0\\
u \frac{\partial u}{\partial x} + v \frac{\partial u}{\partial y} +\frac{\partial p}{\partial x} - \frac{1}{Re} \left( \frac{\partial^2 u}{\partial x^2} + \frac{\partial^2 u}{\partial y^2} \right) = 0\\
u \frac{\partial v}{\partial x} + v \frac{\partial v}{\partial y} +\frac{\partial p}{\partial y} - \frac{1}{Re} \left( \frac{\partial^2 v}{\partial x^2} + \frac{\partial^2 v}{\partial y^2} \right) = 0
\end{cases}$$

由於上面的方程組是完美符合 Navier-Stokes equation 所會符合的式子。因此我們可以取左式的平方作為與原方程式的誤差。這樣的誤差又稱為 Residual Loss。

可寫成如下的式子：

$$\begin{align}
L_1 &= \left(\frac{\partial u}{\partial x} + \frac{\partial v}{\partial y}\right)^2\\
L_2 &= \left(u \frac{\partial u}{\partial x} + v \frac{\partial u}{\partial y} +\frac{\partial p}{\partial x} - \frac{1}{Re} \left( \frac{\partial^2 u}{\partial x^2} + \frac{\partial^2 u}{\partial y^2} \right)\right)^2\\
L_3 &= \left(u \frac{\partial v}{\partial x} + v \frac{\partial v}{\partial y} +\frac{\partial p}{\partial y} - \frac{1}{Re} \left( \frac{\partial^2 v}{\partial x^2} + \frac{\partial^2 v}{\partial y^2} \right)\right)^2
\end{align}$$

加權一下則得到下式作為整體的 Residual Loss

$$L_f = a_1L_1+a_2L_2+a_3L_3$$

### Boundary Loss (邊界損失)

顯然，我們所做的預測也必須符合題目所給出的邊界條件，因此我們也得處理計算預測及邊界給定條件的誤差，這樣的誤差記為 $L_b$

## Physics Loss (物理損失)

由上可知，我們可以透過組合 Residual Loss 及 Boundary Loss 來評估我們一開始所介紹的函數 (也就是 Neural Network) 與物理條件的誤差。

因此可以寫出以下的式子

$$L=a_fL_f+a_bL_b$$

而顯然不同的函數會有不同的誤差，而我們的函數又是由參數所決定的，因此$L$必定是$\theta$的函數。

可以表示成如下：

$$L(\theta)=a_fL_{f}(\theta)+a_bL_{b}(\theta)$$

而這樣使用物理條件進行神經網路評估的技術就稱為 PINN

## Optimization (最佳化)

那我們要如何找到最好的那個函數呢？這是在整個 Deep Learning 過程中非常重要的一個環節。由以上的討論，我們知道可以透過選出一個最好的 $\theta$  來達成這件事。而我們又有了評估函數好壞的 $L(\theta)$ (代表與物理條件的誤差) ，因此我們只要找到一個 $\theta^{\star}$ 使得 $L(\theta^{\star})$ 為最小值即可。

但如果我們將 $L(\theta)$ 對 $\theta$ 的其中兩個分量作圖可能會長得像下圖 (也就是二維投影)

![Loss Landscapes from marcellodebernardi/loss-landscapes at github.com](https://i.ibb.co/JwzTwp8p/loss-landscape.png)

因為神經網路的參數量成千上萬，因此對整個 $L(\theta)$ 而言，它是一個在高維空間中的函數，我們無法對它作圖。不過我們可以透過思考低維度如何得到最小值的方法，進而推廣至高維度的情況。

其中一個有名的方法就是梯度下降 (Gradient descent) ，直覺上可以想像成在上圖看到的地形中根據斜率往低的方向滾。

而在 PINN 中我們常用的最佳化演算法是 Adam (Gradient descent的加強版) + L-BFGS (一種擬牛頓法)

由於文章篇幅，我們不展開討論這些演算法。但這些演算法在神經網路的訓練中扮演非常重要的角色。
