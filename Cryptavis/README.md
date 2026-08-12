<p align="center">
  <img src="assets/banner.png" alt="Cryptavis Banner" width="100%" />
</p>

<p align="center">
  <img src="assets/logo.png" alt="Cryptavis Logo" width="180" />
</p>

<h1 align="center">Cryptavis</h1>

<p align="center">
  <strong>密码学知识体系 · 教学资源 · 可视化 · 前沿追踪 · 工程实践</strong>
</p>

<p align="center">
  <a href="https://github.com/yourname/Cryptavis/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-blue.svg" alt="License" /></a>
  <a href="#"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs Welcome" /></a>
  <a href="#"><img src="https://img.shields.io/badge/status-active-success.svg" alt="Status" /></a>
</p>

---

## 项目简介

**Cryptavis** 是一个系统化的密码学资源汇集项目，涵盖从古典密码到后量子密码的完整知识链条。项目整合了讲解 PPT、源码实现、课程讲义、经典/前沿论文，以及 AI 与密码学交叉领域的内容。

> 无论你是密码学初学者、研究生、工程师还是研究者，都能在这里找到有价值的参考。

---

## 目录结构

```
Cryptavis/
│
├── 01-密码学基础/              # 古典密码、Shannon理论、完善保密性
├── 02-现代密码学/              # 对称/非对称加密、哈希、MAC、数字签名
├── 03-密码工程/                # 安全实现、侧信道防御、TLS/SSH工程
├── 04-密码协议/                # 密钥交换、认证协议、安全信道
├── 05-密码分析学/              # 差分分析、线性分析、代数攻击
├── 06-抗量子密码/              # 基于格的密码学
├── 07-应用密码学/              # 物联网密码、云安全、移动安全
├── 08-信息论/                  # 熵、信道容量、信息论安全
├── 09-计算理论/                # 复杂度理论、可计算性、归约证明
├── 10-编码理论/                # 纠错码、代数编码、LDPC/Turbo码
├── 11-区块链原理与技术/         # 共识机制、智能合约、密码经济
│
├── 前沿领域/
│   ├── 后量子密码/              # 格密码、哈希基、码基密码
│   ├── 同态加密/                # FHE、密文计算、隐私计算
│   ├── 安全多方计算MPC/         # 秘密共享、混淆电路、PSI
│   ├── 零知识证明ZKP/           # zk-SNARK、zk-STARK、区块链应用
│   ├── 量子密码与量子信息/      # QKD、量子通信、量子计算基础
│   ├── 隐私增强技术PETs/        # PETs全景
│   ├── 侧信道攻击与防御/        # 时序、功耗、电磁、缓存攻击
│   ├── 可验证计算与SNARKs/      # 可验证延迟函数、递归证明
│   └── 差分隐私/                # DP基础、局部/全局差分隐私
│
├── AI+Crypto/                   # AI+密码学交叉领域
├── 椭圆曲线密码学/              # ECC、配对密码学
├── 数字签名与认证/              # 高级签名方案
├── 密码学标准与规范/            # NIST、ISO、国密标准
├── 随机数生成与密钥管理/        # TRNG/PRNG、KMS
└── assets/                      # 图片、Logo等静态资源
```

---

## 内容矩阵

每个模块目录下包含以下资源类型：

| 类型 | 说明 |
|------|------|
| **PPT/** | 讲解课件，适合教学与自学 |
| **Code/** | 可运行的源码实现（Python / Rust / Go / SageMath） |
| **Papers/** | 经典论文与前沿文献（含导读笔记） |
| **Courses/** | 课程大纲、讲义、习题 |

---

## 知识图谱

```
密码学基础 ──→ 现代密码学 ──→ 密码工程 / 密码协议
     │               │
     ├── 信息论 ─────┤
     ├── 计算理论 ───┤
     └── 编码理论 ───┘
                     │
          ┌──────────┼──────────┐
          ↓          ↓          ↓
      密码分析学  抗量子密码  应用密码学
          │          │          │
          └──────────┼──────────┘
                     ↓
              前沿领域
        ┌──────┼──────┐
        ↓      ↓      ↓
     后量子  同态加密  MPC
     密码
        │      │      │
        └──────┼──────┘
               ↓
       ZKP / PETs / 量子密码
```

---

## 快速开始

### 克隆仓库
```bash
git clone https://github.com/yourname/Cryptavis.git
cd Cryptavis
```

### 浏览内容
每个模块目录下都有独立的 `README.md`，描述了该模块的内容范围、推荐学习路径和资源索引。

### 贡献指南
欢迎贡献 PPT、代码、论文导读或课程材料。请参考：
1. 在对应模块目录下提交内容
2. 更新该模块的 `README.md` 索引
3. 提交 PR 并附上简要说明

---

## 学习路线建议

### 入门路线
1. [01-密码学基础](01-密码学基础/) → 2. [02-现代密码学](02-现代密码学/) → 3. [07-应用密码学](07-应用密码学/)

### 理论深入路线
1. [08-信息论](08-信息论/) → 2. [09-计算理论](09-计算理论/) → 3. [05-密码分析学](05-密码分析学/)

### 工程实践路线
1. [03-密码工程](03-密码工程/) → 2. [04-密码协议](04-密码协议/) → 3. [11-区块链原理与技术](11-区块链原理与技术/)

### 前沿研究路线
1. [06-抗量子密码](06-抗量子密码/) → 2. [前沿领域/后量子密码](前沿领域/后量子密码/) → 3. [前沿领域/同态加密](前沿领域/同态加密/) → 4. [前沿领域/零知识证明ZKP](前沿领域/零知识证明ZKP/)

---

## 推荐资源

- **经典教材**: *Introduction to Modern Cryptography* (Katz & Lindell)
- **在线课程**: Dan Boneh's Crypto I & II (Stanford / Coursera)
- **标准**: NIST FIPS 140-3, ISO/IEC 18033, 国密 SM 系列
- **竞赛**: NIST PQC Standardization, ZKProof Workshop, Crypto CTF

---

## 许可证

本项目采用 [Apache License 2.0](LICENSE)。各子目录中的论文、课件版权归原作者所有。

---

<p align="center">
  <sub>Made with ❤️ for the cryptography community</sub>
</p>