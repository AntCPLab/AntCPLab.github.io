---
layout: default
title: About us
nav_order: 2
description: "Ant CP Lab’s research in cryptography, secure computation, zero-knowledge proofs and AI privacy."
---

<style>
#main-content{color:#424653;font-size:16px;line-height:1.55}
#main-content h1{margin:0 0 13px;letter-spacing:-.9px;font-weight:500;color:#202536}
#main-content h2{margin:29px 0 12px;font-size:23px;font-weight:550;letter-spacing:-.5px;color:#202536}
#main-content p{margin:0 0 12px}
#main-content .numbers{display:grid;grid-template-columns:1fr 1.48fr;gap:16px;background:#f4f7fd;border-left:3px solid #2367ce;padding:18px 19px;margin-top:22px}
.numbers div{display:flex;align-items:center;gap:13px;font-size:14px;line-height:1.4}
.numbers div+div{border-left:1px solid #ced9ed;padding-left:21px}
.numbers b{font-size:34px;letter-spacing:-1px;font-weight:600;color:#1856b5}
#main-content .line{display:grid;grid-template-columns:36% 1fr;gap:15px;border-top:1px solid #e4e7ed;padding:14px 0;line-height:1.42;font-size:15px}
#main-content .line strong{color:#272e41;font-weight:600}
#main-content .line a,#main-content p a{color:#155bc3;text-decoration:none}
.examples{display:block;margin-top:5px;font-size:14px;word-spacing:2px}
#main-content footer p{font-size:12px}
#main-content hr{margin:24px 0 15px}
@media (max-width: 640px) {
  #main-content .numbers, #main-content .line {grid-template-columns:1fr;gap:8px}
  #main-content .numbers div+div {border:0;border-top:1px solid #ced9ed;padding:8px 0 0}
  #main-content .numbers b {min-width:45px}
}
.numbers small {font-size:12px;color:#44526a}
</style>

<h1>About Ant CP Lab</h1>
<p><strong>Ant Cryptography &amp; Privacy Lab</strong> is part of <a href="https://www.antresearch.com/">Ant Research</a> at Ant Group. Ant CP Lab was established in 2023. We design cryptographic protocols, build open-source software and work with standards bodies to bring our research into everyday use.</p>
<!-- 2023–2026 snapshot: 34 acceptances announced on the homepage plus PRIMUS. 9 USENIX Security + 6 CCS + 5 S&P + 1 NDSS + 1 EUROCRYPT + 1 ASIACRYPT. Soloist is already in the 34. -->
<div class="numbers"><div><b>35</b><span>Conference papers accepted in 2023–2026</span></div><div><b>23</b><span>Papers at top security and cryptography venues<br><small>IEEE S&amp;P, USENIX Security, ACM CCS, NDSS, CRYPTO, EUROCRYPT &amp; ASIACRYPT</small></span></div></div>
<h2>Research highlights</h2>
<div class="line"><strong>Post-quantum cryptography</strong><div>How can we add post-quantum protection to the protocols people already use?<span class="examples"><a href="https://www.niccs.org.cn/symmbzyjy/tzgg/pc/content/2100859557292625920/content_2100859557292625920.html">Chinith</a> · <a href="/docs/blog/4590/">SM2MLKEM768</a> · <a href="https://github.com/Tongsuo-Project/Tongsuo">Tongsuo</a></span></div></div>
<div class="line"><strong>Secure computation &amp; homomorphic encryption</strong><div>How can we search private data and run AI models without exposing the inputs?<span class="examples"><a href="https://github.com/AntCPLab/OpenBumbleBee">BumbleBee</a> · <a href="https://github.com/AntCPLab/OpenCoral">Coral</a> · <a href="https://github.com/AntCPLab/OpenPanther">Panther</a> · <a href="https://dblp.org/rec/conf/asiacrypt/ShiPLHZ26">PRIMUS (ASIACRYPT 2026)</a> · <a href="https://github.com/AntCPLab/xboot-ckks-transciphering">XBOOT</a></span></div></div>
<div class="line"><strong>Zero-knowledge proofs</strong><div>How can we prove that a computation is correct without revealing its private inputs?<span class="examples"><a href="https://github.com/AntCPLab/HyperPianist">HyperPianist</a> · <a href="https://dblp.org/rec/conf/eurocrypt/LiZLZHL26">Soloist (EUROCRYPT 2026)</a> · <a href="https://eprint.iacr.org/2026/1956">PRISM</a> · <a href="https://eprint.iacr.org/2026/1988">Wasp</a></span></div></div>
<div class="line"><strong>AI security &amp; privacy</strong><div>What can language models reveal about their users, and how can we make them forget sensitive information?<span class="examples">DeepInvert · MUTE · <a href="https://aclanthology.org/2026.findings-emnlp.2004/">Leak-Resistant Unlearning</a></span></div></div>
<h2>From research to impact</h2>
<p><strong>Internet standards.</strong> Our researchers co-authored the <a href="https://datatracker.ietf.org/doc/draft-yang-tls-hybrid-sm2-mlkem/">IETF draft</a> combining SM2 and ML-KEM for TLS 1.3. The Tongsuo community implemented the design, and IANA assigned it <a href="https://www.iana.org/assignments/tls-parameters/#tls-parameters-8">TLS group 4590</a>.</p>
<p><strong>Post-quantum signatures.</strong> Our signature scheme <a href="https://www.niccs.org.cn/symmbzyjy/tzgg/pc/content/2100859557292625920/content_2100859557292625920.html">Chinith</a> entered the first round of China’s Next Generation Commercial Cryptography (NGCC) evaluation.</p>
<p><strong>Financial infrastructure.</strong> Cheng Hong represents Ant Group on the Hong Kong Monetary Authority’s <a href="https://www.hkma.gov.hk/eng/news-and-media/press-releases/2026/12/20261221-4/">Quantum Finance Expert Group</a>.</p>
<h2>Our history</h2>
<p>Our team traces its roots to Alibaba Gemini Lab. Today, we continue that work at Ant Group, bringing together researchers and engineers in cryptography, privacy and AI security.</p>
<h2>Work with us</h2>
<p>We welcome research interns, visiting scholars and academic collaborators. <a href="/docs/hiring/">Get in touch →</a></p>
