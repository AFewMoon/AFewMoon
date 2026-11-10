# AFewMoon

把规则繁杂的现实问题拆成能复算的代码。前端偏好无构建的原生 JavaScript 静态站点，Python 用来做抓取、清洗与一致性校验。

UTC+08:00 · [afewmoon.cnblogs.com](https://afewmoon.cnblogs.com)

---

## 关于我

- 偏好无构建、无依赖的前端：原生 HTML + ES Modules + 一份样式表，打开浏览器就能跑，也方便别人直接读源码。
- 对“把公开的计算方法落成可验证代码”有兴趣。做法是先照着文档把每条规则对到公式上，再用案例跑回归，差多少就记多少。
- 界面和文档同步维护。改了控件名称或行为，说明页跟着改，不留下对不上的描述。
- 业余时间做项目，欢迎在 Issues 里指出算错的地方。

## 技术栈

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vue](https://img.shields.io/badge/Vue-4FC08D?style=flat-square&logo=vue.js&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=node.js&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-222222?style=flat-square&logo=githubpages&logoColor=white)

## 精选项目

| 项目 | 语言 | 许可 | 最后更新 |
| --- | --- | --- | --- |
| [gi-text](https://github.com/AFewMoon/gi-text) | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) | ![Other](https://img.shields.io/badge/license-Other-lightgrey?style=flat-square) | ![updated](https://img.shields.io/github/last-commit/AFewMoon/gi-text?label=updated&style=flat-square) |
| [the-New-World-of-Teyvat](https://github.com/AFewMoon/the-New-World-of-Teyvat) | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) | ![Other](https://img.shields.io/badge/license-Other-lightgrey?style=flat-square) | ![updated](https://img.shields.io/github/last-commit/AFewMoon/the-New-World-of-Teyvat?label=updated&style=flat-square) |
| [railway-fare-calculation](https://github.com/AFewMoon/railway-fare-calculation) | ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) | ![MIT](https://img.shields.io/github/license/AFewMoon/railway-fare-calculation?style=flat-square) | ![updated](https://img.shields.io/github/last-commit/AFewMoon/railway-fare-calculation?label=updated&style=flat-square) |
| [platform-styles](https://github.com/AFewMoon/platform-styles) | ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) | ![AGPL-3.0](https://img.shields.io/github/license/AFewMoon/platform-styles?style=flat-square) | ![updated](https://img.shields.io/github/last-commit/AFewMoon/platform-styles?label=updated&style=flat-square) |
| [train-ticket-sales-simulation](https://github.com/AFewMoon/train-ticket-sales-simulation) | ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) | ![GPL-3.0](https://img.shields.io/github/license/AFewMoon/train-ticket-sales-simulation?style=flat-square) | ![updated](https://img.shields.io/github/last-commit/AFewMoon/train-ticket-sales-simulation?label=updated&style=flat-square) |
| [PSF-Survey-Data](https://github.com/AFewMoon/PSF-Survey-Data) | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) | ![GPL-3.0](https://img.shields.io/github/license/AFewMoon/PSF-Survey-Data?style=flat-square) | ![updated](https://img.shields.io/github/last-commit/AFewMoon/PSF-Survey-Data?label=updated&style=flat-square) |
| [train-number-download](https://github.com/AFewMoon/train-number-download) | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) | ![GPL-3.0](https://img.shields.io/github/license/AFewMoon/train-number-download?style=flat-square) | ![updated](https://img.shields.io/github/last-commit/AFewMoon/train-number-download?label=updated&style=flat-square) |
| [RandomPassword](https://github.com/AFewMoon/RandomPassword) | ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) | ![MIT](https://img.shields.io/github/license/AFewMoon/RandomPassword?style=flat-square) | ![updated](https://img.shields.io/github/last-commit/AFewMoon/RandomPassword?label=updated&style=flat-square) |

### gi-text

从[原神 BWIKI](https://wiki.biligame.com/ys) 抓取全部任务的剧情文本，按「任务类型 → 幕 → 子任务」三级结构落成纯文本 txt，不带 Markdown 中间态。

- 覆盖 10 个任务大类、2091 个子任务，剧情正文约 661 万字（非空白字符口径）。
- 目录不走爬链，而是用 Semantic MediaWiki 语义查询取任务与系列任务清单，全量正文仅约 43 次请求。
- 抓取与渲染分离：正文按标题哈希缓存，改解析规则后 `--rebuild` 即可重排，不重复打扰源站。
- 产物 UTF-8（带 BOM）+ CRLF，Windows 记事本双击即可正常阅读；未识别的 wiki 模板记入 `report/` 而不是静默丢弃。
- 剧情文本版权归米哈游 / 原神项目组，来自 BWIKI（CC BY-NC-SA 4.0），仅作个人学习与检索用途。

### the-New-World-of-Teyvat

《提瓦特新世界》是基于《原神》世界观进行的二次创作与深度世界构建项目。涵盖蒙德、璃月、稻妻、枫丹、须弥、纳塔、至冬七大区域的政治体制、经济体系、历史沿革、地理区划与产业发展等内容，尝试以写实笔触构筑一个逻辑自洽、细节丰满的提瓦特世界。

- 以文字资料为主体，Python 用于内容整理与一致性校验。
- 非官方二次创作，与原权利方无隶属关系。
- 在线阅读：<https://the-new-world-of-teyvat.bstinspection.com/>

### railway-fare-calculation

依据[黄河铁路网](https://jprailfan.com)《铁路标准票价计算方法》《铁路非标准票价计算方法》实现的中国铁路票价模拟计算网页。

- 纯静态站点，无构建、无依赖，原生 HTML + 原生 ES Modules + 单一样式表。
- 引擎是纯函数：`calculate(params)` 只依赖入参，返回总价、分项、明细 `trace` 与警告，不碰 DOM，界面只管渲染。
- 每一步换算、累加、舍入、上浮都展示计算式与中间值，支持单步复制。
- 案例回归 `npm test` 的结果是 通过 10 / 失败 0 / 参考偏差 8。偏差项来自历史票价表的查表基准，属于已知现象，不做强行对齐。
- 在线演示：<https://afewmoon.github.io/railway-fare-calculation/>

### platform-styles

「轨道图解」——用原创 SVG 和确定性时间轴演示车站布局、线路闭塞、列车折返与驼峰编组作业的中文静态图册，14 个场景。

- 无后端、无运行时框架、无远程素材；所有轨迹、站台、列车、信号与标注都是手写 SVG。
- 动画不累积状态，任何时刻的画面都由 `render(time)` 从当前时间算出，因此暂停、拖动、倍速、逐阶段走的是同一条路径，画面可重现。
- 支持 `#scene=<id>` 深链、键盘切换场景、离屏自动暂停，以及 `prefers-reduced-motion` 下默认暂停。
- 在线演示：<https://afewmoon.github.io/platform-styles/>

### train-ticket-sales-simulation

纯前端的火车票销售模拟：先登记车站、线路、车次，再按「逐单区间适配」规则自动出票。

- 候补订单按创建时间升序逐单补录到区间空闲的座位，座位允许存在空洞，以最大化利用率；退票释放区间后剩余候补立即重试。
- TypeScript + 领域驱动分层，重度计算（出票、批量仿真、退票模拟、对账）跑在 Web Worker，Worker 不可用时自动降级为主线程直算，行为等价。
- 内置「四纵四横」八条客运专线完整站表，去重后 276 座车站；核心算法由 Vitest 覆盖。
- 在线演示：<https://afewmoon.github.io/train-ticket-sales-simulation/>

### PSF-Survey-Data

对 PSF 年度 Python 开发者调查（2019–2024）原始数据做清洗与跨年对齐，产出可分析的分年数据集与跨年总表。

- 跨年共有列从 42 列提升到 153 列，总表 185,632 行 × 154 列。
- 清洗与对齐都是可复跑脚本，报告随产物一起落盘，已知的数据质量问题（如 2020 年 23% 的全空行）单独列出。
- 另有一条完全由本地 `qwen3.5:4b` 驱动决策的平行管线，决策缓存可审计，与规则管线的对照结果在 `llm/parity_report.md`。
- 原始数据版权归 JetBrains / PSF，仓库许可证只覆盖脚本与文档。

### train-number-download

从 12306 公开接口抓取当前图定全部客运车次及其逐站时刻表，落库 SQLite，并导出 CSV / JSONL。

### RandomPassword

一个纯前端、零依赖、零构建的随机密码生成器。

- 践行无构建、无依赖的前端理念，打开浏览器即可运行。
- 适合需要快速生成安全密码的场景。
- 在线演示：<https://afewmoon.github.io/RandomPassword/>

### 其他

- [train-ticket-maker](https://github.com/AFewMoon/train-ticket-maker)（fork）——火车票 DIY 纪念生成器，非联网项目，不含隐私信息。
- [gbt9704-latex](https://github.com/AFewMoon/gbt9704-latex)（fork）——GB/T 9704 党政机关公文格式的 LaTeX 模板。

## 近况

2026 年 11 月。最近在把原神全部任务剧情整理成可直接检索的纯文本库（gi-text），并继续给《提瓦特新世界》补内容；铁路这边新上线了运行动画图册 platform-styles。票价计算、销售模拟、PSF 调查数据与密码生成器几个项目进入维护状态，有问题照常提 Issue。

## 概览

<!-- 统计卡片依赖第三方图片服务（github-readme-stats），加载不出时页面会留空，属正常现象。 -->
<p align="center">
  <img height="150" src="https://github-readme-stats.vercel.app/api?username=AFewMoon&show_icons=true&hide_border=true" alt="GitHub 统计" />
  <img height="150" src="https://github-readme-stats.vercel.app/api/top-langs/?username=AFewMoon&layout=compact&hide_border=true" alt="常用语言" />
</p>

## 联系

- 博客：[afewmoon.cnblogs.com](https://afewmoon.cnblogs.com)
- 有问题或发现算错的地方，直接在对应仓库开 Issue。
