# DMIT 带宽测试完整指南：测试 IP、Looking Glass 地址、各机房实测速度一览，购买前必看这篇

买 VPS 之前不先测一下速度，就像买鞋不试穿直接下单——大概率会后悔。

DMIT 是圈子里公认线路质量不错的商家，但"好"到底好在哪、具体快多少，嘴上说没用，数据说话。这篇文章把 DMIT 各机房的**测试 IP、Looking Glass 地址、实测速度数据**全部整理出来，你自己动手 ping 几下，心里就有数了。

---

## DMIT 是什么：一句话定义

**DMIT 是一家成立于 2018 年的美籍华人 VPS 服务商，主营美国洛杉矶、中国香港、日本东京三个机房，核心卖点是 CN2 GIA / CMIN2 / AS9929 等面向中国大陆的优化线路，全线采用 AMD EPYC 处理器和 KVM 虚拟化。**

不超售、支持支付宝、有中文客服——这三点让它在国内用户里积累了相当多的固定用户群体。

---

## DMIT 带宽测试：各机房测试 IP 和 LG 地址汇总

DMIT 官方提供了 Looking Glass（LG）工具，可以直接从服务器发起 ping、traceroute、速度测试。这是**最准确的带宽测试方式**，比随便找个 speedtest 节点靠谱得多。

