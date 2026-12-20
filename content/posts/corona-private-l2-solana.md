---
title: "介绍 Corona：Solana 上首个完全私密的 L2"
date: 2026-11-22T12:00:00+08:00
draft: false
description: "Corona 是 Solana 上首个完全私密的 L2，由 Helius Privacy Rings 提供支持：区块公开可验证，余额、金额与交易双方默认私密。"
tags: ["Corona", "Solana", "L2", "隐私"]
categories: ["区块链"]
---

今天我们正式介绍 Corona。

Corona 是 Solana 上的 L2，由 Helius Privacy Rings 提供支持。它拥有真正的区块，并结算在 Solana 上。你可以持有、支付、交易和发币，而没有任何人能看到你的资金。

<!--more-->

**我们为什么做它**

Solana 快速、便宜且开放。但"开放"也意味着每个钱包都是一本公开日记。任何人都能看到你持有什么、付钱给谁、买了什么、什么时候卖出。跟单者会盯上你的钱包，机器人会抢在你前面交易。当你发行一个币时，全世界都在盯着 dev 钱包。

Privacy Rings 给了 Solana 一个私密金库。我们想在它之上构建一整条链——一条拥有自己的区块、自己的 launchpad 和自己的支付系统的链，在这条链上，隐私是默认选项。

于是我们做了 Corona。

![Image](https://pbs.twimg.com/media/HXs5KtDXEAAlEjt?format=jpg&name=large)

**Corona 是什么**

Corona 是一条完整的链。它不会用"一个网站加一个数据库"来假装自己是 L2。

每一笔交易都由你自己的 Solana 钱包签名。交易被排序进区块，每个区块都有高度、父哈希、交易根，以及一个承诺了整条链完整状态的 state root。

Corona 会把这些区块的收据写入它在 Solana 上的结算程序。每份收据包含区块区间、交易数量和 state root。任何人都可以打开浏览器，挑一个区块，然后在 Solscan 上把它和对应的收据对上。

链是公开的。你的钱不是。

**在 Corona 上你能做什么**

持有。你的余额存在 Corona 上，只有你能看到。

支付。向 Corona 上的任何人发送 SOL。金额和参与方都保持私密。

支付链接。创建一个链接，发给任何人，对方一键即可领取。

交易。Corona 上的每个币都在自己的曲线上交易，实时价格和 K 线均以美元计价。

发币。任何人都可以在 Corona 上发行代币，创作者可以从每一笔交易中获得分成。当某个币的曲线走完，创作者可以选择将它"毕业"到公开的 Solana，在那里它会获得一个 Meteora 池，持有者可以领取真正的 SPL 代币。

**它是如何运作的**

![Image](https://pbs.twimg.com/media/HXs5X0GW8AAM4s0?format=jpg&name=large)

1. 充值。连接任意 Solana 钱包，充值普通的 SOL。它会进入 Corona 的大门——Solana 上的一个 Helius Privacy Rings 金库——并记入你的 Corona 账户。如果你已经有 Privacy Rings 余额，可以直接转入，金额从一开始就是隐藏的。
2. 使用 Corona。持有、支付、交易、发币。每一个动作都是一笔由你的钱包签名、并封存进 Corona 区块的交易。
3. 真正的区块。区块通过哈希链接在一起，每个区块都用 Merkle state root 承诺完整状态。
4. 结算在 Solana 上。最新区块的收据会全天候发布到 Solana 上的 Corona 结算程序，因此这条链的历史锚定在 Solana 本身之上。
5. 随时退出。签一笔提现，指定任意 Solana 地址，你就能拿回普通的 SOL。

你完全不需要接触跨链桥界面、封装代币或新钱包。你带着 SOL 进来，带着 SOL 离开。

![Image](https://pbs.twimg.com/media/HXs5dw1WQAASm24?format=jpg&name=large)

**世界能看到什么**

公开的：区块、哈希和 state root；交易哈希、类型和状态；币价、曲线和 K 线；以及 Solana 上的收据。

私密的：谁发送了交易、谁接收了交易、金额和余额，以及是谁创建了某个币。

这种划分正是关键所在。Corona 足够开放，可以被验证；也足够私密，可以被使用。

**自己验证一下**

应用：[coronasol.com/app](https://coronasol.com/app) 浏览器：[coronasol.com/explorer](https://coronasol.com/explorer) 文档：[coronasol.com/docs](https://coronasol.com/docs)

结算程序：GGCiHQfdQTPejomThobPc9268mzF24BECFFCAEgTp33c [solscan.io/account/GGCiHQfdQTPejomThobPc9268mzF24BECFFCAEgTp33c](https://solscan.io/account/GGCiHQfdQTPejomThobPc9268mzF24BECFFCAEgTp33c)

收据：8ZvbQxqenLsDXXUc5dw2yCdvWwAFvRGGLpYKWkjdo7uW [solscan.io/account/8ZvbQxqenLsDXXUc5dw2yCdvWwAFvRGGLpYKWkjdo7uW](https://solscan.io/account/8ZvbQxqenLsDXXUc5dw2yCdvWwAFvRGGLpYKWkjdo7uW)

大门（Privacy Rings 金库）：HQpWXJY8aLnJwDaZ43doVtv2C9fdsqRUQ56WBVjs1AYw [solscan.io/account/HQpWXJY8aLnJwDaZ43doVtv2C9fdsqRUQ56WBVjs1AYw](https://solscan.io/account/HQpWXJY8aLnJwDaZ43doVtv2C9fdsqRUQ56WBVjs1AYw)

**接下来**

Corona 今天已在 Solana 主网上线，而这只是第一个区块。带着 SOL 进来，像钱本该被使用的方式那样使用它：安静地。

Corona。Solana 上首个完全私密的 L2。

---

*本文编译自 [@coronarings 的推文](https://x.com/coronarings/status/2124354901618672094)。*
