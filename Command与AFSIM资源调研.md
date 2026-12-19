# Command 与 AFSIM 作战仿真平台资源调研

检索日期：2026-11-15。目标是寻找舰艇、飞机、武器等仿真模型和数据的可用入口。

## 先看结论

- Command: Modern Operations（CMO）的商用游戏自带两套装备数据库，第三方网站可直接在线检索；专业版提供数据库编辑能力。
- AFSIM 是美国政府所有的仿真框架，具有运动、传感器、武器等组件和模型包，但源代码及完整软件不是面向公众无条件开放下载。公开论文和资料可用于了解框架，实际软件和模型的获取需确认资格及具体授权。
- 这里的“模型库”主要指仿真对象的属性、组件和行为定义，不应直接等同于可独立导出的三维外观模型，或可无修改跨平台运行的模型。数据库数值也需要按使用场景核实。

## Command: Modern Operations

1. [中文 CMO-DB 数据库浏览器](https://cmo-db.com/zh/cmo)：非官方在线查询，可搜索飞机、舰艇、潜艇、武器、传感器、设施和地面单位。网站标明数据来自 DB3000；适合快速查找装备条目。版本与官方游戏可能不同，数值以具体游戏版本和官方数据库为准。
2. [CMANO-DB](https://cmano-db.com/)：另一个非官方数据库浏览与比较网站，支持飞机、舰艇、潜艇、设施、传感器和武器，提供冷战数据库入口。网站显示数据库版本，应与使用中的游戏版本比对。
3. [CMO 官方产品页](https://www.matrixgames.com/game/command-modern-operations)：商用软件获取入口。官方 FAQ 说明 CWDB 和 DB3000 随游戏安装，并随常规更新发布：[官方 FAQ](https://command.matrixgames.com/?page_id=2920)。
4. [官方手册：数据库浏览器](https://ftp.matrixgames.com/pub/CommandModernOperations/CMO%20manual%20EBOOK.pdf)：搜索 6.3.4 Database Viewer；可按类型、国家、名称、ID 等查看和筛选。手册介绍 DB3000 主要覆盖 1980 年至近未来，CWDB 主要覆盖冷战早期至 1979 年，两个库有一定重叠。见[官方手册](https://cdn.akamai.steamstatic.com/steam/apps/1076160/manuals/CMO_manual_EBOOK.pdf)。
5. [Command Professional Edition 官方页面](https://command.matrixgames.com/?page_id=3822) 和 [专业版数据库介绍](https://www6.slitherine.com/news/command-professional-edition-customizable-database)：专业版支持数据库编辑；普通游戏版可在场景中调整平台的部分挂载、传感器和弹药等，但不提供完整数据库编辑器。若需要新增型号、导出或在其他软件使用，应向厂商核实版本能力、许可和交付格式，不能假定网页可浏览即允许批量提取或再分发。见[官方 FAQ](https://command.matrixgames.com/?page_id=2920)。
6. [官方资源下载页](https://command.matrixgames.com/?page_id=1876download)：含社区想定包，按页面说明解压至游戏的 Scenarios/Community 目录。想定文件可用于学习如何配置场景，不等于独立装备数据库。
7. [Command Resources 社区仓库](https://github.com/GrandStrategos/Command_Resources)：提供社区维护的安装设施导入文件、Lua 片段和区域等，附下载说明及仓库许可证；具体文件仍需核实适用许可和来源。

## 使用建议

先在 CMO-DB 或 CMANO-DB 以目标型号搜索并记录条目 ID、数据库版本和字段；需要在仿真中实际运行时使用已授权的 CMO 和游戏内数据库浏览器。若项目要求可修改、跨平台调用或再分发模型，先向相关权利人确认数据授权、接口与交付物格式。若目标是三维网格，应另行寻找有明确许可的 3D 资产；上述数据库并不证明提供此类文件。

# AFSIM 公开资源调研

检索日期：2026-11-15。以下链接面向了解平台、模型组成和合规获取；公开宣传资料不等于软件和模型库可以公开下载。

## 平台与模型库

AFSIM（Advanced Framework for Simulation, Integration, and Modeling）是美国政府拥有的任务级和交战级仿真框架。其平台通过运动、传感器、通信、武器、处理器等组件组合构建；支持不同建模精度，并允许扩展组件。官方公开技术概览列出飞机、水面舰艇、潜航器等运动模型，也列出雷达、声学等传感器模型和武器组件。[AFSIM 技术概览 PDF（公开发布，2016 年资料）](https://imlive.s3.amazonaws.com/Federal%20Government/ID156700649043486100007468415908987547373/Attachment_1_-_AFSIM.pdf)

DCS Corporation（AFRL 的 AFSIM 主集成商）介绍平台提供按领域组织的“box-set”模型和想定，涉及空中、陆地、水面和水下；公开页面并未列出完整舰艇、飞机和武器型号清单，也不能据此推断所有真实装备模型都随软件提供。[DCS AFSIM 产品页](https://www.dcscorp.com/products/afsim/)

## 获取与学习入口

1. [DCS AFSIM 产品和培训页](https://www.dcscorp.com/products/afsim/)：包含能力介绍、Wizard 想定编辑与运行、Mystic 回放分析、Warlock 人在回路推演以及培训信息；页面中的 Download 是介绍资料，不应误认为软件安装包。
2. [AFSIM 能力与配套工具手册（2022，PDF）](https://www.stellarscience.com/wp-content/uploads/2024/04/DISTA-AFSIM-General-Handout-2022.pdf)：公开发布的能力及获取介绍，列出模型领域、工具和咨询地址 AFRL.RQ.AFSIM@us.af.mil。地址来自 2022 年资料，实际申请条件及联系方式请以当前官方回复为准。
3. [AFSIM 技术概览（PDF）](https://imlive.s3.amazonaws.com/Federal%20Government/ID156700649043486100007468415908987547373/Attachment_1_-_AFSIM.pdf)：可查各类组件和多精度建模方式。属于较早版本的公开介绍，不能替代当前发行版文档。
4. [美国空军研究实验室对 AFSIM 的介绍](https://www.afrl.af.mil/News/Article-Display/Article/3243581/afrl-aftc-collaborate-on-future-technology-via-weeklong-autonomy-summit/)：官方背景资料。

## 获取限制和核实要点

DCS 明确说明 AFSIM 并非公开开源：美国政府机构通过协议、符合条件的美国国防工业合作伙伴通过信息转移协议（ITA）免费获取，并包含源代码、文档和培训材料。能否取得特定版本、想定和装备数据，需由发行方逐项确认；不能把页面可公开阅读误认为底层软件、数据及再分发权公开。[DCS 产品页](https://www.dcscorp.com/products/afsim/)；[美国空军关于 ITA 的说明（2017）](https://media.defense.gov/2019/Mar/22/2002104479/-1/-1/1/ITA_ENABLES_AFRL_SOFTWARE_SHARING-MAR2017%20%281%29.PDF)。

如果主要目标是搜集具体装备模型，建议向发行方或持牌服务商核实：可提供的型号目录和版本；平台运动、传感器、武器及 3D 外观各自覆盖范围；数据来源、精度、更新日期；使用、导出、再分发和组织资格限制。本次未找到可验证的、由发行方公开提供的完整装备模型目录或通用公开下载入口。

