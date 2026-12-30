---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

> 从 151 条内容中筛选出 46 条重要资讯。

---

1. [存在 26 年的 glibc 漏洞可导致提权至 root](#item-1) ⭐️ 9.0/10
2. [凭证滥用导致 Gemini 代码被盗](#item-2) ⭐️ 9.0/10
3. [据称证明涉及朗兰兹互反性与广义黎曼猜想](#item-3) ⭐️ 9.0/10
4. [ConfusedTCP 暴露 Linux 内核内存破坏漏洞](#item-4) ⭐️ 8.0/10
5. [首个 MD5 与 SHA-1 或 SHA-0 组合碰撞](#item-5) ⭐️ 8.0/10
6. [中国护照签发证书中发现脆弱的 RSA 密钥](#item-6) ⭐️ 8.0/10
7. [为什么开发者都在制作相似游戏？](#item-7) ⭐️ 7.0/10
8. [欧洲电力实时图景](#item-8) ⭐️ 7.0/10
9. [隐私应被视为手段而非最终目标](#item-9) ⭐️ 7.0/10
10. [Marlin-4B 以紧凑本地推理宣称每秒 115 个词元](#item-10) ⭐️ 7.0/10
11. [通过对话训练一千万参数语言模型](#item-11) ⭐️ 7.0/10
12. [Troomi 儿童追踪设备曝出儿童数据泄露](#item-12) ⭐️ 7.0/10
13. [Windows 3.1 原生运行于 WebAssembly](#item-13) ⭐️ 7.0/10
14. [莫里斯蠕虫原始源代码在 38 年后被找回](#item-14) ⭐️ 7.0/10
15. [OpenSSH 10.7 发布并包含大量变更](#item-15) ⭐️ 7.0/10
16. [英伟达自 2023 年以来规模最大的初创企业投资](#item-16) ⭐️ 7.0/10
17. [美国袭击古巴令能源航运通道面临风险](#item-17) ⭐️ 7.0/10
18. [索尼可能已使用 PlayStation 账户数据训练 AI](#item-18) ⭐️ 7.0/10
19. [Shopify 货位模式或导致库存静默失同步](#item-19) ⭐️ 7.0/10
20. [HN 读者推荐短小而信息密集的书](#item-20) ⭐️ 6.0/10
21. [互联网档案馆上传 1700 盘锐舞录像带](#item-21) ⭐️ 6.0/10
22. [EWM 将 Emacs 工作流带入 Wayland](#item-22) ⭐️ 6.0/10
23. [TexFont 用普通文本生成 LaTeX 风格数学排版](#item-23) ⭐️ 6.0/10
24. [Trapman 为 AI 攻击智能体提供无尽蜜罐迷宫](#item-24) ⭐️ 6.0/10
25. [互动地图展示美国 540 万块太阳能板](#item-25) ⭐️ 6.0/10
26. [PostgreSQL 的开发、构建与发布流程](#item-26) ⭐️ 6.0/10
27. [Linux man-pages 项目因资金不足暂停维护](#item-27) ⭐️ 6.0/10
28. [Lite XL 已编译为 WebAssembly](#item-28) ⭐️ 6.0/10
29. [小鹏汽车 CEO 预计机器人将比汽车更快盈利](#item-29) ⭐️ 6.0/10
30. [AI 使用成本下降，开发成本上升](#item-30) ⭐️ 6.0/10
31. [困惑度猜词游戏能否帮助控制前沿人工智能？](#item-31) ⭐️ 6.0/10
32. [大型科学出版商因网络安全事件持续离线](#item-32) ⭐️ 6.0/10
33. [我们能确认地外生命吗？](#item-33) ⭐️ 6.0/10
34. [2027 年网络安全四大预测](#item-34) ⭐️ 6.0/10
35. [远紫外光有望提升室内空气安全性](#item-35) ⭐️ 6.0/10
36. [Meta 人工智能负责人预测人类或将无需工作](#item-36) ⭐️ 6.0/10
37. [Claude 办公套件或加剧职场垃圾内容](#item-37) ⭐️ 6.0/10
38. [2026 年中期选举后国会酝酿科技巨头与人工智能监管](#item-38) ⭐️ 6.0/10
39. [2026 年最严重的数字安全事件](#item-39) ⭐️ 6.0/10
40. [古巴“危险”无人机计划实为业余设备](#item-40) ⭐️ 6.0/10
41. [美国称摧毁古巴无人机军火库](#item-41) ⭐️ 6.0/10
42. [石油巨头成为碳移除新买家](#item-42) ⭐️ 6.0/10
43. [从 ProGAN 到 StyleGAN：高分辨率图像与风格控制](#item-43) ⭐️ 6.0/10
44. [AI 搜索爬虫无法读取客户端渲染的 React 页面](#item-44) ⭐️ 6.0/10
45. [Spring 的 @Async 为何仍在调用线程运行](#item-45) ⭐️ 6.0/10
46. [任务执行期间过期的 Redis 锁](#item-46) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [存在 26 年的 glibc 漏洞可导致提权至 root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 9.0/10

Wakefield 披露了 CVE-2026-136270，这是 glibc 中的本地权限提升漏洞，据称可让已有的低权限本地用户在无需密码的情况下获得 root 权限。该漏洞影响采用 AT\_SECURE 机制的 setuid 程序，源于环境变量与字符集处理缺陷，主流 Linux 发行版现已提供修复。 由于大量 Linux 软件依赖 glibc，这个基础库中的可利用漏洞可能影响众多原本维护良好的发行版中的 setuid 程序。它使普通本地账户成为获取完整管理员权限的潜在途径，但利用该漏洞仍需能够本地访问存在漏洞的程序。 据报道，攻击路径结合了对特权环境变量名称的不完整黑名单，其中包括 OUTPUT\_CHARSET，以及可编程的字符集替换规则和对未知选项及内嵌 NUL 字节的不一致处理。该问题可追溯约 26 年，于 12 月 8 日修复，并被标识为 CVE-2026-136270；据称 Ubuntu、Debian 和 RHEL 的修补软件包已经发布。

hackernews · Hacker News \(热门\) · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**背景**: GNU C Library 通常称为 glibc，为许多 Linux 应用提供内存、进程、区域设置和字符串处理等标准函数。setuid 程序会在保留调用者身份的同时临时以更高权限运行，因此其环境或区域设置处理中的漏洞可能跨越权限边界。在本事件中，AT\_SECURE 用于标识安全敏感的执行环境；报道同时指出，易受攻击的具体行为约在 2020 年进入 glibc，而更广泛的字符串处理缺陷则被称为已存在 26 年。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://www.noisgate.com/report/CVE-2026-136270">CVE-2026-136270 · GNU C Library OUTPUT_ CHARSET ... — noisgate</a></li>

</ul>
</details>

**社区讨论**: 评论者主要讨论了字符串处理失误形成的技术链条，包括遗漏 OUTPUT\_CHARSET 黑名单项、可编程字符集替换、未知选项处理、使用 NUL 分隔的列表，以及 UTF-7 编码导致的长度变化。一些关于替换 glibc、Linux 内核或桌面技术栈的更广泛主张属于推测；另有读者希望获得文章未提供的漏洞利用脚本，以便亲自测试。

**标签**: `#glibc`, `#privilege-escalation`, `#security`, `#Linux`, `#string-handling`

---

<a id="item-2"></a>
## [凭证滥用导致 Gemini 代码被盗](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 9.0/10

谷歌披露，攻击者在 2026 年 12 月 24 日和 25 日利用一个涉及员工凭证的漏洞，从两个公开可用 AI 模型的版本中获取了代码副本，涉及 Gemini 4 Hydrogen 和 Gemini 4 Carbon。谷歌表示，其安全团队已阻止攻击者访问该独立云测试环境，并且没有迹象表明其他模型遭到访问。 这起事件表明，即使是非生产云环境，凭证弱点也可能使前沿模型的知识产权面临风险。由此，业界将更加审视内部威胁防范、最小权限访问、测试环境隔离，以及检测模型代码或权重外泄的控制措施。 谷歌的说明确认攻击者获取了代码副本，但没有明确说明被窃取的是否包括已训练的模型权重，因此具体资产边界及潜在影响仍不清楚。搜索结果显示，测试环境凭证可能位于模型保密边界之内，而阻断访问及未发现篡改，并不能单独证明或排除模型代码已被复制。

hackernews · Hacker News \(热门\) · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**背景**: 前沿 AI 系统可能构成重要的知识产权，因为其权重及周边代码包含有价值的研究、工程成果和可能敏感的架构信息。模型权重盗窃可能涉及原始权重、专有代码，或训练与推理流水线，其来源包括内部威胁、访问控制薄弱、配置错误或外部入侵。谷歌的 Gemini 平台文档介绍了针对模型和训练数据的安全控制，包括数据驻留保护；更广泛的安全研究则建议采用严格访问控制、机密计算和内部威胁项目等分层防护措施。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://docs.cloud.google.com/gemini/platform/models/security-controls">Security controls for models in the Gemini platform | Google ...</a></li>
<li><a href="https://www.rand.org/pubs/research_briefs/RBA2849-1.html">A Playbook for Securing AI Model Weights | RAND</a></li>

</ul>
</details>

**社区讨论**: 社区成员对事件感到震惊，但并未完全接受谷歌的叙述；他们指出谷歌素有较强的安全声誉、没有报告显示用户数据泄露，而且主动公开事件显得异常透明。其他人则质疑“代码”与模型权重或推理系统之间的区别，担忧零信任控制的有效性，并将事件与专有前沿实验室、开放权重模型发布、蒸馏和监管的更广泛争论联系起来。

**标签**: `#AI security`, `#model exfiltration`, `#insider threats`, `#access control`, `#frontier AI`

---

<a id="item-3"></a>
## [据称证明涉及朗兰兹互反性与广义黎曼猜想](https://github.com/constantterm/gln) ⭐️ 9.0/10

GitHub 仓库 constantterm/gln 提出了朗兰兹互反性在数域上的 GL\_n 情形以及广义黎曼猜想的证明主张。该发布因其可能影响多项重大开放问题而受到关注，但相关主张尚未得到数学共同体的独立验证。 如果这些结果正确，它们可能解决或大幅推进数论与表示论中的核心问题，包括模性、Fontaine–Mazur 猜想、广义拉马努金型命题和权值—单项式现象等重要情形。其更广泛的意义还引发了关于当代研究问题如何表述、检验和求解的讨论。 数域上 GL\_n 的朗兰兹互反性试图把 n 维伽罗瓦表示与自守形式联系起来，而广义黎曼猜想则预测所有自守 L 函数的非平凡零点都位于临界线上。该仓库给出的结论属于非凡的主张，并非已经确立的同行评议成果，因此仍需专家进行严格审查和验证。

hackernews · Hacker News \(热门\) · 12月29日 11:58 · [社区讨论](https://news.ycombinator.com/item?id=51102377)

**背景**: 朗兰兹纲领是一个把数论、自守形式和几何联系起来的宏大框架，其核心是伽罗瓦表示与自守表示之间的对应。广义黎曼猜想推广了黎曼猜想与广义黎曼猜想，其核心表述是自守 L 函数的非平凡零点都位于临界线上。因此，该仓库所主张的结果触及多个彼此深刻关联的领域，而非一项孤立的计算。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Langlands_program">Langlands program - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Grand_Riemann_hypothesis">Grand Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://news.ycombinator.com/item?id=51102377">Langlands reciprocity for GL _ n over number fields ... | Hacker News</a></li>

</ul>
</details>

**社区讨论**: 讨论热度很高，但整体保持谨慎：参与者指出两个部分都异常困难，并根据排版特征与早期版本的相似之处推测工作可能来自 Alpoge 或其合作者，同时列出了证明若经得住审查后可能影响的各项猜想。一位评论者认为，这一发布预示着研究可能从依赖长期协作求解，转向已经形式化的问题以异常迅速的方式获得解答。

**标签**: `#number-theory`, `#langlands-program`, `#grand-riemann-hypothesis`, `#representation-theory`, `#open-problems`

---

<a id="item-4"></a>
## [ConfusedTCP 暴露 Linux 内核内存破坏漏洞](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

ConfusedTCP（CVE-2026-157840）被披露为 Linux TCP/IP 协议栈漏洞：处理 IPv4 ICMP 错误信息时可能错误地操作使用 IPv6 的套接字，从而在默认配置下造成远程内核内存破坏。相关讨论还澄清了受影响的内核版本、防火墙缓解方法，以及一个可能覆盖路由状态但不破坏内存的 IPv6 相关路径。 可远程触发的内核内存破坏漏洞可能使未认证攻击者崩溃或进一步入侵暴露在网络中的 Linux 服务器，而无需获取应用层访问权限。虽然“普遍受影响”的最初说法后来被纠正，但该问题仍然重要，因为默认的双栈配置以及允许入站 ICMP 的服务器可能面临风险。 该漏洞涉及 Linux 内核 TCP/IP 协议栈中的类型混淆，具体表现为处理 IPv4 ICMP 错误信息时未核实所选套接字的地址族。讨论中给出的 iptables 规则会丢弃可疑的“目标不可达”数据包，同时指出，在 ICMPv6 中使用 IPv4 映射地址仍可能覆盖错误的路由，但目前看不会触发内存破坏。

hackernews · Hacker News \(热门\) · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**背景**: ICMP 是用于报告目标不可达等网络错误的 IPv4 控制协议。TCP 协议栈会利用此类错误报告定位并更新受影响的连接，因此错误匹配套接字可能把一个地址族的状态与使用另一地址族的连接混淆起来。Linux 内核对 ICMPv4 的处理位于 net/ipv4/icmp.c，而披露材料引用 RFC 1122 说明主机处理 ICMP 错误信息时的预期行为。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://seclists.org/oss-sec/2026/q4/1386">oss-sec: CVE-2026-157840 &quot;ConfusedTCP&quot;: Linux remote kernel ...</a></li>
<li><a href="https://www.rfc-editor.org/rfc/rfc1122.html">RFC Editor</a></li>
<li><a href="https://github.com/torvalds/linux/blob/master/net/ipv4/icmp.c">linux/net/ipv4/icmp.c at master · torvalds/linux · GitHub</a></li>

</ul>
</details>

**社区讨论**: 讨论参与者质疑该漏洞最初被描述为“普遍受影响”的说法，指出 Linux 7.4 不受影响，而且实际影响会随内核版本和地址族而变化。他们还询问此类漏洞通常是通过分析已修复版本发现的，还是经过协调披露后才公布；另有评论者提到，OpenBSD 此前曾出于防御性简化而移除 IPv6 套接字使用 IPv4 的能力。

**标签**: `#Linux Kernel`, `#Remote Exploitation`, `#Memory Corruption`, `#Network Security`, `#TCP`

---

<a id="item-5"></a>
## [首个 MD5 与 SHA-1 或 SHA-0 组合碰撞](https://github.com/kpdyer/dualcoll) ⭐️ 8.0/10

dualcoll 项目公开了可实际生成的消息对，它们在 MD5 与 SHA-1 组合下产生碰撞，也能在 MD5 与 SHA-0 组合下产生碰撞。该方法复用已有的 SHA-1 碰撞，并附加经过设计的相同后缀，以同时保持 SHA-1 和 MD5 的碰撞状态。 据项目介绍，这是这些哈希组合首批可验证的同步碰撞，也是首批针对 MD5 的相同后缀碰撞。它表明，一个旧式哈希中的已知碰撞可以迁移到另一个哈希，从而削弱组合使用 MD5 与 SHA 系列哈希的协议或构造。 攻击并不直接同时碰撞两个哈希，而是从现成的 SHA-1 碰撞出发，搜索一个既能消除剩余 MD5 差异、又可保持 SHA-1 碰撞的公共后缀；讨论者估计其计算复杂度更接近相加而非相乘。给出的 SHA-384 值可用于验证示例，而能否扩展到 SHA-256 或 SHA-512 仍是开放问题。

hackernews · Hacker News \(热门\) · 12月29日 17:38 · [社区讨论](https://news.ycombinator.com/item?id=51107070)

**背景**: 当不同输入产生相同哈希摘要时，就发生了碰撞。MD5 和 SHA-1 已不适合需要碰撞抗性的用途，但将两个哈希组合起来并不会自动消除其中任一组件的弱点。相同后缀技术之所以可行，是因为把相同后缀附加到一对碰撞消息后，只要后缀选择得当，原有碰撞条件仍可保持。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/kpdyer/dualcoll">GitHub - kpdyer/dualcoll: The First Collisions for MD5 + SHA ...</a></li>
<li><a href="https://auth0.com/blog/sha-1-collision-attack.md">auth0.com/blog/ sha - 1 - collision - attack .md</a></li>
<li><a href="https://en.wikipedia.org/wiki/MD5">MD5 - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 参与者使用 SHA-384 验证了公开的消息对，并普遍认为该构造虽然巧妙，但比直接搜索两个哈希的同步碰撞容易得多。一些评论者质疑 SHA-0 的现实意义，另一些人指出 TLS 1.0 早期曾组合使用 MD5 和 SHA-1，并询问该技术能否扩展到 SHA-256 或 SHA-512。

**标签**: `#cryptanalysis`, `#hash-collision`, `#MD5`, `#SHA-1`, `#SHA-0`

---

<a id="item-6"></a>
## [中国护照签发证书中发现脆弱的 RSA 密钥](https://blog.hboeck.de/archives/911-Insecure-RSA-Keys-in-Chinas-Passport-issuing-certificates.html) ⭐️ 8.0/10

一项技术分析称，中国使用的 20 张护照签发证书包含可被费马因式分解法攻破的 RSA 密钥。据报道，这些受影响密钥是通过 badkeys 和 fastgcd 发现的。 一旦 RSA 模数被分解，攻击者就可能推导出私钥，从而削弱依赖这些证书的身份认证或数据机密性。因此，这一发现引发了有关密钥生成实践以及中国旅行证件所依赖的整条证书链的疑问。 当 RSA 模数由两个足够接近的素因子构成时，费马因式分解法就会异常有效，即便整数较大也可能迅速得到分解。现有材料确认有 20 张证书受影响，并说明了发现工具，但没有提供足够信息来独立核实密钥长度、签发机构、是否已被利用或补救状态。

rss · Lobsters \(技术社区\) · 12月28日 11:08

**背景**: RSA 公钥包含一个通常由两个大型随机素数相乘而成的模数和一个公钥指数；一旦恢复这两个素因子，就可以重建私钥。费马因式分解法在两个素数过于接近时尤其奏效，这属于密钥生成缺陷，与历史上广为人知的 ROCA 漏洞不同。证书验证依赖受信任的数字签名以及支撑这些签名的密钥安全。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.hboeck.de/archives/911-Insecure-RSA-Keys-in-Chinas-Passport-issuing-certificates.html">Insecure RSA Keys in China &#x27;s Passport -issuing certificates</a></li>
<li><a href="https://github.com/hannob/passportcerts/blob/main/README.md">passportcerts/README.md at main · hannob/passportcerts · GitHub</a></li>
<li><a href="https://irreal.org/blog/?p=737">About Those Insecure RSA Keys | Irreal</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#RSA`, `#certificate-security`, `#passports`, `#China`

---

<a id="item-7"></a>
## [为什么开发者都在制作相似游戏？](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/) ⭐️ 7.0/10

文章认为，生成式 AI 与平台激励正促使开发者采用相似的游戏概念，但这并非全新的现象。Hacker News 上的讨论从历史模仿、AI 能力、订阅经济与沉没成本等角度质疑了这一解释框架。 如果这一趋势主要源于更广泛的激励机制和更低的制作门槛，那么生成式 AI 可能只是放大了同质化，而非独自造成这种现象。这将影响玩家选择、开发者曝光、创意多样性以及小型工作室的生存空间。 一位评论者指出，RPG Maker 社区在数十年前就产生了大量借鉴《最终幻想》的游戏，说明模仿与低完成率早于 AI 就已存在。其他评论者认为，AI 扩大了实验范围，但人们只分享成功概念；订阅额度也可能促使创作者消耗本可留存的容量。此外，AI 已用于将游戏移植到 PlayStation Vita 等实际任务。

hackernews · Hacker News \(热门\) · 12月29日 22:09 · [社区讨论](https://news.ycombinator.com/item?id=51110905)

**背景**: 生成式 AI 可以降低制作文本、图像、代码和原型的时间与成本，让更多开发者能够发行游戏。然而，平台排序机制和有限的用户注意力可能奖励那些类似既有成功作品的概念；关于创作者激励的研究将这种竞争描述为争取曝光。相关的市场饱和模型则认为，创作成本下降会使供给增长快于人类注意力的增长。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2206.13102">[2206.13102] Modeling Content Creator Incentives on Algorithm ...</a></li>
<li><a href="https://arxiv.org/abs/2603.23685">[2603.23685] The Economics of Builder Saturation in Digital ...</a></li>
<li><a href="https://www.dexerto.com/gaming/steam-players-are-rejecting-lazy-and-soulless-generative-ai-games-study-finds-3439196/">Steam players are rejecting “lazy” and “soulless” generative AI games ...</a></li>

</ul>
</details>

**社区讨论**: 讨论总体认同趋同由多种因素共同造成，但对何者占主导存在分歧。参与者提到了长期存在的模仿习惯、AI 生成大量可玩创意的能力、基于配额的订阅激励，以及“用掉重置额度”与“因沉没成本继续使用某项服务”之间的区别。

**标签**: `#generative-ai`, `#game-development`, `#AI-tools`, `#creator-economics`, `#Hacker-News`

---

<a id="item-8"></a>
## [欧洲电力实时图景](https://380kv.eu/) ⭐️ 7.0/10

380kv.eu 交互式仪表板集中展示欧洲实时电力交换、发电结构、电价和跨境电网流量。该可视化覆盖多个国家电网，帮助用户比较各国的发电、用电、价格和电力交易情况。 该仪表板让用户更直观地了解欧洲互联电力市场，并揭示各国能源结构与跨境交易如何影响电价和基础设施决策。它也展示了可再生能源、核电、水电、燃气等电源如何在一个区域系统内协同运行。 跨境互联线路使国家市场之间能够实际输送电力，欧洲日内单一耦合机制则支持围绕即时用电需求开展连续跨境交易。该仪表板更适合作为探索性可视化工具，而非研究突破；将数据用于正式分析前，应核对其底层数据来源和更新频率。

hackernews · Hacker News \(热门\) · 12月29日 16:56 · [社区讨论](https://news.ycombinator.com/item?id=51106419)

**背景**: 欧洲各国通过输电互联线路相连，使一国生产的电力能够在另一国消费或交易。由 ENTSO-E 介绍的日内单一耦合等市场耦合系统将各国电力市场连接起来，并促进连续跨境交易。Ember 的互联数据工具和 IEA 的实时电力追踪器等平台，也提供有关电网容量、流量、电价、发电和排放的相关视图。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.entsoe.eu/network_codes/cacm/implementation/sidc/">Single Intraday Coupling (SIDC) - ENTSO-E</a></li>
<li><a href="https://www.next-kraftwerke.com/knowledge/cross-border-interconnectors">Cross-Border Interconnectors: Definition, Projects in Europe</a></li>
<li><a href="https://www.iea.org/data-and-statistics/data-tools/real-time-electricity-tracker">Real-Time Electricity Tracker - IEA</a></li>

</ul>
</details>

**社区讨论**: 评论者赞赏了这些可视化效果，并比较了各国差异显著的发电结构，包括法国的核电主导、德国的高风电占比、意大利对燃气的依赖以及挪威的水电基础。讨论还涉及法国核电出口和瑞士电力交易的表面经济性，同时有人希望明确进口电力由哪些来源构成，并询问该项目是否与 50Hertz 平台重合。

**标签**: `#energy-grid`, `#electricity`, `#Europe`, `#data-visualization`, `#energy-markets`

---

<a id="item-9"></a>
## [隐私应被视为手段而非最终目标](https://media.ccc.de/v/40c3-3134-we-have-forgotten-that-privacy-is-a-means-not-a-goal) ⭐️ 7.0/10

38C3 演讲《我们忘了隐私是手段而非目标》主张，应通过隐私所促成的更广泛结果来评估它，而不是把隐私当作孤立的最终目标。演讲还分析了隐私增强技术在实际使用中可能受到的限制或被重新利用的方式。 这种思路可以把隐私讨论与操纵、定向广告、监控和机构权力等现实问题更紧密地联系起来，从而让讨论变得更加具体。它也提醒人们：部署隐私增强技术并不会自动解决数据收集所带来的社会问题。 隐私增强技术是旨在保护个人数据并改善数据处理控制的工具，但技术上的有效性与伦理上的可接受性并不必然相同。核心术语仍有争议：一些评论者认为隐私本身应继续作为最终目标，因为它是一项人权；另一些人则区分隐私增强技术与隐私，并批评某些系统即使有效也可能产生有害用途。

hackernews · Hacker News \(热门\) · 12月29日 19:14 · [社区讨论](https://news.ycombinator.com/item?id=51108394)

**背景**: 隐私增强技术简称 PETs，是帮助用户限制在线服务推断或披露其个人信息的一类方法。该演讲挑战了一种纯粹以工具为中心的思路，即把部署隐私增强技术直接等同于实现隐私。38C3 于 2024 年 12 月 27 日至 30 日在汉堡举行，是混沌计算机俱乐部每年围绕技术、社会与乌托邦议题举办的会议。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.oecd.org/en/topics/privacy-enhancing-technologies.html">Privacy enhancing technologies - OECD</a></li>
<li><a href="https://en.wikipedia.org/wiki/Privacy-enhancing_technologies">Privacy-enhancing technologies - Wikipedia</a></li>
<li><a href="https://fahrplan.events.ccc.de/congress/2024/fahrplan/talk/DJR7VP/">MacOS Location Privacy Red Pill: A Rabbit Hole Resulting in ...</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍认同应当区分技术层面的隐私保护与反对企业有害行为，也指出在所有情境下隐私增强技术都不等于隐私。核心反对意见是，只把隐私当作手段可能滑向功利主义，并削弱隐私作为独立人权的地位。

**标签**: `#privacy`, `#privacy-enhancing technologies`, `#ethics`, `#surveillance`, `#38C3`

---

<a id="item-10"></a>
## [Marlin-4B 以紧凑本地推理宣称每秒 115 个词元](https://github.com/simeronAI/marlin) ⭐️ 7.0/10

Marlin-4B 是一款参数量为 40 亿、文件大小为 2.6 GB 的模型，据称在 Apple M4 Max 上每秒可生成 115 个词元。项目方宣称，它在六项基准测试中胜过最多包含 240 亿参数的开源模型，并且运行速度是 Qwen3.5 9B 的 3.6 倍。 小巧的体积、高吞吐量和较强的任务性能结合起来，可能让能力出众的本地模型更适合隐私敏感、离线运行和垂直领域的应用。不过，这些结果目前属于项目方公布的声明，而且 Gemma 4 E4B 等更强的近期模型在若干基准测试中缩小甚至逆转了 Marlin-4B 的优势。 项目公布的对比对象包括 Mistral Small 24B、Phi-4 14B、Gemma 3 12B、Qwen3 8B 和 Llama 3.1 8B，但标题强调胜过 24B 的 Mistral 模型说服力有限，因为评论者指出 Mistral 3.2 24B 已是较早发布的模型，并且九个月前就被正式弃用。一位遇到 llama-server 启动失败的用户建议将 MTP 下的“推测解码”关闭，而现有搜索结果并未独立验证其速度和基准测试结论。

hackernews · Hacker News \(热门\) · 12月29日 15:45 · [社区讨论](https://news.ycombinator.com/item?id=51105330)

**背景**: 本地语言模型推理通常以部分模型能力为代价，换取更低的延迟、更少的内存占用以及无需云端连接即可运行的能力。量化可以降低存储模型权重所需的内存，而每秒词元数用于衡量生成吞吐量；这些指标会随硬件、运行时配置和模型实现而显著变化。比较基准测试时还需要谨慎，因为模型发布时间、任务覆盖范围、提示词和评分方法都会影响排名。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51105330">Marlin - 4 B , 2 .6 GB model beating Mistral 24B and... | Hacker News</a></li>
<li><a href="https://huggingface.co/unsloth/gemma-3n-E4B-it-GGUF/discussions/3">unsloth/gemma-3n-E 4 B -it-GGUF · llama_ model _load: error loading...</a></li>

</ul>
</details>

**社区讨论**: 评论者对 Marlin-4B 作为运行经过窄领域调校的本地模型的实用方式颇感兴趣，同时有人称赞 Qwen 3.5 4B 的工具调用表现。质疑主要集中于标题中的对比：一位评论者认为胜过已弃用的 Mistral 3.2 24B 并不值得炫耀，另一位则列出结果表明 Gemma 4 E4B 在 GPQA Diamond、MMLU-Pro、LiveCodeBench v6 和 IFEval 上均优于 Marlin-4B。

**标签**: `#local-llm`, `#small-language-models`, `#model-inference`, `#quantization`, `#benchmarks`

---

<a id="item-11"></a>
## [通过对话训练一千万参数语言模型](https://media.ccc.de/v/40c3-3594-small-quirky-needy-building-language-models-from-scratch) ⭐️ 7.0/10

奥蕾莉・埃尔贝洛特及其团队通过对话训练了一个一千万参数的语言模型，并将其应用于 Botchen——一个关注小动物和环保主义的人格化聊天机器人。他们在 38C3 的演讲将这项工作定位为动手实验和艺术项目，目标是让语言模型训练更易普及。 该项目表明，有意义的语言模型实验可以依靠很小的模型和适中的训练语料，而不必依赖工业级算力。它还把模型训练方法与人格设计和公众参与结合起来，展示了除跑分性能之外的 AI 发展目标。 Botchen 使用了 30 万个词进行训练，以形成连贯的人格和兴趣，而底层模型只有一千万参数，并通过对话工具完成训练。演讲幻灯片还指出了表层文本可能未能充分表达的语言现象，包括否定、量化、情态、可能世界和个人语体；这些遗漏虽被提出，但未得到充分解释。

hackernews · Hacker News \(热门\) · 12月29日 16:30 · [社区讨论](https://news.ycombinator.com/item?id=51106023)

**背景**: 从头训练语言模型，是指在选定语料上直接优化模型参数，而不是改造已有的预训练系统。在这个项目中，对话是训练界面，Botchen 则是面向角色塑造的应用。此类小模型实验能让 AI 训练机制变得更直观，但所给搜索结果并未证明该模型与现代预训练系统的性能差距。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/PRoX2011/PRoX-AI">PRoX2011/PRoX-AI: Training and inference codebase for small LLMs...</a></li>
<li><a href="https://www.ibm.com/think/topics/interpretability">What is AI interpretability? - IBM</a></li>
<li><a href="https://arxiv.org/html/2403.15115v2">Language Models in Dialogue: Conversational Maxims for Human ...</a></li>

</ul>
</details>

**社区讨论**: 评论者对模型遗漏的语言现象表现出强烈兴趣，有人追问否定、量化、情态和个人语体表达不足的原因。另一些人询问训练是否能在 8 GB 显存内完成；至于必须获得 OpenAI 或 Anthropic 许可的警告，则被批评为无关，因为该模型是从头训练的。

**标签**: `#language-models`, `#from-scratch-training`, `#conversational-AI`, `#model-interpretability`, `#democratizing-AI`

---

<a id="item-12"></a>
## [Troomi 儿童追踪设备曝出儿童数据泄露](https://pentester.ca/blog/troomi) ⭐️ 7.0/10

安全研究发现，Troomi Wireless 家长门户的 API 未验证设备归属，任何已认证订阅者都可能读取儿童的通话记录、联系人、设备设置、Google 账号及会话令牌。研究者还称，他们能够向所有 Troomi 手机推送恶意软件，并将权限提升至管理员级别。 这些漏洞削弱了家长对该产品“军用级安全”宣传的信任，可能导致未成年人敏感信息泄露、账户接管、跟踪骚扰以及恶意软件植入等问题。这也引发了更广泛的疑问：面向儿童的追踪设备，其安全营销是否真正对应了实际部署的安全防护。 问题核心是家长门户 API 端点不安全以及缺少归属校验，而不只是加密强度不足。相关报道称，Troomi 在收到披露后修补了漏洞，但没有发放赏金、没有通知用户，也没有提供漏洞披露计划；研究者在 2026 年 1 月后被对方冷处理，随后因收到 Troomi Wrapped 邮件提醒而决定公开研究。

rss · Hacker News \(热门\) · 12月29日 19:11

**背景**: Troomi 销售面向儿童的智能手机和 GPS 追踪设备，其家长门户允许监护人查看位置、联系人、通话、应用、屏幕使用时间和网络访问情况。由于这类服务同时涉及位置追踪、通信元数据以及对儿童设备的控制，其安全风险格外突出。加密可以保护传输中的数据，但无法弥补授权机制失效所造成的越权访问。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://pentester.ca/blog/troomi">Troomi Wireless: &quot;Military-Grade Security&quot; for Kids, Zero ...</a></li>
<li><a href="https://news.lavx.hu/article/troomi-s-military-grade-kids-phone-platform-exposed-every-child-s-call-logs-to-any-user">Troomi&#x27;s &#x27;military-grade&#x27; kids phone platform exposed every ...</a></li>
<li><a href="https://troomi.com/">Kids Phone with Parental Controls | Troomi Kid-safe Smartphones</a></li>

</ul>
</details>

**标签**: `#security`, `#privacy`, `#GPS tracking`, `#consumer electronics`, `#vulnerability research`

---

<a id="item-13"></a>
## [Windows 3.1 原生运行于 WebAssembly](https://john-leitch.github.io/win31.html) ⭐️ 7.0/10

John Leitch 将 Windows 3.1 移植到了 WebAssembly，使该操作系统能够直接在浏览器中运行，而无需传统模拟器或虚拟机。这个项目展示了一种不寻常的兼容方案，把操作系统转换为可在浏览器中原生执行的环境。 该项目表明，WebAssembly 不仅能运行单个应用程序，还能承载整个旧式桌面操作系统。它为在浏览器中探索 Windows 3.1 提供了一种紧凑且可移植的方式，也凸显了 WebAssembly 在系统级兼容方面日益增长的作用。 该实现以 WebAssembly 作为执行基础，避开了运行旧式操作系统时通常采用的模拟器或虚拟机方案。现有材料没有说明编译工具链、硬件模拟范围、性能、浏览器要求或许可证限制。

rss · Hacker News \(热门\) · 12月29日 15:16

**背景**: WebAssembly 是一种可移植的字节码格式，可让程序在现代浏览器及其他环境中高效运行。WebAssembly 模块通常不能直接访问操作系统服务，而 WASI 等接口可以通过标准化方式提供文件系统、网络和并发等能力。因此，将 Windows 3.1 移植到 WebAssembly 并不只是编译应用程序，还必须提供该操作系统所依赖的系统接口和设备行为。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nodejs.org/learn/getting-started/nodejs-with-webassembly">Node.js with WebAssembly | Node.js Learn</a></li>
<li><a href="https://en.wikipedia.org/wiki/WebAssembly">WebAssembly - Wikipedia</a></li>
<li><a href="https://hacks.mozilla.org/2019/03/standardizing-wasi-a-webassembly-system-interface/">Standardizing WASI: A system interface to run WebAssembly ...</a></li>

</ul>
</details>

**标签**: `#WebAssembly`, `#Windows 3.1`, `#Retro Computing`, `#Emulation`, `#Browser Technology`

---

<a id="item-14"></a>
## [莫里斯蠕虫原始源代码在 38 年后被找回](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

研究人员找回了 1988 年莫里斯蠕虫的原始源代码，这是这款标志性恶意软件问世近四十年后的重要突破。此次发现意味着研究者首次获得了蠕虫的原始源代码，而不必继续依赖不完整或不准确的报告。 找回网络安全史上最具影响力的蠕虫之一的源代码，可以为研究 1988 年事件的发生机制提供直接证据。这项成果也对恶意软件考古、计算机历史研究以及总结漏洞与传播技术经验具有重要价值。 此次找回的是莫里斯蠕虫的原始源代码，而不是后来重建的版本或事后描述。不过，现有材料没有说明恢复方法、具体代码内容、验证标准，也没有完整介绍调查过程。

rss · Lobsters \(技术社区\) · 12月29日 02:54

**背景**: 莫里斯蠕虫于 1988 年 11 月传播，主要影响运行 Berkeley UNIX 的 VAX 计算机和 Sun-3 工作站。该蠕虫利用了 fingerd、sendmail、可信主机弱点和缓冲区溢出等传播途径，后来成为网络安全史上的重要里程碑。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm">The recovery of the Morris Worm&#x27;s original source code, after ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>
<li><a href="https://groups.csail.mit.edu/mac/classes/6.805/articles/morris-worm.html">groups.csail.mit.edu/mac/classes/6.805/articles/ morris - worm .html</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#computer history`, `#malware archaeology`, `#source code recovery`, `#Morris Worm`

---

<a id="item-15"></a>
## [OpenSSH 10.7 发布并包含大量变更](https://www.openssh.org/releasenotes.html) ⭐️ 7.0/10

OpenSSH 10.7 现已发布，加入了新功能及其他改进。官方说明还指出，可移植版本因疏漏而将自身标识为“10.7p2”，而不是通常使用的“10.7p1”。 OpenSSH 是广泛部署且与安全密切相关的远程访问工具，因此管理员应查阅发布说明，并评估是否适合升级。本次变更数量异常庞大，部署前的测试更为重要。 官方发布说明称，从 OpenSSH 10.6 到 10.7 的 2.5 个月内提交的变更数量，超过了 2025 年全年的变更总量。项目方面表示，这一增长部分得益于众多社区成员的报告以及 Anthropic 的开源扫描器。

rss · Lobsters \(技术社区\) · 12月28日 15:28

**背景**: OpenSSH 是 SSH 协议的开源实现，通常用于加密的命令行访问、文件传输和安全远程管理。可移植版本以源代码包形式分发，其版本标识可能包含“p1”或“p2”等包级别后缀。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/release- 10 . 7</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#Security`, `#Remote Access`, `#Release`

---

<a id="item-16"></a>
## [英伟达自 2023 年以来规模最大的初创企业投资](https://techcrunch.com/2026/12/29/nvidias-ai-empire-a-look-at-its-top-startup-investments/) ⭐️ 7.0/10

TechCrunch 梳理了英伟达自 2023 年以来规模最大的初创企业投资，重点关注其已覆盖 100 多家人工智能公司的投资组合。相关审查涉及知名 AI 实验室、AI 编程平台 Poolside 以及机器人初创企业。 英伟达的投资能够加速依赖其硬件和软件生态的公司发展，同时进一步扩大对其平台的需求。通过投资 AI 实验室和机器人企业，英伟达正将战略布局从芯片延伸至更广泛的 AI 应用。 报道显示，英伟达已投资 100 多家 AI 初创企业，其中 Poolside 的潜在投资额最高可达 10 亿美元。英伟达还通过 NVentures 和 NVIDIA VC Alliance 支持创业公司，并为其提供生态资源和合作机会，但现有材料并未列出完整的单笔交易金额。

rss · TechCrunch AI · 12月29日 16:05

**背景**: 英伟达是一家半导体公司，其 CUDA 软件平台和图形处理器被广泛用于训练和运行 AI 模型。其风险投资部门 NVentures 致力于支持构建 AI 生态的创业者，NVIDIA VC Alliance 则向投资者提供英伟达的专业资源、项目机会和投资组合支持。Thinking Machines Lab 是英伟达投资布局中的 AI 实验室之一；这家由前 OpenAI 首席技术官 Mira Murati 创办的公司正在开发 Inkling 开放权重大语言模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nvidia.com/en-us/startups/nventures/">NVentures — NVIDIA’s Venture Capital Arm | NVIDIA</a></li>
<li><a href="https://www.nvidia.com/en-us/startups/venture-capital/">Venture Capital Alliance | NVIDIA</a></li>
<li><a href="https://en.wikipedia.org/wiki/Thinking_Machines_Lab">Thinking Machines Lab - Wikipedia</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#AI startups`, `#venture capital`, `#robotics`, `#AI ecosystem`

---

<a id="item-17"></a>
## [美国袭击古巴令能源航运通道面临风险](https://www.theverge.com/news/1063453/cuba-us-strikes-energy-gas-shipping-costs) ⭐️ 7.0/10

特朗普政府袭击了古巴的军事设施，引发了古巴附近石油和液化天然气航运通道安全性的疑问。袭击发生在佛罗里达海峡附近，而该航道是美国墨西哥湾沿岸能源出口的重要通道。 美国几乎所有液化天然气出口都从墨西哥湾沿岸出发，并会从古巴附近通过，因此该航线关系到电力和供暖供应链。运输中断或保险、运费上涨都可能影响液化天然气价格和能源市场。 据 Kpler 的数据，原油、成品油和液化天然气合计占佛罗里达海峡通过量的近 70%。每月约有 2,000 至 2,500 艘商业船舶通过基韦斯特与哈瓦那之间约 93 英里的水道；袭击发生后，航运运营商一度报告该航线未受影响。

rss · The Verge · 12月29日 23:24

**背景**: 佛罗里达海峡位于佛罗里达州南部与古巴之间，连接墨西哥湾、加勒比海和大西洋。液化天然气是把天然气冷却成液体，以便使用专用储罐进行远距离运输，而美国相关出口终端集中在墨西哥湾沿岸。围绕该航道的安全担忧可能影响运费、保险费率和进口国获得液化天然气的稳定性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nytimes.com/2026/12/29/business/trump-cuba-strikes-us-oil-gas-shipping.html">Cuba Strike Threatens Key U.S. Oil and Gas Shipping Route</a></li>
<li><a href="https://news.sky.com/story/cuba-latest-trump-announces-us-strikes-on-cuban-drone-and-missile-sites-13627798">Cuba attack latest: UN holding emergency meeting after... | Sky News</a></li>
<li><a href="https://fortune.com/2026/12/28/us-airstrike-cuba-straits-of-florida-yucatan-channel-shipping-routes-oil-lng-energy-exports/">First the Strait of Hormuz, now Straits of Florida : Cuba ... | Fortune</a></li>

</ul>
</details>

**标签**: `#geopolitics`, `#energy markets`, `#LNG`, `#shipping security`, `#Cuba`

---

<a id="item-18"></a>
## [索尼可能已使用 PlayStation 账户数据训练 AI](https://www.theverge.com/games/1063188/sony-playstation-policy-update-ai-training) ⭐️ 7.0/10

索尼可能在数月内使用自动收集的 PlayStation 账户数据训练 AI 系统，直到近期才通过隐私政策更新告知用户。相关通知截至 12 月 26 日发出，由此引发了外界对延迟披露的质疑。 这一做法可能影响大量游戏用户的隐私，并凸显消费数据被改用于 AI 训练时更广泛的治理问题。索尼没有提供专门的退出选项，也限制了用户控制自身信息使用方式的能力。 索尼没有明确说明将使用哪些收集到的信息，但该政策将游戏画面录制和 PlayStation Store 购买记录等广泛归为个人信息。现有隐私控制可限制个性化广告、购买推荐、部分设备数据、营销邮件、社交与内容分享以及语音数据，但据报道没有单独的 AI 训练退出选项。

rss · The Verge · 12月29日 13:57

**背景**: PlayStation 账户会随着用户的游戏活动积累行为和购买相关信息。AI 训练通常需要数据集，而更新隐私政策通常用于界定企业可以如何处理和再利用此类信息；据报道，正是在索尼更新政策后，用户才了解到其中包含 AI 相关条款。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theverge.com/games/1063188/sony-playstation-policy-update-ai-training">PlayStation has been training AI on your personal data ... | The Verge</a></li>
<li><a href="https://www.techspot.com/news/115119-sony-new-privacy-policy-train-ai-playstation-data.html">Sony &#x27;s new privacy policy lets it train AI on your PlayStation data</a></li>
<li><a href="https://www.notebookcheck.net/New-PlayStation-Privacy-Policy-lets-Sony-train-AI-on-personal-data-with-no-opt-out.1488073.0.html">Sony updates PlayStation privacy policy with AI rules users can&#x27;t opt...</a></li>

</ul>
</details>

**标签**: `#AI training data`, `#privacy`, `#PlayStation`, `#Sony`, `#data ethics`

---

<a id="item-19"></a>
## [Shopify 货位模式或导致库存静默失同步](https://dev.to/getdropflow/shopify-inventory-moves-to-bins-on-january-1-your-old-sync-will-put-the-difference-in-the-wrong-343n) ⭐️ 7.0/10

Shopify 的 GraphQL 管理 API 2027-01 候选版本新增了货位级库存追踪，并将于 1 月 1 日成为稳定版本，使商家能够按地点内的指定货架或货位记录库存。现有集成仍可运行，但若应用混用旧版地点级数量写入与货位级操作，货架库存就可能被静默扭曲。 即使各货位的数字与实物库存不一致，地点汇总数字仍可能看起来正常，从而在盘点、履约和对账时造成代价高昂的偏差。因此，ERP 连接器、市场平台集成和同步任务应统一采用货位级模式，或继续只使用地点级操作，切勿混用两种方式。 新 API 提供 inventoryBinsEdit、inventoryCountCreate 和 inventoryBinMoveCreate，并支持在履约时记录取货货位。若通过旧版地点级操作调整数量，Shopify 不会报错，而会将全部差额计入地点的默认货位，甚至可能使其变为负数；在文中示例中，可用库存减少 5 件后，初始为 3 件的默认货位变成 −2 件，而货架 A 仍显示 20 件。

rss · Dev.to · 12月30日 00:00

**背景**: Shopify 传统库存模型按地点追踪库存项目的数量状态，包括可用、现存、已占用和入库中等。货位模式则在每个地点内增加物理层级，其中默认货位用于存放未分配到其他位置的库存，地点的现存总量等于其所有货位之和。Shopify 还将逐步淘汰损坏、安全库存等基于用途的数量状态，改用标记为不可销售的货位来表示。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://shopify.dev/docs/api/admin-graphql/latest/objects/InventoryLevel">InventoryLevel - GraphQL Admin - Shopify Developers Platform</a></li>
<li><a href="https://shopify.dev/docs/apps/build/inventory-management-apps/manage-inventory-in-bins">Manage inventory in bins - Shopify Developers Platform</a></li>
<li><a href="https://dev.to/unreact_saito/shopify-inventory-is-moving-from-states-to-bins-migrate-before-your-default-bin-goes-negative-31e2">Shopify Inventory Is Moving From States to Bins — Migrate ...</a></li>

</ul>
</details>

**标签**: `#Shopify`, `#GraphQL API`, `#Inventory Management`, `#API Migration`, `#E-commerce`

---

<a id="item-20"></a>
## [HN 读者推荐短小而信息密集的书](https://news.ycombinator.com/item?id=51109767) ⭐️ 6.0/10

这条 Hacker News 讨论帖征集能够以较少篇幅提供高密度知识的书籍，并以《生命运转 machinery》为例。读者推荐的书籍横跨生物学、编程、哲学和强化学习，其中包括《C 程序设计语言》和《强化学习小书》。 这条讨论为希望快速掌握广泛知识、又不愿投入大量时间阅读长篇教材的人提供了一份精选书单。其推荐能够帮助技术学习者在多个领域优先选择篇幅短、概念密度高的资料。 《生命运转 machinery》用约 150 页和大量图解讲解蛋白质生成及细胞机制，而《C 程序设计语言》中关于语言本身的部分约为 160 页。《强化学习小书》被描述为更接近一篇加长的博客文章，其他推荐还包括柏拉图《申辩篇》、莎士比亚《哈姆雷特》和《一百万个随机数字》。

hackernews · Hacker News \(热门\) · 12月29日 20:50

**背景**: 蛋白质合成是细胞内的核心过程，负责生成具有酶、结构蛋白和激素等功能的蛋白质。强化学习通常被描述为智能体采取行动、获得奖励，并利用得到的状态信息调整行为的过程。这些领域中的短小书籍旨在以较少篇幅解释核心概念和术语，同时避免完整教材的篇幅与节奏。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Protein_biosynthesis">Protein biosynthesis - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Reinforcement_learning">Reinforcement learning - Wikipedia</a></li>
<li><a href="http://www.incompleteideas.net/book/the-book-2nd.html">Sutton &amp; Barto Book : Reinforcement Learning : An Introduction</a></li>

</ul>
</details>

**社区讨论**: 读者普遍青睐能够反复带来深刻印象、且篇幅精炼的著作：有人称《C 程序设计语言》是自己读过最好的编程书，也有人认为《强化学习小书》非常值得阅读。讨论还接纳了不少非常规推荐，包括哲学经典、《哈姆雷特》以及带有幽默意味的数据集《一百万个随机数字》。

**标签**: `#book-recommendations`, `#technical-learning`, `#programming`, `#biology`, `#reinforcement-learning`

---

<a id="item-21"></a>
## [互联网档案馆上传 1700 盘锐舞录像带](https://boingboing.net/2026/12/27/1700-rave-tapes-uploaded-to-the-internet-archive.html) ⭐️ 6.0/10

互联网档案馆公开了 1700 盘数字化的锐舞录像带，引发社区的强烈关注与怀旧情绪，也促成了关于保存电子音乐历史的讨论。

hackernews · Hacker News \(热门\) · 12月29日 14:34 · [社区讨论](https://news.ycombinator.com/item?id=51104263)

**标签**: `#Internet Archive`, `#rave culture`, `#music preservation`, `#electronic music`, `#digital archives`

---

<a id="item-22"></a>
## [EWM 将 Emacs 工作流带入 Wayland](https://codeberg.org/ezemtsov/ewm) ⭐️ 6.0/10

EWM 是一款以 Emacs 为核心的 Wayland 合成器和窗口管理器，可将 Wayland 应用呈现为普通的 Emacs 缓冲区。它支持符合 Emacs 使用习惯的窗口管理、焦点处理、快捷键和全屏功能，并提供支持热插拔、输出配置和分数缩放的多显示器 DRM 后端。 EWM 允许 Emacs 用户通过熟悉的缓冲区式工作流管理 Wayland 应用，而不必依赖独立的桌面环境。它可能对偏好键盘操作的 Linux 用户尤其有用，但现有资料尚不足以证明该项目已获得广泛采用或产生重大行业影响。 EWM 会在 Emacs 与 Wayland 客户端之间转发文本输入，使 russian-computer 等 Emacs 输入法能够在客户端文本字段中透明工作。其多显示器后端还提供 DRM 热插拔、输出配置和分数缩放功能。

rss · Hacker News \(热门\) · 12月29日 05:16

**背景**: Wayland 是现代 Linux 图形环境采用的显示服务器协议，Wayland 合成器负责屏幕渲染、输入处理和窗口布局。Emacs 是一款可扩展的文本编辑器，其缓冲区和窗口管理模型也可用于控制图形应用。EWM 进一步整合了这一思路，让 Wayland 应用表现为 Emacs 缓冲区。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wiki.archlinux.org/title/EWM">EWM - ArchWiki</a></li>
<li><a href="https://codeberg.org/ezemtsov/ewm">ezemtsov/ ewm : ewm - Emacs Wayland Manager - Codeberg.org</a></li>
<li><a href="https://news.ycombinator.com/item?id=47138474">EWM : The Emacs Wayland Manager | Hacker News</a></li>

</ul>
</details>

**标签**: `#Emacs`, `#Wayland`, `#Window Management`, `#Linux`

---

<a id="item-23"></a>
## [TexFont 用普通文本生成 LaTeX 风格数学排版](https://theblazehen.github.io/texfont/) ⭐️ 6.0/10

TexFont 是一款自定义开源字体，可将普通文本直接呈现为 LaTeX 风格的数学排版。它为数学排版提供了一种新途径，用户无需为每个公式逐一编写 LaTeX 标记。 该工具可能简化教育、出版等需要统一数学格式的工作流程。通过将相关行为封装进字体，它可能让不支持 LaTeX 的应用更容易获得接近 TeX 的排版效果。 该实现依靠专门设计的字体，将普通文本渲染为数学符号。现有说明没有交代所支持的语法、平台兼容性、许可证信息，以及其输出与完整 LaTeX 行为的接近程度。

rss · Hacker News \(热门\) · 12月29日 17:13

**背景**: LaTeX 通常通过解析命令和组织表达式来生成公式，而字体主要控制最终的视觉呈现。数学字体往往包含斜体变量、双线体集合和花体字母等专用字母表与符号，Overleaf 的数学字体指南对此有进一步说明。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.overleaf.com/learn/latex/Mathematical_fonts">Mathematical fonts - Overleaf, Online LaTeX Editor How can I set math font to a custom TrueType font? - TeX 8. Fonts in math formulas - Aspose Documentation I have a custom font I&#x27;d like to load to my document. How can ... Understanding Mathematical Fonts in LaTeX - typevia.com Font Library &amp; Custom Fonts | Mathcha Docs</a></li>
<li><a href="https://fonts.google.com/noto/specimen/Noto+Sans+Math">Noto Sans Math - Google Fonts</a></li>

</ul>
</details>

**标签**: `#LaTeX`, `#typesetting`, `#fonts`, `#typography`, `#open-source`

---

<a id="item-24"></a>
## [Trapman 为 AI 攻击智能体提供无尽蜜罐迷宫](https://github.com/colombo-77/trapman) ⭐️ 6.0/10

Trapman 是一款开源蜜罐项目，可生成无尽迷宫，用于测试和遏制自主 AI 攻击智能体。该项目在 Show HN 上发布，定位涵盖 AI 安全、对抗性智能体研究和网络欺骗防御。 ARTEX 等自主渗透测试智能体能够规划并执行多步骤攻击，使传统防御机制更难由人工逐一评估。无尽生成的环境有助于研究人员观察智能体行为、消耗攻击者资源，并研究新型攻击模式。 该项目以 Node.js 实现，涵盖蜜网、拖网、欺骗和威胁情报等能力。不过，该发布缺少广泛采用、独立技术验证和深入讨论的证据，因此其在真实环境中的遏制效果尚未得到确认。

rss · Hacker News \(热门\) · 12月29日 11:30

**背景**: 蜜罐是一种故意表现得容易受攻击的防御系统，用于研究或遏制入侵者；拖网则通过减慢或困住自动化攻击者来扩展这一思路。Trapman 将这一理念用于自主 AI 智能体；与传统机器人不同，这类智能体能够理解上下文、规划行动并追求多步骤目标。相关研究通过在 SSH 蜜罐中加入提示注入和时序分析来识别由大语言模型驱动的攻击者。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/colombo-77/trapman">GitHub - colombo-77/Trapman: Endless honeypot maze for AI attack...</a></li>
<li><a href="https://www.crowdstrike.com/en-us/cybersecurity-101/artificial-intelligence/artex/">What Is ARTEX ?</a></li>
<li><a href="https://arxiv.org/abs/2410.13919">LLM Agent Honeypot : Monitoring AI Hacking Agents in the Wild</a></li>

</ul>
</details>

**标签**: `#AI security`, `#honeypots`, `#adversarial agents`, `#cybersecurity`, `#open source`

---

<a id="item-25"></a>
## [互动地图展示美国 540 万块太阳能板](https://tech.marksblogg.com/american-solar-farms-v3.html) ⭐️ 6.0/10

一个互动可视化项目绘制了美国各地约 540 万块太阳能板的分布。该项目以直观、地理化的方式呈现了美国太阳能部署的分散格局。 这种规模的安装地图让人们更容易理解美国太阳能采用的地理广度及其不均衡分布。研究人员、政策制定者和能源规划者可借此识别部署模式，并判断哪些地区可能需要更多基础设施或政策支持。 该项目聚焦小型太阳能安装，而非仅覆盖公用事业规模的光伏电站。作为对比，美国地质调查局的大型太阳能光伏数据库收录容量至少为 1 兆瓦的设施，并包含阵列边界、面板类型、场地类型和初始投运年份；现有材料未说明该可视化项目采用的具体数据来源和方法。

rss · Hacker News \(热门\) · 12月29日 20:13

**背景**: 美国分布式太阳能近年来快速增长；太阳能产业协会在 2024 年 5 月报告称，全国太阳能安装项目已超过 500 万个。全国性光伏地图通常会整合公用事业规模阵列与较小型屋顶或社区系统，但各项目的数据覆盖范围和归类方式可能不同。太阳能潜力也常通过太阳辐射数据和地理信息进行评估，Google Maps Platform 的 Solar API 即为相关例子。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://seia.org/news/5million/">America Exceeds Five Million Solar Installations Nationwide</a></li>
<li><a href="https://energy.usgs.gov/uspvdb/">The U.S. Large-Scale Solar Photovoltaic Database - USGS</a></li>
<li><a href="https://mapsplatform.google.com/maps-products/solar/">Solar API | Google Maps Platform</a></li>

</ul>
</details>

**标签**: `#solar energy`, `#data visualization`, `#renewable energy`, `#mapping`, `#climate technology`

---

<a id="item-26"></a>
## [PostgreSQL 的开发、构建与发布流程](https://www.snowflake.com/en/blog/engineering/how-postgres-actually-gets-built/) ⭐️ 6.0/10

Snowflake 工程团队发布了一篇深度文章，介绍 PostgreSQL 的开发、构建与发布流程。这篇文章分析了这一个被广泛部署的开源关系型数据库背后的工程工作流。 了解 PostgreSQL 的开发生命周期，有助于开发者和维护者理解补丁如何转化为稳定版本，以及该项目如何协调大型数据库软件的开发。它也为构建、打包或参与 PostgreSQL 贡献的团队提供了实用背景。 PostgreSQL 采用基于 Git 的开发方式，通过发布分支和带标签的版本来管理版本，其构建系统也支持在多种平台上从源代码编译。发布工作包括整理源代码树、标记版本并执行发布流程；每个主版本在首次发布后会获得五年支持。

rss · Hacker News \(热门\) · 12月29日 20:16

**背景**: PostgreSQL 是由 PostgreSQL 全球开发小组协作开发的开源关系型数据库。其版本策略为主版本分配独立的发布系列，并在首次发布后提供五年支持，随后再发布一个最终的小版本。贡献者通过源代码、评审和提交变更来协作，并在分发最终产物前准备发布分支和版本标签。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wiki.postgresql.org/wiki/Release_process">Release process - PostgreSQL wiki</a></li>
<li><a href="https://www.postgresql.org/docs/current/install-make.html">PostgreSQL: Documentation: 19: 17.3. Building and ...</a></li>

</ul>
</details>

**标签**: `#PostgreSQL`, `#database-engineering`, `#open-source`, `#release-process`, `#software-development`

---

<a id="item-27"></a>
## [Linux man-pages 项目因资金不足暂停维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x%40devuan/) ⭐️ 6.0/10

Linux man-pages 维护者 Alejandro Colomar 宣布，他已无法继续承担这项工作的经济成本，因此暂时且无限期停止维护该项目及其影子项目。由此，该项目因资金不足而不再获得积极维护。 man-pages 项目记录 Linux 内核和 C 库供用户空间程序使用的接口，长期缺乏维护可能使重要文档日益过时。此次停维也凸显了依赖资金不足的志愿劳动维持关键开源基础设施所面临的风险。 此次暂停同时影响 Linux man-pages 主项目和影子项目，公告称停维虽属暂时措施，但实际上没有明确结束期限。原始讨论几乎没有技术细节；项目文档则说明，其主要关注 GNU C Library，并在已知情况下记录其他 Linux C 库的差异。

rss · Lobsters \(技术社区\) · 12月29日 01:08

**背景**: Linux man-pages 是 Linux 内核与 C 库用户空间接口文档的上游项目。Michael Kerrisk 自 2004 年起担任维护者，Alejandro Colomar 于 2020 年加入并担任共同维护者，随后宣布因资金问题暂停维护。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.kernel.org/doc/man-pages/">The Linux man-pages project - The Linux Kernel Archives</a></li>
<li><a href="https://lwn.net/Articles/1116771/">A pause for man-pages maintenance - lwn.net</a></li>
<li><a href="https://www.kernel.org/doc/man-pages/maintaining.html">Maintaining Linux man-pages - The Linux Kernel Archives</a></li>

</ul>
</details>

**标签**: `#Linux`, `#man-pages`, `#open-source funding`, `#documentation`, `#project maintenance`

---

<a id="item-28"></a>
## [Lite XL 已编译为 WebAssembly](https://lite-xl.com/playground/) ⭐️ 6.0/10

Lite XL 已被编译为 WebAssembly，并现已通过在线游乐场提供。用户可以直接在浏览器中运行这款轻量级文本编辑器。 WebAssembly 是一种底层编译目标，可让使用 C、C++、C\# 或 Rust 等语言编写的程序以接近原生的性能在浏览器中运行。Lite XL 主要使用 Lua 编写，源自 lite 编辑器；不过现有材料并未详细说明该 WebAssembly 版本所采用的具体编译器工具链、构建配置及浏览器兼容性。

rss · Lobsters \(技术社区\) · 12月29日 10:44

**背景**: Lite XL 是一款主要使用 Lua 编写的轻量级、可扩展文本编辑器，源自 lite，并强调速度、体积、字体渲染和 CPU 使用效率。WebAssembly 为 C、Rust 等语言提供可移植的编译目标，使原生风格的软件组件能够在网页浏览器中执行。该游乐场项目将 Lite XL 打包用于浏览器，避免用户安装桌面版本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://developer.mozilla.org/en-US/docs/WebAssembly">WebAssembly | MDN</a></li>
<li><a href="https://github.com/lite-xl/lite-xl">GitHub - lite-xl/lite-xl: A lightweight text editor written ...</a></li>
<li><a href="https://github.com/lite-xl/playground">GitHub - lite-xl/playground: Use Lite XL in your browser!</a></li>

</ul>
</details>

**社区讨论**: 所提供的内容仅包含一个指向讨论评论的链接，并未附上评论正文，因此无法总结社区情绪或具体观点。

**标签**: `#WebAssembly`, `#Lite XL`, `#compilers`, `#web-based editor`

---

<a id="item-29"></a>
## [小鹏汽车 CEO 预计机器人将比汽车更快盈利](https://techcrunch.com/2026/12/29/xpeng-ceo-says-humanoid-robots-could-become-more-profitable-than-its-cars/) ⭐️ 6.0/10

小鹏汽车创始人兼 CEO 何小鹏向 TechCrunch 表示，小鹏的人形机器人业务可能在三到四年内创造的利润超过汽车业务。此前他给出的时间预期更长，此次预测有所提前。 这一预测表明，在中国电动车市场竞争加剧、增长承压的背景下，小鹏可能加快从电动汽车向商用人形机器人业务转型。它也说明汽车制造商正将机器人视为潜在的新利润来源，而不只是长期技术试验。 小鹏的 IRON 人形机器人计划于 1 月开始量产，首批用户预计包括企业。尽管如此，小鹏整体仍处于亏损状态，而且报道没有提供可支撑何小鹏盈利预测的收入、利润率、订单或成本数据。

rss · TechCrunch AI · 12月29日 20:15

**背景**: 小鹏是中国一家电动汽车与科技公司，已通过 IRON 平台拓展人形机器人业务。其机器人项目利用了公司在人工智能、自动驾驶和先进控制系统方面的积累。人形机器人正日益被视为让人工智能进入人类活动环境的途径，但广泛实现商业盈利仍存在不确定性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thenextweb.com/news/xpeng-humanoid-robots-profit-cars-forecast">Xpeng expects its robots to out-earn its cars in three to four years</a></li>
<li><a href="https://electrek.co/guides/xpeng/">Xpeng | Electrek</a></li>
<li><a href="https://www.niceggie.com/en/news/chinese-automakers-shift-toward-humanoid-robots-2026-6aa103351bc406cba4e48c62">Chinese Automakers Shift Toward Humanoid Robots | Niceggie</a></li>

</ul>
</details>

**标签**: `#humanoid robotics`, `#XPeng`, `#profitability`, `#commercial robotics`, `#electric vehicles`

---

<a id="item-30"></a>
## [AI 使用成本下降，开发成本上升](https://techcrunch.com/2026/12/29/ai-will-get-cheaper-to-use-and-pricier-to-build-in-2027/) ⭐️ 6.0/10

AI 投资者和创始人预计，2027 年 AI 能力的调用成本将下降，而开发成本将上升。他们还预计行业将进一步整合基础设施，并削弱前沿 AI 实验室的定价能力。 推理成本下降可能推动 AI 在更多应用中的普及，而开发费用上升则可能更有利于拥有充足资本和计算资源的大型组织。这一趋势可能使竞争优势从拥有前沿模型，转向高效部署模型并掌控基础设施。 训练是一个计算密集型的有限过程，用于构建或更新模型；推理则在用户每次使用 AI 产品时持续运行，并可能随规模扩大而累积大量成本。所提供的摘要属于前瞻性市场预测，未给出具体成本估算或支持性基准数据。

rss · TechCrunch AI · 12月29日 15:45

**背景**: AI 公司的主要计算支出可分为两类：构建或更新模型的训练成本，以及向用户提供模型输出的推理成本。随着前沿 AI 开发依赖昂贵芯片、能源、数据中心和大规模工程投入，实验室、芯片厂商与云服务商之间的整合可能加强其对供应链的控制。该预测的背景还包括一种广泛担忧：基础设施投资未必能顺利转化为生产率提升。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://hackernoon.com/how-big-tech-is-locking-in-the-frontier-ai-supply-chain">hackernoon.com/how-big-tech-is-locking-in-the- frontier - ai -supply-chain</a></li>
<li><a href="https://www.digitalocean.com/resources/articles/ai-inference-vs-training">AI Inference vs Training: Key Differences Explained</a></li>
<li><a href="https://corporate.vanguard.com/content/corporatesite/us/en/corp/vemo/2027-outlook-ai-nearing-critical-phase.html">2027 outlook: AI nearing a critical phase | Vanguard</a></li>

</ul>
</details>

**标签**: `#AI economics`, `#infrastructure`, `#pricing`, `#venture capital`, `#frontier AI`

---

<a id="item-31"></a>
## [困惑度猜词游戏能否帮助控制前沿人工智能？](https://techcrunch.com/2026/12/28/openai-thinks-perplexity-could-help-put-a-speed-limit-on-ai-researchers-see-some-blind-spots/) ⭐️ 6.0/10

OpenAI 首席科学家 Jakub Pachocki 提议利用基于困惑度的猜词游戏来控制人工智能的发展节奏，Perplexity 也在推广这一方法，希望以此量化前沿模型的能力。该方法要求模型根据有限线索推断隐藏词语，从而提供一种直观衡量语言与推理能力的方式。 如果这一指标能与模型更广泛的能力可靠相关，它可能成为治理或调节前沿人工智能发展的简化安全信号。然而，任何单一基准都无法覆盖所有重要能力，因此将其用于控制机制之前，仍需审视其盲点以及被模型操纵的可能性。 在信息论中，困惑度衡量概率分布对样本的预测效果；用于语言模型评估时，它反映模型预测下一个词元时的不确定性。这种猜词游戏形式可以交互式比较人类与机器的策略，但现有报道尚不足以证明该基准的方法严谨性、稳健性或对人工智能发展的实际影响。

rss · TechCrunch AI · 12月28日 21:27

**背景**: 困惑度通常是一种用于比较语言模型预测词元准确程度的信息论指标，数值越低通常表示预测表现越好。前沿人工智能基准旨在衡量数学、研究和网络安全等高级能力，但现有测试仍然有限，可能遗漏重要能力。猜词方案把困惑度改造成一种受“谁是卧底”和 Wordle 等游戏启发的交互式评估。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Perplexity">Perplexity - Wikipedia</a></li>
<li><a href="https://arxiv.org/abs/2310.20499v2">[2310.20499v2] Leveraging Word Guessing Games to Assess the ... Can a word-guessing game keep AI under control? | TechCrunch Word-Guessing Game to Gauge Frontier AI Capabilities Evaluating LLMs Adversarially with Word Guessing Game Strategic Insights in Human and Large Language Model Tactics ... Leveraging Word Guessing Games to Assess the Intelligence of ...</a></li>
<li><a href="https://contentlora.com/explain/how-ai-capabilities-are-measured">How frontier AI capabilities are measured · ContentLora</a></li>

</ul>
</details>

**标签**: `#AI Evaluation`, `#Frontier AI`, `#Perplexity`, `#AI Safety`, `#Benchmarks`

---

<a id="item-32"></a>
## [大型科学出版商因网络安全事件持续离线](https://arstechnica.com/science/2026/12/big-scientific-publisher-down-for-five-days-due-to-cybersecurity-incident/) ⭐️ 6.0/10

一家大型科学出版商在发生尚未公开细节的网络安全事件后，已持续离线五天。目前尚未公布恢复访问的时间表。 长达五天的中断可能影响研究人员访问学术文章、引用数据和出版服务，尤其是依赖该平台的机构。该事件也凸显了数字研究基础设施在运营层面的脆弱性。 报道没有说明受影响系统、攻击方式、数据影响、干扰范围或恢复计划，也没有表明事件是否涉及凭据泄露、勒索软件或其他类型。

rss · Ars Technica · 12月28日 15:13

**背景**: 科学出版商运营的大型在线平台提供期刊、文章、摘要、引文工具和稿件管理服务。这些平台的长期中断可能影响研究流程、图书馆访问以及多个机构之间的学术协作。

**标签**: `#cybersecurity`, `#scientific publishing`, `#service outage`, `#research infrastructure`

---

<a id="item-33"></a>
## [我们能确认地外生命吗？](https://www.technologyreview.com/2026/12/29/1152476/biosignatures-how-will-we-know-life-beyond-earth/) ⭐️ 6.0/10

《麻省理工科技评论》探讨了天体生物学家如何判断潜在生物特征，尤其是火星上的相关证据，是否真的意味着地外生命的存在。文章还关注了数十年来高度宣传的发现之后，科学界转向更系统地评估候选生物特征的趋势。 可靠的生命识别标准对于解释火星样本、未来行星任务以及潜在宜居系外行星的数据至关重要。误判生物特征可能引发关于地外生命的非凡主张，而标准过于谨慎又可能导致真正的生命证据被忽视。 生物特征是可能暗示生物活动的可检测迹象，但非生物过程也可能产生类似信号并造成假阳性。NASA 在 2025 年 9 月表示，毅力号火星车从耶泽罗陨石坑古河床采集的“Sapphire Canyon”样本含有潜在生物特征，这既体现了火星探测的潜力，也凸显了判读过程中的模糊性。

rss · MIT Technology Review · 12月29日 10:00

**背景**: 天体生物学研究生命的起源与演化，包括生命可能在宇宙其他何处出现的条件。火星是重要的研究目标，因为其古河床和其他地质环境曾可能具备宜居条件。拉曼光谱仪等仪器可以寻找生物分子，但在把候选信号视为生命证据之前，必须评估非生物来源等其他解释。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.technologyreview.com/2026/12/29/1152476/biosignatures-how-will-we-know-life-beyond-earth/">How will we know when we’ve found life beyond Earth?</a></li>
<li><a href="https://www.nasa.gov/news-release/nasa-says-mars-rover-discovered-potential-biosignature-last-year/">NASA Says Mars Rover Discovered Potential Biosignature Last ...</a></li>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC9451166/">Biosignature stability in space enables their use for life ...</a></li>

</ul>
</details>

**标签**: `#extraterrestrial life`, `#biosignatures`, `#Mars exploration`, `#astrobiology`, `#scientific methodology`

---

<a id="item-34"></a>
## [2027 年网络安全四大预测](https://www.technologyreview.com/2026/12/29/1154954/four-predictions-for-cybersecurity-in-2027/) ⭐️ 6.0/10

这篇文章预测了四项可能重塑 2027 年网络安全格局的发展趋势，其背景是服务中断、数据泄露、漏洞和网络攻击频繁发生。文中还指出，包括用于修复人工智能所发现缺陷的紧急软件更新在内 rushed 的补丁发布，正给科技公司和安全团队带来更大压力。 如果人工智能发现生产软件漏洞的速度继续超过防御方的修复速度， organizations 可能面临更大的补丁积压和更高的运营风险。这一趋势将影响科技企业、安全团队、关键服务运营机构和政府，因为软件更新失败如今也可能引发大范围服务中断。 所给摘录称，在 2026 年 11 月的一周内，与软件更新相关的服务中断影响了 Microsoft、Amazon Web Services、JPMorgan Chase 和 Apple。现有材料没有披露文章提出的四项具体预测，而检索结果显示，人工智能已经能够发现部署系统中的真实漏洞，但修复速度仍难以跟上。

rss · MIT Technology Review · 12月29日 10:00

**背景**: 漏洞管理是一个持续过程，涉及在终端、工作负载和系统上识别、评估、排序并修复缺陷。人工智能发现的漏洞提高了漏洞的发现速率，并可能缩短从披露到被利用之间的时间，因此软件补丁部署和运营测试会变得更加困难。威胁预测利用当前情报判断敌对活动最可能出现的位置，它并不预测具体事件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://securityarsenal.com/blog/preparing-for-the-flood-of-ai-discovered-vulnerabilities-what-dario-amodeis-warning-means-for-defenders">Preparing for the Flood of AI - Discovered Vulnerabilities : What Dario...</a></li>
<li><a href="https://www.crowdstrike.com/en-us/cybersecurity-101/exposure-management/vulnerability-management/">What is Vulnerability Management ? | CrowdStrike</a></li>
<li><a href="https://nhimg.org/glossary/threat-forecasting/">What Is Threat Forecasting ? Definition &amp; Examples</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#threat forecasting`, `#AI security`, `#vulnerability management`, `#risk trends`

---

<a id="item-35"></a>
## [远紫外光有望提升室内空气安全性](https://www.technologyreview.com/2026/12/28/1151713/far-uvc-invisible-light-makes-indoor-air-safer/) ⭐️ 6.0/10

远紫外光灯具正被视为过滤器和通风系统之外的补充方案，可用于灭活随空气传播的呼吸道病原体。该技术利用波长为 222 纳米的紫外线，针对空气中的生物性污染物发挥作用。 远紫外光通常指波长约为 222 纳米的紫外线，并通过滤光手段限制皮肤和眼睛的直接暴露。研究已在房间大小的生物气溶胶舱中考察其灭活空气传播病原体的效果，但人员暴露限值、臭氧生成、二次化学过程以及真实环境中的实际效能仍是关键考量。

rss · MIT Technology Review · 12月28日 10:00

**背景**: 呼吸道病原体可能附着在微小气溶胶颗粒上，并随悬浮颗粒在室内空气中传播。过滤器能够截留部分颗粒，通风系统则可稀释或排出污染空气，但两种方法都无法彻底消除所有空气传播病原体。远紫外光通过直接灭活空气中的病原体，旨在增加一层消毒手段。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nature.com/articles/s41598-022-08462-z">Far-UVC (222 nm) efficiently inactivates an airborne pathogen ...</a></li>
<li><a href="https://www.nature.com/articles/s41598-020-67211-2">Far-UVC light (222 nm) efficiently and safely inactivates ...</a></li>
<li><a href="https://far-uvclight.com/safety/">Safety &amp; Exposure Limits — Far-UVC Light</a></li>

</ul>
</details>

**标签**: `#far-UVC`, `#airborne-pathogens`, `#public-health`, `#indoor-air-quality`, `#UVC-technology`

---

<a id="item-36"></a>
## [Meta 人工智能负责人预测人类或将无需工作](https://www.theverge.com/ai-artificial-intelligence/1063402/meta-ai-alexandr-wang-recording) ⭐️ 6.0/10

据报道，Meta 人工智能负责人亚历山大·王曾告诉初创企业创始人，先进的人工智能最终将超越人类能力。《纽约时报》获得的一段录音还显示，他预见了人类不再需要工作的未来。 这位 Meta 高管的言论将超级智能竞赛与就业及经济生产率的重大变化联系起来。它们也反映出，围绕人工智能领导人如何看待劳动力市场及人类角色转变的讨论正日益升温。 据称，这番言论是在初创企业创始人参加的一场私人活动上发表的，但现有摘录很短且经过大幅删节。报道没有给出具体路线图、技术里程碑、时间表或支持王更广泛社会预测的证据。

rss · The Verge · 12月29日 22:44

**背景**: 通用人工智能是指一种假想阶段：人工智能可能在多种任务上匹敌或超越人类认知能力，包括迁移技能和解决陌生问题。人工智能自动化可能改变工作岗位、技能需求、工资和劳动力需求，但其影响规模与时间仍不确定。王的言论更适合被视为一种推测性预测，而非已经得到验证的技术结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ibm.com/think/topics/artificial-general-intelligence">What is artificial general intelligence (AGI)? - IBM</a></li>
<li><a href="https://www.mckinsey.com/featured-insights/future-of-work/jobs-lost-jobs-gained-what-the-future-of-work-will-mean-for-jobs-skills-and-wages">Jobs of the future : Jobs lost, jobs gained | McKinsey</a></li>

</ul>
</details>

**标签**: `#Artificial Intelligence`, `#AGI`, `#Future of Work`, `#Meta`, `#AI Leadership`

---

<a id="item-37"></a>
## [Claude 办公套件或加剧职场垃圾内容](https://www.theverge.com/ai-artificial-intelligence/1058674/claude-docs-slides-office-suite-ai-slop) ⭐️ 6.0/10

Anthropic 正将 Claude 扩展为一套用于创建和共享文档的协作办公工具，把聊天机器人直接带入常见职场流程。《The Verge》认为，这一符合产品逻辑的举措也可能加快公式化、低质量企业内容的泛滥。 将 AI 嵌入文档创作可能提高效率，同时降低生成看似精致却信息不足的报告、幻灯片和摘要所需的投入。这可能造成更多“职场垃圾内容”，增加清理与审核负担，也使实质性的工作更难与企业套话区分。 Anthropic 现有的 Claude for Microsoft 365 集成允许用户在 Word、Excel、PowerPoint 和 Outlook 中编辑文件并沿用上下文。这篇评论的核心警示是，便捷的 AI 辅助文档制作可能营造出工作取得进展的假象，即使最终材料缺少原创思考或有用背景。

rss · The Verge · 12月29日 13:00

**背景**: AI 生成的职场内容通常被称为“职场垃圾内容”，其特点是外观完整精致，却没有多少实质价值。Claude 正从对话工具拓展到文档与协作流程，而其 Microsoft 365 集成已将该模型置于广泛使用的生产力应用之中。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://claude.com/claude-for-microsoft-365">Claude for Microsoft 365 | Claude by Anthropic</a></li>
<li><a href="https://www.forbes.com/sites/vibhasratanjee/2025/10/01/the-hidden-cost-of-ai-workslop---and-why-leaders-must-hit-delete/">The Hidden Cost Of AI ‘Workslop’ — And Why ... - Forbes</a></li>
<li><a href="https://www.betterup.com/workslop">Workslop: The Hidden Cost of AI-Generated Busywork - BetterUp</a></li>

</ul>
</details>

**标签**: `#Claude`, `#Generative AI`, `#Productivity Software`, `#AI Ethics`, `#Workplace Automation`

---

<a id="item-38"></a>
## [2026 年中期选举后国会酝酿科技巨头与人工智能监管](https://www.theverge.com/policy/1062287/democrats-congress-tech-policy-ai-data-centers) ⭐️ 6.0/10

文章预告了民主党在新国会于 1 月 3 日成立后，针对科技巨头问责、人工智能监管、数据中心能源使用和消费者保护提出的政策计划。民主党将这些主张与生活成本问题联系起来，其中包括人工智能数据中心可能推高电价的担忧。 这些提案可能改变大型科技平台受到监管的方式，也可能影响人工智能带来的电力需求和基础设施负担。政策若付诸实施，将影响科技公司、数据中心开发商、消费者以及更广泛的人工智能应用生态。 这些计划源自民主党在 2026 年中期选举期间强调问责与可负担性的政治信息，而不是已经成型的详细立法文本。现有摘录没有说明具体法案、执法机制、监管机构职责或除国会任期开始之外的时间表。

rss · The Verge · 12月29日 13:00

**背景**: 文章以公众对科技巨头日益增长的政治反弹以及加强人工智能监管的诉求为背景。文章还强调了数据中心扩张与电力市场之间的联系：人工智能设施需要大量电力，而搜索结果所引用的研究发现，批发电价上涨主要集中在数据中心活动密集的地区。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bloomberg.com/graphics/2025-ai-data-centers-electricity-prices/">How AI Data Centers Are Sending Your Power Bill Soaring</a></li>
<li><a href="https://www.usatoday.com/story/tech/2026/11/04/democrats-promise-ai-regulation-in-new-congress/92612851007/">Democrats promise AI regulation in new Congress - USA TODAY</a></li>
<li><a href="https://www.brookings.edu/articles/answering-the-call-for-ai-oversight/">Answering the call for AI oversight - Brookings</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#Big Tech regulation`, `#U.S. Congress`, `#data centers`, `#tech policy`

---

<a id="item-39"></a>
## [2026 年最严重的数字安全事件](https://www.wired.com/story/the-worst-hacks-of-2026/) ⭐️ 6.0/10

《连线》盘点了 2026 年最值得关注的数字安全威胁，包括遭入侵的 AI 智能体、美国供水设施遭网络攻击，以及冰箱等联网设备中的异常漏洞。文章将这些事件呈现为今年最突出的网络安全失误案例。 这些事件表明，攻击者的目标正从传统 IT 系统扩展到自主运行的软件智能体以及关键基础设施中的运营技术。组织因此需要将智能体权限、暴露的工业远程访问入口和长期未更新的消费设备纳入整体安全防护。 针对美国供水基础设施的攻击被指利用了未打补丁的 PLC、弱密码和暴露的远程访问入口，而遭入侵的 AI 智能体可能滥用其有权访问的所有系统。联网设备停止获得安全更新后风险会进一步加剧，不过这篇盘点文章本身提供的技术细节有限。

rss · Wired · 12月29日 10:00

**背景**: AI 智能体能够代表用户调用多种工具和服务，因此智能体一旦被攻破，攻击者就可能从一次入侵转化为对多个下游系统的访问。供水设施依赖工业控制系统，其中暴露的接口或过时设备带来的风险可能超出传统企业 IT 环境的范畴。此外，物联网设备往往会持续联网多年，有时甚至超过厂商提供支持的期限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.npr.org/2026/12/09/nx-s1-6069939/cyberattack-water-facilities-research">Hacks on water facilities more widespread than previously... : NPR</a></li>
<li><a href="https://www.thetechedvocate.org/the-silent-threat-how-cyberattacks-could-poison-your-water-supply/">The Silent Threat: How Cyberattacks Could Poison Your Water Supply</a></li>
<li><a href="https://podkey.fm/stories/refrigeration-attacks-highlight-risks-in-connected">Refrigeration Attacks Highlight Risks in Connected Devices – Podkey</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#AI security`, `#critical infrastructure`, `#IoT security`, `#security trends`

---

<a id="item-40"></a>
## [古巴“危险”无人机计划实为业余设备](https://www.wired.com/story/the-truth-about-cubas-dangerous-drone-program/) ⭐️ 6.0/10

专家认为，特朗普政府传播的图片展示的是低成本、短航程的消费级无人机，其中包括一款看起来是中国制造、价格约 200 美元的业余型号，而非古巴真正具备威胁性的无人航空器计划。 这一区分很重要，因为对古巴无人机能力的夸大描述可能扭曲威胁认知，并影响针对哈瓦那的政策制定。将其认定为业余设备，也意味着它们不太可能执行远程侦察、武装行动或其他复杂军事任务。 据报道，图片中的飞行器航程和性能均有限，其中一架类似价格低廉的消费级四旋翼无人机。相比之下，军用战斗无人航空器用于搭载武器弹药，其效能取决于航程、载荷、续航时间和控制系统等因素。

rss · Wired · 12月28日 20:11

**背景**: 无人航空器可用于监视、情报收集和侦察等民用任务，而战斗无人机则专门用于携带武器。消费级四旋翼无人机通常比军用飞行器便宜得多，能力也更有限，不过不同业余无人机在航程和载荷方面仍存在显著差异。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.sciencedirect.com/science/article/pii/S1110982324000607">A comprehensive review on payloads of unmanned aerial vehicle</a></li>
<li><a href="https://www.weaponspecs.com/articles/uav-payload-vs-range-tradeoff/">UAV Payload vs. Range: How Closely Do the Two Scale?</a></li>
<li><a href="https://en.wikipedia.org/wiki/Unmanned_combat_aerial_vehicle">Unmanned combat aerial vehicle - Wikipedia</a></li>

</ul>
</details>

**标签**: `#drones`, `#Cuba`, `#geopolitics`, `#UAVs`, `#fact-checking`

---

<a id="item-41"></a>
## [美国称摧毁古巴无人机军火库](https://www.wired.com/story/everything-we-know-about-the-us-attack-on-cuba/) ⭐️ 6.0/10

美国称，美方打击摧毁了威胁美国领土的古巴无人机军火库，据报道使用了四架 F-35“雷电”战斗机并投下 32 枚小型爆炸物。古巴否认拥有能够攻击美国的武器，随后与华盛顿断绝了外交关系。 这起据称的打击行动及随后的外交决裂标志着美古关系的重大升级，并可能影响地区安全、航空运输、制裁措施和双方外交互动。围绕古巴军事能力的争议，也使美国政府的相关说法受到审视。 CBS News 和 CNN 采访的专家质疑相关威胁的规模，指出古巴军队受到装备陈旧、以征召兵为主以及燃料、备件和维护不足的限制。据报道，特朗普政府公布的照片显示，这些无人机的射程和能力有限，其中包括一架看起来像廉价业余爱好者无人机的飞行器，而古巴被指称的无人机和导弹库存的实际规模仍不清楚。

rss · Wired · 12月28日 16:53

**背景**: 受历史冲突和意识形态分歧影响，美古关系长期冷淡，但两国在 1961 年断交后于 2015 年恢复外交关系。由于古巴在加勒比海的战略位置，其不断扩展的无人飞行器能力引发了地区安全方面的担忧，不过分析人士普遍认为古巴整体军事能力仍然有限。古巴同时还面临美国长期、全面且影响各行业的经济制裁。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cbsnews.com/news/cuba-drone-strike-weapons-destroyed-abilities/">The U.S. targeted Cuban drones. How sophisticated were the ... Experts describe Cuba’s military prowess as ‘limited’ | CNN Cuba’s Expanding Drone Capabilities Raise Regional Security ... Doubts emerge about a Cuban drone threat | AP News Lethal drones or a &#x27;garage experiment&#x27;? Experts ... - PBS The Truth About Cuba’s ‘Dangerous’ Drone Program - WIRED Trump says Cuban drones ‘had a lot of bite.’ Experts are ...</a></li>
<li><a href="https://www.cnn.com/2026/12/28/americas/cubas-drone-missile-programs-what-we-know-intl">Experts describe Cuba’s military prowess as ‘limited’ | CNN</a></li>
<li><a href="https://www.riotimesonline.com/cuba-united-states-tensions-explained-2026/">What Is Going On Between Cuba and the United States?</a></li>

</ul>
</details>

**标签**: `#geopolitics`, `#US-Cuba relations`, `#military action`, `#drones`, `#diplomacy`

---

<a id="item-42"></a>
## [石油巨头成为碳移除新买家](https://www.wired.com/story/expired-tired-wired-carbon-removal-big-oil/) ⭐️ 6.0/10

随着人工智能支出优先事项和特朗普政府时期的政策不确定性促使科技公司减少碳移除采购，石油巨头正成为碳信用需求的一个意外来源。 石油公司的需求可能为碳移除开发商提供新市场和更多融资，正好弥补科技买家收缩造成的缺口。这也可能重塑碳信用的激励机制，因为企业正试图抵消那些难以直接消除的排放。 这一变化据称由人工智能相关的支出调整和政策不确定性推动，但现有摘要没有列出具体石油公司、采购规模、信用价格或碳移除技术。碳信用代表排放抵消，而直接空气捕集和增强岩石风化等移除方法旨在捕获二氧化碳并进行更持久的储存。

rss · Wired · 12月28日 11:00

**背景**: 碳抵消让企业通过购买碳信用来抵销其报告的温室气体排放。碳移除方法则侧重于从大气中去除二氧化碳并加以储存；例如，增强岩石风化使用细粉岩石加速自然风化过程，将碳锁定在岩石中数千年。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Carbon_offsets_and_credits">Carbon offsets and credits - Wikipedia</a></li>
<li><a href="https://climate.mit.edu/explainers/enhanced-rock-weathering">Enhanced Rock Weathering - MIT Climate Portal</a></li>
<li><a href="https://www.sylvera.com/blog/how-do-companies-buy-carbon-credits">How Do Companies Buy Carbon Credits: Understanding Corporate ...</a></li>

</ul>
</details>

**标签**: `#carbon removal`, `#climate technology`, `#carbon markets`, `#Big Tech`, `#oil industry`

---

<a id="item-43"></a>
## [从 ProGAN 到 StyleGAN：高分辨率图像与风格控制](https://dev.to/zeromathai/high-resolution-image-generation-and-style-control-from-progan-to-stylegan-2nco) ⭐️ 6.0/10

文章综合介绍了 ProGAN、神经风格迁移、AdaIN 和 StyleGAN 如何实现逼真的 1024×1024 人脸生成，并控制姿势、发型、颜色和视觉风格。文章指出，这些内容是对既有技术的梳理，并非提出新的突破。 渐进式训练让高分辨率 GAN 合成的稳定性和计算可行性大幅提高，而 StyleGAN 进一步增加了对独立属性的精细控制。这些方法共同形成了一条影响深远的可控逼真图像生成技术路线。 ProGAN 将生成器和判别器从 4×4 逐步扩展至中间分辨率，最终达到 1024×1024；淡入机制会把已有输出与新加入的层平滑融合，避免训练突然失衡。StyleGAN 建立在神经风格迁移和 AdaIN 的风格表示之上，在不同合成阶段控制特征，而不再依赖单一的潜在向量直接输入。

rss · Dev.to · 12月30日 00:00

**背景**: 生成对抗网络通过训练生成器产生样本，并让判别器区分生成结果与真实数据，但在极高分辨率下同时学习细节容易导致训练不稳定。NVIDIA 研究人员于 2017 年提出的 ProGAN 通过逐步扩展网络并把新层平滑融入已有网络来缓解这一问题。神经风格迁移和 AdaIN 展示了如何利用归一化统计量表示与操控视觉风格，而 StyleGAN 进一步将这些思想整合进基于风格控制的生成器，可对姿势、发型和颜色等属性进行可解释调节。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://apxml.com/courses/synthetic-data-gans-diffusion/chapter-2-advanced-gan-architectures-techniques/progressive-growing-gans">Progressive Growing of GANs ( ProGAN )</a></li>
<li><a href="https://blog.paperspace.com/exploring-and-exploiting-the-latent-style-space/">Exploring and Exploiting the Latent Style Space</a></li>
<li><a href="https://www.emergentmind.com/topics/adaptive-instance-normalization-adain.md">emergentmind.com/topics/ adaptive - instance - normalization - adain .md</a></li>

</ul>
</details>

**标签**: `#StyleGAN`, `#ProGAN`, `#Generative Adversarial Networks`, `#Style Transfer`, `#High-Resolution Image Generation`

---

<a id="item-44"></a>
## [AI 搜索爬虫无法读取客户端渲染的 React 页面](https://dev.to/riaj53/why-client-side-react-spas-are-invisible-to-oai-searchbot-and-perplexitybot-ssr-fix-2hee) ⭐️ 6.0/10

文章指出，OAI-SearchBot、PerplexityBot、ClaudeBot 和 ChatGPT-User 通常只获取原始 HTML，不执行客户端 JavaScript，因此客户端渲染的 React 单页应用可能只向爬虫暴露空的应用外壳。文章建议将面向公众且需要收录的路由迁移至 Next.js 的 SSR、SSG 或 ISR，使标题、正文、表格和链接直接出现在初始 HTML 中。 网站可能在 Google 中排名良好，却实际上无法被 AI 搜索与检索系统读取，从而降低其页面被生成式答案引用的概率。采用 SSR 或 ISR 可改善内容可发现性，团队无需放弃 React，但仅改变渲染方式并不保证一定被收录或引用。 文中描述的失效形式包括：文字只存在于 JavaScript 包中、导航未使用可抓取的 \`&lt;a href&gt;\` 元素，以及缺少语义化标记或结构化数据。Next.js 的 SSG 在构建时生成静态 HTML，SSR 在每次请求时生成页面，ISR 则按指定间隔重新生成静态页面；团队还应验证爬虫收到的响应，并避免使用依赖 JavaScript 的防火墙质询。

rss · Dev.to · 12月30日 00:00

**背景**: 客户端渲染最初只返回最小化的 HTML 外壳，再由浏览器中的 JavaScript 构建可见页面。不同搜索爬虫采用的渲染方式并不相同：Googlebot 被描述为可在后续阶段渲染 JavaScript，而主要 AI 爬虫通常只检查初始响应。服务端渲染在请求时生成 HTML，静态站点生成在构建时生成页面，增量静态再生则在指定时间间隔后刷新已生成的页面。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nextjs.org/learn/seo/rendering-strategies">SEO: Rendering Strategies | Next.js</a></li>
<li><a href="https://nextjs.org/docs/pages/building-your-application/rendering/server-side-rendering">Server-side Rendering (SSR) - Next.js</a></li>
<li><a href="https://ssrchecker.com/learn/ai-crawlers-javascript">AI crawlers and JavaScript: what GPTBot, ClaudeBot and ...</a></li>

</ul>
</details>

**标签**: `#React`, `#Next.js`, `#AI Search`, `#SEO`, `#Server-Side Rendering`

---

<a id="item-45"></a>
## [Spring 的 @Async 为何仍在调用线程运行](https://dev.to/cratesium/trap-async-that-still-runs-on-the-same-thread-5ck) ⭐️ 6.0/10

文章介绍了一种实用的诊断方法：分别在调用方和带 @Async 注解的方法中打印当前线程名称，以确认任务是否真正异步执行。文章还解释了四种常见原因，并建议通过 @EnableAsync 启用异步支持。 静默退化为同步执行的 @Async 调用可能阻塞 Web 请求和其他对延迟敏感的业务路径，却不会直接抛出明显错误。识别与代理机制有关的限制，有助于排查这类容易被误认为普通性能问题的并发故障。 主要原因包括缺少 @EnableAsync、绕过 Spring 代理的同类自调用，以及无法被代理的方法，例如 private 或 final 方法。使用 new 手动创建对象也会使 Spring 无法将其包装为受管 Bean；异步执行成功时通常会切换到不同线程，在标准 Spring Boot 环境中该线程名往往以 task- 开头。

rss · Dev.to · 12月29日 23:59

**背景**: Spring 通过异步代理实现 @Async：当调用经过该代理时，Spring 会把方法执行提交给任务执行器，使调用方无需等待即可继续。必须先使用 @EnableAsync 启用注解处理。同一 Bean 内部直接发起的调用不会经过代理，而在某些类修改方式和方法可见性条件下，Spring 也无法代理相关方法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/scheduling/annotation/EnableAsync.html">EnableAsync (Spring Framework 7.1.0 API)</a></li>
<li><a href="https://www.baeldung.com/spring-async">How To Do @ Async in Spring | Baeldung</a></li>
<li><a href="https://stackoverflow.com/questions/6610563/spring-async-not-working">java - Spring @ Async Not Working - Stack Overflow</a></li>

</ul>
</details>

**标签**: `#Spring`, `#Java`, `#@Async`, `#Concurrency`, `#Debugging`

---

<a id="item-46"></a>
## [任务执行期间过期的 Redis 锁](https://dev.to/cratesium/trap-a-lock-that-expires-while-youre-still-working-5ch1) ⭐️ 6.0/10

文章指出，设置了固定 10 秒租期的 Redisson 锁可能在任务尚未完成时过期，从而让另一台服务器获取锁并重复执行任务。文章建议省略显式租期，让 Redisson 的看门狗机制自动续锁，同时也强调看门狗无法应对长时间停顿或网络故障。 租约过期会破坏分布式任务所依赖的互斥性，造成报告重复发送、旧结果覆盖新结果，以及解锁时出现 IllegalMonitorStateException 等错误。由于隔离令牌能够拒绝过期锁持有者的写入，因此在下游系统支持校验令牌时，它可以成为额外的保护层。 问题代码使用 tryLock\(1, 10, TimeUnit.SECONDS\)，第二个参数会设置固定租期，无论任务运行多久，锁都会在 10 秒后结束。Redisson 的看门狗可在客户端正常工作时为未指定租期的锁自动续锁，但带隔离令牌的 RFencedLock 从 Redisson 3.19.0 起可用，适合能够执行单调递增隔离令牌校验的外部系统。

rss · Dev.to · 12月29日 23:59

**背景**: Redis 分布式锁是存储在 Redis 中、具有有效期限的租约，用于让多个应用实例协调任务。若租约在处理完成前结束，第二个实例可能进入临界区，而原实例之后会尝试释放一把已不再归自己所有的锁。隔离令牌是每次获取锁时递增发放的标识符，下游服务可以拒绝较旧的令牌，因此它比仅依赖锁所有权提供了更强的保护。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://redisson.pro/blog/how-to-use-redis-locks-in-java.html">How to Use Redis Locks in Java with Redisson | Redisson</a></li>
<li><a href="https://www.javabypankaj.live/interview/microservices/data-management/distributed-locks-redis-microservices-duplicate-prevention/">How do distributed locks work with Redis in... | javabypankaj</a></li>
<li><a href="https://algoroq.io/learn/system-design-advanced/distributed-locks-with-redis/">Distributed Locks With Redis - System Design Advanced - Algoroq</a></li>

</ul>
</details>

**标签**: `#distributed-locks`, `#Redis`, `#Redisson`, `#concurrency`, `#reliability`

---