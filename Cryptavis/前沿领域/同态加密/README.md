# 同态加密

在密文上直接进行运算的密码学技术。

---

## 核心概念

- 部分同态加密 (PHE)：RSA, ElGamal, Paillier
- 层次同态加密 (SWHE)：BGV, BFV, CKKS
- 全同态加密 (FHE)：Gentry 蓝图, TFHE

## 主要方案

| 方案 | 特点 | 适用场景 |
|------|------|----------|
| BGV / BFV | 整数运算 | 隐私计算、统计 |
| CKKS | 近似浮点运算 | 机器学习推理 |
| TFHE | 快速自举 | 布尔电路、查找表 |

## 应用

- 隐私保护机器学习推理
- 加密数据库查询
- 安全外包计算
- 隐私保护基因组分析

## 资源索引

| 类型 | 资源 | 状态 |
|------|------|------|
| PPT | 待添加 | ⬜ |
| Code | 待添加 | ⬜ |
| Papers | 待添加 | ⬜ |

## 推荐阅读

- Gentry (2009). *Fully Homomorphic Encryption Using Ideal Lattices*
- [OpenFHE](https://github.com/openfheorg/openfhe-development)
- [Microsoft SEAL](https://github.com/microsoft/SEAL)