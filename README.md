<h1 align="center">Grefer</h1>

<p align="center">
  <a href="https://blog.grefer.cn"><img src="https://img.shields.io/badge/Blog-blog.grefer.cn-0076a8?style=flat-square&logo=hexo&logoColor=white" alt="Blog" /></a>
  <a href="mailto:melonsneverdie@gmail.com"><img src="https://img.shields.io/badge/Email-melonsneverdie%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://komarev.com/ghpvc/?username=Grefer&color=0076a8&style=flat-square&label=Profile%20Views" alt="Profile Views" />
</p>

---

## 🧭 About

金融量化从业者，关注衍生品与可转债定价、动态对冲回测及量化研究工具。这里沉淀日常研究与交易中的代码与开源项目；长篇实证与工程笔记发在 [blog.grefer.cn](https://blog.grefer.cn)。

<sub>Quantitative finance practitioner working on derivatives and convertible bond pricing, dynamic hedging backtests, and research tooling. Empirical and engineering notes are published at <a href="https://blog.grefer.cn">blog.grefer.cn</a>.</sub>

---

## 📦 Projects

### [DeltaLab](https://github.com/Grefer/DeltaLab) · 期权 Delta 动态对冲回测引擎

<p>
  <a href="https://github.com/Grefer/DeltaLab"><img src="https://img.shields.io/github/stars/Grefer/DeltaLab?style=flat-square&label=stars&color=0076a8" alt="stars" /></a>
  <img src="https://img.shields.io/badge/Python-3.10--3.13-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
</p>

期权动态对冲的核心权衡在于「何时调仓」：调得勤，跟踪误差小但交易成本高；调得松，成本省下来但敞口放大。DeltaLab 基于真实行情回测各类期权结构在不同调仓规则下的损益与跟踪误差，为日常动态对冲提供历史参考。

- **多结构覆盖**：支持香草、累计 / 累沽、亚式、气囊、雪球等主流场外结构，奇异结构走蒙特卡洛路径模拟
- **灵活调仓组合**：数据源（Wind / CSV）× 调仓规则（定时、价格区间、日波动率倍数）自由组合
- **多周期策略优选**：以「每日收盘」为固定基准，在近周至近年五档周期上严格连续回放，按增量收益 / 增量信噪比排名——并在各周期结论不一致时**主动提示**

### [CBLens](https://github.com/Grefer/CBLens) · A 股可转债定价与研究工作台

<p>
  <a href="https://github.com/Grefer/CBLens"><img src="https://img.shields.io/github/stars/Grefer/CBLens?style=flat-square&label=stars&color=0076a8" alt="stars" /></a>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
</p>

A 股可转债包含赎回、回售、下修等复杂博弈条款，且条款随公告动态变更。CBLens 将公告解析、条款回溯与 PDE 数值定价串联成可复现的桌面（GUI）与命令行（CLI）研究工作台。

- **PDE 定价引擎**：用 Crank–Nicolson 有限差分格式完整处理赎回 / 回售 / 下修条款、分层票息与应计利息、含信用利差贴现的宽限期，输出 Δ / Γ / ν / Θ 与价值分解
- **公告解析与条款回溯**：支持 Wind / akshare / CSV 多源接入，自动抽取公告中的下修、强赎、回售等条款变更事件回溯至条款库，保证估值口径与真实条款一致
- **批量筛选与单债钻取**：支持全市场并发批量定价与异常排查，以及单债隐含波动率反解、参数敏感性热力图与研究报告导出

---

## 🛠 Stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy" />
  <img src="https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white" alt="SciPy" />
  <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas" />
  <img src="https://img.shields.io/badge/MATLAB-0076a8?style=flat-square&logo=mathworks&logoColor=white" alt="MATLAB" />
  <img src="https://img.shields.io/badge/Wind%20API-c8102e?style=flat-square" alt="Wind API" />
</p>

数值方法：蒙特卡洛路径模拟、有限差分 PDE 求解、希腊字母与价值分解、隐含波动率反解。

---

## 📊 Stats

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://stats.grefer.cn/api?username=Grefer&show_icons=true&theme=tokyonight&hide_border=true&count_private=true&card_width=445" />
    <source media="(prefers-color-scheme: light)" srcset="https://stats.grefer.cn/api?username=Grefer&show_icons=true&hide_border=true&count_private=true&card_width=445&bg_color=f6f8fa&title_color=0076a8&icon_color=0076a8&text_color=24292f" />
    <img src="https://stats.grefer.cn/api?username=Grefer&show_icons=true&hide_border=true&count_private=true&card_width=445&bg_color=f6f8fa&title_color=0076a8&icon_color=0076a8&text_color=24292f" alt="Grefer GitHub Stats" width="420" height="165" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://stats.grefer.cn/api/top-langs/?username=Grefer&layout=compact&theme=tokyonight&hide_border=true&langs_count=8&card_width=445" />
    <source media="(prefers-color-scheme: light)" srcset="https://stats.grefer.cn/api/top-langs/?username=Grefer&layout=compact&hide_border=true&langs_count=8&card_width=445&bg_color=f6f8fa&title_color=0076a8&text_color=24292f" />
    <img src="https://stats.grefer.cn/api/top-langs/?username=Grefer&layout=compact&hide_border=true&langs_count=8&card_width=445&bg_color=f6f8fa&title_color=0076a8&text_color=24292f" alt="Grefer Top Languages" width="420" height="165" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://grefer-activity-graph.vercel.app/graph?username=Grefer&theme=tokyo-night&hide_border=true&area=true" />
    <source media="(prefers-color-scheme: light)" srcset="https://grefer-activity-graph.vercel.app/graph?username=Grefer&hide_border=true&area=true&bg_color=f6f8fa&title_color=0076a8&color=57606a&line=0076a8&point=24292f&area_color=0076a8" />
    <img src="https://grefer-activity-graph.vercel.app/graph?username=Grefer&hide_border=true&area=true&bg_color=f6f8fa&title_color=0076a8&color=57606a&line=0076a8&point=24292f&area_color=0076a8" alt="Grefer Activity Graph" width="806" />
  </picture>
</p>

<p align="center">
  <sub>Commit small, commit often.</sub>
</p>
