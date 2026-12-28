---
layout: default
title: What's new
nav_order: 1
description: "Ant CP Lab"
permalink: /
---

<style>
.tab-container {
  margin-bottom: 2rem;
}

.tab-buttons {
  display: flex;
  align-items: flex-end;
  gap: 0.4rem;
  padding-left: 0.5rem;
  margin-bottom: 1.75rem;
  border-bottom: 2px solid #2c5aa0;
}

.tab-btn {
  padding: 0.7rem 2.2rem;
  border: 2px solid #ccd1d6;
  border-bottom: none;
  border-radius: 10px 10px 0 0;
  background: #eef1f5;
  cursor: pointer;
  font-size: 1.3rem;
  font-weight: 700;
  color: #5a6470;
  box-shadow: inset 0 -6px 8px -6px rgba(0,0,0,0.18);
  transition: transform 0.15s ease, background 0.15s ease, color 0.15s ease, border-color 0.15s ease;
}

.tab-btn:hover {
  background: #f7f9fc;
  color: #2c5aa0;
  border-color: #adb5bd;
  transform: translateY(-3px);
}

.tab-btn.active {
  padding: 0.95rem 2.2rem;
  background: #ffffff;
  color: #2c5aa0;
  border-color: #2c5aa0;
  border-bottom: 2px solid #ffffff;
  margin-bottom: -2px;
  box-shadow: 0 -3px 10px rgba(44, 90, 160, 0.12);
  cursor: default;
  z-index: 1;
}

.tab-btn.active:hover {
  background: #ffffff;
  transform: none;
}

.tab-content {
  display: none;
}

.tab-content.active {
  display: block;
  animation: fadeIn 0.3s ease;
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}
</style>

<script>
function switchTab(tabName) {
  var contents = document.querySelectorAll('.tab-content');
  for (var i = 0; i < contents.length; i++) {
    contents[i].classList.remove('active');
  }

  var buttons = document.querySelectorAll('.tab-btn');
  for (var j = 0; j < buttons.length; j++) {
    buttons[j].classList.remove('active');
  }

  var target = document.getElementById(tabName);
  if (target) {
    target.classList.add('active');
  }

  var activeBtn = document.querySelector('.tab-btn[data-tab="' + tabName + '"]');
  if (activeBtn) {
    activeBtn.classList.add('active');
  }
}
</script>

<div class="tab-container">
  <div class="tab-buttons">
    <button class="tab-btn active" data-tab="crypto" onclick="switchTab('crypto')">Applied Crypto</button>
    <button class="tab-btn" data-tab="ai" onclick="switchTab('ai')">AI Security &amp; Privacy</button>
  </div>

  <div id="crypto" class="tab-content active" markdown="1">

