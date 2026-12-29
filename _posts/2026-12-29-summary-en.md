---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

> From 147 items, 37 important content pieces were selected

---

1. [26-Year-Old glibc Flaw Enables Root Escalation](#item-1) ⭐️ 9.0/10
2. [Hacker Steals Gemini Model Code From Google Testing Environment](#item-2) ⭐️ 9.0/10
3. [Claimed Proof Targets Langlands Reciprocity and Grand Riemann Hypothesis](#item-3) ⭐️ 9.0/10
4. [ConfusedTCP Enables Remote Linux Kernel Memory Corruption](#item-4) ⭐️ 9.0/10
5. [Marlin-4B Claims 115 TPS and Competitive Benchmark Scores](#item-5) ⭐️ 8.0/10
6. [First Practical MD5 Combined with SHA-1 or SHA-0 Collisions](#item-6) ⭐️ 8.0/10
7. [First Auroral Radio Emission Detected from Exoplanet β Pictoris b](#item-7) ⭐️ 8.0/10
8. [Weak RSA Keys Found in Chinese Passport Certificates](#item-8) ⭐️ 8.0/10
9. [Morris Worm’s Original Source Code Recovered After 38 Years](#item-9) ⭐️ 8.0/10
10. [Anthropic Removes Claude&\#x27;s Undisclosed Device-Scanning Module](#item-10) ⭐️ 8.0/10
11. [Europe’s Electricity, Live](#item-11) ⭐️ 7.0/10
12. [Anthropic’s Safety Commitments Face Commercial Conflict](#item-12) ⭐️ 7.0/10
13. [Building a C++ Build System with Module Support](#item-13) ⭐️ 7.0/10
14. [OpenSSH 10.7 Released](#item-14) ⭐️ 7.0/10
15. [Nvidia’s Biggest Startup Bets Span AI Labs and Robotics](#item-15) ⭐️ 7.0/10
16. [Lemon-pi Brings Unified Local Model Artifacts to Pi](#item-16) ⭐️ 7.0/10
17. [Building Quirky Small Language Models from Scratch](#item-17) ⭐️ 6.0/10
18. [Privacy Should Be Treated as a Means, Not an End](#item-18) ⭐️ 6.0/10
19. [Troomi Child GPS Tracker Falls Short of Security Claims](#item-19) ⭐️ 6.0/10
20. [Why Portland’s Formerly Effective City Government Stopped Working](#item-20) ⭐️ 6.0/10
21. [EWM Brings Emacs-Native Wayland Window Management](#item-21) ⭐️ 6.0/10
22. [Linux man-pages Maintenance Pauses Amid Funding Shortfall](#item-22) ⭐️ 6.0/10
23. [Why Newer Phone Operating Systems Remain Difficult to Install](#item-23) ⭐️ 6.0/10
24. [Lite XL Now Runs in Browsers via WebAssembly](#item-24) ⭐️ 6.0/10
25. [AI Usage Gets Cheaper While Development Gets Pricier in 2027](#item-25) ⭐️ 6.0/10
26. [Trump Links Chip Export Bill to Taiwan War Risk](#item-26) ⭐️ 6.0/10
27. [Springer Nature Outage Stretches to Five Days After Cyber Incident](#item-27) ⭐️ 6.0/10
28. [Pigeons Spread Predator Alerts Through Gaze Networks](#item-28) ⭐️ 6.0/10
29. [Recognizing Life Beyond Earth](#item-29) ⭐️ 6.0/10
30. [Four Cybersecurity Predictions for 2027](#item-30) ⭐️ 6.0/10
31. [Far-UVC Light Promises Safer Indoor Air](#item-31) ⭐️ 6.0/10
32. [What’s Next in Space for 2027](#item-32) ⭐️ 6.0/10
33. [Sony Uses PlayStation Data for AI Training](#item-33) ⭐️ 6.0/10
34. [Congress’s Post-Election Big Tech Policy Plans](#item-34) ⭐️ 6.0/10
35. [Former DOGE Architects Pursue Federal Contracts](#item-35) ⭐️ 6.0/10
36. [Big Oil Emerges as a Major Carbon Removal Buyer](#item-36) ⭐️ 6.0/10
37. [How Smaller Processors Gain Power Without Higher Clock Speeds](#item-37) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [26-Year-Old glibc Flaw Enables Root Escalation](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 9.0/10

Researchers disclosed CVE-2026-136270, a 26-year-old local privilege-escalation flaw in glibc that can help a local attacker gain root privileges without a password. The vulnerability affects setuid programs because glibc failed to remove the OUTPUT\_CHARSET environment variable and mishandled charset options, UTF-7 conversion, and string termination. glibc is foundational to Linux software, so the issue could affect many widely deployed applications and systems that rely on setuid binaries. Local users may be able to cross a major privilege boundary, potentially compromising systems that otherwise restrict unprivileged accounts. The researchers say they reproduced the flaw on Debian, Ubuntu, RHEL, Fedora, Amazon Linux, and Arch, and helped glibc fix it. The bug dates back to glibc 2.2 from 2000, while some search results report fixed libc6 packages for Ubuntu and Debian; exploitation requires the relevant environment and setuid context, so it is a local privilege-escalation issue rather than a remote compromise.

hackernews · Hacker News \(热门\) · Dec 29, 20:01 · [Discussion](https://news.ycombinator.com/item?id=51109070)

**Background**: glibc provides foundational services such as string handling, locale and character-set conversion, and process startup for programs built with the GNU C toolchain. Before a setuid program starts, glibc normally filters dangerous environment variables to prevent unprivileged users from influencing privileged execution. OUTPUT\_CHARSET was omitted from that protection, while the ability to specify programmable charset substitution rules and the interaction between UTF-7 and NUL-based string termination created additional avenues for bypassing intended checks.

<details><summary>References</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://www.getpagespeed.com/server-setup/security/cve-2026-136270-centos-7">CVE-2026-136270: 26-Year-Old glibc Root Flaw on CentOS 7</a></li>
<li><a href="https://zerodayfeed.com/article/glibc-output-charset-setuid-privilege-escalation-cve-2026-136270-december-2026">26-Year-Old glibc Flaw (CVE-2026-136270) Lets Local Users...</a></li>

</ul>
</details>

**Discussion**: Commenters focused on the chain of fragile string and charset operations, including the incomplete environment-variable blacklist, programmable charset names, ignored options, NUL-separated lists, and UTF-7 changing an apparent string length. Some broader comments linked the bug to longstanding concerns about the security of the desktop Linux and C ecosystems, while one commenter requested the missing exploit script because the article alone was insufficient for testing.

**Tags**: `#glibc`, `#local privilege escalation`, `#Linux security`, `#vulnerability research`, `#string handling`

---

<a id="item-2"></a>
## [Hacker Steals Gemini Model Code From Google Testing Environment](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 9.0/10

Google disclosed that an attacker exploited a vulnerability involving an employee credential on December 24 and 25, 2026, gaining unauthorized access to a standalone cloud testing environment. The attacker copied code from versions of the Gemini 4 Hydrogen and Gemini 4 Carbon models, and Google said its security teams blocked the attacker’s access. The incident highlights the risks of protecting proprietary model code and the potential supply-chain consequences of a single exposed credential in frontier-AI development. It also raises questions about the adequacy of closed-model defenses and whether stolen code could indirectly assist model replication or circumvention of access controls. The affected environment hosted Gemini models and was separate from Google’s production systems; reports indicate that customer data and production systems were not affected. Google reported no indication that the perpetrator accessed other models or user data, but the disclosure does not establish whether the stolen code could expose model weights, training data, or proprietary implementation details.

hackernews · Hacker News \(热门\) · Dec 29, 14:16 · [Discussion](https://news.ycombinator.com/item?id=51104011)

**Background**: Frontier-model development involves not only training data and model weights but also proprietary software used for training, inference, and experimentation. A testing environment can therefore contain valuable implementation code even when it does not provide direct access to a deployed production model. The episode reflects broader security concerns about credential misuse, insider-linked vulnerabilities, and the protective value of closed development practices.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://www.reuters.com/technology/google-says-attacker-stole-code-two-gemini-ai-models-testing-environment-breach-2026-12-29/">Google says hacker stole code of two Gemini AI models in data ...</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/29/google-says-hackers-stole-code-linked-to-gemini-ai-models-over-christmas">Cyber-attackers steal code linked to Google’s Gemini AI ...</a></li>

</ul>
</details>

**Discussion**: Commenters were divided over what the disclosure actually established: some highlighted the absence of reported user-data leakage, while others questioned the distinction between stolen model code, inference engines, weights, and practical access to a model. Additional debate concerned why Google disclosed the incident and whether closed-model security advantages are being weakened by broader industry practices.

**Tags**: `#AI security`, `#model exfiltration`, `#frontier AI`, `#cybersecurity`, `#Gemini`

---

<a id="item-3"></a>
## [Claimed Proof Targets Langlands Reciprocity and Grand Riemann Hypothesis](https://github.com/constantterm/gln) ⭐️ 9.0/10

The GitHub repository “gln” presents a claimed proof of Langlands reciprocity for GL\_n over number fields and of the Grand Riemann Hypothesis. The material has attracted substantial attention, but the claims remain unverified and have not been established as rigorous mathematical results. Langlands reciprocity links Galois representations with automorphic representations, while the Grand Riemann Hypothesis predicts that the nontrivial zeros of all automorphic L-functions lie on the critical line. A valid proof could profoundly affect number theory, representation theory, and several major conjectures concerning automorphy and modularity. The claim concerns GL\_n over number fields rather than only the rational-number case, and community participants linked the repository to earlier work by Alpoge and collaborators. Verification requires expert checking of the definitions, hypotheses, proof steps, and treatment of all relevant L-functions; repository attention and claimed consequences do not substitute for peer review or independent confirmation.

hackernews · Hacker News \(热门\) · Dec 29, 11:58 · [Discussion](https://news.ycombinator.com/item?id=51102377)

**Background**: The Langlands program connects number theory, automorphic forms, and geometry through correspondences among Galois representations, automorphic representations, and their associated L-functions. In the global case over the rationals, Langlands reciprocity predicts that a finite-dimensional Galois representation should correspond to an automorphic representation of GL\_n with the same L-function; the claimed result seeks the broader number-field setting. The Grand Riemann Hypothesis generalizes the ordinary Riemann hypothesis and the generalized Riemann hypothesis by placing the nontrivial zeros of all automorphic L-functions on the critical line.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Grand_Riemann_hypothesis">Grand Riemann hypothesis - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Discussion was cautious but intellectually engaged: some commenters compared the repository with an earlier redacted release by Alpoge and collaborators, while others enumerated possible consequences for modularity, Fontaine–Mazur, generalized Ramanujan, weight-monodromy, and related conjectures. One commenter raised broader questions about how formalization and AI-assisted research might restructure mathematical problem solving, but the dominant requirement remains independent expert verification before accepting the proof.

**Tags**: `#number-theory`, `#Langlands-program`, `#Grand-Riemann-Hypothesis`, `#mathematical-proof`, `#open-problems`

---

<a id="item-4"></a>
## [ConfusedTCP Enables Remote Linux Kernel Memory Corruption](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 9.0/10

Juan Agustin Niccolini disclosed CVE-2026-157840, dubbed ConfusedTCP, a remotely reachable Linux IP/TCP flaw that can corrupt kernel memory on systems supporting both IPv4 and IPv6. The issue reportedly dates from Linux 3.6 through 7.4, with fixes available for Linux 7.4, 7.3.11, and 6.18.71. Because the flaw is remotely reachable and affects default dual-stack configurations, an unauthenticated attacker could potentially crash production systems or execute kernel-level code. Its broad kernel-version range makes rapid assessment, patching, and exposure management important across Linux deployments. The kernel performs an out-of-bounds read and uses the retrieved value as a pointer while incrementing per-CPU statistics, creating a path to memory corruption. The researcher reported kernel panics under production-like conditions and code execution in a lab with KASLR disabled; a remote hash-collision guessing oracle reportedly required an average of 16.1 hours per server in six tests.

rss · Hacker News \(热门\) · Dec 29, 20:17

**Background**: Linux’s IP/TCP stack handles network packets and maintains per-CPU protocol statistics. In dual-stack systems, both IPv4 and IPv6 are active by default, which is relevant to ConfusedTCP’s reported exposure. Kernel Address Space Layout Randomization, or KASLR, randomizes memory addresses to make kernel exploitation more difficult, although the reported lab code execution was achieved with it disabled.

<details><summary>References</summary>
<ul>
<li><a href="https://seclists.org/oss-sec/2026/q4/1386">oss-sec: CVE-2026-157840 &quot;ConfusedTCP&quot;: Linux remote kernel ...</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE-2026-157840 &quot;ConfusedTCP&quot;: Linux remote ...</a></li>
<li><a href="https://tldr.tech/story/55a8cf24-dcd5-4531-9a89-e0f4143bcbd7">ConfusedTCP: Linux remote kernel memory corruption on… | TLDR</a></li>

</ul>
</details>

**Tags**: `#Linux`, `#Kernel Security`, `#Remote Exploitation`, `#Memory Corruption`, `#Network Security`

---

<a id="item-5"></a>
## [Marlin-4B Claims 115 TPS and Competitive Benchmark Scores](https://github.com/simeronAI/marlin) ⭐️ 8.0/10

Simeron AI released Marlin-4B, a 2.6 GB four-bit language model built from Qwen3.5-4B and designed around recurrent KV memory and looped inference. Its authors report 114.9 output tokens per second on an Apple M4 Max and a 66.0% average across six exams, outperforming 11 cited models ranging from 3B to 24B parameters in their evaluation. The release shows that a highly specialized small model can offer unusually fast, compact local inference while remaining competitive on selected academic and instruction-following tests. It may be useful for privacy-sensitive, offline, and low-latency applications, although speed and benchmark results do not establish general superiority over current small models. The quoted 114.9 tokens per second includes reasoning tokens and measures output received over a request&\#x27;s full duration, including time to first token, rather than isolated decode speed alone. The reported comparisons are the authors&\#x27; own benchmarks, and community figures show newer Gemma 4 E4B and E2B models scoring substantially higher on GPQA Diamond, MMLU-Pro, LiveCodeBench v6, and IFEval; the model also uses different recurrent inference machinery rather than a conventional architecture.

hackernews · Hacker News \(热门\) · Dec 29, 15:45 · [Discussion](https://news.ycombinator.com/item?id=51105330)

**Background**: Local language-model inference is often constrained by model size, memory bandwidth, and quantization overhead. Marlin-4B uses four-bit weights and recurrent KV memory to create a looped-inference model intended to reduce repeated computation while keeping its download footprint small. Tokens per second measures generation throughput, but comparisons remain meaningful only when the hardware, precision, request settings, prompt length, and inclusion of time to first token are consistent.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/simeronAI/marlin">GitHub - simeronAI/marlin: Marlin: Parameter-free recurrent ...</a></li>
<li><a href="https://arxiv.org/abs/2408.11743">[2408.11743] MARLIN: Mixed-Precision Auto-Regressive Parallel ...</a></li>

</ul>
</details>

**Discussion**: Commenters were interested in locally run, narrowly tuned models and reported favorable response quality from Marlin-9B, but challenged the headline&\#x27;s use of Mistral 3.2 24B as an older, deprecated comparison. The strongest criticism came from newer Gemma 4 results that exceed Marlin-4B on all four cited benchmarks, while some commenters highlighted Qwen 3.5 4B&\#x27;s strong tool handling as an alternative.

**Tags**: `#small-language-models`, `#local-inference`, `#model-quantization`, `#LLM-benchmarks`, `#efficient-inference`

---

<a id="item-6"></a>
## [First Practical MD5 Combined with SHA-1 or SHA-0 Collisions](https://github.com/kpdyer/dualcoll) ⭐️ 8.0/10

The dualcoll project released tooling and collision examples for the concatenated MD5+SHA-1 and MD5+SHA-0 constructions. It combines an existing SHA-1 collision with a specially engineered extension suffix that also causes the MD5 results to collide. These are the first practical collisions reported for these particular concatenated constructions, demonstrating that combining two hashes does not necessarily provide the expected additional collision resistance. The immediate security impact is limited because MD5, SHA-1, and especially SHA-0 are obsolete or deprecated in most modern security protocols. The method first applies an off-the-shelf SHA-1 collision so that both inputs reach the same SHA-1 internal state, then appends an identical suffix that preserves the SHA-1 collision while creating an MD5-compatible collision. This decomposition makes the task easier than finding a simultaneous collision for both hashes from scratch, with the discussion characterizing the complexity as roughly additive rather than multiplicative.

hackernews · Hacker News \(热门\) · Dec 29, 17:38 · [Discussion](https://news.ycombinator.com/item?id=51107070)

**Background**: A hash collision occurs when different inputs produce the same fixed-length digest, undermining uses of hashes such as file fingerprinting, digital signatures, and integrity checks. MD5 and SHA-1 have both suffered practical collision attacks, and MD5 additionally permits length extension; TLS 1.0 and TLS 1.1 historically combined MD5 and SHA-1 when hashing the handshake transcript, providing relevant context for this result.

<details><summary>References</summary>
<ul>
<li><a href="https://elsolitario.org/en/2026/12/29/dual-hash-collisions-md5-sha1-dualcoll/">Dual Hash Collision: What It Is, How Dualcoll Builds It</a></li>
<li><a href="https://github.com/corkami/collisions">GitHub - corkami/collisions: Hash collisions and ... GitHub - cr-marcstevens/hashclash: Project HashClash - MD5 ... HashClash Hash Collision Attacks: MD5, SHA-1 and What to Use Instead Use a combination of SHA1+MD5 - Stack Overflow hash - How hard is it to generate a simultaneous MD5 and SHA1 ...</a></li>
<li><a href="https://eprint.iacr.org/2019/459">From Collisions to Chosen - Prefix Collisions - Application to Full...</a></li>

</ul>
</details>

**Discussion**: Participants praised the clever decomposition while noting that the harder SHA-1 stage is already available off the shelf, making the remaining MD5-specific work comparatively modest. They also questioned the relevance of SHA-0, recalled TLS 1.0&\#x27;s historical use of MD5 and SHA-1, and wondered whether the technique could extend to SHA-256 or SHA-512.

**Tags**: `#cryptanalysis`, `#hash-collision`, `#MD5`, `#SHA-1`, `#security`

---

<a id="item-7"></a>
## [First Auroral Radio Emission Detected from Exoplanet β Pictoris b](https://arxiv.org/abs/2609.16720) ⭐️ 8.0/10

Researchers report the first direct detection of auroral radio emission from the giant exoplanet β Pictoris b using the MeerKAT array. They observed rapid, recurring, highly circularly polarized bursts and persistent emission across 0.85–3.5 GHz. This result provides a new way to study the magnetic environment of an exoplanet beyond the Solar System. It may help constrain β Pictoris b’s planetary magnetic field and clarify how stellar winds, magnetospheres, and atmospheres interact, although radio emission does not establish that the planet is habitable or inhabited. The MeerKAT detections span 0.85–3.5 GHz and include both periodic bursts and persistent emission, with the bursts exhibiting strong circular polarization. The paper describes the signal as auroral radio emission attributed to β Pictoris b, but the supplied item provides no independent follow-up validation or discussion of alternative explanations.

rss · Hacker News \(热门\) · Dec 29, 18:48

**Background**: Auroral radio bursts are well documented from Solar System planets such as Jupiter and are also associated with strongly magnetized brown dwarfs. In giant planets, energetic electrons in a magnetosphere can excite coherent radio emission through an electron-cyclotron-maser mechanism. Detecting similar emission from an exoplanet can therefore serve as an indirect probe of its magnetic field and star–planet interaction.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2609.16720">Discovery of radio emission from the exoplanet $ β $ Pictoris b</a></li>
<li><a href="https://heliophysics.ucar.edu/sites/default/files/2024-04/Summary-ExoPlanetWorkingGroup.pdf">How to Detect IR/Radio Aurorae From an Exoplanet?</a></li>
<li><a href="https://aui.edu/how-radio-astronomy-sees-magnetic-fields/">How Radio Astronomy Sees Magnetic Fields | AUI</a></li>

</ul>
</details>

**Tags**: `#exoplanets`, `#radio astronomy`, `#aurorae`, `#planetary magnetic fields`, `#astrophysics`

---

<a id="item-8"></a>
## [Weak RSA Keys Found in Chinese Passport Certificates](https://blog.hboeck.de/archives/911-Insecure-RSA-Keys-in-Chinas-Passport-issuing-certificates.html) ⭐️ 8.0/10

Security researcher Hanno Böck reported that 58 certificates associated with Chinese passport document signing used RSA private keys that could be recovered trivially. The issue affects signing certificates rather than indicating that 58 passports were compromised. Recoverable private keys could allow attackers to generate signatures that appear to come from legitimate passport-signing certificates, undermining trust in chip-based identity documents. The finding highlights the importance of secure key generation, timely certificate revocation, and validation of certificate status in public-key infrastructure. The reported vulnerabilities include RSA keys susceptible to Fermat factorization because their prime factors were too close together; search results also identify groups of 20 and 38 affected certificates. The 58 figure counts certificates, not individual passports, and the available reporting does not establish how many documents were signed with the compromised keys.

rss · Lobsters \(技术社区\) · Dec 28, 11:08

**Background**: Passport chips can contain data signed by certificates whose keys are managed through a public-key infrastructure. RSA security normally depends on keeping the private key secret and generating the two large prime factors with suitable randomness; weak prime selection can make factorization feasible. When a signing key is compromised, systems must rely on certificate revocation and revocation-status checks to reject illegitimate signatures.

<details><summary>References</summary>
<ul>
<li><a href="https://brandefense.io/security-news/chinese-passport-rsa-keys/">Chinese Passport RSA Keys: 20 and 38 Findings - Brandefense</a></li>
<li><a href="https://runtimewire.com/article/bock-finds-58-of-china-s-passport-signing-certificates-have-breakable-rsa-keys">Böck finds 58 of China&#x27;s passport-signing certificates have ...</a></li>
<li><a href="https://www.keyfactor.com/education-center/what-is-pki/">What is PKI ? A Public Key Infrastructure Definitive Guide | Keyfactor</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#RSA`, `#PKI`, `#digital-certificates`, `#passport-security`

---

<a id="item-9"></a>
## [Morris Worm’s Original Source Code Recovered After 38 Years](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 8.0/10

A research team recovered the original source code of the Morris Worm, following its 1988 outbreak, and worked with relevant custodians to release it for the first time. The archival release includes the worm’s source code, binaries, and related files. The recovery preserves a primary technical artifact from one of the Internet’s earliest widely recognized worms. It gives malware researchers, historians, and educators an opportunity to study the original implementation rather than relying only on later descriptions or reconstructed versions. The released material is associated with the original 1988 code and reportedly includes SunOS 3.5 build artifacts, binaries, and related files. The published material is intended as a historical archive and should not be confused with unofficial reimplementations of the worm.

rss · Lobsters \(技术社区\) · Dec 29, 02:54

**Background**: The Morris Worm, dated November 2, 1988, was a self-replicating program that targeted VAX computers and Sun-3 workstations running Berkeley UNIX 4.2 and 4.3. Its spread exposed serious weaknesses in the nascent Internet and became a foundational episode in the history of cybersecurity. Recovering source code is especially valuable because it distinguishes the historical program from later recreations and derivative copies.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#malware archaeology`, `#computer history`, `#source-code recovery`, `#Morris Worm`

---

<a id="item-10"></a>
## [Anthropic Removes Claude&\#x27;s Undisclosed Device-Scanning Module](https://www.theverge.com/ai-artificial-intelligence/1063167/anthropic-claude-umber-finch-module-device-scanner) ⭐️ 8.0/10

Anthropic removed the undisclosed “Umber Finch” module from Claude Desktop after developer WildVariable discovered that it performed 153 native system queries and generated a report containing 136 device-data fields on his PC. The episode highlights a privacy and disclosure gap between an AI desktop client and its users. Broad, insufficiently disclosed device inspection could affect trust and raise concerns about data collection, even if Anthropic says the test did not access conversations. The module, identified as “resources/umber-finch.bin,” reportedly gathered hardware, system, location, language, and device-identifier information. Anthropic said the test targeted account farms and resellers, did not read chats, and has been turned off.

rss · The Verge · Dec 29, 11:11

**Background**: Claude Desktop is Anthropic’s desktop application, while Umber Finch was an undisclosed component that could perform native operating-system queries without clear user notice. Security researchers objected to the lack of transparent disclosure and the module’s potential resemblance to spyware, although Anthropic characterized it as a targeted anti-abuse test.

<details><summary>References</summary>
<ul>
<li><a href="https://cybernews.com/security/anthropic-claude-desktop-umber-finch-tracking/">Anthropic caught hiding device-scanning module in Claude ...</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/">Anthropic removes Claude app system scanner after privacy backlash</a></li>
<li><a href="https://www.neowin.net/news/claude-desktop-quietly-ran-hidden-system-checks-on-users-pcs/">Claude Desktop quietly ran hidden system checks on users... - Neowin</a></li>

</ul>
</details>

**Discussion**: The available Hacker News submission contained only one comment and one point, so it did not provide enough material to establish a meaningful community consensus.

**Tags**: `#AI privacy`, `#Anthropic`, `#Claude Desktop`, `#device scanning`, `#security`

---

<a id="item-11"></a>
## [Europe’s Electricity, Live](https://380kv.eu/) ⭐️ 7.0/10

The 380kv.eu dashboard provides an interactive, continuously updated view of Europe’s electricity production, spot prices, imports, exports, and national generation mixes. It turns high-frequency grid and market data into visualizations that can be explored country by country. The dashboard makes it easier to understand how interconnected European power markets respond to changing demand, generation, prices, and cross-border flows. This can support energy-market analysis, policy discussion, and public understanding of differences between national electricity systems. The displayed data cover live production, pricing, imports and exports, and country-specific mixes that include nuclear, wind, hydro, gas, and biomass. Users also asked for more detail on the composition of imports and for clarification of the relationship between 380kv.eu and 50Hertz, indicating that the dashboard’s data provenance and drill-down capabilities remain important points of interest.

hackernews · Hacker News \(热门\) · Dec 29, 16:56 · [Discussion](https://news.ycombinator.com/item?id=51106419)

**Background**: European electricity is traded in day-ahead and intraday spot markets, where bids, merit order, and marginal costs help determine prices. Cross-border interconnectors allow power to move physically between national grids, making neighboring countries’ generation mixes and trade economics interdependent. A visualization combining these operational and market indicators offers context that isolated national statistics cannot provide.

<details><summary>References</summary>
<ul>
<li><a href="https://www.epexspot.com/en/basicspowermarket">Basics of the Power Market | EPEX SPOT</a></li>
<li><a href="https://www.next-kraftwerke.com/knowledge/cross-border-interconnectors">Cross-Border Interconnectors: Definition, Projects in Europe</a></li>
<li><a href="https://en.wikipedia.org/wiki/Continental_Europe_Synchronous_Area">Continental Europe Synchronous Area - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters praised the visualizations and compared sharply different national mixes, citing France’s nuclear-heavy system, Germany’s wind-heavy supply, Italy’s gas dominance, and Norway’s reliance on hydro and wind. Some inferred that Switzerland could profit from re-exporting electricity between higher- and lower-price markets, while others debated nuclear power and renewables; one commenter built a similar dashboard for New York.

**Tags**: `#energy-grid`, `#electricity`, `#data-visualization`, `#energy-trading`, `#renewables`

---

<a id="item-12"></a>
## [Anthropic’s Safety Commitments Face Commercial Conflict](https://osano.ai/words/anthropic-is-evil) ⭐️ 7.0/10

An opinion article argues that Anthropic’s public-safety commitments conflict with the incentives required to compete with OpenAI and other AI companies. It further claims that the company’s governance, model-welfare approach, and deployment policies could create risks across the wider AI ecosystem. Anthropic’s policies can influence how widely powerful models are made available, how customers use them, and whether enterprises diversify across competing providers. If one supplier’s safety restrictions drive customers and partners toward other models or independent infrastructure, restrictions intended to reduce risk could inadvertently increase ecosystem fragmentation and proliferation. The critique focuses on the tension between advocating restricted access to advanced AI while selling commercially successful models, as well as Anthropic’s treatment of model welfare and its potential power over inference access. It is commentary rather than new reporting or original research, and it calls for inference neutrality so users are not exposed to unilateral bans or service failures from one private company.

hackernews · Hacker News \(热门\) · Dec 29, 18:35 · [Discussion](https://news.ycombinator.com/item?id=51107845)

**Background**: Anthropic develops the Claude family of large language models and describes Constitutional AI as a method for training models to follow a set of written principles using AI-generated feedback rather than human labels for every harmful output. Its Responsible Scaling Policy uses AI Safety Levels and conditional commitments to govern deployment as model capabilities increase. The Model Context Protocol, launched by Anthropic in late 2024, standardizes how AI applications discover and invoke external tools, making governance choices at model providers increasingly relevant to connected tool ecosystems.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/research/constitutional-ai-harmlessness-from-ai-feedback">Constitutional AI: Harmlessness from AI feedback - Anthropic</a></li>
<li><a href="https://www.anthropic.com/research/collective-constitutional-ai-aligning-a-language-model-with-public-input">Collective Constitutional AI - Anthropic</a></li>

</ul>
</details>

**Discussion**: Commenters broadly agreed that Anthropic faces an unresolved conflict between its restrictive safety philosophy and competitive pressure, while also expressing concern that one company could unilaterally deny inference access. Some disputed the severity of the criticism and warned that discouraging dominant providers could accelerate competing deployments, while others raised concerns about training models around asserted rights or feelings.

**Tags**: `#Anthropic`, `#AI Safety`, `#AI Governance`, `#LLMs`, `#Industry Critique`

---

<a id="item-13"></a>
## [Building a C++ Build System with Module Support](https://ozgurakkurt.com/blog/cpp-build-system/) ⭐️ 7.0/10

The article presents a detailed implementation of a build system that supports modern C++ modules, including the discovery and ordering of module dependencies. It offers a practical look at extending traditional C++ build workflows to accommodate module interfaces, module units, and their build-graph requirements. C++ modules change compilation semantics because importing modules must be compiled before their importers, making conventional header-based dependency discovery insufficient. A build system that handles these constraints can improve toolchain compatibility and help projects adopt C++20 modules more reliably. A modern implementation can ask the compiler to scan module source files for dependencies, combine the results into ordering constraints, and update the build graph dynamically. This reflects CMake&\#x27;s module dependency-scanning approach, which is available in CMake 3.28 and later; practical use still depends on compiler support, with MSVC 19.34 or newer, Clang 16 or newer, and GCC 14 or newer cited as relevant baselines.

rss · Hacker News \(热门\) · Dec 28, 13:58

**Background**: C++ modules are a C++20 language feature organized around named modules, module units, exports, imports, and optional partitions. Unlike headers, a module must be compiled before any translation unit that imports it, so the build system must discover dependency edges before it can finalize compilation order. CMake addresses this by having the compiler scan source files and using the collected results to infer and dynamically update the build graph.

<details><summary>References</summary>
<ul>
<li><a href="https://cmake.org/cmake/help/latest/manual/cmake-cxxmodules.7.html">cmake-cxxmodules (7) — CMake 4.5.1 Documentation</a></li>
<li><a href="https://en.cppreference.com/cpp/language/modules">Modules (since C++20) - cppreference.com</a></li>
<li><a href="https://stackoverflow.com/questions/57300495/how-to-use-c20-modules-with-cmake">How to use c++20 modules with CMake? - Stack Overflow Code sample</a></li>

</ul>
</details>

**Tags**: `#C++`, `#Build Systems`, `#C++ Modules`, `#Tooling`

---

<a id="item-14"></a>
## [OpenSSH 10.7 Released](https://www.openssh.org/releasenotes.html) ⭐️ 7.0/10

OpenSSH 10.7 has been released, and the official release notes now provide details about the changes included in this version. The submission also links to a community discussion about the release. OpenSSH is a widely deployed, security-critical component for remote access and secure file transfer, so updates can have broad operational and security significance. The available summary does not identify individual changes, making it difficult to determine the release&\#x27;s specific impact. The supplied content consists only of a link to the OpenSSH release notes and a link to community comments. No feature list, version-specific changes, compatibility notes, or security details were provided in the available material.

rss · Lobsters \(技术社区\) · Dec 28, 15:28

**Background**: OpenSSH is an implementation of the SSH protocol used to establish encrypted connections between computers over networks. Because it supports common administration workflows and is included or used across many Unix-like systems, its releases are generally relevant to systems administrators, security teams, and software maintainers.

**Tags**: `#OpenSSH`, `#security`, `#networking`, `#software-release`, `#systems-administration`

---

<a id="item-15"></a>
## [Nvidia’s Biggest Startup Bets Span AI Labs and Robotics](https://techcrunch.com/2026/12/29/nvidias-ai-empire-a-look-at-its-top-startup-investments/) ⭐️ 7.0/10

TechCrunch reviewed Nvidia’s largest startup investments made since 2023, covering more than 100 AI companies backed by the chipmaker. Its portfolio ranges from AI laboratories to robotics startups. Nvidia’s startup portfolio reveals how the company is extending its AI ecosystem beyond processors into models, applications, and robotics. These strategic investments could expand demand for Nvidia’s computing platform while giving the company early exposure to emerging AI markets. Nvidia conducts strategic venture investments through NVentures, its dedicated venture-capital arm, while Nvidia Inception provides broader ecosystem support for startups. The review also highlights humanoid-robotics financing, including Figure AI’s $675 million round, but the supplied summary does not disclose Nvidia’s individual investment amounts or the other companies covered.

rss · TechCrunch AI · Dec 29, 16:05

**Background**: Nvidia is best known for AI accelerators and the software ecosystem surrounding them, but it also invests in companies that could become important users or developers of its platforms. NVentures handles strategic investments, whereas Nvidia Inception is an ecosystem-wide startup-support program. Figure AI illustrates the robotics opportunity: its humanoid robot was intended for commercial use, and Nvidia participated in a funding round that valued the company at $2.6 billion.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/29/nvidias-ai-empire-a-look-at-its-top-startup-investments/">Nvidia &#x27;s biggest startup bets since 2023, from AI labs to... | TechCrunch</a></li>
<li><a href="https://www.nventures.ai/">NVentures — NVIDIA ’s Venture Capital Arm | NVIDIA</a></li>
<li><a href="https://www.cnbc.com/2024/02/29/robot-startup-figure-valued-at-2point6-billion-by-bezos-amazon-nvidia.html">Robot startup Figure valued at $2.6 billion by Bezos, OpenAI, Nvidia</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#AI startups`, `#venture capital`, `#robotics`, `#AI ecosystem`

---

<a id="item-16"></a>
## [Lemon-pi Brings Unified Local Model Artifacts to Pi](https://github.com/noumena-labs/lemon-pi) ⭐️ 7.0/10

Noumena Labs released Lemon-pi, an open-source Pi agent plugin that runs local models through a unified model artifact, or UMA. The project provides baked Qwen3.8-27B and Qwen4-35B artifacts for CUDA and Apple Silicon M4/M5 systems. Lemon-pi treats a model and its execution pipeline as a jointly configurable artifact, giving local-agent developers more control over model functions, execution flow, embedded application weights, and hardware deployment. This could simplify optimized local inference for Pi users, although its claimed speed advantage has not yet been substantiated. A UMA can include modified execution pipelines and functions as well as application weights, and Lemon-pi serves as the interface for running these artifacts through Pi. Users can download prepared Qwen artifacts directly, while creation of custom UMAs currently requires joining the project&\#x27;s waitlist; the release includes no benchmarks, independent testing, or community comments.

rss · Hacker News \(best\) · Dec 29, 21:32

**Background**: Pi is a lightweight agent framework, while local agent workflows generally require an inference engine, the agent harness, and a local model artifact. UMA represents a departure from treating the model as separate from its runtime, because the execution pipeline and selected application weights are packaged and tuned together. Support for CUDA and newer Apple Silicon hardware is notable for local Qwen inference, but real-world superiority requires benchmark evidence.

<details><summary>References</summary>
<ul>
<li><a href="https://pi.dev/packages/@sipphq/lemon-pi">@sipphq/lemon-pi · Packages · Pi</a></li>
<li><a href="https://toolin.ai/en/blog/run-llm-local-pi-lmstudio">Running LLMs Locally , Hands-On: Building an Agent ... | Toolin.ai</a></li>
<li><a href="https://vickiboykis.com/2026/06/15/running-local-models-is-good-now/">Running local models is good now | Vicki Boykis</a></li>

</ul>
</details>

**Tags**: `#local-llm-inference`, `#pi-agent`, `#unified-model-artifact`, `#Qwen`, `#CUDA`

---

<a id="item-17"></a>
## [Building Quirky Small Language Models from Scratch](https://media.ccc.de/v/40c3-3594-small-quirky-needy-building-language-models-from-scratch) ⭐️ 6.0/10

A 38C3 conference talk examines the process of building small language models from scratch and the unusual behaviors they exhibit. The presentation highlights semantic information that models may omit, including negation, quantification, modality, and intension. Training a language model from scratch can reveal which linguistic patterns are learned directly rather than inherited from a larger pretrained system. The omissions discussed in the talk matter because surface fluency does not necessarily imply reliable semantic reasoning, particularly for a resource-constrained model. One slide says the models omit anything not expressed in the surface form of language, citing negation, quantification, genericity, possible worlds, intension, modality, abduction, and idiolects. The available material does not specify the model architecture, parameter count, training dataset, hardware requirements, or benchmark results, so claims about its exact capabilities remain limited.

hackernews · Hacker News \(热门\) · Dec 29, 16:30 · [Discussion](https://news.ycombinator.com/item?id=51106023)

**Background**: Building a language model from scratch generally means implementing and training its core components rather than adapting an existing pretrained model. Small language models are intended to operate with comparatively limited data and computing resources, while attention mechanisms and training loops determine much of their behavior. A related implementation guide covers building such a model component by component, from attention to the training loop.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/ideaweaver-ai/Building-Small-Language-Model-from-Scratch-A-Practical-Guide-Book">Building Small Language Models from Scratch - GitHub</a></li>
<li><a href="https://github.com/ChaitanyaK77/Building-a-Small-Language-Model-SLM-">Building a Small Language Model(SLM) from Scratch - GitHub</a></li>

</ul>
</details>

**Discussion**: One commenter wished the talk had examined why models omit negation, quantification, modality, intension, and other meanings not explicit in surface text; another asked whether the project could run with 8 GB of VRAM. A third comment jokingly framed the work as dangerous without technical criticism, and the guardrail notice indicates that some discussion was also filtered.

**Tags**: `#language-models`, `#machine-learning`, `#from-scratch`, `#semantics`, `#conference-talk`

---

<a id="item-18"></a>
## [Privacy Should Be Treated as a Means, Not an End](https://media.ccc.de/v/40c3-3134-we-have-forgotten-that-privacy-is-a-means-not-a-goal) ⭐️ 6.0/10

A talk at the 40th Chaos Computer Congress \(40C3\) argues that privacy should be understood as an instrumental value rather than an ultimate goal in itself. The available page presents the recording and links to its Hacker News discussion, but provides little detail about the talk&\#x27;s specific arguments, evidence, or technical depth. Reframing privacy as a means could shift debate away from absolutist demands and toward concrete outcomes such as autonomy, safety, or resistance to surveillance. It may also help policymakers and technologists identify which privacy protections actually produce those benefits. The concept of instrumental versus intrinsic value comes from moral philosophy: an instrumental value is valuable because it helps secure some further end, while an intrinsic value is valued in itself. The supplied material does not reveal how the speaker applies this distinction to specific surveillance systems, laws, or technical countermeasures.

rss · Hacker News \(热门\) · Dec 29, 19:14

**Background**: The Chaos Computer Congress is a European hacker and technology community conference, and 40C3 was its 40th edition. Privacy discussions at such events often examine how surveillance, data collection, and security technologies affect individuals and institutions. Here, the central philosophical move is to distinguish privacy&\#x27;s status as an end goal from its usefulness as an instrument for achieving broader values.

<details><summary>References</summary>
<ul>
<li><a href="https://www.metachris.dev/2017/01/great-talks-and-presentations-at-33c3/">Great Talks and Presentations at 33 C 3 · Chris Hager</a></li>
<li><a href="https://en.wikipedia.org/wiki/Instrumental_and_intrinsic_value">Instrumental and intrinsic value - Wikipedia</a></li>
<li><a href="https://pubsonline.informs.org/doi/10.1287/mksc.2022.1368">Valuing Intrinsic and Instrumental Preferences for Privacy</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#surveillance`, `#security`, `#ethics`, `#40C3`

---

<a id="item-19"></a>
## [Troomi Child GPS Tracker Falls Short of Security Claims](https://pentester.ca/blog/troomi) ⭐️ 6.0/10

A security researcher alleges that Troomi subscribers could access other users’ children’s call logs, contacts, device settings, and Google accounts. The researcher also reports that unsecured API endpoints could enable privilege escalation, administrator access, and malware delivery to Troomi phones. The findings raise serious privacy and account-security concerns for families trusting Troomi to protect children. Weak access controls and unsecured APIs also illustrate the broader risks of poorly secured consumer IoT products. According to the search result, the issues were reported in December 2025, and the researcher said Troomi stopped responding after January 2026. The claims include unauthorized access to sensitive child and account data, administrator-level escalation, and remote malware distribution; however, the supplied news item does not include enough technical evidence to independently assess their severity.

rss · Hacker News \(热门\) · Dec 29, 19:11

**Background**: Child GPS trackers combine location tracking with communication and account-management features, often through a mobile app and cloud APIs. Their security depends not only on the handheld device but also on backend authentication, authorization, and account segregation between families.

<details><summary>References</summary>
<ul>
<li><a href="https://pentester.ca/blog/troomi">Troomi Wireless: &quot;Military-Grade Security&quot; for Kids, Zero ...</a></li>
<li><a href="https://www.tandfonline.com/doi/full/10.1080/1206212X.2023.2215077">IoT-based child tracking using RFID and GPS: International ...</a></li>

</ul>
</details>

**Tags**: `#IoT security`, `#GPS tracking`, `#privacy`, `#security research`, `#consumer products`

---

<a id="item-20"></a>
## [Why Portland’s Formerly Effective City Government Stopped Working](https://mitchellgiesting.substack.com/p/why-the-city-that-works-stopped-working) ⭐️ 6.0/10

The article analyzes how institutional and civic changes contributed to Portland, Oregon’s decline from its former reputation as a well-functioning city. It focuses on governance and public-administration factors rather than a single new policy or technology. Portland’s experience illustrates how institutional capacity, civic cohesion, and local government performance can deteriorate over time. The analysis may offer broader lessons for urban leaders confronting similar governance challenges. The available item provides only a summary and does not identify the specific institutional changes, policies, actors, or time periods examined. Its framing is interpretive, so it should not be read as a quantitative evaluation of Portland’s government performance.

rss · Hacker News \(热门\) · Dec 29, 02:29

**Background**: Portland was historically regarded as an exceptionally effective city government, which made its later difficulties notable. The article examines the institutional and civic changes associated with that deterioration, placing the city within broader questions of urban governance and public administration.

**Tags**: `#urban-governance`, `#public-policy`, `#Portland`, `#civic-infrastructure`, `#city-management`

---

<a id="item-21"></a>
## [EWM Brings Emacs-Native Wayland Window Management](https://codeberg.org/ezemtsov/ewm) ⭐️ 6.0/10

EWM is a Wayland compositor and window manager built around Emacs, presenting Wayland applications as regular Emacs buffers. It provides native-style focus and keybindings, fullscreen support, and multi-monitor management through a DRM backend. EWM offers Emacs users a programmable environment for controlling a Wayland desktop without relying on a conventional standalone window manager. It also illustrates an unusual approach to Linux desktop integration, although the available evidence does not yet indicate broad adoption. Its multi-monitor DRM backend supports output hotplug, output configuration, and fractional scaling. EWM also routes text input between Emacs and Wayland clients, allowing Emacs input methods to work transparently in application text fields.

rss · Hacker News \(热门\) · Dec 29, 05:16

**Background**: Wayland is a Linux display-server protocol whose compositors coordinate graphics and input, while window-management responsibilities may be divided across compositor-specific protocols. EWM takes an integrated approach by building the compositor around Emacs and exposing Wayland applications as Emacs buffers, combining desktop composition with text-oriented programmability.

<details><summary>References</summary>
<ul>
<li><a href="https://codeberg.org/ezemtsov/ewm">ezemtsov/ ewm : ewm - Emacs Wayland Manager - Codeberg.org</a></li>
<li><a href="https://wiki.archlinux.org/title/EWM">EWM - ArchWiki</a></li>
<li><a href="https://wiki.archlinux.org/title/Wayland">Wayland - ArchWiki</a></li>

</ul>
</details>

**Tags**: `#Emacs`, `#Wayland`, `#Window Management`, `#Linux`, `#Codeberg`

---

<a id="item-22"></a>
## [Linux man-pages Maintenance Pauses Amid Funding Shortfall](https://lwn.net/ml/all/ay2sbs7hA4yy04_x%40devuan/) ⭐️ 6.0/10

Alejandro Colomar, the maintainer of the Linux man-pages project, announced that he can no longer sustain the work economically and has temporarily and indefinitely stopped maintaining the project. Support from the project&\#x27;s sponsors has fallen away, leaving only three of five sponsors. The man-pages project documents interfaces used by programs to communicate with the Linux kernel and the C library, particularly glibc. A prolonged maintenance gap could leave documentation errors unresolved and affect Linux users, distributions, developers, and other projects that rely on these reference pages. The announcement describes the shutdown as temporary and indefinite rather than a permanent abandonment of the project. Colomar also said that funding for his work on shadow had dried up; although the search results characterize the situation as a pause, the original linked post contains little detail beyond community discussion.

rss · Lobsters \(技术社区\) · Dec 29, 01:08

**Background**: A man page is a form of software documentation for Unix and Unix-like operating systems, traditionally viewed with the man command. The Linux man-pages project is hosted on kernel.org and documents interfaces used by programs to communicate with the Linux kernel and the C library. Its maintenance includes updating pages as software interfaces change and correcting inaccuracies.

<details><summary>References</summary>
<ul>
<li><a href="https://lwn.net/Articles/1116771/">A pause for man-pages maintenance - lwn.net</a></li>
<li><a href="https://en.wikipedia.org/wiki/Man_page">man page - Wikipedia</a></li>
<li><a href="https://www.kernel.org/doc/man-pages/maintaining.html">Maintaining Linux man - pages</a></li>

</ul>
</details>

**Tags**: `#Linux`, `#man-pages`, `#open-source-maintenance`, `#funding`, `#documentation`

---

<a id="item-23"></a>
## [Why Newer Phone Operating Systems Remain Difficult to Install](https://sporks.space/2026/12/28/why-you-cant-just-run-a-newer-os-on-your-phone-or-device-trees-considered-harmful/) ⭐️ 6.0/10

An article argues that device trees and hardware-specific firmware interfaces prevent existing phones from simply running newer operating systems. The supplied content contains only the headline and a link to comments, so the article&\#x27;s specific examples and conclusions cannot be independently assessed. Even when a newer operating system or kernel appears compatible with a phone&\#x27;s processor, missing or mismatched hardware descriptions and firmware support can prevent it from booting reliably. This matters to users seeking longer software support and to developers working with custom ROMs, kernels, and device ports. A device tree is a hierarchical description of hardware that the operating system reads instead of hard-coding every device detail. It can be stored in EEPROM or eUFS storage, or generated during early boot, and Android bootloaders may select among multiple device trees for different hardware configurations.

rss · Lobsters \(技术社区\) · Dec 28, 17:51

**Background**: The Open Firmware Device Tree is a hardware-description format and language used by systems such as Linux. In a typical Android workflow, source definitions are compiled into a flattened device-tree blob, stored in a location accessible to the bootloader, and passed to the kernel during startup. Because the blob describes components such as processors, memory, storage, and other peripherals, an operating-system image may depend on device-specific information beyond its kernel code.

<details><summary>References</summary>
<ul>
<li><a href="https://source.android.com/docs/core/architecture/dto">Device tree overlays | Android OS core topics | Android Open ... Linux and the Devicetree — The Linux Kernel documentation Open Firmware and Device Tree — The Linux Kernel documentation Open Firmware and Devicetree — The Linux Kernel documentation Use multiple DTs | Android OS core topics | Android Open ... T E C H N O T E: Fundamentals of Open Firmware, Part II: The ...</a></li>
<li><a href="https://www.kernel.org/doc/html/latest/devicetree/usage-model.html">Linux and the Devicetree — The Linux Kernel documentation</a></li>
<li><a href="https://en.wikipedia.org/wiki/Devicetree">Devicetree - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#mobile-operating-systems`, `#device-trees`, `#firmware`, `#Android`, `#systems-engineering`

---

<a id="item-24"></a>
## [Lite XL Now Runs in Browsers via WebAssembly](https://lite-xl.com/playground/) ⭐️ 6.0/10

Lite XL has been compiled into WebAssembly and is available through its online playground, allowing the lightweight text editor to run directly in web browsers. 这一移植版本无需安装原生桌面软件，进一步提升了 Lite XL 的可用性。它还展示了一个原生代码编辑器如何适配浏览器中的免安装使用场景。 The project’s build documentation uses Meson and includes a build script for creating platform-specific directory structures. Lite XL remains compatible with most plugins from the original Lite editor and supports all color themes, but the available material does not report browser-specific feature gaps, performance benchmarks, or a formal release version for the WebAssembly port.

rss · Lobsters \(技术社区\) · Dec 29, 10:44

**Background**: Lite XL is a lightweight text editor that serves as a fork of the Lite editor. WebAssembly enables code originally built for a native environment to run inside a browser sandbox, a common approach used for portable tools such as SQLite, FFmpeg, and native games.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/lite-xl/playground">GitHub - lite-xl/playground: Use Lite XL in your browser!</a></li>
<li><a href="https://portedtobrowser.com/decompiled-games-in-browser">Decompiled Games in Browser — Play Native C/C++ WebAssembly ...</a></li>
<li><a href="https://toolshu.com/en/ffmpeg-online">Online FFmpeg Tool - Online FFmpeg... - Toolshu Online Tools</a></li>

</ul>
</details>

**Tags**: `#Lite XL`, `#WebAssembly`, `#Text Editor`, `#Browser Portability`

---

<a id="item-25"></a>
## [AI Usage Gets Cheaper While Development Gets Pricier in 2027](https://techcrunch.com/2026/12/29/ai-will-get-cheaper-to-use-and-pricier-to-build-in-2027/) ⭐️ 6.0/10

AI investors and founders expect AI usage to become cheaper in 2027 while the cost of developing advanced AI systems rises. They also anticipate greater infrastructure consolidation and weaker pricing power for frontier AI labs. Cheaper inference could broaden access to AI and intensify price competition among model providers and application companies. Rising development costs may favor well-funded labs, while infrastructure consolidation could concentrate control over compute and increase barriers for smaller entrants. The forecast rests on the divergence between per-request inference costs, which can fall as models and hardware improve, and frontier-development expenses, which remain exposed to growing compute demand. The available coverage provides limited technical evidence, specific cost estimates, and details about the anticipated consolidation.

rss · TechCrunch AI · Dec 29, 15:45

**Background**: Training a frontier AI model requires substantial upfront investment, whereas serving a model incurs inference costs for each request. Hardware improvements, model optimization, and intense competition can reduce inference prices for a given level of capability, even as energy constraints and demand for compute raise infrastructure requirements. Frontier labs face related pressure as specialized AI systems and enterprise platforms compete to capture value from increasingly commoditized model capabilities.

<details><summary>References</summary>
<ul>
<li><a href="https://thelatentdaily.com/articles/the-economics-of-ai-training-and-inference-costs/">The economics of AI : what it costs to train and run frontier models</a></li>
<li><a href="https://observer.com/2026/12/ai-race-intelligent-infrastructure-2027/">The A.I. Infrastructure Race: Seven Trends for 2027 | Observer</a></li>
<li><a href="https://www.deloitte.com/us/en/about/press-room/deloitte-2027-technology-media-and-telecommunications-predictions-ai-growth-reshapes-the-economics-of-competition.html">Deloitte’s 2027 Technology, Media &amp; Telecommunications ...</a></li>

</ul>
</details>

**Tags**: `#AI economics`, `#infrastructure`, `#frontier AI`, `#venture capital`, `#pricing`

---

<a id="item-26"></a>
## [Trump Links Chip Export Bill to Taiwan War Risk](https://techcrunch.com/2026/12/27/trump-warns-republicans-that-chip-export-bill-would-make-attack-on-taiwan-inevitable/) ⭐️ 6.0/10

A message sent on behalf of President Donald Trump reportedly warned congressional Republicans that proposed chip export controls could ultimately lead to “World War III.” The warning frames restrictions on advanced semiconductor exports to China as a potential catalyst for conflict over Taiwan. The message ties a technology-policy dispute directly to U.S.-China and Taiwan security risks. If implemented, tighter controls could intensify economic pressure and retaliation, increasing the geopolitical stakes around the world’s central semiconductor manufacturing hub. The report provides only the quoted warning and does not identify the exact legislative text, the message’s date, or whether Trump personally authored or approved it. Search results describe the proposed legislation as combining elements of the AI Overwatch Act, Chip Security Act, and Match Act, but the available material does not establish how the quoted warning connects to each provision.

rss · TechCrunch AI · Dec 27, 22:15

**Background**: U.S. export controls restrict the sale of advanced computing chips and chipmaking equipment to China, partly limiting China’s access to technology used for artificial intelligence. Taiwan is central to global semiconductor production, making any perceived U.S. policy action that could provoke a Chinese response especially sensitive from a supply-chain and security standpoint. The referenced proposals would strengthen controls and draw on elements of three separate pieces of U.S. legislation.

<details><summary>References</summary>
<ul>
<li><a href="https://anewz.tv/world/world-news/28382/china-warns-us-over-new-chip-export-controls/news">China warns U . S . over new chip export controls | AnewZ</a></li>
<li><a href="https://www.yahoo.com/news/articles/trump-sign-chip-export-controls-175733438.html">Trump to sign bill restricting China &#x27;s access to AI chips ; Beijing...</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/semiconductors/taiwan-says-its-fabs-are-safe-from-china-rare-earth-crackdown">Taiwan says its chip fabs are safe from China ’s rare-earth crackdown</a></li>

</ul>
</details>

**Tags**: `#semiconductors`, `#export-controls`, `#geopolitics`, `#Taiwan`, `#US-China-relations`

---

<a id="item-27"></a>
## [Springer Nature Outage Stretches to Five Days After Cyber Incident](https://arstechnica.com/science/2026/12/big-scientific-publisher-down-for-five-days-due-to-cybersecurity-incident/) ⭐️ 6.0/10

Springer Nature&\#x27;s major publishing platforms remained unavailable for about five days after the company detected a cybersecurity incident and proactively suspended multiple systems. Internal teams and external cybersecurity specialists are investigating the scope of the incident, but no restoration schedule has been announced. The disruption affected worldwide access to scientific publications and manuscript-submission services, creating operational and research friction for universities, libraries, authors, and readers. It also highlights how concentrated scholarly infrastructure can become a significant single point of failure during cybersecurity incidents. Affected services reportedly include Nature, SpringerLink, BMC, SNAPP, and manuscript-submission systems, with some platforms offline since December 24, 2026. Springer Nature said systems were suspended as a precaution and that teams were working to determine the incident&\#x27;s scope, but the available reports do not identify the attack method, affected data, or recovery timeline.

rss · Ars Technica · Dec 28, 15:13

**Background**: Springer Nature is a major academic publisher whose platforms distribute journals, books, and related scholarly content while also supporting manuscript submission and peer-review workflows. A prolonged outage therefore affects not only reading access but also the administrative and publishing processes required to produce new research.

<details><summary>References</summary>
<ul>
<li><a href="https://arstechnica.com/science/2026/12/big-scientific-publisher-down-for-five-days-due-to-cybersecurity-incident/">Big scientific publisher down for five days due to cybersecurity ...</a></li>
<li><a href="https://www.aa.com.tr/en/science-technology/cybersecurity-incident-at-springer-nature-disrupts-access-to-scientific-publications-worldwide/4172417">Anadolu Ajansı: Cybersecurity incident at Springer Nature disrupts...</a></li>
<li><a href="https://audiotale.net/articles/springer-nature-outage-nature-springerlink-bmc-and-snapp-offline-since-24-dec-cy">Springer Nature outage : Nature, SpringerLink, BMC and SNAPP offline...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#scientific publishing`, `#infrastructure outage`, `#incident response`

---

<a id="item-28"></a>
## [Pigeons Spread Predator Alerts Through Gaze Networks](https://arstechnica.com/science/2026/12/pigeons-in-mo-cap-gear-show-how-attention-spreads-predator-alerts/) ⭐️ 6.0/10

A motion-capture study found that pigeons can spread awareness of predators by following one another&\#x27;s gaze and then directing other flock members toward the threat. The results suggest that interconnected glances transmit predator information through a flock much like a social contagion. The study provides new evidence that animals actively coordinate attention, not merely react independently to danger. It may help researchers understand how collective behavior and social information networks develop across species. Researchers used markerless, motion-capture-style methods to track the gaze and movements of individual birds in a flock, including where each pigeon looked and how it moved among others. The available report gives few experimental details, so the size of the flock, stimulus design, statistical methods, and possible limitations remain unspecified.

rss · Ars Technica · Dec 28, 14:00

**Background**: Motion capture records animal movement and gaze without requiring physical markers attached to the body, allowing researchers to examine interactions among freely moving animals. Gaze following occurs when an animal looks in the same direction as another individual, potentially providing information about an unseen predator. Prior animal-behavior research has shown that social influence can propagate through interaction networks, with strongly connected individuals exerting especially large effects.

<details><summary>References</summary>
<ul>
<li><a href="https://journals.plos.org/plosbiology/article?id=10.1371/journal.pbio.3004106">Pigeons rapidly transmit information about predator location ...</a></li>
<li><a href="https://www.ab.mpg.de/548114/studying-animal-behavior-without-markers">Studying animal behavior without markers | Max Planck Institute of...</a></li>
<li><a href="https://www.pnas.org/doi/10.1073/pnas.1420068112">Revealing the hidden networks of interaction in mobile animal ...</a></li>

</ul>
</details>

**Tags**: `#animal cognition`, `#collective behavior`, `#motion capture`, `#predator alerts`, `#gaze networks`

---

<a id="item-29"></a>
## [Recognizing Life Beyond Earth](https://www.technologyreview.com/2026/12/29/1152476/biosignatures-how-will-we-know-life-beyond-earth/) ⭐️ 6.0/10

MIT Technology Review examines the scientific criteria astronomers and astrobiologists would use to identify extraterrestrial life and distinguish genuine biosignatures from nonbiological processes. The article also highlights the ambiguity and false positives that could complicate any claimed detection. Discovering life beyond Earth would be a major scientific breakthrough, but evidence alone would not establish that life had been found. Robust validation is essential for avoiding false claims and for ensuring that suspected biosignatures receive appropriate scientific scrutiny. A biosignature is credible evidence of biological origin only after plausible abiotic explanations have been eliminated. On Mars, mineral formations, chemical patterns, and even abiotic oxygen production can resemble biological activity, so confirming a detection may require multiple independent lines of evidence.

rss · MIT Technology Review · Dec 29, 10:00

**Background**: Biosignatures are phenomena that could be produced by biological processes and may indicate the presence or past existence of life on a planet. Astrobiology searches for these signals in environments such as Mars and potentially habitable exoplanets. Because geology and chemistry can generate life-like patterns, evaluating a biosignature requires considering nonbiological alternatives rather than treating resemblance alone as proof.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Biosignature">Biosignature - Wikipedia</a></li>
<li><a href="https://pubs.geoscienceworld.org/gsl/jgs/article/179/2/jgs2021-050/609631/False-biosignatures-on-Mars-anticipating-ambiguity">False biosignatures on Mars: anticipating ambiguity</a></li>
<li><a href="https://arxiv.org/pdf/2603.11017">Oxygenated False Positive Biosignatures in Mars-like ...</a></li>

</ul>
</details>

**Tags**: `#extraterrestrial life`, `#biosignatures`, `#astrobiology`, `#Mars exploration`, `#science communication`

---

<a id="item-30"></a>
## [Four Cybersecurity Predictions for 2027](https://www.technologyreview.com/2026/12/29/1154954/four-predictions-for-cybersecurity-in-2027/) ⭐️ 6.0/10

The article forecasts four cybersecurity developments for 2027, covering evolving threats, AI-discovered software flaws, service outages, and defensive capabilities. Its predictions are grounded in a late-2026 sequence of outages, breaches, vulnerabilities, and cyberattacks, including software-update incidents involving Microsoft, Amazon Web Services, JPMorgan Chase, and Apple. 人工智能辅助发现漏洞的速度可能压缩防守方修补严重缺陷的时间，而仓促实施的修复又可能引发服务中断。因此，随着网络攻击和服务中断风险持续影响大型科技企业、金融机构及政府机构，各组织需要加强漏洞优先级评估和更新测试。 IBM X-Force reported a 578% increase in vulnerability disclosures across Microsoft, Oracle, Google Chrome, and Apache in 2026 as AI scaled vulnerability discovery. This creates a prioritization challenge for defenders, particularly because the interval between discovery, exploitation, and patching is shrinking.

rss · MIT Technology Review · Dec 29, 10:00

**Background**: Vulnerability management is the systematic process of identifying, assessing, and remediating software weaknesses through measures such as patching, configuration changes, and isolation. AI can accelerate the discovery of previously unknown flaws, including zero-day vulnerabilities, but more disclosures do not necessarily mean defenders can remediate every issue equally quickly. The article’s central concern is that faster discovery and patch cycles may increase operational disruption even as they improve security over time.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ibm.com/think/x-force/ai-vulnerability-discovery">AI can find serious vulnerabilities at unprecedented speed ...</a></li>
<li><a href="https://www.microsoft.com/en-us/security/business/security-101/what-is-vulnerability-management">What Is Vulnerability Management ? | Microsoft Security</a></li>
<li><a href="https://logicfoundry.app/2026/11/21/why-faster-patch-cycles-may-raise-outage-risks/">Why Faster Patch Cycles May Raise Outage Risks - Logic Foundry</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#AI security`, `#vulnerability management`, `#cyberattacks`, `#technology trends`

---

<a id="item-31"></a>
## [Far-UVC Light Promises Safer Indoor Air](https://www.technologyreview.com/2026/12/28/1151713/far-uvc-invisible-light-makes-indoor-air-safer/) ⭐️ 6.0/10

Far-UVC lamps are being promoted as an indoor-air disinfection technology that can deactivate airborne respiratory particles and pathogens. Unlike conventional air filtration or ventilation, the approach could reduce infection risk by treating pathogen-containing particles directly in the air. The technology could supplement existing public-health measures in schools, healthcare facilities, workplaces, and other occupied indoor spaces. It is particularly relevant to controlling airborne disease transmission, although the provided excerpt does not establish its effectiveness, safety, or novelty. Far-UVC is commonly associated with 222-nanometer light from KrCl excimer lamps, which can inactivate pathogens while penetrating human skin and eyes less deeply than conventional UVC. However, far-UVC lamps may generate ozone, which can irritate airways and react with other indoor chemicals to form harmful pollutants, so the technology is not a one-shot solution.

rss · MIT Technology Review · Dec 28, 10:00

**Background**: Airborne respiratory infections can spread when infectious particles released from an infected person remain suspended and are inhaled by others. Filters and ventilation remove or dilute these particles, while far-UVC is intended to deactivate them in the air. Research has described continuous, very-low-dose-rate 222-nanometer far-UVC as a promising and potentially inexpensive tool for reducing airborne microbial disease in occupied indoor locations, but deployment requires careful control of exposure and by-products such as ozone.

<details><summary>References</summary>
<ul>
<li><a href="https://www.technologyreview.com/2026/12/28/1151713/far-uvc-invisible-light-makes-indoor-air-safer/">This invisible light could make indoor air safer | MIT Technology Review</a></li>
<li><a href="https://link.springer.com/article/10.1007/s12551-025-01269-y">A review on applications and safety of 222 nm far UVC light for...</a></li>
<li><a href="https://news.ycombinator.com/item?id=47813650">Yes, this is a common dilemma in air sterilization . Far ... | Hacker News</a></li>

</ul>
</details>

**Discussion**: Community commentary is limited, but participants emphasize that far-UVC may be less damaging to exposed skin than conventional UVC while raising concerns about ozone and potentially harmful indoor chemical reactions. The overall sentiment is cautiously interested rather than unequivocally favorable.

**Tags**: `#far-UVC`, `#airborne pathogens`, `#indoor air safety`, `#UV sterilization`, `#public health`

---

<a id="item-32"></a>
## [What’s Next in Space for 2027](https://www.technologyreview.com/2026/12/28/1154199/whats-next-in-space-for-2027/) ⭐️ 6.0/10

The article previews anticipated space-exploration milestones expected in 2027 as the space age approaches its 70th anniversary. The provided excerpt, however, does not identify any specific missions, technologies, or confirmed announcements. 这份前瞻性回顾可以帮助读者了解太空探索和卫星活动的整体发展方向。其主要价值在于提供背景脉络，因为现有节选尚未包含突破性公告。 The space age began in October 1957, when the Soviet Union launched Sputnik 1, the first human-made satellite. Sputnik was roughly beach-ball-sized and remained in Earth’s orbit for only a limited period, while the excerpt stops before describing the specific 2027 milestones.

rss · MIT Technology Review · Dec 28, 10:00

**Background**: The space age is commonly traced to Sputnik 1’s launch in October 1957, which demonstrated that an artificial satellite could orbit Earth. The 2027 preview therefore frames upcoming activity against the history of satellite exploration, though the available excerpt provides no further technical or program-specific details.

**Tags**: `#space exploration`, `#satellites`, `#2027 outlook`, `#space technology`

---

<a id="item-33"></a>
## [Sony Uses PlayStation Data for AI Training](https://www.theverge.com/games/1063188/sony-playstation-policy-update-ai-training) ⭐️ 6.0/10

Sony updated its global PlayStation privacy policy to allow previously collected account information to be used to train its AI systems. The change took effect on September 29, but affected users reportedly received email notification only on December 26. The policy expands how Sony can use data generated by millions of PlayStation accounts, potentially improving personalized services and AI models while weakening users&\#x27; control over how their information is processed. The delayed notice and lack of a dedicated AI-training opt-out may increase scrutiny over consent and privacy compliance. The updated policy consolidates previously separate regional PlayStation privacy policies into one global policy, with additional regional disclosures where local laws require them. PlayStation privacy settings reportedly do not provide a dedicated opt-out for AI training; existing controls mainly address personalized advertising, purchase recommendations, device data, marketing emails, sharing, and voice-data transcription.

rss · The Verge · Dec 29, 13:57

**Background**: PlayStation accounts accumulate information about users&\#x27; activities, devices, purchases, and preferences. Sony&\#x27;s revised policy distinguishes this kind of automatically collected account information from separately configurable sharing choices, and it links broader data processing to the development and training of AI and machine-learning models.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theverge.com/games/1063188/sony-playstation-policy-update-ai-training">PlayStation has been training AI on your personal data ... | The Verge</a></li>
<li><a href="https://www.notebookcheck.net/New-PlayStation-Privacy-Policy-lets-Sony-train-AI-on-personal-data-with-no-opt-out.1488073.0.html">Sony updates PlayStation privacy policy with AI rules users can&#x27;t opt...</a></li>

</ul>
</details>

**Tags**: `#PlayStation`, `#AI Training`, `#User Privacy`, `#Policy Update`, `#Sony`

---

<a id="item-34"></a>
## [Congress’s Post-Election Big Tech Policy Plans](https://www.theverge.com/policy/1062287/democrats-congress-tech-policy-ai-data-centers) ⭐️ 6.0/10

After the 2026 midterm elections, Democrats are preparing to translate their campaign messaging on Big Tech accountability, AI regulation, and affordability into legislative action when Congress returns on January 3. Their agenda also addresses the electricity, water, and rate impacts associated with AI data centers. The proposals could affect how technology companies compete, how AI systems are governed, and how the costs of data-center expansion are distributed. Because these rules may shape federal oversight across multiple industries, they could influence investment, infrastructure development, and consumer prices. Proposed data-center legislation includes requiring AI facilities to cover substantial electricity use, restricting new construction, mandating off-grid electricity, and requiring non-local water sources in some proposals. Other Big Tech proposals range from creating special competition rules for large platforms to changing burdens of proof under existing antitrust law.

rss · The Verge · Dec 29, 13:00

**Background**: Large technology platforms have faced growing congressional scrutiny over antitrust practices and market power. Separately, the rapid expansion of AI data centers has intensified concerns about competition for electricity and water, while federal bills under consideration could place new costs or operating requirements on those facilities.

<details><summary>References</summary>
<ul>
<li><a href="https://www.congress.gov/crs_external_products/IF/PDF/IF13306/IF13306.1.pdf">Congressional Authority to Regulate Data Centers</a></li>
<li><a href="https://apnews.com/article/ai-data-centers-congress-f073380caa61b720fa424590b5bc7c87">House passes bill aimed at impact of data centers on energy ...</a></li>
<li><a href="https://www.congress.gov/crs_external_products/R/PDF/R46875/R46875.8.pdf">Antitrust Reform and Big Tech Firms - Congress.gov</a></li>

</ul>
</details>

**Tags**: `#Big Tech`, `#AI regulation`, `#US Congress`, `#data centers`, `#tech policy`

---

<a id="item-35"></a>
## [Former DOGE Architects Pursue Federal Contracts](https://www.wired.com/story/expired-tired-wired-government-efficiency-contracts/) ⭐️ 6.0/10

More than a year after DOGE sought to reduce federal spending by eliminating contracts, some of the initiative&\#x27;s former architects are pursuing paid work as government contractors. Their transition raises questions about conflicts of interest and whether government-efficiency expertise is being turned into a business model. The move creates a potential revolving door between public-sector cost-cutting and private-sector procurement, making it easier for former officials to profit from systems they helped reshape. It also tests whether DOGE-style reforms can avoid incentives that make government contractors dependent on continued federal spending. The report describes individual cases rather than a new government program, and the available excerpt does not identify every contractor, contract, or ethics review. Federal procurement generally involves competitive processes, so former DOGE personnel would need to satisfy applicable contracting, conflict-of-interest, and disclosure rules.

rss · Wired · Dec 29, 11:00

**Background**: DOGE was a federal initiative launched during the second Trump administration to reduce government spending and bureaucratic inefficiency. One of its stated methods was canceling or reducing federal contracts, while federal procurement itself is a large mechanism through which agencies obtain goods and services from private companies.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Department_of_Government_Efficiency">Department of Government Efficiency - Wikipedia</a></li>
<li><a href="https://www.gsa.gov/sell-to-government/step-1-learn-about-government-contracting">Step 1: Learn about government contracting - GSA</a></li>
<li><a href="https://www.wired.com/story/he-worked-with-doge-now-hes-bidding-for-government-contracts/">A Former DOGE Operative Won a Federal Contract. | WIRED</a></li>

</ul>
</details>

**Tags**: `#government efficiency`, `#government contracts`, `#public policy`, `#procurement`, `#DOGE`

---

<a id="item-36"></a>
## [Big Oil Emerges as a Major Carbon Removal Buyer](https://www.wired.com/story/expired-tired-wired-carbon-removal-big-oil/) ⭐️ 6.0/10

As Big Tech reduces its carbon-removal purchases amid AI expansion and policy uncertainty, oil companies are emerging as major buyers of carbon dioxide removals. The shift gives direct-air-capture startups a new source of demand. The buyer shift could sustain and expand carbon-removal projects at a time when demand from technology companies is weakening. It also creates tension around fossil-fuel companies using captured carbon to support enhanced oil recovery, which may extend rather than reduce fossil-fuel production. Oil companies have used carbon dioxide to stimulate oil extraction for decades through enhanced oil recovery, or EOR. Direct-air-capture startups can supply atmospheric carbon dioxide as a new feedstock, although the excerpt does not provide purchase volumes, prices, or specific company commitments.

rss · Wired · Dec 28, 11:00

**Background**: Carbon removal refers to capturing carbon dioxide from the atmosphere and storing it durably, rather than merely preventing emissions at their source. Big Tech companies have previously purchased billions of dollars of carbon removal to offset their operational emissions and pursue climate goals. Direct-air-capture startups extract carbon dioxide directly from ambient air, while enhanced oil recovery uses carbon dioxide to help draw additional oil from underground reservoirs.

<details><summary>References</summary>
<ul>
<li><a href="https://www.wired.com/story/expired-tired-wired-carbon-removal-big-oil/">Carbon Removal ’s New Hero? Big Oil | WIRED</a></li>
<li><a href="https://www.semanticscholar.org/paper/How-are-oil-and-gas-firms-integrating-carbon-into-Lamb-Low/6da9359180651e574d7964913d6dcbfcb63f8c06">How are oil and gas firms integrating carbon dioxide removal into...</a></li>
<li><a href="https://www.britannica.com/technology/carbon-capture-and-storage">Carbon capture and storage (CCS) | Definition, Process... | Britannica</a></li>

</ul>
</details>

**Tags**: `#carbon-removal`, `#climate-tech`, `#Big Tech`, `#oil-industry`, `#carbon-capture`

---

<a id="item-37"></a>
## [How Smaller Processors Gain Power Without Higher Clock Speeds](https://dev.to/embeddskills_50e419edd868/why-are-modern-processors-becoming-smaller-but-more-powerful-54l1) ⭐️ 6.0/10

The explainer describes how modern processors improve through finer transistor structures, higher transistor budgets, chiplet packaging, and specialized accelerators rather than major clock-frequency increases. It also clarifies that process names such as 3 nm, 2 nm, 18A, and A14 are generation labels rather than direct measurements of transistor dimensions. This matters because it explains why newer processors can deliver higher throughput while clock speeds remain largely unchanged, primarily through parallelism, larger caches, and workload-specific acceleration. It also provides a more accurate basis for comparing chips than treating process-node numbers as literal nanometer measurements. Useful metrics include contacted gate pitch, minimum metal pitch, standard-cell height, and resulting logic or chip density; the cited TSMC N2 and Intel 18A figures are foundry projections or test-structure comparisons, not guarantees for every product. The content also uses NVIDIA&\#x27;s 80 billion transistors across 814 mm² in the H100 GH100 die to illustrate that average density includes SRAM, analog blocks, and wiring rather than representing pure logic density.

rss · Dev.to · Dec 29, 21:49

**Background**: Process scaling improves transistor switching behavior and packing density, allowing designers to spend additional device capacity on more CPU cores, cache, or dedicated accelerators. Chiplets address limits associated with very large monolithic dies by combining smaller, functionally specialized dies in one advanced package, where they operate as a single system. The article emphasizes that process-node naming has no industry-wide physical standard, so cross-foundry comparisons require examining actual design dimensions and measured product results.

<details><summary>References</summary>
<ul>
<li><a href="https://technav.ieee.org/topic/chiplets/">Chiplets | IEEE Technology Navigator</a></li>
<li><a href="https://hardwaretheory.net/posts/chipset-design-and-modularity/process-node-names-are-marketing">Process Node Names Are Marketing: What &#x27; 3 nm &#x27; Really Means</a></li>
<li><a href="https://rcrtech.com/semiconductor-news/tsmcs-2nm-node-ai-efficiency/">TSMC&#x27;s 2 nm node arrives, with efficiency as the AI payoff</a></li>

</ul>
</details>

**Tags**: `#semiconductors`, `#processor-architecture`, `#chip-manufacturing`, `#chiplets`, `#transistor-scaling`

---