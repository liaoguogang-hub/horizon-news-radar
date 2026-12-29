---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

> 从 147 条内容中筛选出 37 条重要资讯。

---

1. [存在 26 年的 glibc 漏洞可导致权限提升至 root](#item-1) ⭐️ 9.0/10
2. [黑客从谷歌测试环境窃取 Gemini 模型代码](#item-2) ⭐️ 9.0/10
3. [仓库声称证明朗兰兹互反性与广义黎曼猜想](#item-3) ⭐️ 9.0/10
4. [ConfusedTCP 可远程破坏 Linux 内核内存](#item-4) ⭐️ 9.0/10
5. [Marlin-4B 主打每秒 115 个词元及竞争性基准成绩](#item-5) ⭐️ 8.0/10
6. [首次实现 MD5 与 SHA-1、SHA-0 组合碰撞](#item-6) ⭐️ 8.0/10
7. [首次探测到系外行星β Pictoris b 的极光射电辐射](#item-7) ⭐️ 8.0/10
8. [中国护照签发证书发现脆弱 RSA 密钥](#item-8) ⭐️ 8.0/10
9. [莫里斯蠕虫原始源代码在 38 年后被找回](#item-9) ⭐️ 8.0/10
10. [Anthropic 移除 Claude 未公开的设备扫描模块](#item-10) ⭐️ 8.0/10
11. [欧洲实时电力全景](#item-11) ⭐️ 7.0/10
12. [Anthropic 的安全承诺面临商业利益冲突](#item-12) ⭐️ 7.0/10
13. [构建支持模块的 C++ 构建系统](#item-13) ⭐️ 7.0/10
14. [OpenSSH 10.7 正式发布](#item-14) ⭐️ 7.0/10
15. [英伟达加码 AI 实验室与机器人初创企业](#item-15) ⭐️ 7.0/10
16. [Lemon-pi 将统一模型工件引入 Pi](#item-16) ⭐️ 7.0/10
17. [从零构建古怪的小型语言模型](#item-17) ⭐️ 6.0/10
18. [隐私应是手段而非最终目标](#item-18) ⭐️ 6.0/10
19. [Troomi 儿童 GPS 追踪器未达到其安全承诺](#item-19) ⭐️ 6.0/10
20. [波特兰市政府为何失去昔日的高效](#item-20) ⭐️ 6.0/10
21. [EWM 提供 Emacs 原生的 Wayland 窗口管理](#item-21) ⭐️ 6.0/10
22. [Linux 手册页维护因资金短缺暂停](#item-22) ⭐️ 6.0/10
23. [为何手机难以安装更新的操作系统](#item-23) ⭐️ 6.0/10
24. [Lite XL 现可通过 WebAssembly 在浏览器中运行](#item-24) ⭐️ 6.0/10
25. [2027 年 AI 使用成本下降，开发成本上升](#item-25) ⭐️ 6.0/10
26. [特朗普将芯片出口法案与台海战争风险相联系](#item-26) ⭐️ 6.0/10
27. [施普林格自然网络安全事件导致停运五天](#item-27) ⭐️ 6.0/10
28. [鸽子通过注视网络传播捕食者警报](#item-28) ⭐️ 6.0/10
29. [如何确认地外生命](#item-29) ⭐️ 6.0/10
30. [2027 年网络安全四大预测](#item-30) ⭐️ 6.0/10
31. [远紫外线或让室内空气更安全](#item-31) ⭐️ 6.0/10
32. [2027 年太空探索前景展望](#item-32) ⭐️ 6.0/10
33. [索尼使用 PlayStation 数据训练人工智能](#item-33) ⭐️ 6.0/10
34. [国会中期选举后的大型科技监管计划](#item-34) ⭐️ 6.0/10
35. [前 DOGE 架构师转而竞逐联邦合同](#item-35) ⭐️ 6.0/10
36. [石油巨头成为碳移除的重要买家](#item-36) ⭐️ 6.0/10
37. [处理器如何在不提高主频的情况下增强性能](#item-37) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [存在 26 年的 glibc 漏洞可导致权限提升至 root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 9.0/10

研究人员披露了 CVE-2026-136270，这是 glibc 中一个存在 26 年的本地权限提升漏洞，可帮助本地攻击者在无需密码的情况下获得 root 权限。该漏洞影响 setuid 程序，因为 glibc 未清除 OUTPUT\_CHARSET 环境变量，并在字符集选项、UTF-7 转换和字符串终止处理上存在缺陷。 glibc 是 Linux 软件的基础组件，因此该问题可能影响许多广泛部署且依赖 setuid 二进制文件的应用程序和系统。本地用户可能借此跨越重要的权限边界，进而危害原本严格限制普通账户的系统。 研究人员称已在 Debian、Ubuntu、RHEL、Fedora、Amazon Linux 和 Arch 上复现该漏洞，并协助 glibc 完成修复。该缺陷可追溯至 2000 年的 glibc 2.2 版本，部分搜索结果称 Ubuntu 和 Debian 已经发布修复版 libc6 软件包；利用仍需特定环境变量和 setuid 运行上下文，因此它属于本地权限提升问题，而非远程入侵。

hackernews · Hacker News \(热门\) · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**背景**: glibc 为使用 GNU C 工具链构建的程序提供字符串处理、区域设置与字符集转换以及进程启动等基础服务。setuid 程序启动前，glibc 通常会过滤危险环境变量，以阻止无权限用户影响特权执行过程。OUTPUT\_CHARSET 未被纳入该保护范围，而可编程字符集替换规则以及 UTF-7 与基于 NUL 的字符串终止机制之间的交互，又为绕过预期检查提供了额外路径。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://www.getpagespeed.com/server-setup/security/cve-2026-136270-centos-7">CVE-2026-136270: 26-Year-Old glibc Root Flaw on CentOS 7</a></li>
<li><a href="https://zerodayfeed.com/article/glibc-output-charset-setuid-privilege-escalation-cve-2026-136270-december-2026">26-Year-Old glibc Flaw (CVE-2026-136270) Lets Local Users...</a></li>

</ul>
</details>

**社区讨论**: 评论者重点分析了脆弱的字符串与字符集操作链，包括不完整的环境变量黑名单、可编程字符集名称、被忽略的选项、以 NUL 分隔的列表，以及 UTF-7 改变表观字符串长度的行为。部分评论将该漏洞与桌面 Linux 和 C 生态系统长期以来的安全性争议联系起来，另有一名评论者因文章未提供漏洞利用脚本而无法进行测试，并请求补充该脚本。

**标签**: `#glibc`, `#local privilege escalation`, `#Linux security`, `#vulnerability research`, `#string handling`

---

<a id="item-2"></a>
## [黑客从谷歌测试环境窃取 Gemini 模型代码](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 9.0/10

谷歌披露，攻击者在 2026 年 12 月 24 日至 25 日利用涉及员工凭据的漏洞，未经授权进入一个独立的云端测试环境。攻击者复制了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两个模型版本的代码，谷歌表示其安全团队随后阻止了攻击者继续访问。 这起事件凸显了前沿人工智能研发中保护专有模型代码的风险，以及单个凭据暴露可能带来的供应链后果。它还引发了人们对封闭模型防御措施是否充分的疑问：被盗代码是否可能帮助攻击者间接复制模型或绕过访问控制。 受影响的是一个托管 Gemini 模型的独立测试环境，并非谷歌的生产系统；相关报道显示客户数据和生产系统未受影响。谷歌称没有迹象表明攻击者访问了其他模型或用户数据，但披露内容并未确定被盗代码是否可能暴露模型权重、训练数据或专有实现细节。

hackernews · Hacker News \(热门\) · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**背景**: 前沿模型开发不仅涉及训练数据和模型权重，也包括用于训练、推理和实验的专有软件。因此，即使测试环境不能直接访问已部署的生产模型，也可能包含有价值的实现代码。该事件反映了业界对凭据滥用、与内部人员关联的漏洞，以及封闭开发模式保护价值的广泛担忧。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://www.reuters.com/technology/google-says-attacker-stole-code-two-gemini-ai-models-testing-environment-breach-2026-12-29/">Google says hacker stole code of two Gemini AI models in data ...</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/29/google-says-hackers-stole-code-linked-to-gemini-ai-models-over-christmas">Cyber-attackers steal code linked to Google’s Gemini AI ...</a></li>

</ul>
</details>

**社区讨论**: 评论者对披露内容究竟证明了什么存在分歧：有人强调目前没有报告显示用户数据泄露，也有人质疑被盗模型代码、推理引擎、模型权重以及实际获得模型能力之间的区别。其他讨论还关注谷歌为何主动披露，以及封闭式模型的安全优势是否正受到行业普遍做法的影响。

**标签**: `#AI security`, `#model exfiltration`, `#frontier AI`, `#cybersecurity`, `#Gemini`

---

<a id="item-3"></a>
## [仓库声称证明朗兰兹互反性与广义黎曼猜想](https://github.com/constantterm/gln) ⭐️ 9.0/10

GitHub 仓库“gln”声称证明了数域上 GL\_n 的朗兰兹互反性以及广义黎曼猜想。该材料获得了广泛关注，但相关论断仍待核验，尚未成为公认的严格数学成果。 朗兰兹互反性把伽罗瓦表示与自守表示联系起来，而广义黎曼猜想断言所有自守 L 函数的非平凡零点都位于临界线上。若证明成立，将深刻影响数论、表示论以及若干关于自守性和模性的重大猜想。 该论断涉及数域上的 GL\_n，而不只是有理数情形；社区参与者还将仓库与 Alpoge 及其合作者的早期工作联系起来。核验必须由专家检查定义、假设、证明步骤以及所有相关 L 函数的处理，仓库热度和所声称的后果不能替代同行评议或独立确认。

hackernews · Hacker News \(热门\) · 12月29日 11:58 · [社区讨论](https://news.ycombinator.com/item?id=51102377)

**背景**: 朗兰兹纲领通过伽罗瓦表示、自守表示及其 L 函数之间的对应关系，把数论、自守形式和几何联系起来。在有理数上的整体情形中，朗兰兹互反性预言有限维伽罗瓦表示应对应于具有相同 L 函数的 GL\_n 自守表示；该仓库声称的结果瞄准更广的数域情形。广义黎曼猜想推广了普通黎曼猜想和广义黎曼猜想，要求所有自守 L 函数的非平凡零点都位于临界线上。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Grand_Riemann_hypothesis">Grand Riemann hypothesis - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 社区讨论态度谨慎但深入：部分评论者将仓库与 Alpoge 及其合作者此前删节发布的版本进行比较，另一些人列举了它可能影响的模性、Fontaine–Mazur 猜想、广义拉马努金猜想、权重—单值性猜想及相关结果。一位评论者还提出，形式化与人工智能辅助研究可能如何改变数学问题的解决方式，但接受证明前仍须由独立专家核验。

**标签**: `#number-theory`, `#Langlands-program`, `#Grand-Riemann-Hypothesis`, `#mathematical-proof`, `#open-problems`

---

<a id="item-4"></a>
## [ConfusedTCP 可远程破坏 Linux 内核内存](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 9.0/10

Juan Agustin Niccolini 披露了名为 ConfusedTCP 的 CVE-2026-157840；该 Linux IP/TCP 漏洞可被远程触达，并在同时支持 IPv4 和 IPv6 的系统上破坏内核内存。问题据称自 Linux 3.6 至 7.4 均存在，Linux 7.4、7.3.11 和 6.18.71 已提供修复。 由于该漏洞可被远程触达，并影响默认的双协议栈配置，未经身份验证的攻击者可能使生产系统崩溃或执行内核级代码。其涉及的内核版本范围较广，因此 Linux 部署需要迅速评估、修补并管理暴露风险。 Linux 内核在进行越界读取后，会把取得的值当作指针，用于递增每 CPU 统计信息，从而形成内存破坏路径。研究人员报告称，该漏洞在接近生产环境的条件下可导致内核崩溃，并在关闭 KASLR 的实验环境中实现了代码执行；在针对 6 台服务器的测试中，远程猜测哈希冲突平均每台耗时 16.1 小时。

rss · Hacker News \(热门\) · 12月29日 20:17

**背景**: Linux 的 IP/TCP 协议栈负责处理网络数据包并维护每 CPU 的协议统计信息。Linux 双协议栈系统默认同时启用 IPv4 和 IPv6，这与 ConfusedTCP 所报告的暴露条件有关。内核地址空间布局随机化（KASLR）会随机化内存地址，从而提高内核漏洞利用的难度；不过研究人员报告的实验环境代码执行是在关闭该功能时实现的。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://seclists.org/oss-sec/2026/q4/1386">oss-sec: CVE-2026-157840 &quot;ConfusedTCP&quot;: Linux remote kernel ...</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE-2026-157840 &quot;ConfusedTCP&quot;: Linux remote ...</a></li>
<li><a href="https://tldr.tech/story/55a8cf24-dcd5-4531-9a89-e0f4143bcbd7">ConfusedTCP: Linux remote kernel memory corruption on… | TLDR</a></li>

</ul>
</details>

**标签**: `#Linux`, `#Kernel Security`, `#Remote Exploitation`, `#Memory Corruption`, `#Network Security`

---

<a id="item-5"></a>
## [Marlin-4B 主打每秒 115 个词元及竞争性基准成绩](https://github.com/simeronAI/marlin) ⭐️ 8.0/10

Simeron AI 发布了 Marlin-4B，这是一款基于 Qwen3.5-4B、采用四比特量化并围绕循环 KV 内存与循环推理设计的 2.6 GB 语言模型。作者报告称，该模型在苹果 M4 Max 上可达到每秒 114.9 个输出词元，并在六项考试中取得 66.0% 的平均分，在其评测中超过了 11 款参数量介于 30 亿至 240 亿之间的模型。 这一发布表明，经过专门设计的超小型模型仍可提供极高的本地推理速度，并在部分学术与指令遵循测试中保持竞争力。它可能适用于重视隐私、离线运行和低延迟的场景，但速度与单项基准成绩并不能证明该模型全面优于当前的小型模型。 文中所称的每秒 114.9 个词元包含推理词元，并按完整请求期间收到的输出计量，其中包括首词元延迟，因此不是单独测得的解码速度。相关对比来自作者自己的评测；社区给出的数据表明，更新的 Gemma 4 E4B 和 E2B 在 GPQA Diamond、MMLU-Pro、LiveCodeBench v6 与 IFEval 上得分明显更高，而该模型还采用了不同于常规架构的循环推理机制。

hackernews · Hacker News \(热门\) · 12月29日 15:45 · [社区讨论](https://news.ycombinator.com/item?id=51105330)

**背景**: 本地语言模型推理通常会受到模型体积、内存带宽和量化开销的限制。Marlin-4B 使用四比特权重和循环 KV 内存构建循环推理模型，旨在减少重复计算并保持较小的下载体积。每秒词元数用于衡量生成吞吐量，但只有在硬件、精度、请求设置、提示词长度以及是否计入首词元延迟等条件一致时，对比才具有意义。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/simeronAI/marlin">GitHub - simeronAI/marlin: Marlin: Parameter-free recurrent ...</a></li>
<li><a href="https://arxiv.org/abs/2408.11743">[2408.11743] MARLIN: Mixed-Precision Auto-Regressive Parallel ...</a></li>

</ul>
</details>

**社区讨论**: 评论者对可在本地运行、针对特定场景调优的模型颇感兴趣，并反馈 Marlin-9B 的回答质量令人满意；但他们质疑标题选用 Mistral 3.2 24B 作为对手，因为这既较老且已被官方弃用。批评最集中的一点是更新的 Gemma 4 在所列四项基准中均超过 Marlin-4B，也有评论者强调 Qwen 3.5 4B 的工具调用能力可作为替代选择。

**标签**: `#small-language-models`, `#local-inference`, `#model-quantization`, `#LLM-benchmarks`, `#efficient-inference`

---

<a id="item-6"></a>
## [首次实现 MD5 与 SHA-1、SHA-0 组合碰撞](https://github.com/kpdyer/dualcoll) ⭐️ 8.0/10

dualcoll 项目发布了用于构造 MD5+SHA-1 和 MD5+SHA-0 级联哈希碰撞的工具与示例。其方法将已有的 SHA-1 碰撞与精心设计的扩展后缀结合，使两个输入在 MD5 下也产生相同摘要。 这是这些特定级联构造首次公开的实用碰撞，说明将两种哈希组合起来并不一定能获得预期的额外抗碰撞能力。由于 MD5、SHA-1，尤其是 SHA-0，在现代安全协议中大多已经过时或被弃用，其直接安全影响较为有限。 该方法首先使用现成的 SHA-1 碰撞，使两个输入进入相同的 SHA-1 内部状态；随后为二者追加完全相同的后缀，在保留 SHA-1 碰撞的同时构造出兼容 MD5 的碰撞。这种分解方式比从头寻找两种哈希的同时碰撞更容易，讨论中将其复杂度概括为近似加法而非乘法。

hackernews · Hacker News \(热门\) · 12月29日 17:38 · [社区讨论](https://news.ycombinator.com/item?id=51107070)

**背景**: 当不同输入产生相同的定长哈希摘要时，就发生了哈希碰撞，这会削弱文件指纹、数字签名和完整性校验等用途的安全性。MD5 与 SHA-1 都已遭遇实用的碰撞攻击，MD5 还具有长度扩展特性；TLS 1.0 和 TLS 1.1 在计算握手记录摘要时曾组合使用 MD5 与 SHA-1，这构成了该结果的重要历史背景。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://elsolitario.org/en/2026/12/29/dual-hash-collisions-md5-sha1-dualcoll/">Dual Hash Collision: What It Is, How Dualcoll Builds It</a></li>
<li><a href="https://github.com/corkami/collisions">GitHub - corkami/collisions: Hash collisions and ... GitHub - cr-marcstevens/hashclash: Project HashClash - MD5 ... HashClash Hash Collision Attacks: MD5, SHA-1 and What to Use Instead Use a combination of SHA1+MD5 - Stack Overflow hash - How hard is it to generate a simultaneous MD5 and SHA1 ...</a></li>
<li><a href="https://eprint.iacr.org/2019/459">From Collisions to Chosen - Prefix Collisions - Application to Full...</a></li>

</ul>
</details>

**社区讨论**: 评论者赞赏这种巧妙的分解思路，同时指出最困难的 SHA-1 阶段已有现成方案，因此剩余的 MD5 专项工作相对有限。有人质疑 SHA-0 的现实价值，并回顾了 TLS 1.0 历史上使用 MD5 与 SHA-1 的情况，还询问该技术能否扩展到 SHA-256 或 SHA-512。

**标签**: `#cryptanalysis`, `#hash-collision`, `#MD5`, `#SHA-1`, `#security`

---

<a id="item-7"></a>
## [首次探测到系外行星β Pictoris b 的极光射电辐射](https://arxiv.org/abs/2609.16720) ⭐️ 8.0/10

研究人员使用 MeerKAT 阵列首次直接探测到巨行星β Pictoris b 的极光射电辐射。观测显示，在 0.85 至 3.5 GHz 频率范围内存在快速、重复且高度圆偏振的爆发，以及持续的射电辐射。 这一结果为研究太阳系之外的系外行星磁场环境提供了新方法。它可能有助于约束β Pictoris b 的行星磁场，并揭示恒星风、磁层与大气之间的相互作用，但射电辐射本身并不能证明该行星适宜居住或存在生命。 MeerKAT 探测到的信号覆盖 0.85 至 3.5 GHz，包括周期性爆发和持续辐射，其中爆发表现出很强的圆偏振。论文将信号归因于β Pictoris b 的极光射电辐射，但所给材料未提供独立后续验证，也未讨论其他可能解释。

rss · Hacker News \(热门\) · 12月29日 18:48

**背景**: 极光射电爆发在木星等太阳系行星中已有充分记录，也与强磁化的褐矮星密切相关。在巨行星中，磁层内的高能电子可通过电子回旋 maser 机制激发相干射电辐射。因此，探测到类似信号可作为研究系外行星磁场及恒星—行星相互作用的间接手段。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2609.16720">Discovery of radio emission from the exoplanet $ β $ Pictoris b</a></li>
<li><a href="https://heliophysics.ucar.edu/sites/default/files/2024-04/Summary-ExoPlanetWorkingGroup.pdf">How to Detect IR/Radio Aurorae From an Exoplanet?</a></li>
<li><a href="https://aui.edu/how-radio-astronomy-sees-magnetic-fields/">How Radio Astronomy Sees Magnetic Fields | AUI</a></li>

</ul>
</details>

**标签**: `#exoplanets`, `#radio astronomy`, `#aurorae`, `#planetary magnetic fields`, `#astrophysics`

---

<a id="item-8"></a>
## [中国护照签发证书发现脆弱 RSA 密钥](https://blog.hboeck.de/archives/911-Insecure-RSA-Keys-in-Chinas-Passport-issuing-certificates.html) ⭐️ 8.0/10

Security researcher Hanno Böck reported that 58 certificates associated with Chinese passport document signing used RSA private keys that could be recovered trivially. The issue affects signing certificates rather than indicating that 58 passports were compromised. Recoverable private keys could allow attackers to generate signatures that appear to come from legitimate passport-signing certificates, undermining trust in chip-based identity documents. The finding highlights the importance of secure key generation, timely certificate revocation, and validation of certificate status in public-key infrastructure. The reported vulnerabilities include RSA keys susceptible to Fermat factorization because their prime factors were too close together; search results also identify groups of 20 and 38 affected certificates. The 58 figure counts certificates, not individual passports, and the available reporting does not establish how many documents were signed with the compromised keys.

rss · Lobsters \(技术社区\) · 12月28日 11:08

**背景**: 护照芯片可以包含由证书签名的数据，而这些证书的密钥通过公钥基础设施进行管理。RSA 的安全性通常取决于私钥的保密性，以及生成两个足够随机且适当的大质数；如果质数选择不当，密钥就可能被成功分解。私钥一旦泄露，系统必须依靠证书吊销和吊销状态检查来拒绝伪造签名。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://brandefense.io/security-news/chinese-passport-rsa-keys/">Chinese Passport RSA Keys: 20 and 38 Findings - Brandefense</a></li>
<li><a href="https://runtimewire.com/article/bock-finds-58-of-china-s-passport-signing-certificates-have-breakable-rsa-keys">Böck finds 58 of China&#x27;s passport-signing certificates have ...</a></li>
<li><a href="https://www.keyfactor.com/education-center/what-is-pki/">What is PKI ? A Public Key Infrastructure Definitive Guide | Keyfactor</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#RSA`, `#PKI`, `#digital-certificates`, `#passport-security`

---

<a id="item-9"></a>
## [莫里斯蠕虫原始源代码在 38 年后被找回](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 8.0/10

一个研究团队找回了 1988 年爆发的莫里斯蠕虫的原始源代码，并与相关资料保管方合作，首次对外发布。此次档案发布内容涵盖该蠕虫的源代码、二进制文件及相关文件。 这次找回工作保存了互联网早期最广为人知的蠕虫之一的原始技术史料。它使恶意软件研究人员、历史学者和教育者能够直接研究原始实现，而不必只依赖后来的描述或重构版本。 此次发布的材料与 1988 年的原始代码有关，据称还包括 SunOS 3.5 构建产物、二进制文件及相关文件。公开材料属于历史档案，不应与非官方的蠕虫重实现版本混为一谈。

rss · Lobsters \(技术社区\) · 12月29日 02:54

**背景**: 莫里斯蠕虫发生于 1988 年 11 月 2 日，是一种可自我复制的程序，目标包括运行 Berkeley UNIX 4.2 和 4.3 的 VAX 计算机及 Sun-3 工作站。它的传播暴露了早期互联网的严重弱点，并成为网络安全史上的标志性事件。找回源代码尤其重要，因为这能够把历史上的原始程序与后来的重实现及衍生副本区分开来。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#malware archaeology`, `#computer history`, `#source-code recovery`, `#Morris Worm`

---

<a id="item-10"></a>
## [Anthropic 移除 Claude 未公开的设备扫描模块](https://www.theverge.com/ai-artificial-intelligence/1063167/anthropic-claude-umber-finch-module-device-scanner) ⭐️ 8.0/10

开发者 WildVariable 发现，Claude Desktop 中未公开的“Umber Finch”模块会执行 153 次原生系统查询，并生成包含 136 个设备数据字段的报告；Anthropic 随后移除了该模块。 此事凸显了 AI 桌面客户端与用户之间在隐私和信息披露方面的差距。范围广泛且披露不足的设备检查可能损害用户信任，并引发对数据收集行为的担忧，即使 Anthropic 表示该测试没有读取聊天记录。 该模块被识别为“resources/umber-finch.bin”，据称会收集硬件、系统、位置、语言和设备标识符等信息。Anthropic 表示，这项测试针对的是账号农场和转售商，没有读取聊天内容，并且现已关闭。

rss · The Verge · 12月29日 11:11

**背景**: Claude Desktop 是 Anthropic 的桌面应用，而 Umber Finch 是一个未公开的组件，能够在用户未得到明确告知的情况下执行原生操作系统查询。安全研究人员批评其缺乏透明披露，并认为该模块可能被误认为间谍软件；Anthropic 则将其描述为一次针对滥用的测试。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cybernews.com/security/anthropic-claude-desktop-umber-finch-tracking/">Anthropic caught hiding device-scanning module in Claude ...</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/">Anthropic removes Claude app system scanner after privacy backlash</a></li>
<li><a href="https://www.neowin.net/news/claude-desktop-quietly-ran-hidden-system-checks-on-users-pcs/">Claude Desktop quietly ran hidden system checks on users... - Neowin</a></li>

</ul>
</details>

**社区讨论**: 现有的 Hacker News 提交只有一条评论和一个得分，无法据此形成有意义的社会共识。

**标签**: `#AI privacy`, `#Anthropic`, `#Claude Desktop`, `#device scanning`, `#security`

---

<a id="item-11"></a>
## [欧洲实时电力全景](https://380kv.eu/) ⭐️ 7.0/10

380kv.eu 交互式仪表板持续展示欧洲电力生产、现货价格、进口、出口以及各国发电结构。它将高频电网和市场数据转化为可视化界面，方便用户逐国探索。 该仪表板让人们更容易理解互联的欧洲电力市场如何应对需求、发电、价格和跨境流动的变化。它有助于能源市场分析、政策讨论，以及公众认识各国电力体系之间的差异。 展示的数据涵盖实时发电量、价格、进出口，以及核能、风能、水电、天然气和生物质等各国发电结构。用户还希望看到进口电力来源的更多明细，并明确 380kv.eu 与 50Hertz 的关系，说明数据来源说明和进一步下钻仍是重要关注点。

hackernews · Hacker News \(热门\) · 12月29日 16:56 · [社区讨论](https://news.ycombinator.com/item?id=51106419)

**背景**: 欧洲电力通过日前和日内现货市场交易，报价、边际机组排序和边际成本共同影响价格。跨境互联线路使电力能够在各国电网之间实际流动，因此邻国的发电结构和贸易经济相互关联。将这些运营指标与市场指标结合展示，可提供单一国家统计无法呈现的更完整背景。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.epexspot.com/en/basicspowermarket">Basics of the Power Market | EPEX SPOT</a></li>
<li><a href="https://www.next-kraftwerke.com/knowledge/cross-border-interconnectors">Cross-Border Interconnectors: Definition, Projects in Europe</a></li>
<li><a href="https://en.wikipedia.org/wiki/Continental_Europe_Synchronous_Area">Continental Europe Synchronous Area - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者称赞了可视化效果，并比较了各国差异明显的发电结构，包括法国偏重核电、德国偏重风电、意大利依赖天然气，以及挪威依托水电和风电。一些人据此认为，瑞士可通过在价格高低不同的邻国市场之间转售电力获利；其他人则讨论了核能与可再生能源的政策取舍，还有一位评论者为纽约制作了类似仪表板。

**标签**: `#energy-grid`, `#electricity`, `#data-visualization`, `#energy-trading`, `#renewables`

---

<a id="item-12"></a>
## [Anthropic 的安全承诺面临商业利益冲突](https://osano.ai/words/anthropic-is-evil) ⭐️ 7.0/10

一篇评论文章认为，Anthropic 对公众安全的承诺与同 OpenAI 等公司竞争所需的商业激励相互冲突。文章进一步主张，其治理方式、模型福利理念和部署政策可能给更广泛的 AI 生态带来风险。 Anthropic 的政策可能影响高能力模型的普及范围、客户使用方式，以及企业是否分散依赖多个供应商。如果一家公司的安全限制促使客户和合作伙伴转向其他模型或自建基础设施，旨在降低风险的限制反而可能加剧生态碎片化和能力扩散。 文章的核心批评是，Anthropic 一方面主张限制先进 AI 的公开使用，另一方面又依靠模型商业化取得成功；其模型福利立场以及单方面控制推理访问的潜力也受到质疑。该文属于评论而非新闻报道或原创研究，并主张实现推理服务中立，避免用户因单一私营公司的误封、黑客攻击或其他服务故障而失去访问能力。

hackernews · Hacker News \(热门\) · 12月29日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51107845)

**背景**: Anthropic 开发了 Claude 系列大语言模型，并将 Constitutional AI 描述为一种训练方法：模型依据一套书面原则，利用 AI 生成的反馈而非逐条人工有害标签进行改进。其 Responsible Scaling Policy 通过 AI Safety Levels 和条件式承诺管理模型能力提升后的部署风险。Anthropic 于 2024 年末推出的 Model Context Protocol 统一了 AI 应用发现和调用外部工具的方式，因此模型提供商在模型治理上的选择也会影响互联工具生态。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/research/constitutional-ai-harmlessness-from-ai-feedback">Constitutional AI: Harmlessness from AI feedback - Anthropic</a></li>
<li><a href="https://www.anthropic.com/research/collective-constitutional-ai-aligning-a-language-model-with-public-input">Collective Constitutional AI - Anthropic</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍认同 Anthropic 面临限制性安全理念与竞争压力之间尚未解决的冲突，同时也担心单一公司可以单方面切断推理访问权限。部分评论者质疑批评的严重程度，并警告限制头部提供商反而可能加速其他部署；另一些人则担忧，围绕模型被宣称拥有权利或感受来训练模型可能会造成不良后果。

**标签**: `#Anthropic`, `#AI Safety`, `#AI Governance`, `#LLMs`, `#Industry Critique`

---

<a id="item-13"></a>
## [构建支持模块的 C++ 构建系统](https://ozgurakkurt.com/blog/cpp-build-system/) ⭐️ 7.0/10

文章详细介绍了如何实现一个支持现代 C++ 模块的构建系统，包括模块依赖关系的发现与编译顺序的确定。它从实际角度探讨了如何在传统 C++ 构建流程中处理模块接口、模块单元及其构建图需求。 C++ 模块改变了编译语义，因为导入模块必须先于使用它的模块完成编译，传统的基于头文件的依赖发现机制已不足以应对这种需求。能够处理这些约束的构建系统可以提升工具链兼容性，并帮助项目更可靠地采用 C++20 模块。 现代实现可以让编译器扫描模块源文件中的依赖关系，再汇总结果以生成编译顺序约束，并动态更新构建图。这与 CMake 3.28 及更高版本提供的模块依赖扫描机制一致；实际使用仍取决于编译器支持，搜索结果列出的相关基线包括 MSVC 19.34 及以上、Clang 16 及以上和 GCC 14 及以上。

rss · Hacker News \(热门\) · 12月28日 13:58

**背景**: C++ 模块是 C++20 的一项语言特性，其核心概念包括具名模块、模块单元、导出、导入以及可选的分区。与头文件不同，模块必须先完成编译，包含它的编译单元才能导入，因此构建系统必须先发现依赖关系，再确定最终编译顺序。CMake 的做法是让编译器扫描源文件，并利用汇总结果推导和动态更新构建图。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cmake.org/cmake/help/latest/manual/cmake-cxxmodules.7.html">cmake-cxxmodules (7) — CMake 4.5.1 Documentation</a></li>
<li><a href="https://en.cppreference.com/cpp/language/modules">Modules (since C++20) - cppreference.com</a></li>
<li><a href="https://stackoverflow.com/questions/57300495/how-to-use-c20-modules-with-cmake">How to use c++20 modules with CMake? - Stack Overflow Code sample</a></li>

</ul>
</details>

**标签**: `#C++`, `#Build Systems`, `#C++ Modules`, `#Tooling`

---

<a id="item-14"></a>
## [OpenSSH 10.7 正式发布](https://www.openssh.org/releasenotes.html) ⭐️ 7.0/10

OpenSSH 10.7 已正式发布，官方发布说明现已提供本次版本所含改动的详细信息。该提交还链接了一场关于此次发布的社区讨论。 OpenSSH 是广泛部署且与安全密切相关的远程访问和安全文件传输组件，因此版本更新可能具有广泛的运维与安全影响。不过，现有摘要没有列出具体改动，因此难以判断此次发布的直接影响。 现有内容仅包含指向 OpenSSH 发布说明和社区评论的链接。所提供的材料中没有功能清单、版本专属改动、兼容性说明或具体安全细节。

rss · Lobsters \(技术社区\) · 12月28日 15:28

**背景**: OpenSSH 是 SSH 协议的一种实现，用于在计算机之间建立加密的网络连接。由于它支持常见的管理工作流，并被许多类 Unix 系统内置或使用，因此其版本发布通常与系统管理员、安全团队和软件维护者密切相关。

**标签**: `#OpenSSH`, `#security`, `#networking`, `#software-release`, `#systems-administration`

---

<a id="item-15"></a>
## [英伟达加码 AI 实验室与机器人初创企业](https://techcrunch.com/2026/12/29/nvidias-ai-empire-a-look-at-its-top-startup-investments/) ⭐️ 7.0/10

TechCrunch 梳理了英伟达自 2023 年以来规模最大的初创企业投资，涉及获得其支持的 100 多家人工智能公司。其投资组合涵盖 AI 实验室、机器人初创企业等多个方向。 英伟达的初创企业投资组合表明，公司正将 AI 生态从处理器扩展至模型、应用和机器人等领域。这些战略投资不仅可能扩大市场对英伟达计算平台的需求，也能让公司提前布局新兴 AI 赛道。 英伟达通过旗下风险投资机构 NVentures 进行战略投资，同时由 Nvidia Inception 为初创企业提供更广泛的生态支持。报道还涉及人形机器人领域的融资，例如 Figure AI 完成的 6.75 亿美元融资；但现有摘要没有披露英伟达在各项交易中的具体投资金额，也未列出其他被投资公司。

rss · TechCrunch AI · 12月29日 16:05

**背景**: 英伟达最为人熟知的是 AI 加速器及其配套软件生态，但公司也投资可能成为其平台重要用户或开发者的企业。NVentures 负责战略投资，Nvidia Inception 则是面向整个生态的初创企业支持计划。Figure AI 体现了机器人方向的潜力：这家公司开发面向商业应用的人形机器人，英伟达参与的融资使其估值达到 26 亿美元。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/29/nvidias-ai-empire-a-look-at-its-top-startup-investments/">Nvidia &#x27;s biggest startup bets since 2023, from AI labs to... | TechCrunch</a></li>
<li><a href="https://www.nventures.ai/">NVentures — NVIDIA ’s Venture Capital Arm | NVIDIA</a></li>
<li><a href="https://www.cnbc.com/2024/02/29/robot-startup-figure-valued-at-2point6-billion-by-bezos-amazon-nvidia.html">Robot startup Figure valued at $2.6 billion by Bezos, OpenAI, Nvidia</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#AI startups`, `#venture capital`, `#robotics`, `#AI ecosystem`

---

<a id="item-16"></a>
## [Lemon-pi 将统一模型工件引入 Pi](https://github.com/noumena-labs/lemon-pi) ⭐️ 7.0/10

Noumena Labs 发布了开源 Pi 智能体插件 Lemon-pi，该插件通过统一模型工件（即 UMA）运行本地模型。项目提供适用于 CUDA 以及 Apple Silicon M4/M5 设备的 Qwen3.8-27B 和 Qwen4-35B 预制工件。 Lemon-pi 将模型及其执行流程作为可联合配置的整体工件，使本地智能体开发者能够更精细地控制模型函数、执行路径、内嵌应用权重和硬件部署方式。它可能简化 Pi 用户的本地推理优化，但其“最快”的性能主张尚未得到验证。 UMA 可包含修改后的执行流程与函数以及应用权重，Lemon-pi 则充当在 Pi 中运行这些工件的接口。用户可直接下载预制的 Qwen 工件，但创建自定义 UMA 目前需要加入项目等候名单；此次发布未提供性能基准、独立测试或社区评论。

rss · Hacker News \(best\) · 12月29日 21:32

**背景**: Pi 是一个轻量级智能体框架，而本地智能体工作流通常需要推理引擎、智能体框架和本地模型工件。UMA 的不同之处在于不再把模型与运行时视为彼此独立的组件，而是将执行流程及选定的应用权重打包并联合调优。其对 CUDA 和新一代 Apple Silicon 硬件的支持为本地 Qwen 推理提供了实际价值，但实际优势仍需基准测试证明。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://pi.dev/packages/@sipphq/lemon-pi">@sipphq/lemon-pi · Packages · Pi</a></li>
<li><a href="https://toolin.ai/en/blog/run-llm-local-pi-lmstudio">Running LLMs Locally , Hands-On: Building an Agent ... | Toolin.ai</a></li>
<li><a href="https://vickiboykis.com/2026/06/15/running-local-models-is-good-now/">Running local models is good now | Vicki Boykis</a></li>

</ul>
</details>

**标签**: `#local-llm-inference`, `#pi-agent`, `#unified-model-artifact`, `#Qwen`, `#CUDA`

---

<a id="item-17"></a>
## [从零构建古怪的小型语言模型](https://media.ccc.de/v/40c3-3594-small-quirky-needy-building-language-models-from-scratch) ⭐️ 6.0/10

38C3 的一场会议演讲探讨了从零构建小型语言模型的过程，以及这些模型表现出的异常行为。演讲特别指出，模型可能会遗漏否定、量化、情态和内涵等语义信息。 从零训练语言模型，有助于揭示模型究竟直接学会了哪些语言规律，而不是从更大的预训练系统中继承了什么。演讲讨论的遗漏现象十分重要，因为表面表达流畅并不等于语义推理可靠，资源受限的模型尤其如此。 其中一页幻灯片称，模型会遗漏任何未直接体现在语言表层形式中的信息，并列举了否定、量化、通指性、可能世界、内涵、情态、溯因和个体语言风格。现有材料没有说明模型架构、参数规模、训练数据集、硬件需求或基准测试结果，因此无法对其具体能力作出更精确的判断。

hackernews · Hacker News \(热门\) · 12月29日 16:30 · [社区讨论](https://news.ycombinator.com/item?id=51106023)

**背景**: 从零构建语言模型，通常意味着自行实现并训练核心组件，而不是改造已有的预训练模型。小型语言模型旨在使用相对有限的数据和计算资源运行，而注意力机制和训练循环会影响其大部分行为。一份相关实践指南介绍了如何从注意力机制到训练循环逐个组件构建这类模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/ideaweaver-ai/Building-Small-Language-Model-from-Scratch-A-Practical-Guide-Book">Building Small Language Models from Scratch - GitHub</a></li>
<li><a href="https://github.com/ChaitanyaK77/Building-a-Small-Language-Model-SLM-">Building a Small Language Model(SLM) from Scratch - GitHub</a></li>

</ul>
</details>

**社区讨论**: 一名评论者希望演讲能进一步解释模型为何遗漏否定、量化、情态、内涵等未在表层文本中明确表达的语义；另一人询问该项目能否在只有 8GB 显存的环境中运行。第三名评论者只是以玩笑方式将这项工作形容为极其危险，并未提出技术批评；此外，防护系统提示说明部分讨论也已被过滤。

**标签**: `#language-models`, `#machine-learning`, `#from-scratch`, `#semantics`, `#conference-talk`

---

<a id="item-18"></a>
## [隐私应是手段而非最终目标](https://media.ccc.de/v/40c3-3134-we-have-forgotten-that-privacy-is-a-means-not-a-goal) ⭐️ 6.0/10

在第 40 届混沌计算机大会（40C3）的一场演讲中，主讲人主张将隐私理解为一种工具性价值，而不是本身就值得追求的最终目标。现有页面提供了演讲录像和对应的 Hacker News 讨论链接，但没有展示具体论点、证据或技术细节。 将隐私重新定义为一种手段，可能使讨论从绝对化的隐私诉求转向自主权、安全或抵制监控等具体结果。这也能帮助政策制定者和技术从业者判断哪些隐私保护措施真正能够带来这些收益。 工具性价值与内在价值的区分源自道德哲学：工具性价值因有助于实现进一步目标而重要，内在价值则因其自身而被珍视。现有材料没有说明主讲人如何把这一区分应用于具体的监控系统、法律或技术反制措施。

rss · Hacker News \(热门\) · 12月29日 19:14

**背景**: 混沌计算机大会是欧洲的黑客与技术社区会议，40C3 是其第 40 届大会。这类大会上的隐私议题通常关注监控、数据收集和安全技术如何影响个人与机构。本场演讲的核心思想，是区分隐私作为最终目标与隐私作为实现其他价值的工具这两种不同地位。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.metachris.dev/2017/01/great-talks-and-presentations-at-33c3/">Great Talks and Presentations at 33 C 3 · Chris Hager</a></li>
<li><a href="https://en.wikipedia.org/wiki/Instrumental_and_intrinsic_value">Instrumental and intrinsic value - Wikipedia</a></li>
<li><a href="https://pubsonline.informs.org/doi/10.1287/mksc.2022.1368">Valuing Intrinsic and Instrumental Preferences for Privacy</a></li>

</ul>
</details>

**标签**: `#privacy`, `#surveillance`, `#security`, `#ethics`, `#40C3`

---

<a id="item-19"></a>
## [Troomi 儿童 GPS 追踪器未达到其安全承诺](https://pentester.ca/blog/troomi) ⭐️ 6.0/10

一名安全研究人员称，Troomi 订户可能访问其他用户子女的通话记录、联系人、设备设置和 Google 账户。研究还指出，未受保护的 API 端点可能造成权限提升、管理员账户接管，并向 Troomi 手机推送恶意软件。 这些发现引发了对家庭隐私和账户安全的严重担忧，因为许多家庭信任 Troomi 来保护子女。薄弱的访问控制和未受保护的 API 也凸显了消费级物联网产品安全不足所带来的普遍风险。 根据搜索结果，这些问题于 2025 年 12 月被报告，研究人员称 Troomi 在 2026 年 1 月后不再回应。所披露的问题包括未经授权访问敏感儿童数据和账户数据、提升至管理员权限以及远程分发恶意软件；但所提供新闻仅含标题和讨论链接，技术证据不足以独立评估严重程度。

rss · Hacker News \(热门\) · 12月29日 19:11

**背景**: 儿童 GPS 追踪器通常结合定位、通信和账户管理功能，并通过移动应用及云端 API 运行。其安全性不仅取决于手持设备，还取决于后端身份验证、授权机制以及不同家庭账户之间的数据隔离。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://pentester.ca/blog/troomi">Troomi Wireless: &quot;Military-Grade Security&quot; for Kids, Zero ...</a></li>
<li><a href="https://www.tandfonline.com/doi/full/10.1080/1206212X.2023.2215077">IoT-based child tracking using RFID and GPS: International ...</a></li>

</ul>
</details>

**标签**: `#IoT security`, `#GPS tracking`, `#privacy`, `#security research`, `#consumer products`

---

<a id="item-20"></a>
## [波特兰市政府为何失去昔日的高效](https://mitchellgiesting.substack.com/p/why-the-city-that-works-stopped-working) ⭐️ 6.0/10

文章分析了制度与公民社会层面的变化如何促成俄勒冈州波特兰从昔日高效运转城市的声誉中下滑。其重点是治理与公共管理因素，而非某一项新政策或新技术。 波特兰的经历说明，制度能力、公民凝聚力与地方政府的治理绩效可能随时间持续恶化。该分析或许能为面临类似治理挑战的城市管理者提供更广泛的启示。 现有条目只提供摘要，没有说明文章具体讨论了哪些制度变化、政策、参与者或时间段。文章采用的是解释性框架，因此不应被视为对波特兰政府绩效的量化评估。

rss · Hacker News \(热门\) · 12月29日 02:29

**背景**: 波特兰历史上曾被视为政府运转尤其有效的城市，因此其后来遭遇的困难格外引人关注。文章通过制度与公民社会变化来解释这种衰退，并将波特兰置于城市治理和公共管理的广泛讨论中。

**标签**: `#urban-governance`, `#public-policy`, `#Portland`, `#civic-infrastructure`, `#city-management`

---

<a id="item-21"></a>
## [EWM 提供 Emacs 原生的 Wayland 窗口管理](https://codeberg.org/ezemtsov/ewm) ⭐️ 6.0/10

EWM 是一款以 Emacs 为核心构建的 Wayland 合成器与窗口管理器，可将 Wayland 应用显示为普通的 Emacs 缓冲区。它支持类似 Emacs 原生的焦点管理、快捷键和全屏模式，并通过 DRM 后端管理多显示器。 EWM 让 Emacs 用户能够使用可编程的环境控制 Wayland 桌面，而不必依赖传统的独立窗口管理器。它展示了 Linux 桌面集成的一种不同思路，但现有证据尚未表明该项目已获得广泛采用。 其多显示器 DRM 后端支持输出设备热插拔、输出配置和分数缩放。EWM 还会在 Emacs 与 Wayland 客户端之间传递文本输入，使 Emacs 输入法能够透明地应用于应用程序的文本框。

rss · Hacker News \(热门\) · 12月29日 05:16

**背景**: Wayland 是一种 Linux 显示服务器协议，由合成器负责协调图形和输入，窗口管理职责则可能通过合成器专用协议进行拆分。EWM 采用一体化路线，以 Emacs 为基础构建合成器并将 Wayland 应用作为 Emacs 缓冲区展示，从而把桌面合成与面向文本的可编程性结合起来。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://codeberg.org/ezemtsov/ewm">ezemtsov/ ewm : ewm - Emacs Wayland Manager - Codeberg.org</a></li>
<li><a href="https://wiki.archlinux.org/title/EWM">EWM - ArchWiki</a></li>
<li><a href="https://wiki.archlinux.org/title/Wayland">Wayland - ArchWiki</a></li>

</ul>
</details>

**标签**: `#Emacs`, `#Wayland`, `#Window Management`, `#Linux`, `#Codeberg`

---

<a id="item-22"></a>
## [Linux 手册页维护因资金短缺暂停](https://lwn.net/ml/all/ay2sbs7hA4yy04_x%40devuan/) ⭐️ 6.0/10

Linux 手册页项目维护者 Alejandro Colomar 宣布，他已无法从经济上继续承担这项工作，因此暂时且无限期停止了该项目的维护。项目的赞助支持已经流失，目前五家赞助方中只剩三家。 该手册页项目记录程序与 Linux 内核及 C 库（主要是 glibc）通信时所使用的接口。长期维护中断可能使文档错误得不到修复，并影响依赖这些参考页面的 Linux 用户、发行版、开发者及其他项目。 这则公告将停止维护描述为“暂时但无限期”，而不是永久放弃项目。Colomar 还表示，他为 shadow 所做工作的资金也已耗尽；尽管搜索结果将这一情况描述为暂停，但原链接帖除社区讨论链接外几乎没有提供更多细节。

rss · Lobsters \(技术社区\) · 12月29日 01:08

**背景**: 手册页是 Unix 及类 Unix 操作系统中的一种软件文档形式，传统上通过 man 命令查看。Linux 手册页项目托管在 kernel.org，记录程序与 Linux 内核及 C 库通信所使用的接口。其维护工作包括随软件接口变化更新页面，以及纠正文档中的不准确之处。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lwn.net/Articles/1116771/">A pause for man-pages maintenance - lwn.net</a></li>
<li><a href="https://en.wikipedia.org/wiki/Man_page">man page - Wikipedia</a></li>
<li><a href="https://www.kernel.org/doc/man-pages/maintaining.html">Maintaining Linux man - pages</a></li>

</ul>
</details>

**标签**: `#Linux`, `#man-pages`, `#open-source-maintenance`, `#funding`, `#documentation`

---

<a id="item-23"></a>
## [为何手机难以安装更新的操作系统](https://sporks.space/2026/12/28/why-you-cant-just-run-a-newer-os-on-your-phone-or-device-trees-considered-harmful/) ⭐️ 6.0/10

这篇文章认为，设备树和面向特定硬件的固件接口，使现有手机无法直接运行更新的操作系统。所提供的内容只有标题和评论链接，因此无法独立核实文章采用的具体案例与结论。 即使更新的操作系统或内核看似与手机处理器兼容，缺失或不匹配的硬件描述及固件支持也可能使其无法可靠启动。这一问题会影响希望获得更长期软件支持的用户，也会影响开发定制系统、内核和设备移植的开发者。 设备树是以层次化结构描述硬件的数据，使操作系统无需把所有设备细节硬编码在内。它可以存放在 EEPROM 或 eUFS 存储器中，也可以在启动早期生成；Android 引导加载程序还可能针对不同硬件配置选择多个设备树。

rss · Lobsters \(技术社区\) · 12月28日 17:51

**背景**: Open Firmware Device Tree 是一种供 Linux 等系统使用的硬件描述格式与语言。在典型的 Android 流程中，源文件会被编译为扁平化的设备树二进制文件，存放在引导加载程序可访问的位置，并在启动时传递给内核。由于该文件会描述处理器、内存、存储及其他外设，操作系统镜像可能依赖设备专用信息，而不只是内核代码。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://source.android.com/docs/core/architecture/dto">Device tree overlays | Android OS core topics | Android Open ... Linux and the Devicetree — The Linux Kernel documentation Open Firmware and Device Tree — The Linux Kernel documentation Open Firmware and Devicetree — The Linux Kernel documentation Use multiple DTs | Android OS core topics | Android Open ... T E C H N O T E: Fundamentals of Open Firmware, Part II: The ...</a></li>
<li><a href="https://www.kernel.org/doc/html/latest/devicetree/usage-model.html">Linux and the Devicetree — The Linux Kernel documentation</a></li>
<li><a href="https://en.wikipedia.org/wiki/Devicetree">Devicetree - Wikipedia</a></li>

</ul>
</details>

**标签**: `#mobile-operating-systems`, `#device-trees`, `#firmware`, `#Android`, `#systems-engineering`

---

<a id="item-24"></a>
## [Lite XL 现可通过 WebAssembly 在浏览器中运行](https://lite-xl.com/playground/) ⭐️ 6.0/10

Lite XL 已被编译为 WebAssembly，并通过其在线 playground 提供，用户现在可以直接在网页浏览器中使用这款轻量级文本编辑器。 该项目的构建文档使用 Meson，并提供构建脚本，用于创建适用于各操作系统的目录结构。Lite XL 仍兼容原 Lite 编辑器的大多数插件和全部配色主题，但现有资料没有说明浏览器专用功能缺失、性能基准或 WebAssembly 移植版的正式版本号。

rss · Lobsters \(技术社区\) · 12月29日 10:44

**背景**: Lite XL 是一款轻量级文本编辑器，也是 Lite 编辑器的分支。WebAssembly 可以让原本面向原生环境构建的代码在浏览器沙箱中运行，SQLite、FFmpeg 和原生游戏等可移植工具都采用了类似方式。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/lite-xl/playground">GitHub - lite-xl/playground: Use Lite XL in your browser!</a></li>
<li><a href="https://portedtobrowser.com/decompiled-games-in-browser">Decompiled Games in Browser — Play Native C/C++ WebAssembly ...</a></li>
<li><a href="https://toolshu.com/en/ffmpeg-online">Online FFmpeg Tool - Online FFmpeg... - Toolshu Online Tools</a></li>

</ul>
</details>

**标签**: `#Lite XL`, `#WebAssembly`, `#Text Editor`, `#Browser Portability`

---

<a id="item-25"></a>
## [2027 年 AI 使用成本下降，开发成本上升](https://techcrunch.com/2026/12/29/ai-will-get-cheaper-to-use-and-pricier-to-build-in-2027/) ⭐️ 6.0/10

AI 投资者和创始人预计，2027 年 AI 的使用成本将下降，而开发先进 AI 系统的成本将上升。他们还预计，AI 基础设施将进一步整合，前沿实验室的定价能力也将减弱。 推理成本下降可能扩大 AI 的普及范围，并加剧模型提供商和应用公司之间的价格竞争。开发成本上升可能让资金雄厚的实验室占据优势，而基础设施整合则可能进一步集中算力控制权，并抬高较小参与者的进入门槛。 这一预测建立在两类成本的分化之上：随着模型和硬件改进，单次请求的推理成本可能下降，而前沿 AI 开发费用仍会受到算力需求增长的推动。现有报道提供的技术证据、具体成本估算和基础设施整合细节均较为有限。

rss · TechCrunch AI · 12月29日 15:45

**背景**: 训练前沿 AI 模型需要大量前期投入，而模型投入服务时则要为每次请求承担推理成本。硬件进步、模型优化和激烈竞争可能降低同等能力水平下的推理价格，同时能源约束和算力需求增长会推高基础设施要求。随着模型能力日益商品化，专用 AI 系统和大型企业平台也在争夺价值，这使前沿实验室持续面临定价压力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thelatentdaily.com/articles/the-economics-of-ai-training-and-inference-costs/">The economics of AI : what it costs to train and run frontier models</a></li>
<li><a href="https://observer.com/2026/12/ai-race-intelligent-infrastructure-2027/">The A.I. Infrastructure Race: Seven Trends for 2027 | Observer</a></li>
<li><a href="https://www.deloitte.com/us/en/about/press-room/deloitte-2027-technology-media-and-telecommunications-predictions-ai-growth-reshapes-the-economics-of-competition.html">Deloitte’s 2027 Technology, Media &amp; Telecommunications ...</a></li>

</ul>
</details>

**标签**: `#AI economics`, `#infrastructure`, `#frontier AI`, `#venture capital`, `#pricing`

---

<a id="item-26"></a>
## [特朗普将芯片出口法案与台海战争风险相联系](https://techcrunch.com/2026/12/27/trump-warns-republicans-that-chip-export-bill-would-make-attack-on-taiwan-inevitable/) ⭐️ 6.0/10

据报道，一则代表总统唐纳德·特朗普发出的信息警告国会共和党人，拟议中的芯片出口管制最终可能导致“世界大战”。该警告把针对中国的高端半导体出口限制描述为可能引发台海冲突的诱因。 这则信息把技术政策争端与美国、中国及台湾的安全风险直接联系起来。如果更严格的管制落地，可能会加剧经济施压与反制，进一步提高全球核心半导体制造基地周边冲突的地缘政治代价。 报道仅提供了上述警告，没有说明具体法案文本、消息日期，也没有确认特朗普是否亲自撰写或批准该信息。搜索结果称，拟议立法 combines 了《AI 监督法案》《芯片安全法案》和《匹配法案》的部分内容，但现有材料并未说明这项警告与各项条款的具体关联。

rss · TechCrunch AI · 12月27日 22:15

**背景**: 美国出口管制限制向中国销售先进计算芯片和芯片制造设备，部分目的是限制中国获取用于人工智能的技术。台湾在全球半导体生产中占据核心地位，因此任何可能激起中国反制的美国政策行动，都会从供应链和安全角度引发高度关注。所提方案将强化出口管制，并整合美国三项不同法案的部分内容。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://anewz.tv/world/world-news/28382/china-warns-us-over-new-chip-export-controls/news">China warns U . S . over new chip export controls | AnewZ</a></li>
<li><a href="https://www.yahoo.com/news/articles/trump-sign-chip-export-controls-175733438.html">Trump to sign bill restricting China &#x27;s access to AI chips ; Beijing...</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/semiconductors/taiwan-says-its-fabs-are-safe-from-china-rare-earth-crackdown">Taiwan says its chip fabs are safe from China ’s rare-earth crackdown</a></li>

</ul>
</details>

**标签**: `#semiconductors`, `#export-controls`, `#geopolitics`, `#Taiwan`, `#US-China-relations`

---

<a id="item-27"></a>
## [施普林格自然网络安全事件导致停运五天](https://arstechnica.com/science/2026/12/big-scientific-publisher-down-for-five-days-due-to-cybersecurity-incident/) ⭐️ 6.0/10

施普林格自然在发现网络安全事件后主动暂停了多个系统，其主要出版平台因此已连续约五天无法访问。内部团队正与外部网络安全专家共同调查事件范围，但公司尚未公布恢复服务的时间表。 据报道，受影响服务包括《自然》、SpringerLink、BMC、SNAPP 以及稿件提交系统，其中部分平台自 2026 年 12 月 24 日起离线。施普林格自然表示，为安全起见主动暂停了相关系统，团队正在确定事件范围，但现有报道未说明攻击方式、数据是否受损或恢复时间表。

rss · Ars Technica · 12月28日 15:13

**背景**: 施普林格自然是主要学术出版机构，其平台提供期刊、图书及相关学术内容，并支持稿件提交和同行评审流程。因此，长期停运不仅会影响读者查阅资料，也会阻碍产生新研究所必需的管理与出版流程。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arstechnica.com/science/2026/12/big-scientific-publisher-down-for-five-days-due-to-cybersecurity-incident/">Big scientific publisher down for five days due to cybersecurity ...</a></li>
<li><a href="https://www.aa.com.tr/en/science-technology/cybersecurity-incident-at-springer-nature-disrupts-access-to-scientific-publications-worldwide/4172417">Anadolu Ajansı: Cybersecurity incident at Springer Nature disrupts...</a></li>
<li><a href="https://audiotale.net/articles/springer-nature-outage-nature-springerlink-bmc-and-snapp-offline-since-24-dec-cy">Springer Nature outage : Nature, SpringerLink, BMC and SNAPP offline...</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#scientific publishing`, `#infrastructure outage`, `#incident response`

---

<a id="item-28"></a>
## [鸽子通过注视网络传播捕食者警报](https://arstechnica.com/science/2026/12/pigeons-in-mo-cap-gear-show-how-attention-spreads-predator-alerts/) ⭐️ 6.0/10

一项动作捕捉研究发现，鸽子会追随同伴的视线发现捕食者，随后再把威胁的方向传递给其他群体成员。结果表明，交织的注视行为能像社会传染一样在鸽群中传播捕食者信息。 这项研究提供了新的证据，表明动物会主动协调注意力，而不是各自独立地对危险作出反应。它可能有助于研究人员理解群体行为和社会信息网络如何在不同物种中形成。 研究人员采用无标记的动作捕捉方法追踪鸽群中每只鸟的视线和移动情况，包括每只鸽子看向何处以及如何在群体中活动。现有报道给出的实验细节有限，因此鸽群规模、刺激设计、统计方法及潜在局限均未说明。

rss · Ars Technica · 12月28日 14:00

**背景**: 动作捕捉技术无需在动物身上安装实体标记，即可记录其移动和视线，从而研究自由活动动物之间的互动。视线跟随是指动物朝着另一同伴所看的方向观察，这可能帮助它们获知尚未直接看到的捕食者信息。此前的动物行为研究表明，社会影响能够通过互动网络传播，而联系紧密的个体往往具有特别强的影响力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://journals.plos.org/plosbiology/article?id=10.1371/journal.pbio.3004106">Pigeons rapidly transmit information about predator location ...</a></li>
<li><a href="https://www.ab.mpg.de/548114/studying-animal-behavior-without-markers">Studying animal behavior without markers | Max Planck Institute of...</a></li>
<li><a href="https://www.pnas.org/doi/10.1073/pnas.1420068112">Revealing the hidden networks of interaction in mobile animal ...</a></li>

</ul>
</details>

**标签**: `#animal cognition`, `#collective behavior`, `#motion capture`, `#predator alerts`, `#gaze networks`

---

<a id="item-29"></a>
## [如何确认地外生命](https://www.technologyreview.com/2026/12/29/1152476/biosignatures-how-will-we-know-life-beyond-earth/) ⭐️ 6.0/10

《麻省理工科技评论》分析了天文学家和天体生物学家确认地外生命所依据的科学标准，以及如何将真正的生物特征与非生物过程区分开来。文章还强调了误判和非生物成因可能给生命探测带来的模糊性。 发现地外生命将是重大的科学突破，但仅凭迹象还不足以证明生命确实存在。严格验证对于避免误报，并确保疑似生物特征接受充分而审慎的科学审查至关重要。 只有在排除所有合理的非生物成因后，生物特征才能被视为生命起源的可信证据。在火星上，矿物形成、化学模式乃至非生物过程产生的氧气都可能类似生命活动，因此确认探测结果可能需要多条相互独立的证据链。

rss · MIT Technology Review · 12月29日 10:00

**背景**: 生物特征是可能由生物过程产生、能够指示行星上生命存在或曾经存在的现象。天体生物学会在火星等环境以及可能宜居的系外行星上寻找这类信号。由于地质和化学过程也可能形成类似生命的模式，评估生物特征时必须考虑非生物替代解释，而不能把表面相似直接视为证据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Biosignature">Biosignature - Wikipedia</a></li>
<li><a href="https://pubs.geoscienceworld.org/gsl/jgs/article/179/2/jgs2021-050/609631/False-biosignatures-on-Mars-anticipating-ambiguity">False biosignatures on Mars: anticipating ambiguity</a></li>
<li><a href="https://arxiv.org/pdf/2603.11017">Oxygenated False Positive Biosignatures in Mars-like ...</a></li>

</ul>
</details>

**标签**: `#extraterrestrial life`, `#biosignatures`, `#astrobiology`, `#Mars exploration`, `#science communication`

---

<a id="item-30"></a>
## [2027 年网络安全四大预测](https://www.technologyreview.com/2026/12/29/1154954/four-predictions-for-cybersecurity-in-2027/) ⭐️ 6.0/10

文章针对 2027 年提出四项网络安全预测，涵盖威胁演变、人工智能发现的软件缺陷、服务中断以及防御能力的发展。预测以 2026 年末接连发生的中断、泄露、漏洞和网络攻击为依据，其中包括涉及 Microsoft、Amazon Web Services、JPMorgan Chase 和 Apple 的软件更新事件。 IBM X-Force 报告称，随着人工智能扩大漏洞发现规模，Microsoft、Oracle、Google Chrome 和 Apache 在 2026 年的漏洞披露量增长了 578%。这给防守方带来优先级排序难题，尤其是在漏洞从发现到遭利用再到完成修补之间的时间窗口不断缩短的情况下。

rss · MIT Technology Review · 12月29日 10:00

**背景**: 漏洞管理是通过修补软件、调整配置和隔离系统等方式，系统识别、评估并处置软件弱点的过程。人工智能能够加快未知漏洞乃至零日漏洞的发现，但披露数量增加并不意味着防守方能以同样速度完成所有修复。文章的核心担忧是，更快的发现和修补周期虽然会长期改善安全状况，却可能在短期内增加运营中断。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ibm.com/think/x-force/ai-vulnerability-discovery">AI can find serious vulnerabilities at unprecedented speed ...</a></li>
<li><a href="https://www.microsoft.com/en-us/security/business/security-101/what-is-vulnerability-management">What Is Vulnerability Management ? | Microsoft Security</a></li>
<li><a href="https://logicfoundry.app/2026/11/21/why-faster-patch-cycles-may-raise-outage-risks/">Why Faster Patch Cycles May Raise Outage Risks - Logic Foundry</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#AI security`, `#vulnerability management`, `#cyberattacks`, `#technology trends`

---

<a id="item-31"></a>
## [远紫外线或让室内空气更安全](https://www.technologyreview.com/2026/12/28/1151713/far-uvc-invisible-light-makes-indoor-air-safer/) ⭐️ 6.0/10

远紫外线灯正被视为一种室内空气消毒技术，可使空气中的呼吸道颗粒物和病原体失活。与传统空气过滤或通风相比，该方法有望通过直接处理空气中的含病原体颗粒来降低感染风险。 这项技术可作为学校、医疗场所、办公室及其他有人室内空间现有公共卫生措施的有益补充。它尤其有望用于控制空气传播疾病，但现有摘录不足以证明其有效性、安全性或技术新颖性。 远紫外线通常与 KrCl 准分子灯产生的 222 纳米光有关；与传统紫外线相比，它能灭活病原体，同时对人类皮肤和眼睛的穿透较浅。不过，这类灯具可能产生臭氧，刺激呼吸道并与室内其他化学物质反应形成有害污染物，因此它并非一劳永逸的解决方案。

rss · MIT Technology Review · 12月28日 10:00

**背景**: 当感染者释放的传染性颗粒物悬浮在空气中并被他人吸入时，呼吸道疾病可能通过空气传播。过滤器和通风系统分别通过拦截或稀释来减少这些颗粒物，而远紫外线旨在直接使空气中的颗粒物失活。相关研究认为，在有人室内持续使用低剂量率的 222 纳米远紫外线，是一种有前景且可能成本较低的工具，可减少空气中的微生物疾病传播，但实际部署必须严格控制人体暴露以及臭氧等副产物。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.technologyreview.com/2026/12/28/1151713/far-uvc-invisible-light-makes-indoor-air-safer/">This invisible light could make indoor air safer | MIT Technology Review</a></li>
<li><a href="https://link.springer.com/article/10.1007/s12551-025-01269-y">A review on applications and safety of 222 nm far UVC light for...</a></li>
<li><a href="https://news.ycombinator.com/item?id=47813650">Yes, this is a common dilemma in air sterilization . Far ... | Hacker News</a></li>

</ul>
</details>

**社区讨论**: 社区讨论较为有限，但参与者强调，远紫外线对暴露皮肤的伤害可能小于传统紫外线，同时担忧其产生臭氧并与室内化学物质发生潜在有害反应。整体态度更倾向于谨慎关注，而非完全看好。

**标签**: `#far-UVC`, `#airborne pathogens`, `#indoor air safety`, `#UV sterilization`, `#public health`

---

<a id="item-32"></a>
## [2027 年太空探索前景展望](https://www.technologyreview.com/2026/12/28/1154199/whats-next-in-space-for-2027/) ⭐️ 6.0/10

这篇文章展望了 2027 年可能出现的太空探索里程碑，适逢太空时代迎来 70 周年。不过，所提供的节选并未列出具体任务、新技术或已确认的重要公告。 太空时代始于 1957 年 10 月，当时苏联发射了首颗人造卫星“斯普特尼克 1 号”。这颗卫星大小近似沙滩球，在地球轨道上运行的时间很短；节选在介绍 2027 年的具体里程碑之前便已中断。

rss · MIT Technology Review · 12月28日 10:00

**背景**: 太空时代通常以 1957 年 10 月“斯普特尼克 1 号”的发射为起点，它证明了人造卫星能够进入地球轨道。因而，这份 2027 年展望是以卫星探索的历史为背景展开的，但现有节选没有提供更多技术细节或具体项目信息。

**标签**: `#space exploration`, `#satellites`, `#2027 outlook`, `#space technology`

---

<a id="item-33"></a>
## [索尼使用 PlayStation 数据训练人工智能](https://www.theverge.com/games/1063188/sony-playstation-policy-update-ai-training) ⭐️ 6.0/10

索尼更新了全球统一的 PlayStation 隐私政策，允许使用此前收集的账户信息训练其人工智能系统。该条款于 9 月 29 日生效，但据报道，受影响的用户直到 12 月 26 日才收到邮件通知。 这项政策扩大了索尼使用数百万 PlayStation 账户所产生数据的方式，可能有助于改进个性化服务和人工智能模型，但也削弱了用户对信息处理方式的控制。通知延迟且缺少专门的人工智能训练退出选项，可能引发外界对用户同意和隐私合规问题的更多审查。 更新后的政策将此前按地区划分的 PlayStation 隐私政策整合为一份全球统一政策，并在当地法律要求时补充地区性说明。据报道，现有隐私设置没有提供专门针对人工智能训练的退出选项；现有控制项主要涉及个性化广告、购买推荐、设备数据、营销邮件、社交与内容分享以及语音数据转录。

rss · The Verge · 12月29日 13:57

**背景**: PlayStation 账户会积累用户活动、设备、购买记录和偏好等信息。索尼修订后的政策将这类自动收集的账户信息与可单独配置的信息共享选择区分开来，并把更广泛的数据处理与人工智能及机器学习模型的开发和训练联系起来。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theverge.com/games/1063188/sony-playstation-policy-update-ai-training">PlayStation has been training AI on your personal data ... | The Verge</a></li>
<li><a href="https://www.notebookcheck.net/New-PlayStation-Privacy-Policy-lets-Sony-train-AI-on-personal-data-with-no-opt-out.1488073.0.html">Sony updates PlayStation privacy policy with AI rules users can&#x27;t opt...</a></li>

</ul>
</details>

**标签**: `#PlayStation`, `#AI Training`, `#User Privacy`, `#Policy Update`, `#Sony`

---

<a id="item-34"></a>
## [国会中期选举后的大型科技监管计划](https://www.theverge.com/policy/1062287/democrats-congress-tech-policy-ai-data-centers) ⭐️ 6.0/10

2026 年中期选举后，民主党准备从 1 月 3 日国会复会时起，将其有关大型科技问责、人工智能监管和负担能力的竞选主张转化为立法行动。其议程还将处理人工智能数据中心对电价、水资源及消费者负担造成的影响。 这些提案可能影响科技企业的竞争方式、人工智能系统的治理方式，以及数据中心扩张成本的承担主体。由于相关规则可能形成跨行业的联邦监管框架，其影响将波及投资、基础设施建设和消费者价格。 拟议中的数据中心立法包括要求人工智能设施承担其大量用电成本、限制新设施建设、要求使用电网外供电，以及在部分方案中要求从地方公用事业系统之外获取水资源。其他大型科技提案则从为大型平台设立特殊竞争规则，到调整现行反垄断法下的举证责任不等。

rss · The Verge · 12月29日 13:00

**背景**: 大型科技平台因反垄断行为和市场权力问题持续受到国会日益密切的审查。与此同时，人工智能数据中心的快速扩张加剧了社会对电力和水资源竞争的担忧，拟议中的联邦法案可能为这些设施增加成本或运营要求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.congress.gov/crs_external_products/IF/PDF/IF13306/IF13306.1.pdf">Congressional Authority to Regulate Data Centers</a></li>
<li><a href="https://apnews.com/article/ai-data-centers-congress-f073380caa61b720fa424590b5bc7c87">House passes bill aimed at impact of data centers on energy ...</a></li>
<li><a href="https://www.congress.gov/crs_external_products/R/PDF/R46875/R46875.8.pdf">Antitrust Reform and Big Tech Firms - Congress.gov</a></li>

</ul>
</details>

**标签**: `#Big Tech`, `#AI regulation`, `#US Congress`, `#data centers`, `#tech policy`

---

<a id="item-35"></a>
## [前 DOGE 架构师转而竞逐联邦合同](https://www.wired.com/story/expired-tired-wired-government-efficiency-contracts/) ⭐️ 6.0/10

在 DOGE 试图通过取消合同来削减联邦开支一年多以后，该倡议的部分前架构师已开始以政府承包商身份承接有偿业务。这一转变引发了利益冲突方面的疑问，也使人关注政府效率领域的专业经验是否正在被转化为一种商业模式。 这种转变可能在削减公共部门成本的公职岗位与获取公共采购合同的私营部门之间形成旋转门，使前官员更容易从自己参与改造的制度中获利。它也将检验 DOGE 式改革能否避免政府承包商依赖联邦持续开支所形成的利益激励。 报道描述的是若干个人层面的案例，而非一项新的政府项目，现有节选也没有列出所有承包商、合同或伦理审查结果。联邦采购通常包含竞争性流程，因此 DOGE 前人员必须遵守适用的合同规则、利益冲突规定和信息披露要求。

rss · Wired · 12月29日 11:00

**背景**: DOGE 是第二届特朗普政府任内启动的联邦倡议，旨在削减政府开支并减少官僚体系低效。取消或缩减联邦合同是其宣称采用的 methods 之一，而联邦采购本身也是政府机构从私营企业获取商品和服务的重要机制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Department_of_Government_Efficiency">Department of Government Efficiency - Wikipedia</a></li>
<li><a href="https://www.gsa.gov/sell-to-government/step-1-learn-about-government-contracting">Step 1: Learn about government contracting - GSA</a></li>
<li><a href="https://www.wired.com/story/he-worked-with-doge-now-hes-bidding-for-government-contracts/">A Former DOGE Operative Won a Federal Contract. | WIRED</a></li>

</ul>
</details>

**标签**: `#government efficiency`, `#government contracts`, `#public policy`, `#procurement`, `#DOGE`

---

<a id="item-36"></a>
## [石油巨头成为碳移除的重要买家](https://www.wired.com/story/expired-tired-wired-carbon-removal-big-oil/) ⭐️ 6.0/10

随着人工智能业务扩张和政策不确定性加剧，大型科技公司正在减少碳移除采购，石油企业则逐渐成为二氧化碳移除的主要买家。这一变化为直接空气捕集初创公司带来了新的需求来源。 在科技公司需求减弱之际，买家结构的变化可能帮助维持并扩大碳移除项目规模。但石油企业利用捕集的碳支持提高采收率，也引发了新的争议，因为这可能延续而非减少化石燃料生产。 石油企业数十年来一直通过提高采收率利用二氧化碳来促进石油开采。直接空气捕集初创公司可以把从大气中提取的二氧化碳作为新的原料，但现有摘要未提供采购量、价格或具体的企业承诺。

rss · Wired · 12月28日 11:00

**背景**: 碳移除是指从大气中捕获二氧化碳并进行长期储存，而不是仅仅在排放源头避免排放。此前，大型科技公司曾采购价值数十亿美元的碳移除产品，以抵消自身运营排放并推进气候目标。直接空气捕集初创企业从环境空气中直接提取二氧化碳，而提高采收率则利用二氧化碳帮助从地下储层开采更多石油。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.wired.com/story/expired-tired-wired-carbon-removal-big-oil/">Carbon Removal ’s New Hero? Big Oil | WIRED</a></li>
<li><a href="https://www.semanticscholar.org/paper/How-are-oil-and-gas-firms-integrating-carbon-into-Lamb-Low/6da9359180651e574d7964913d6dcbfcb63f8c06">How are oil and gas firms integrating carbon dioxide removal into...</a></li>
<li><a href="https://www.britannica.com/technology/carbon-capture-and-storage">Carbon capture and storage (CCS) | Definition, Process... | Britannica</a></li>

</ul>
</details>

**标签**: `#carbon-removal`, `#climate-tech`, `#Big Tech`, `#oil-industry`, `#carbon-capture`

---

<a id="item-37"></a>
## [处理器如何在不提高主频的情况下增强性能](https://dev.to/embeddskills_50e419edd868/why-are-modern-processors-becoming-smaller-but-more-powerful-54l1) ⭐️ 6.0/10

文章指出，现代处理器主要依靠更精细的晶体管结构、更多晶体管、芯粒封装和专用加速器提升性能，而非大幅提高时钟频率。文章还澄清，3 nm、2 nm、18A 和 A14 等工艺节点名称代表技术世代，并非对晶体管实际尺寸的直接测量。 这一解释说明，即使主频自 2000 年代中期以来变化不大，处理器仍能通过并行计算、更大缓存和针对具体工作负载的加速来提高吞吐量。比较不同芯片时，也不应再把工艺节点名称直接当作实际的纳米尺寸。 评估工艺时更有参考价值的指标包括接触栅极间距、最小金属间距、标准单元高度以及由此产生的逻辑密度或芯片密度；文中引用的台积电 N2 和英特尔 18A 数据属于代工厂预测或测试结构比较，并不保证适用于每一款量产产品。文章还以英伟达 H100 所用 GH100 裸片的 814 平方毫米面积和 800 亿个晶体管为例，说明平均密度还包含静态随机存取存储器、模拟电路和布线，并非纯粹的逻辑密度。

rss · Dev.to · 12月29日 21:49

**背景**: 工艺缩放能够改善晶体管开关特性并提高布局密度，使设计者可以把新增的器件容量用于更多中央处理器核心、缓存或专用加速器。芯粒技术则通过在同一先进封装中组合功能各异的小裸片来克服超大单片裸片的限制，并使其作为一个系统协同工作。文章强调，工艺节点命名没有统一的物理标准，因此跨代工厂比较时需要考察实际设计尺寸和量产产品的测量结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://technav.ieee.org/topic/chiplets/">Chiplets | IEEE Technology Navigator</a></li>
<li><a href="https://hardwaretheory.net/posts/chipset-design-and-modularity/process-node-names-are-marketing">Process Node Names Are Marketing: What &#x27; 3 nm &#x27; Really Means</a></li>
<li><a href="https://rcrtech.com/semiconductor-news/tsmcs-2nm-node-ai-efficiency/">TSMC&#x27;s 2 nm node arrives, with efficiency as the AI payoff</a></li>

</ul>
</details>

**标签**: `#semiconductors`, `#processor-architecture`, `#chip-manufacturing`, `#chiplets`, `#transistor-scaling`

---