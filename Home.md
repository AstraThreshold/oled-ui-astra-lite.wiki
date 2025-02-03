Welcome to the oled-ui-astra-lite wiki!

![image](https://github.com/dcfsswindy/oled-ui-astra/assets/59963050/159bd518-976e-4fa5-bb5c-66452e0d698a)
# 简体中文 
***or [English](#English)***
## 序言
自从去年年中完成 `astra ui` 并得到了不错的反响后，我便开始策划一个基于纯 C 语言、轻量化但保有 `astra ui` 大部分特性的 `lite` 版 `astra ui`，顺理成章地命名为 `astra ui lite`。

首先感谢大家对于 `astra ui` 的支持，短短几个月，`astra ui` 的代码仓库便收到了 **1.8k stars**，这是对我最大的认可，我也感到不胜荣幸。同时，也有很多像我一样的爱好者朋友，移植并部署了 `astra ui`，对于我来说，这又是另外一重独特的意义，真的感谢你们，希望我的作品能给你们带来一些价值。

最近这段时间我经历了从未有过的低谷，耽误了 `astra ui lite` 的开发进程，所以想给对本项目怀有热切期待的朋友们说声抱歉。受限于篇幅以及并不愿再次回忆起不好的经历，便不再展开描述了。真诚地说，如果你正处于一段感情中，或者还未开始一段感情，或者不幸地已然结束一段感情，都要时刻记住：一段健康的感情需要两个人付出对等，同时共同去用心经营。我依然相信，无论什么样的问题，只要两个人都有勇气一起去面对，总会有解决办法。

`astra ui lite` 的前期开发工作是建立在我的一个硬件项目 `astraLauncher` 的基础上完成的，我也一并开源在了对应的仓库。这就导致 `astra ui lite` 开发过程中的提交日志可能不会出现在本仓库，如果您好奇或者只是想研究，可以移步 `astraLauncher` 的仓库。当然，在所有基础功能测试完成后，从 `astra ui lite` 的第一个正式版本 `v1.0.0` 开始，所有开发工作都会转移到本仓库。

和 `astra ui` 一样，`astra ui lite` 依然具有如下特性：
+ **高度可移植** 
+ **不依赖特定图形库** 
+ **适用于大部分屏幕**
+ **高度可自定义/可组织性** 

同时还具有如下新特性：
+ **仅占用约 20-35 KB 内存**（去除中文字库的情况下）
+ **用户添加或者删除菜单项，并不会大幅度改变其内存占用**（得益于 C 语言的力量）

`astra ui lite` 是我目前做过**最牛b**的项目。

最后，如果你有疑问的话，可以参考本 Wiki，或者提交 `Issues`，等待你的来信。

依然，感谢大家有耐心看到这里，愿你们玩得开心。

forpaindream 2025.02.03 13:27

于北京

---
# English
***或者 [简体中文](#简体中文)***
## Preamble
Since the successful launch of `astra ui` in mid-last year, I've been planning a lightweight `lite` version built with pure C while retaining most features - naturally named `astra ui lite`.

First, massive thanks to all `astra ui` supporters! Within just a few months, the repository hit **1.8k stars**, which is both humbling and the greatest recognition I could ask for. Special shoutout to fellow enthusiasts who've ported and deployed `astra ui` - knowing my work brings real value to others adds unique meaning to this project.

I owe apologies to those eagerly awaiting `astra ui lite`. Recent personal challenges created an unprecedented rough patch that delayed development. Without dwelling on details, let me just say: Whether you're in a relationship, single, or healing from a breakup - "A healthy relationship demands equal effort from both sides - it's about two hearts choosing to nurture love together through mutual understanding, even when life tests that bond."

The foundation of `astra ui lite` originated from my hardware project `astraLauncher` (now open-sourced in its repo). Early commit history might appear there instead of here. After completing core functionality tests, all development from the first official release (`v1.0.0`) will migrate to this repository.

Like its predecessor, `astra ui lite` maintains these core strengths:
- **Highly Portable**
- **Graphics Library Agnostic**
- **Broad Screen Compatibility**
- **Customizable Architecture**

Plus new advantages:
- **20-35KB memory footprint** (without Chinese font support)
- **Stable memory usage regardless of menu modifications** (thanks to C's efficiency)

This is hands-down the **most badass project** I've ever built.
For support:
1. Check the Wiki first
2. Open an Issue if needed

Thanks for reading this far - now go have fun tinkering! 

forpaindream. 2025.02.03 13:27

Beijing