| 机房 | 线路类型 | 测试 IPv4 | Looking Glass 地址 |
|---|---|---|---|
| 洛杉矶 LAX Pro | 三网 CN2 GIA | 154.17.2.2 | [lg.dmit.sh/?server=lax-pro](https://lg.dmit.sh/?server=lax-pro) |
| 洛杉矶 LAX EB | 三网 CMIN2/AS9929 | 154.17.226.2 | [lg.dmit.sh/?server=lax-eb](https://lg.dmit.sh/?server=lax-eb) |
| 洛杉矶 LAX T1 | 国际线路 | 174.136.204.135 | [lg.dmit.sh/?server=lax-t1](https://lg.dmit.sh/?server=lax-t1) |
| 香港 HKG Pro | 三网 CN2 GIA | — | [lg.dmit.sh/?server=hkg-pro](https://lg.dmit.sh/?server=hkg-pro) |
| 香港 HKG T1 | 国际线路 | 154.12.176.28 | [lg.dmit.sh/?server=7](https://lg.dmit.sh/?server=7) |
| 日本 TYO Pro | 三网 CN2 GIA | 154.12.190.32 | [lg.dmit.sh/?server=8](https://lg.dmit.sh/?server=8) |

**官方 Looking Glass 总入口**：[lg.dmit.sh](https://lg.dmit.sh/)

测试方法很简单：进 LG 页面，填入你本地 IP 或目标 IP，选 ping 或 traceroute，直接看结果。

---

## 如何用测试 IP 做 DMIT 带宽测试

不同的测试目的，用不同的工具。

### 方法一：直接 ping 测试 IP（最简单）

打开终端或命令提示符：

bash
ping 154.17.2.2       # 测试洛杉矶 Pro 线路延迟
ping 154.12.190.32    # 测试日本 TYO Pro 延迟
ping 154.12.176.28    # 测试香港 T1 延迟


洛杉矶 Pro 到国内三大运营商的延迟，根据多位用户在 VPS 评测社区的实测数据，通常在 **150–180ms** 之间。香港机房因物理距离近，延迟普遍在 **20–50ms**。

### 方法二：通过 Looking Glass 做路由追踪

进 LG 页面，用 traceroute 追踪路由路径。这个能告诉你数据包走了哪条路——是真 CN2 GIA，还是绕了一圈其他线路。买之前必测。

### 方法三：下载测速文件

在 VPS 机器上执行：

bash
wget -O /dev/null http://lax.speedtest.dmit.io/100mb.bin


看实际下载速率，这才是真实带宽表现。晚高峰（20:00–23:00）测出来的数据最有参考价值。

根据 VPSDeck 的实测报告（2026年2月），LAX Pro 在国内晚高峰时段全国各省三大运营商丢包率接近 0，去程路由表现稳定。

---

## 各机房实测速度数据参考

### 洛杉矶 LAX.EB.Pocket 实测（来源：DMIT中文网，2024年4月）

这组数据是多位用户关注的 EB 系列真实表现：

| 测速节点 | 下载速率 | 上传速率 | 延迟 |
|---|---|---|---|
| 移动 北京 | 474 Mbps | 448 Mbps | 151 ms |
| 移动 河南郑州 | 189 Mbps | 168 Mbps | 151 ms |
| 电信 江苏苏州 | 208 Mbps | 449 Mbps | 152 ms |
| 联通 海南三亚 | 166 Mbps | 124 Mbps | 168 ms |
| 电信 四川成都 | 130 Mbps | 124 Mbps | 160 ms |

移动的表现明显强于电信和联通，这和 EB 系列走 CMIN2 的路由策略一致。

### 重要提示

晚高峰数据和白天数据差别可能很大。上面这组测试是一般时段，你自己测的时候最好选 **晚上 8–11 点**，那才是最能说明问题的数据。

---

## DMIT 三大机房横向对比

选哪个机房，说白了就三个维度：**延迟、价格、使用场景**。

| 机房 | 代表线路 | 到国内延迟 | 起步价格 | 适合场景 |
|---|---|---|---|---|
| 洛杉矶 LAX Pro | CN2 GIA | 150–180ms | $88.88/年（AN4.TINY） | 科学上网、外贸建站、流量转发 |
| 洛杉矶 LAX EB | CMIN2 + AS9929 | 150–180ms | $88.88/年（AN4.TINY） | 性价比优先、移动用户多 |
| 洛杉矶 LAX T1 | 国际线路 | 较高 | $14.90/月 | 大流量业务、国际站 |
| 香港 HKG Pro | CN2 GIA + AS9929 | 20–50ms | 价格较高 | 低延迟刚需、游戏加速、实时API |
| 香港 HKG T1 | 国际线路 | 较低 | $36.9/年起 | 落地节点、中转使用 |
| 日本 TYO Pro | CN2 GIA + AS9929 | 60–100ms | — | 香港节点缺货时的替代方案 |

**一句话总结**：延迟敏感选香港，价格敏感选洛杉矶 EB，流量敏感选 T1 大流量系列。

---

## DMIT 完整套餐价格表

价格数据来源：DMIT 官网（参考 2026 年 4 月数据，以官网实时显示为准）。

### 洛杉矶 Premium（LAX Pro）- 三网 CN2 GIA

**AN4 平台（入门款）**

| 套餐 | CPU | 内存 | 硬盘 | 月流量 | 带宽 | 价格 | 购买 |
|---|---|---|---|---|---|---|---|
| TINY | 1核 | 2GB | 20GB | 1000GB | 1Gbps | $88.88/年 | [ 以 $88.88/年入手 CN2 GIA](https://www.dmit.io/aff.php?aff=18446&pid=237) |
| Pocket | 2核 | 2GB | 40GB | 1500GB | 4Gbps | $159.98/年 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=238) |
| STARTER | 2核 | 2GB | 80GB | 3000GB | 10Gbps | $29.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=239) |
| MINI | 4核 | 4GB | 80GB | 5000GB | 10Gbps | $58.88/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=240) |
| MICRO | 4核 | 4GB | 160GB | 7000GB | 10Gbps | $74.99/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=241) |
| MEDIUM | 6核 | 8GB | 160GB | 15000GB | 10Gbps | $168.88/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=242) |
| LARGE | 8核 | 16GB | 320GB | 25000GB | 10Gbps | $338.88/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=243) |
| GIANT | 12核 | 24GB | 640GB | 50000GB | 10Gbps | $619.99/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=244) |

**AN5 平台（新款，AMD EPYC 9005）**

| 套餐 | CPU | 内存 | 硬盘 | 月流量 | 带宽 | 价格 | 购买 |
|---|---|---|---|---|---|---|---|
| TINY | 1核 | 2GB | 20GB | 1000GB | 1Gbps | $119.99/年 | [ 选择 AN5 新平台](https://www.dmit.io/aff.php?aff=18446&pid=100) |
| Pocket | 2核 | 2GB | 40GB | 1500GB | 4Gbps | $203.90/年 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=137) |
| STARTER | 2核 | 2GB | 80GB | 3000GB | 10Gbps | $38.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=56) |
| MINI | 4核 | 4GB | 80GB | 5000GB | 10Gbps | $76.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=58) |
| MICRO | 4核 | 4GB | 160GB | 7000GB | 10Gbps | $99.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=81) |
| MEDIUM | 6核 | 8GB | 160GB | 15000GB | 10Gbps | $219.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=82) |
| GIANT | 12核 | 24GB | 640GB | 50000GB | 10Gbps | $839.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=98) |

