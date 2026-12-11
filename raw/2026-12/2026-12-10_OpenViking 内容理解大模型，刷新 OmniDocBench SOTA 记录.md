---
title: OpenViking 内容理解大模型，刷新 OmniDocBench SOTA 记录
date: 2026-12-10
source: https://mp.weixin.qq.com/s?__biz=MzI1MzYzMjE0MQ==&amp;mid=2247525515&amp;idx=2&amp;sn=db6f527a77589b1d82909f6658404297
account: 字节跳动技术团队
fetched_at: 2026-12-11 18:00:04 CST
article_id: db6f527a77589b1d82909f6658404297
---

OpenViking 2026-12-10 20:06 北京

  
  
*[图片]*

  
  

公式少了一个点，表格挪了一列，解析结果看起来仍然很整齐。这次 OpenViking Understanding API 的文档解析能力（内容理解大模型）升级，重点处理这些容易被忽略的错误。按 OmniDocBench 官方评测代码实测，Overall 达到 98.58。

把 PDF 转成文字后，我们通常会先看看：有没有乱码，内容是不是完整，排版乱不乱。

但有些错误，光看这些还发现不了。比如下面的公式，积分号中间有一条很短的横线，意思是 “在 Q′ 上取平均”。漏掉这条线，输出照样排得整整齐齐，公式的意思却变了。我们拿它测了 6 个模型，只有 Understanding API 认了出来。

*[图片]*

*[图片]*

*[图片]*

*[图片]*

Understanding API

TeleOCR

OXR

*[图片]*

*[图片]*

*[图片]*

OvisOCR2

PaddleOCR

MinerU

Understanding api 这次的文档解析升级，重点就是这类容易被忽略的错误：困难的公式符号，以及复杂表格的行列关系。

**01 | 空白的格子，也有信息**

再看一张没有框线的表。它的首列和中间都有空单元格，表头是 α′、β′、γ′、δ′。

解析时如果忽略这些空位，后面的内容就会往左补。输出看起来像一张完整的表，但表头已经和数值错开了。在这个样例中，TeleOCR、OvisOCR2、PaddleOCR 和 MinerU 都出现了这类问题；Understanding API 保留了空列的位置。

*[图片]*

*[图片]*

*[图片]*

*[图片]*

Understanding API

TeleOCR

OXR

*[图片]*

*[图片]*

*[图片]*

OvisOCR2

PaddleOCR

MinerU

另一张“年份—事件”表则是行出了问题。原表有 10 组对应关系，容易把开头两行 “Description” 错误合并，导致后面的年份-事件对应关系跟着错位，最后一行的事件栏空了。Understanding API 在这个样例中还原了全部 10 组对应关系。

*[图片]*

*[图片]*

*[图片]*

*[图片]*

Understanding API

TeleOCR

OXR

这些错误不一定会让页面变得难看。恰恰因为输出很整齐，检查时更容易放过去。等到拿它做检索或问答，才会发现数字、年份和对象已经对不上了。

**02 | 公式里的位置关系，也要读对**

除了指数上标，我们还对照了几种容易出错的公式：

容易分错组的方程。 原图是两组并排的方程，每组两行，右侧的u/v = u₀/v₀ 单独成式。5 个对比模型有的漏行，有的多写等式，有的分错组；只有 Understanding API 完整保留了两组方程，并把右侧等式留在括号外。

连在一起的复合上标。原式中的 μ 带有 ♯ 和撇号。部分模型漏了撇号，OvisOCR2 的 LaTeX 嵌套也出现了错误；Understanding API 保留了两个符号及其层级。

箭头上下的标注。原图中，箭头上方是 t → 0，下方是 C∞。对比输出里出现了漏掉下方标注、把标注挤进主行，或上下颠倒的情况；Understanding API 还原了它们的位置。

下标里面还有上标。H′ 的下标是 j⁰，其中 0 属于 j。TeleOCR 漏了这个 0；Understanding API 保留了这一层关系。

识别这类公式，不能只把出现过的字符抄出来。哪个符号在谁的上方、哪个标注属于哪一层，都要和原图对应。上面的结果也只说明这些具体样例的表现，其他文档仍需要逐页验证。

*[图片]*

*[图片]*

*[图片]*

*[图片]*

Understanding API

TeleOCR

OXR

*[图片]*

*[图片]*

*[图片]*

OvisOCR2

PaddleOCR

MinerU

*[图片]*

*[图片]*

*[图片]*

*[图片]*

Understanding API

TeleOCR

OXR

*[图片]*

*[图片]*

*[图片]*

OvisOCR2

PaddleOCR

MinerU

*[图片]*

*[图片]*

*[图片]*

*[图片]*

Understanding API

TeleOCR

OXR

*[图片]*

*[图片]*

*[图片]*

OvisOCR2

PaddleOCR

MinerU

*[图片]*

*[图片]*

*[图片]*

Understanding API

TeleOCR

**03 | 放到完整评测里，结果是多少**

截至 2026 年 12 月 10 日，在 OmniDocBench v1.6_full 榜单上 Understanding API 得分为 98.58 分，PaddleOCR-VL-1.8 得分为 97.43，Understanding API 高出 1.15 分，效果最优。同时，在 PureDocBench 榜单上，Understanding API 取得 80.45 分，比第二名高出 0.76 分，同样取得了总分 SOTA。

复测脚本已经开源，按仓库说明可以自己跑一遍：

[https://github.com/volcengine/OpenViking/tree/main/benchmark/document_understanding](https://github.com/volcengine/OpenViking/tree/main/benchmark/document_understanding)

*[图片]*

*[图片]*

*[图片]*

*[图片]*

*[图片]*

*[图片]*

*[图片]*

*[图片]*

*[图片]*

**04 | 拿自己的文档试一试**

这次升级的文档解析能力已在 Understanding API 中提供。

如果你在处理题库、论文、财报或技术手册，可以先挑几页公式多、表格复杂的内容试试。检查时，除了正文，也留意指数上标、上下标、空单元格，以及年份和数值是否还对应原来的行列。

解析准确，能减少后续检索和问答的一类错误来源。至于在你的文档上表现如何，拿实际样本对一遍会更有用。

想亲自体验 Understanding API，点击**「阅读原文」**打开即可直接上手试用。

🚀 **上手试用，前 50 文档免费：**

[https://www.volcengine.com/product/openviking-service](https://www.volcengine.com/product/openviking-service)

🌟**开****源 OpenViking：**

访问 GitHub 仓库，为我们点亮一颗 Star！

[https://github.com/volcengine/OpenViking](https://github.com/volcengine/OpenViking)

❓三分钟测出你是哪种 Agent 饲养员选择属于你的 OpenViking

[https://blog.openviking.ai/post/should-you-use-openviking/](https://blog.openviking.ai/post/should-you-use-openviking/)

💬 加入飞书交流群&微信群！

*[图片]*

*[图片]*

[阅读原文](https://openviking.ai/understanding-api?utm_medium=social%5cx26amp;utm_source=wechat_bytetech%5cx26amp;utm_campaign=ov_omnidocbench_sota_20261210%5cx26amp;ov_target=landing)

[跳转微信打开](https://wechat2rss.xlab.app/link-proxy/?k=5e27b732&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzI1MzYzMjE0MQ%3D%3D%26mid%3D2247525515%26idx%3D2%26sn%3Ddb6f527a77589b1d82909f6658404297)
