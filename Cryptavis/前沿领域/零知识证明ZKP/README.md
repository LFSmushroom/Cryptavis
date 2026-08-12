# 零知识证明 (ZKP)

在不泄露秘密信息的情况下证明某陈述为真。

---

## 核心概念

- 交互式证明系统
- 非交互式零知识证明 (NIZK)
- 简洁非交互式知识论证 (SNARK)
- 可扩展透明知识论证 (STARK)
- Bulletproofs

## 主流方案

| 方案 | 特点 | 适用场景 |
|------|------|----------|
| Groth16 | 最小证明大小 | 区块链验证 |
| Plonk | 通用可信设置 | 通用电路 |
| STARK | 无可信设置 | 大规模计算 |
| Bulletproofs | 对数大小 | 范围证明 |
| Nova | 增量可验证计算 | 递归证明 |

## 应用

- 区块链隐私交易（Zcash, Tornado Cash）
- 可验证计算
- 隐私身份认证
- zk-Rollup（Layer 2 扩容）
- zkML（零知识机器学习）

## 资源索引

| 类型 | 资源 | 状态 |
|------|------|------|
| PPT | 待添加 | ⬜ |
| Code | 待添加 | ⬜ |
| Papers | 待添加 | ⬜ |

## 推荐阅读

- Goldwasser, Micali & Rackoff (1985). *The Knowledge Complexity of Interactive Proof Systems*
- [zkp.science](https://zkp.science/)
- [Awesome Zero-Knowledge Proofs](https://github.com/matter-labs/awesome-zero-knowledge-proofs)