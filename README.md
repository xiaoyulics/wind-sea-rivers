<a href="https://github.com/xiaoyulics/wind-sea-rivers/raw/refs/heads/main/wind-sea-rivers.pdf"><img src="./cover.png" width="100%" alt="风、海与河　从一片落叶读懂中国自然地理"></a>

<div align="center">

### 一本从小学减法讲到纳维–斯托克斯方程的高中地理书

**[免费下载全书 ↓](https://github.com/xiaoyulics/wind-sea-rivers/raw/refs/heads/main/wind-sea-rivers.pdf)**　 ·　 **[先读铁路章](https://github.com/xiaoyulics/wind-sea-rivers/raw/refs/heads/main/rail-journey.pdf)**　 ·　 **[下载交互版](https://github.com/xiaoyulics/wind-sea-rivers/raw/refs/heads/main/index.html)**

357 页　 /　 24 个中国案例　 /　 30 幅地图与配套剖面　 /　 24 项交互实验

</div>

<br>

**第 8 页，第一道算式是 15 − 7。** 一片银杏叶漂过两根木桩。你第一次按下秒表，读数是 7 秒，第二次是 15 秒。它漂了 8 秒。

**翻过 60 页，还是那片叶子。** 第 68 页的河道渐渐收窄。上游的测速仪整天报每秒 1 米。往下游走 100 米，第二台整天报每秒 2 米。两台仪器的读数都没变。

## 那片叶子怎么就加速了？

![在定常流里，随水漂流的银杏叶从每秒 1 米加速到每秒 2 米，两处测站的读数始终不变。](./leaf.gif)

站在岸上，你每次看的是**同一个地方**。跟着叶子走，你每次看的是**同一团水**。哪怕每个地方的流速都不随时间变，叶子也会不断漂进流速更快的河段。

读到这里，你就能认出纳维–斯托克斯方程里的**对流项**了。

<details>
<summary><b>试着算一遍　·　漂到第 50 米时，叶子的加速度有多大？</b></summary>

假定叶子紧跟水流，沿河每前进一米，流速都增加 0.01 米每秒。到第 50 米，叶子的速度正好是每秒 1.5 米。

把「一秒走多远」乘以「每走一米，速度增加多少」，就得到了这一刻的加速度。

$$1.5  \times  \frac{2-1}{100}=0.015\ \mathrm{m/s^2}$$

现在把沿河位置写成 $x$，时间写成 $t$，水速写成 $u$。在这条一维河道里，跟着水走时感受到的加速度，可以拆成两部分。

$$\frac{Du}{Dt}=\frac{\partial u}{\partial t}+u\frac{\partial u}{\partial x}$$

右边第一项是站在原地等来的变化，在这道题里等于零。第二项是走到别处遇到的变化，正是你刚才算出的那个乘积。

完整推导见第 68–69 页。动图按书中的理想速度场计算，水面上的橙色叶片走完全程约需 69.3 秒。

</details>

<br>

## 为什么要重写一本高中地理书？

我们很容易记住「背风坡下沉增温」。可如果有一天，你在乌鲁木齐过冬，天还没亮，窗外一小时暖了 **15.5 ℃**，又在下一小时冷了 **18.6 ℃**，你会先去看什么？山口的风，头顶的暖空气，还是楼下的温度计？

这是 2021 年 2 月 19 日发生的事。只看凌晨三点和五点，这两小时就只剩下「降温 3.1 ℃」。**最值得解释的一个钟头，恰好从纸上消失了。**

《风、海与河》想让你在离开课本以后，遇到一个从没见过的地方，也知道该找哪张图，先算哪个数，还缺哪一条证据。

| 翻到这里 | 先猜，再看观测 |
| :--- | :--- |
| **风**　124–127 页 | 乌鲁木齐天亮前的那阵暖风，为什么有时吹过头顶，有时却能吹到街上？ |
| **海**　193–196 页 | 海南岛东岸，海面上看不清冷水带。仪器下到三四十米，温差却超过 7 ℃。冷水从哪里来？ |
| **河**　248–250 页 | 五条河每秒送进鄱阳湖 781 立方米水。湖口的出湖流量却写着 **−1080**。这一秒，湖里多了多少水？ |

<details>
<summary>揭开鄱阳湖的答案</summary>

水文站把「从湖里流向长江」定为正方向。负号告诉你，那一刻，长江也在往湖里送水。

只计这两笔，净流入量是 **781 − (−1080) = 1861 立方米每秒**。这是 2025 年 10 月 2 日 8 时的瞬时账。要算一整天的蓄水变化，还需把全天流量加起来，并补上湖面降雨、蒸发等收支。

</details>

<br>

## 最后一章，带上秒表去成都

**北京西　→　郑州东　→　西安北　→　汉中　→　广元　→　成都东**

列车驶进秦岭，车窗忽然成了镜子。四分钟后，对面乘客的脸又让位给树梢和山谷。

假如一路保持每小时 240 千米，从你这扇窗进洞算到出洞，就能估出隧道长约 16 千米。

**刚才那四分钟，你头顶的山有多厚？**

[![图 28　沿东经 108.19° 从关中向汉中走。地图上的点与右侧的地表高程一一对应。](./qinling.gif)](https://github.com/xiaoyulics/wind-sea-rivers/raw/refs/heads/main/index.html)

沿黑线走，右侧画出的是地表的起伏。橙色虚线只连接途经城市。要算头顶的山有多厚，还得拿到隧道的位置和高程，把两条线对到同一个地方。

再往前，火车穿过黄河与长江的分水岭。那一刻，列车可能还在爬坡。

**[坐上这趟车，免费试读第十八章 →](https://github.com/xiaoyulics/wind-sea-rivers/raw/refs/heads/main/rail-journey.pdf)**　23 页，含地图、剖面和资料出处。

<details>
<summary>翻看四张原书内页</summary>

![第十八章扉页、北京到成都的地形图、天山北坡的焚风、秦岭主脊下的隧道](./pages.png)

</details>

## 从哪一页开始？

**从零开始。** 先读第 8 页。前 14 课从秒表、比例尺和一毫米的雨讲起。等到需要知道「这一瞬间有多快」，导数才出场。定义、引理、证明和练习解答都放在问题旁边。

**喜欢数学。** 从第 68 页的物质导数读到第 86 页的旋转流体方程。接下来，拿同一组方程去算高空风、沿岸上升流和弯道里的泥沙。每划掉一项，先估算它有多大。

**想带学生上一节课。** 直接翻到第 324 页。遮住四座城市的名字，只给全班十二个月的气温和降水。每组除了报出地名，还得拿出一条能排除另一个城市的证据。

### 把书带走

| 文件 | 里面有什么 |
| :--- | :--- |
| [全书 PDF](https://github.com/xiaoyulics/wind-sea-rivers/raw/refs/heads/main/wind-sea-rivers.pdf) | 357 页，含可点击目录、数学索引、地图索引和参考资料。 |
| [离线交互版](https://github.com/xiaoyulics/wind-sea-rivers/raw/refs/heads/main/index.html) | 下载 HTML 后用浏览器打开。拖动剖面滑尺、改变实验参数、导出自己的笔记。关闭或刷新前请先导出笔记。 |
| [可编辑书稿](https://github.com/xiaoyulics/wind-sea-rivers/raw/refs/heads/main/source.zip) | Markdown 正文、110 幅教学图、制图程序、排版与交互源码。解压后先看《使用说明》。 |
| [地形采样表](./profiles.csv) | 16,837 个采样点。用距离和高程两列，就可以自己重画一条剖面。 |
| [宣传海报](./poster.png)　·　[整套下载](https://github.com/xiaoyulics/wind-sea-rivers/archive/refs/heads/main.zip) | 海报适合竖屏分享。整包包含以上文件与[校验表](./SHA256SUMS)。 |

<details>
<summary><b>地图怎么画的？数据和插图从哪里来？</b></summary>

地形与海底高程来自 [NOAA NCEI · ETOPO 2022 v1](https://doi.org/10.25921/fd45-gt74) 的 60 角秒地表网格。剖面沿指定经线或纬线作双线性插值，竖向放大倍数随版面而变。秦岭动图和第 314 页取同一条线，纵横比例不同。

海岸、水系和湖泊取自 [Natural Earth](https://www.naturalearthdata.com/)，城市参考点据 [GeoNames](https://www.geonames.org/) 筛选、译注，原坐标按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 提供。气候常值取自 [日本气象厅](https://ds.data.jma.go.jp/gmd/tcc/tcc/products/climate/normal/)。制图说明见第 337 页，观测资料和文献可从正文跳转核对。

书中版画、题图和海报由图像模型生成。定量地图、剖面、物理示意和两幅动图分别依据数据或模型绘制。教学图不可用于铁路工程或航道测量。

</details>

---

**如果只给家乡出一道地理题，你会问什么？**

[留下一条当地的观察](https://github.com/xiaoyulics/wind-sea-rivers/issues/new)　·　[指出一处值得重算的地方](https://github.com/xiaoyulics/wind-sea-rivers/issues/new?title=勘误%20%E2%80%94%20第%20页)

喜欢这本书，欢迎点一颗 **Star**，或把[这趟火车](https://github.com/xiaoyulics/wind-sea-rivers/raw/refs/heads/main/rail-journey.pdf)发给一个曾经讨厌背地理的人。

