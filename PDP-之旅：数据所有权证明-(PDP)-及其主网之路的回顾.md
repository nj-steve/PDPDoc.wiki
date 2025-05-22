https://medium.com/@filoz/the-pdp-journey-a-refresher-on-proof-of-data-possession-and-its-path-to-mainnet-e6b481d9ad9a

在之前的文章[《PoRep、PDP、交付证明：不同用例的不同证明》](https://medium.com/@filoz/porep-pdp-proof-of-delivery-different-proofs-for-different-use-cases-e6daede195fb)中，我们探讨了各种证明系统如何在 Filecoin 生态系统中服务于不同的用途，并介绍了数据持有证明 (PDP)。自那时起，PDP 的开发取得了重大进展。今天，我们很高兴推出一个全新的博客系列——PDP之旅——我们将在其中探索数据持有证明的开发历程，并追踪其在主网合约部署方面的进展。在本系列的第一部分中，我们将回顾 PDP，并概述其部署路线图。

💡 什么是 PDP：数据持有证明 (PDP) 复习
数据持有证明 (PDP) 是 Filecoin 生态系统的一个新组成部分，旨在与复制证明 (PoRep) 协同工作。复制证明确保数据安全存储并进行唯一编码，而 PDP 则侧重于验证数据在特定时间点的可访问性。PDP 的功能如下：

定期可访问性： PDP 检查数据在需要时是否可用，确保数据定期存储和访问。
高效检索：与 PoRep 不同，PDP 对未编码的数据进行操作，因此无需解码数据即可更快地进行检索。
轻量级验证： PDP 的证明过程计算效率高，不需要 GPU 等重型资源。
PDP 对于需要频繁访问数据的应用（例如热存储场景）尤其有用。它确保存储提供商维护可访问的数据副本，而无需持续解码的开销。这使得 PDP 成为提高 Filecoin 检索效率的宝贵工具。

需要注意的是，虽然 PDP 是高效检索的支持元素，但它并不能保证检索的有效性；恶意存储提供商仍然可能拒绝服务。此外，PDP 是对 PoRep 的补充，而非替代，因为它不能保证数据复制或不可压缩性——而这两者对于基于存储的共识至关重要。

这些优势使得像[Storacha](https://storacha.network/)和[Akave](https://www.akave.ai/)这样的 Filecoin 入口平台正在探索 PDP，成为主网上 PDP 协议的首批采用者之一。

🛣️ 未来之路：PDP 迈向主网之路
那么，数据持有证明 (PDP) 的下一步是什么？该合约已在校准网络 ([链接) 上线运行，我们正处于主网部署的最后冲刺阶段。您可以通过我们的](https://beryx.io/fil/calibration/address/t410flcy3maporace6wt7k2z2x3cf7kt6o2a3putcfra)[顶级跟踪项目](https://github.com/FilOzone/pdp/issues/95)来关注我们的进展。以下是未来阶段的概述：

🏃‍♂️2025年2月：

完成PDP合同工程任务，包括完成PDP设计文档和进行最后的优化。
Curio-PDP 管道，使[Curio](https://curiostorage.org/)用户可以轻松接受 PDP 交易并支持创建以 PDP 为中心的存储提供商，同时提供全面的文档。
Onramp 集成： [Storacha](https://storacha.network/)将开始积极致力于将 PDP 集成到他们的产品中，提供真实世界的数据并识别集成痛点。