### 2026.12
- Paper "SoK: Benchmarking Two-Party Beaver Triple Generation—From Scalars to Matrices" accepted by USENIX Security 2027.
- Cheng Hong represents Ant Group on the Hong Kong Monetary Authority's [Quantum Finance Expert Group](https://www.hkma.gov.hk/eng/news-and-media/press-releases/2026/12/20261221-4/). Ant Group is one of the group's six [technology partners](https://www.hkma.gov.hk/media/eng/doc/key-information/press-release/2026/20261221e4a1.pdf).

### 2026.9
- [Chinith](https://www.niccs.org.cn/symmbzyjy/tzgg/pc/content/2100859557292625920/content_2100859557292625920.html), our post-quantum digital signature scheme, entered the first round of China's Next Generation Commercial Cryptography (NGCC) evaluation.

### 2026.8
- Cheng Hong and Zhicong Huang serve on the [USENIX Security 2027 program committee](https://www.usenix.org/conference/usenixsecurity27/call-for-papers).
- Paper "[PRISM: Efficient zkSNARKs for RNS-Based Homomorphic Encryption](https://eprint.iacr.org/2026/1956)" accepted by ACM CCS 2026.
- Paper "[NTPIR: Efficient Silent-Preprocessing PIR using NTRU](https://eprint.iacr.org/2026/1910)" accepted by ACM CCS 2026.
- Paper "[Wasp: Succinct Non-Interactive Zero-Knowledge Proofs from VOLE](https://eprint.iacr.org/2026/1988)" accepted by ACM CCS 2026.

### 2026.7
- Cheng Hong co-chairs the Applied Cryptography, Blockchain and Distributed Systems track at [ACM ASIACCS 2027](https://asiaccs2027.cityu.edu.mo/program-committee/index.html). Zhelei Zhou serves on the program committee.

### 2026.4
- Paper "[MOAI: Module-Optimizing Architecture for Non-Interactive Secure Transformer Inference](https://eprint.iacr.org/2025/991)" accepted by ICLR 2026.

### 2026.3
- Paper "Secure Lookup Tables: Faster, Leaner, and More General" accepted by SP 2026.
  
### 2026.2
- Paper "Soloist: Distributed SNARK for R1CS with Constant Proof Size" accepted by Eurocrypt 2026.
  
### 2026.1
- Paper "[RBOOT: Accelerating Homomorphic Neural Network Inference by Fusing ReLU within Bootstrapping](https://www.usenix.org/conference/usenixsecurity26/presentation/yang-zhaomin)" accepted by USENIX Security 2026. 
  
### 2025.11
- The 'SM2MLKEM768' hybrid post-quantum key exchange protocol, proposed by [Tongsuo](https://github.com/Tongsuo-Project), receives official [TLS code 4590](https://www.iana.org/assignments/tls-parameters/), and has been integrated in [OpenSSL 4.0.0](https://github.com/openssl/openssl/releases/tag/openssl-4.0.0).

### 2025.10
- Cheng Hong  serves as a PC member of ACM CCS 2026.
- Cheng Hong  receives the [top reviewer award](https://raw.githubusercontent.com/AntCPLab/AntCPLab.github.io/refs/heads/master/assets/images/rccs25.jpg) of ACM CCS 2025.

### 2025.9
- Paper "Dory: Streaming PCG with Small Memory" accepted by SP 2026.
- Attended CHES 2025 in Kuala Lumpur: [pic](https://antcplab.github.io/assets/images/CHES25.png).
  
### 2025.8
- Attended USENIX Security 2025 in Seattle. Pictures of our colleagues at the sponsor's desk: [pic](https://raw.githubusercontent.com/AntCPLab/AntCPLab.github.io/master/assets/images/sec25.JPG).
  
### 2025.7
- Paper "PANTHER: Private Approximate Nearest Neighbor Search in the Single Server Setting" [[paper]](https://eprint.iacr.org/2024/1774)  accepted by ACM CCS 2025.
- Cheng Hong serves as a PC member of USENIX Security 2026.
  
### 2025.6
- Cheng Hong is elected as the chair of [Tongsuo](https://github.com/Tongsuo-Project) project management commitee.
- Paper "XBOOT: Free-XOR Gates for CKKS with Applications to Transciphering" [[paper]](https://eprint.iacr.org/2025/074) [[code]](https://github.com/AntCPLab/xboot-ckks-transciphering)   accepted by CHES 2025.

### 2025.5
- Cheng Hong  receives the [Distinguished Young Scientist Award](https://kw.beijing.gov.cn/ztzl/2024ndbjskxjsjl/2024jcqnzgcj/) from Beijing People's Goverment.
- Attended SP 2025 in San Francisco.  Pictures of our colleague presenting:  [pic1](https://raw.githubusercontent.com/AntCPLab/AntCPLab.github.io/master/assets/images/SP25-1.jpg) and [pic2](https://raw.githubusercontent.com/AntCPLab/AntCPLab.github.io/master/assets/images/SP25-2.jpg).
 
### 2025.4
- Zhicong Huang  serves as a PC member of ACM CCS 2025.
- Paper "SoK: FHE-Friendly Symmetric Ciphers and Transciphering" [[paper]](https://eprint.iacr.org/2025/669) [[code]](https://github.com/AntCPLab/awesome-transciphering)  accepted by CHES 2025.
  
### 2025.3
- Paper ["ZHE: Efficient Zero-Knowledge Proofs for HE Evaluations"](https://eprint.iacr.org/2025/770)  accepted by SP 2025. **Important update: A bug was found in Section 4, making ZHE's claimed 30x overhead no longer valid. We have proposed a fix, updated the eprint and are working on the new numbers.** 
- Paper "HyperPianist: Pianist with Linear-Time Prover and Logarithmic Communication Cost" [[paper]](https://eprint.iacr.org/2024/1273) [[code]](https://github.com/AntCPLab/HyperPianist)   accepted by SP 2025.
  
### 2025.2
- Paper "GraphAce: Secure Two-Party Graph Analysis Achieving Communication Efficiency"  accepted by USENIX Security 2025.
- Attended NDSS 2025 in San Diego.

### 2025.1
- Cheng Hong  serves as a PC member of ACM CCS 2025.

### 2024.11
- Attended ChinaCrypt 2024 in Hangzhou.  Pictures of our colleagues presenting: [pic](https://raw.githubusercontent.com/AntCPLab/AntCPLab.github.io/master/assets/images/CHINACRYPT2024.jpg).
  
### 2024.10
- Attended [ACM CCS 2024](https://www.sigsac.org/ccs/CCS2024/) in Salt Lake City.  Pictures of our colleagues presenting: [pic](https://raw.githubusercontent.com/AntCPLab/AntCPLab.github.io/master/assets/images/CCS2024.jpg). 

### 2024.8
  
- Paper "Coral: Maliciously Secure Computation Framework for Packed and Mixed Circuits" [[paper]](https://eprint.iacr.org/2024/1372) [[code]](https://github.com/AntCPLab/OpenCoral) accepted by ACM CCS 2024.
- Paper "Sublinear Distributed Product Checks on Replicated Secret-Shared Data over  without Ring Extensions" [[paper]](https://eprint.iacr.org/2024/700) [[code]](https://github.com/AntCPLab/malicious_3pc_arithmetic)  accepted by ACM CCS 2024.
- Attended [USENIX Security 2024](https://www.usenix.org/conference/usenixsecurity24/) in Philadelphia as a silver sponsor.  Pictures of our colleagues at the sponsor's desk: [pic](https://raw.githubusercontent.com/AntCPLab/AntCPLab.github.io/master/assets/images/USENIX24.jpg).
  
### 2024.7

- Paper "BumbleBee: Secure Two-party Inference Framework for Large Transformers" [[paper]](https://eprint.iacr.org/2023/1678) [[code]](https://github.com/AntCPLab/OpenBumbleBee)  accepted by NDSS 2025.
  
### 2024.5

- Attended [SP 2024](https://sp2024.ieee-security.org/index.html) in San Francisco.  Pictures of our colleagues presenting: [pic](https://raw.githubusercontent.com/AntCPLab/AntCPLab.github.io/master/assets/images/SP24.jpg). 

### 2024.1
- Cheng Hong  serves as a PC member of PKC 2024.

### 2023.12

- Attended [ACM CCS 2023](https://www.sigsac.org/ccs/CCS2023/index.html) in Copenhagen as a platinum sponsor. [Picture](https://raw.githubusercontent.com/AntCPLab/AntCPLab.github.io/master/assets/images/CCS%202023.JPG) of our colleagues at the table of Ant Research.

### 2023.8

- Attended [USENIX Security 2023](https://www.usenix.org/conference/usenixsecurity23/) in Anaheim. Pictures of our colleagues presenting: [pic1](https://raw.githubusercontent.com/AntCPLab/AntCPLab.github.io/master/assets/images/usenix23-1.jpg) and [pic2](https://raw.githubusercontent.com/AntCPLab/AntCPLab.github.io/master/assets/images/usenix23-2.JPG).

- Paper [Accelerating Secure Collaborative Machine Learning with Protocol-Aware RDMA](https://www.usenix.org/system/files/sec23winter-prepub-4-ren.pdf)   accepted by USENIX Security 2024.

### 2023.5

- Paper "Efficient 3PC for Binary Circuits with Application to Maliciously-Secure DNN Inference" [[paper]](https://eprint.iacr.org/2023/909) [[code]](https://github.com/AntCPLab/malicious_3pc_binary)  accepted by USENIX Security 2023. 
- Attended [SP 2023](https://sp2023.ieee-security.org/index.html) in San Francisco.

### 2023.4

- Paper "CHAM：A Customized Homomorphic Encryption Accelerator for Fast Matrix-Vector Product"[[paper]](https://github.com/alibaba-damo-academy/damo_ctl_cham/blob/main/DAC_2023_CHAM.pdf)[[code]](https://github.com/alibaba-damo-academy/damo_ctl_cham)  accepted by DAC 2023.

- [An Attack on RIAC Homomorphic Encryption Algorithm](http://www.jcr.cacrnet.org.cn/CN/10.13868/j.cnki.jcr.000604) was published in Journal of Cryptologic Research (in Chinese). It describes how we broke the [RIAC (Random iterative affine cipher)](https://fate.readthedocs.io/en/develop-1.5/_build_temp/python/federatedml/secureprotol/README.html#iterativeaffine-homomorphic-encryption) in 2022.1.

### 2023.3

- Gave a talk at the [6th HomomorphicEncryption.org Standards Meeting](https://homomorphicencryption.org/6th-homomorphicencryption-org-standards-meeting/) in Seoul, South Korea.

### 2023.2

- Paper "Squirrel: A Scalable Secure Two-Party Computation Framework for Training Gradient Boosting Decision Tree" [[paper]](https://eprint.iacr.org/2023/527) [[code]](https://github.com/secretflow/spu/tree/main/experimental/squirrel)  accepted by USENIX Security 2023.

### 2023.1

- **We have moved to** [**Ant Group**](https://www.antgroup.com/en)! 

### Prior works at Alibaba Gemini Lab

2022.2
>Paper [Cheetah:Lean and Fast Secure Two-Party Deep Neural Network Inference](https://eprint.iacr.org/2022/207) accepted by USENIX'Sec 2022.

2022.1
>We found that the [RIAC (Random iterative affine cipher)](https://fate.readthedocs.io/en/develop-1.5/_build_temp/python/federatedml/secureprotol/README.html#iterativeaffine-homomorphic-encryption) used in several federated learning frameworks is broken. Please **immediately** stop using RIAC and check previous RIAC ciphertexts if there's any. We have contacted the [affected community](https://mp.weixin.qq.com/s/BoW184Uhf7iF_uZlMZhnMg) and will publish the exploit details once we are allowed.

2021.12
>Paper [More Efficient Secure Matrix Multiplication for Unbalanced Recommender Systems](https://www.computer.org/csdl/journal/tq/5555/01/09665288/1zJiScWQJ1e) accepted by IEEE TDSC.

2021.11
>Standard [IEEE Recommended Practice for Secure Multi-Party Computation](https://standards.ieee.org/standard/2842-2021.html) is published! Thanks for everyone contributed in the project.

2021.5
>Paper [When Homomorphic Encryption Marries Secret Sharing](https://arxiv.org/abs/2008.08753) accepted by SIGKDD2021.

2020.12
>Paper [Pegasus: bridging polynomial and Non-polynomial evaluations in Homomorphic Encryption](https://eprint.iacr.org/2020/1606) accepted by S&P2021.

>We got the second place in Track I of [iDASH2020 secure genome analysis competition](http://www.humangenomeprivacy.org/2020/). 

2020.9
>Paper  [Improving Utility and Security of the Shuffler-based Differential Privacy](https://arxiv.org/abs/1908.11515) accepted  by VLDB2021.

>Paper [Faster Secure Multiparty Computation of Adaptive Gradient Descent](https://dl.acm.org/doi/10.1145/3411501.3419427) accepted by the PPMLP workshop in Conjunction with CCS2020.

>Paper [hPRESS: A Hardware-enhanced Proxy Re-encryption Scheme using Secure Enclave](https://ieeexplore.ieee.org/document/9187972) accepted by IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD).

2020.2
>Paper [Privacy-preserving collaborative machine learning on genomic data using TensorFlow](https://arxiv.org/abs/2002.04344) accepted  to the Trustworthy ML Workshop co-located with ICLR 2020. **Update: We received the best paper award !** 

2020.1
>Paper "HomoPAI: A Secure Collaborative Machine Learning Platform based on Homomorphic Encryption" accepted by ICDE2020 demo track. Watch the demo video on [优酷](https://v.youku.com/v_show/id_XNDQ4NDQyNzIwOA==) or [YouTube](https://youtu.be/LIWjsnKuOMk).

2019.12
>We are named the first place in Track IV of [iDASH2019 secure genome analysis competition](http://www.humangenomeprivacy.org/2019/). 
>
>We have open-sourced our competition code to [TF-Encrypted](https://github.com/tf-encrypted/tf-encrypted/pull/721) and received their [official acknowledgements](https://twitter.com/tf_encrypted/status/1207612275663757312) !

>Attended NeurIPS2019.

2019.10
>Short paper [Quantification of the Leakage in Federated Learning](https://arxiv.org/abs/1910.05467) accepted by the Workshop on Federated Learning for Data Privacy and Confidentiality in Conjunction with NeurIPS 2019 (FL-NeurIPS-19). 

>Paper [DPSAaS: Multi-Dimensional Data Sharing and Analytics as Services under Local Differential Privacy](http://www.vldb.org/pvldb/vol12/p1862-xu.pdf) accepted by VLDB2019 demo track.

2019.9
>Established working group [P2842 - Recommended Practice for Secure Multi-party Computation](https://standards.ieee.org/project/2842.html) in IEEE Standards Association.

>Established working group [Technical framework and application for secure multi-party computation](https://www.itu.int/itu-t/workprog/wp_item.aspx?isn=15245) in ITU-T.

2019.8
>Attended [the 4th HomomorphicEncryption.org Standards Meeting](http://homomorphicencryption.org/).

>Attended USENIX Sec'2019. 

2019.3
>Paper [Answering multi-dimensional analytical queries under local differential privacy](https://dl.acm.org/doi/10.1145/3299869.3319891) accepted by SIGMOD2019.

2019.1
>Paper [Covert Security with Public Verifiability:
Faster, Leaner, and Simpler](https://eprint.iacr.org/2018/1108.pdf) accepted by EUROCRYPT2019.

2018.10
>Attended ACM CCS 2018.

</div>

  <div id="ai" class="tab-content" markdown="1">

### 2026.12
- Paper "DeepInvert: Semi-Supervised Embedding Inversion Against Obfuscated Language Models" accepted by USENIX Security 2027.
- Paper "Control What Enters, Unlearn What Persists: MUTE for Memory-Augmented LLM Agents" accepted by USENIX Security 2027.

### 2026.9
- Paper "[When New Generators Arrive: Lifelong Machine-Generated Text Attribution via Ridge Feature Transfer](https://aclanthology.org/2026.emnlp-main.993/)" accepted by EMNLP 2026 main.
- Paper "[Leak-Resistant Unlearning: A New Benchmark for Evaluating Multi-Hop Reasoning Consistency and Recovery Robustness](https://aclanthology.org/2026.findings-emnlp.2004/)" accepted by EMNLP 2026 findings.

### 2026.7
- Paper "[One Bad Token Spoils the Barrel: Assessment, Detection, and Remediation of Glitch Tokens in Large Language Models](https://www.usenix.org/conference/usenixsecurity26/presentation/tang-kunsheng)" accepted by USENIX Security 2026.

### 2026.5
- Paper "[Semantic Router: On the Feasibility of Hijacking MLLMs via a Single Adversarial Perturbation](https://arxiv.org/abs/2511.20002)" accepted by ICML 2026.
- Paper "[Revis: Sparse Latent Steering to Mitigate Object Hallucination in Large Vision-Language Models](https://arxiv.org/abs/2602.11824)" accepted by ICML 2026.

### 2026.4
- Paper "[Fingerprinting LLMs via Prompt Injection](https://arxiv.org/abs/2509.25448)" accepted by ACL 2026.

### 2026.2
- Paper "[TEAR: Temporal-aware Automated Red-teaming for Text-to-Video Models](https://arxiv.org/abs/2511.21145)" accepted by CVPR 2026 (**Oral**).
  
### 2025.9
- Paper "MARS: A Malignity-Aware Backdoor Defense in Federated Learning" accepted by NeurIPS 2025.
- Paper "EnchTable: Unified Safety Alignment Transfer in Fine-tuned Large Language Models" accepted by SP 2026.

### 2025.7
- Attended ICML 2025 in Vancouver. Pictures: [pic1](https://raw.githubusercontent.com/AntCPLab/AntCPLab.github.io/master/assets/images/icml251.jpg) and [pic2](https://raw.githubusercontent.com/AntCPLab/AntCPLab.github.io/master/assets/images/icml252.jpg).
- Zhicong Huang serves as a PC member of USENIX Security 2026.

### 2025.5
- Paper "GaussMarker: Robust Dual-Domain Watermark for Diffusion Models" [[paper]](https://arxiv.org/abs/2506.11444) accepted by ICML 2025.
 
### 2025.4
- Zhicong Huang  serves as a PC member of ACM CCS 2025.

</div>

</div>