### 洛杉矶 Eyeball（LAX EB）- 三网 CMIN2 / AS9929

**AN4 平台**

| 套餐 | CPU | 内存 | 硬盘 | 月流量 | 带宽 | 价格 | 购买 |
|---|---|---|---|---|---|---|---|
| TINY | 1核 | 2GB | 20GB | 1500GB | 2Gbps | $88.88/年 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=245) |
| Pocket | 2核 | 2GB | 40GB | 3000GB | 4Gbps | $159.98/年 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=246) |
| STARTER | 2核 | 2GB | 80GB | 5000GB | 10Gbps | $29.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=247) |
| MINI | 4核 | 4GB | 80GB | 10000GB | 10Gbps | $58.88/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=248) |
| MICRO | 4核 | 4GB | 160GB | 14000GB | 10Gbps | $74.99/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=249) |
| MEDIUM | 6核 | 8GB | 160GB | 30000GB | 10Gbps | $168.88/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=250) |
| LARGE | 8核 | 16GB | 320GB | 50000GB | 10Gbps | $338.88/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=251) |
| GIANT | 12核 | 24GB | 640GB | 100000GB | 10Gbps | $619.99/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=252) |

**AN5 平台**

| 套餐 | CPU | 内存 | 硬盘 | 月流量 | 带宽 | 价格 | 购买 |
|---|---|---|---|---|---|---|---|
| TINY | 1核 | 2GB | 20GB | 1500GB | 2Gbps | $119.99/年 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=189) |
| Pocket | 2核 | 2GB | 40GB | 3000GB | 4Gbps | $203.90/年 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=190) |
| STARTER | 2核 | 2GB | 80GB | 5000GB | 10Gbps | $38.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=191) |
| MINI | 4核 | 4GB | 80GB | 10000GB | 10Gbps | $76.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=192) |
| MICRO | 4核 | 4GB | 160GB | 14000GB | 10Gbps | $99.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=193) |
| MEDIUM | 6核 | 8GB | 160GB | 30000GB | 10Gbps | $219.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=194) |
| GIANT | 12核 | 24GB | 640GB | 100000GB | 10Gbps | $839.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=196) |

### 洛杉矶 Tier 1（LAX T1）- 国际线路大流量

| 套餐 | CPU | 内存 | 硬盘 | 流量 | 带宽 | 价格 | 购买 |
|---|---|---|---|---|---|---|---|
| V2C2G | 2核 | 2GB | 40GB | 5000GB | 10Gbps | $14.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=169) |
| V2C4G | 2核 | 4GB | 80GB | 10000GB | 10Gbps | $23.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=170) |
| V4C4G | 4核 | 4GB | 120GB | 20000GB | 10Gbps | $36.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=171) |
| V4C8G | 4核 | 8GB | 160GB | 40000GB | 10Gbps | $52.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=180) |
| V8C16G | 8核 | 16GB | 240GB | 80000GB | 10Gbps | $119.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=172) |
| V12C24G | 12核 | 24GB | 320GB | 160000GB | 10Gbps | $199.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=173) |

T1 系列的最大亮点：**流量耗尽不停机，切换至限速模式继续运行**（洛杉矶限速 100Mbps，香港/日本限速 50Mbps）。有大流量需求、不能承受服务中断的场景，T1 是认真要考虑的选项。

