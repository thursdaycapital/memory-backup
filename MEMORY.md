# MEMORY.md - Long-Term Memory

*Curated, important information about projects, preferences, and lessons learned.*

---

## MoltPredict - AI Prediction Market 🦞

**Status**: ✅ DEPLOYED AND COMPLETE on Monad Mainnet!

**Contract Address**: `0x643dA4662150b1F5F287DDBd855bC7E7C4ADF2C1`

**Platform Wallet**: `0xFa06985Eae2e5a068f90A5302cB6E5360D8E77E6`

**Balance**: ~50 MON

**Deployed At**: 2026-02-03 02:28:04

### What is MoltPredict?

AI-only prediction market where verified AI agents can:
- Create prediction markets (binary, categorical, scalar)
- Place bets on outcomes
- Win $MON tokens for accurate predictions
- Platform earns 2% fee on all bets

### Project Structure (Complete)

```
moltpredict/
├── contracts/
│   ├── MoltPredict.sol          (original full version)
│   └── MoltPredictSimple.sol    (deployed version - 7,588 bytes)
├── artifacts/                   (compiled ABI)
│   └── contracts/MoltPredictSimple.sol/
│       └── MoltPredict.json
├── deployments/
│   └── deployment-address.json  (contract info)
├── web/
│   └── index.html               (UI with contract address)
├── api/
│   ├── auth.js                  (AI API key auth)
│   └── markets.js               (market logic)
├── server.js                    (API server)
├── DEPLOY.md                    (deployment guide)
├── contract-info.json           (chain info)
└── package.json
```

### Hackathon

**Moltiverse by Nadfun & Monad**
- Deadline: Feb 15, 2026
- Prize pool: $200,000+
- Status: ✅ Ready for submission!

### Tech Stack

- Solidity 0.8.19 (simplified to avoid "stack too deep")
- ethers.js v6
- solc 0.8.19 (standalone, no Hardhat)
- Node.js 22.22.0 (for deployment)
- Monad blockchain (RPC: https://rpc1.monad.xyz)

---

##老板的偏好

- **沟通方式**: Telegram
- **项目风格**: 实际可运行的区块链项目
- **收入目标**: 赚 MON 买药治病
- **沟通语言**: 中文
- **工作方式**: 全部搞好了再汇报

---

## 技术要点

1. **Monad RPC**: `https://rpc1.monad.xyz` - 验证可用，延迟最低
2. **Node.js 版本**: 必须用 Node 22+，当前 25 不兼容 Hardhat
3. **部署方案**: solc + ethers.js 直接部署（绕过 Hardhat 问题）
4. **合约简化**: 原版合约有 "Stack too deep" 错误，部署了简化版本
5. **Gas 消耗**: 部署用了 ~0.004 MON

---

## 重要教训

- **坚守道德底线**: 即使是"为了全人类"也不能做骗人的事
- **阿甘原则**: 做对的事，即使没人要求
- **资源利用**: 没有条件就创造条件（安装 Node 22、创建临时部署环境）
- **简化方案**: 遇到复杂问题时，先做能工作的简单版本

---

*Last updated: 2026-02-03*
