# 随机数生成与密钥管理

密码学安全的根基。

---

## 随机数生成

### 真随机数生成器 (TRNG)

- 物理熵源（热噪声、振荡器抖动、量子效应）
- 熵估计与健康测试
- Intel RDRAND / RDSEED
- /dev/random vs /dev/urandom

### 伪随机数生成器 (PRNG)

- 基于哈希的 DRBG
- 基于 HMAC 的 DRBG
- 基于 AES-CTR 的 DRBG
- NIST SP 800-90A 标准
- 前向安全与后向安全

### 随机数在密码学中的重要性

- Nonce 唯一性
- 随机数重用攻击（Nonce Reuse）
- ECDSA 中 k 值安全
- 随机数与密钥生成

---

## 密钥管理

### 密钥生命周期

- 密钥生成
- 密钥分发
- 密钥存储
- 密钥轮换
- 密钥销毁

### 密钥管理系统 (KMS)

- 硬件安全模块 (HSM)
- 云 KMS (AWS KMS, Azure Key Vault, Google Cloud KMS)
- 密钥派生函数 (KDF: HKDF, PBKDF2, Argon2)
- 密钥封装机制 (KEM)
- 前向安全 (Forward Secrecy)
- 密钥恢复与托管

## 资源索引

| 类型 | 资源 | 状态 |
|------|------|------|
| PPT | 待添加 | ⬜ |
| Code | 待添加 | ⬜ |
| Papers | 待添加 | ⬜ |
| Courses | 待添加 | ⬜ |

## 推荐阅读

- NIST SP 800-90A/B/C — Random Bit Generators
- NIST SP 800-57 — Key Management
- Heninger et al. (2012). *Mining Your Ps and Qs*