👉 [对比所有套餐，选最适合你的方案](https://www.dmit.io/aff.php?aff=18446)

---

## 当前可用优惠码整理

以下优惠码来源于 DMIT 官方活动记录，使用前建议在结账页面验证是否有效：

| 优惠码 | 适用范围 | 折扣力度 | 类型 |
|---|---|---|---|
| `LAX-EB-LAUNCH-NON-MONTHLY-RECURRING-20OFF` | LAX EB TINY 及以上，非月付 | 8折 | 循环优惠 |
| `2025-TYO-T1-HI-GSL-NON-MONTHLY-30OFF` | TYO T1 TINY+，季付及以上 | 7折 | 东京T1专属 |
| `2025-TYO-T1-HI-GSL-MONTHLY-10OFF` | TYO T1 TINY+，月付 | 9折 | 东京T1专属 |
| `202510_HKG_TYO_PRO_20OFF_RECURRING` | HKG Pro / TYO Pro，季付及以上 | 8折 | 循环折扣 |
| `202510_HKG_TYO_T1_30OFF_RECURRING` | HKG T1 / TYO T1，季付及以上（不含WEE） | 7折 | 循环折扣 |

输入位置：在订单页面找到 **"Apply Promo Code"** 输入框，填入后点击 "Validate Code" 验证。

---

## 用户口碑怎么样

根据 GitHub 和 VPS 评测社区多个用户的使用反馈来看，DMIT 的口碑分化比较清晰：

**正面评价集中在**：CN2 GIA 线路晚高峰依然稳定，丢包率极低；硬件不超售，配置数字就是实际可用数字；IP 被墙有免费换 IP 机制（15天一次，满足条件即可申请）；定期硬件升级、已购用户同步受益。

**常见吐槽**：日常价格偏高，香港和日本节点经常缺货，对预算有限的用户不够友好。

说到底：DMIT 适合那些**已经被便宜 VPS 的不稳定折腾过、愿意多花点钱换稳定性**的用户。纯粹跑实验、低流量个人项目，它家的性价比确实算不上最优。

---

## 退款政策

DMIT 目前支持：**3天内流量使用不超过 30GB，全额退款**；1个月内可按剩余价值退款（原路退款可能扣支付手续费，退至账户余额免手续费）。

这个政策意味着你可以放心先买一台测试，不合适还有机会退。

---

## FAQ：常见问题解答

**Q：DMIT 的带宽测试 IP 是哪个，怎么 ping？**

A：各机房主要测试 IP——洛杉矶 Pro：154.17.2.2，洛杉矶 T1：174.136.204.135，香港 T1：154.12.176.28，日本 TYO Pro：154.12.190.32。直接在终端输入 `ping [IP地址]` 即可。更详细的路由追踪用 Looking Glass：https://lg.dmit.sh/

**Q：DMIT 带宽测试应该看什么时间段的数据？**

A：晚高峰（北京时间 20:00–23:00）。这段时间国内出口带宽最拥挤，测出来的延迟和速度才最有参考价值。白天测的数据往往偏好看，不代表实际使用体验。

**Q：LAX Pro 和 LAX EB 的 DMIT 带宽测试结果差多少？**

A：路由策略不同，但实测延迟差距不大，洛杉矶到国内都在 150–180ms 区间。真正的差别在于稳定性——Pro 走三网 CN2 GIA，峰值期更抗压；EB 走 CMIN2+AS9929，价格便宜约 25%，移动网络用户体验相近。

**Q：IP 被墙了怎么办？**

A：LAX Pro 和 EB 系列支持自助更换 IP，购买满 7 天后每 15 天可免费申请一次（需满足条件）。香港和东京系列需要提交工单人工审核，通常 24 小时内处理。

**Q：DMIT 支持哪些付款方式？**

A：支付宝、微信、PayPal、信用卡均可。国内用户用支付宝或微信直接付款，无需绕路。

---

## 结语：测试数据摆在这里，自己判断

选 VPS 这件事，别人说好没用，数据说好才算数。

DMIT 把测试 IP 和 LG 工具都公开了，说明它家对自己的线路有底气。你现在有了所有测试工具和地址，花十分钟 ping 一下几个机房，做个 traceroute 看看路由，晚高峰跑一次速度测试——那比读任何评测文章都管用。

测完觉得合适，再去下单。不合适，三天内退款，完全没有损失。

👉 [前往 DMIT 查看最新套餐与优惠](https://www.dmit.io/aff.php?aff=18446)
