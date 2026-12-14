# Awesome AI 热舒适预测

**Papers · Code · Datasets · Metrics · Research Insights**

个人反馈、视觉与生理感知、有序概率、动态暴露及住户导向控制。

[专题综述](docs/research-brief.md) · [研究比较](docs/evidence.md) · [数据与指标](docs/benchmarks.md) · [逐篇分析](docs/papers.md) · [理论与版本](docs/theory-and-versions.md) · [代码与数据](docs/software.md) · [JSON](data/papers.json) · [CSV](data/papers.csv)

[![从人体感知到建筑调控](assets/figures/wearable-sensing-actuation-review-2026-fig-11.png)](assets/figures/wearable-sensing-actuation-review-2026-fig-11.png)

**从人体感知到建筑调控。** 综述将研究组织为数据获取、特征融合、个体舒适建模和建筑调控四阶段，显示每阶段的覆盖范围。

图11 · Yorgos Spanodimitriou et al. · [Paper](https://doi.org/10.3390/s26175640) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

**研究资源：** [数据与指标](docs/benchmarks.md) · [作者代码与实现](docs/software.md) · [来源索引](docs/by-source.md)

## Contents · 目录

- [News](#news)
- [Research Insights](#research-insights)
- [Papers](#papers)
  - [综述](#综述)
  - [理论与现场数据](#理论与现场数据)
  - [个人模型与迁移](#个人模型与迁移)
  - [视觉与生理感知](#视觉与生理感知)
  - [概率与有序学习](#概率与有序学习)
  - [环境干预与控制](#环境干预与控制)

## 数据与指标

[数据与指标](docs/benchmarks.md) · [JSON](data/study-protocols.json) · [CSV](data/study-protocols.csv)

[![生理信号的研究覆盖](assets/figures/wearable-sensing-actuation-review-2026-fig-09.png)](assets/figures/wearable-sensing-actuation-review-2026-fig-09.png)

**生理信号的研究覆盖。** 条形图统计不同生理信号在综述语料中的出现次数，帮助选择输入模态和比较测量负担。

图9 · Yorgos Spanodimitriou et al. · [Paper](https://doi.org/10.3390/s26175640) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)



## 代码与数据

[代码与数据](docs/software.md) · [来源索引](docs/by-source.md)


## News


- **2026-12-13：** 增补4张有来源及许可标注的论文原图，连接方法、结果与评价解读。

- **2026-12-11 · 评价设计：** 完善25项核心研究的量表、人员与行为迁移、暴露顺序及反馈控制比较；补齐六项核心输入输出协议，并整理热舒适指标计算的版本协议。

- **2026-12-11 · 人员、时间与反馈：** 整理25项研究的整人留出、时间评价、校准负担与感知覆盖；分别列出投票记录、参与者、搜索配置和模拟实验的单位。

- **2026-12-10：** 新增四篇前沿研究，覆盖保持动作世界模型、水力耦合舒适控制、街谷昼夜Pareto设计和分布鲁棒温度约束；五条洞见连接热环境记忆、共享能力、风险曲线与完整事件评价。

- **2026-12-10：** 新增六项实验研究与四篇前沿预印本，覆盖热历史、局部供热/送风、视觉情境、热缓解、干预世界模型与约束控制；六条洞见连接人体体验、预测和执行接口。

- **2026-12-10：** 新增十一项研究，连接量表信息、会话层级、群体满意、动态暴露、交互建模与协同执行；新增六条洞见，把反馈预算连到空间设计和控制。

- **2026-12-10：** 新增十项研究，覆盖长期反馈、多源适应、生理感知、动态暴露与控制接口；人员、投票和帧分列，比较主观标签、标准派生标签与代理目标。

- **2026-12-10 · 人员、时间与反馈：** 串联[面部关键点GAT](https://doi.org/10.1016/j.buildenv.2026.115349)的整人留出、[ActiveTL](https://doi.org/10.1016/j.enbuild.2024.114507)的反馈预算及[分体热泵控制](https://doi.org/10.1016/j.enbuild.2026.118039)的时间测试，把感知覆盖、个人适应和执行动作放在共同阅读路径中。

## Research Insights

### 1. 个人适应：共同核算身份、标签和传感资源

- **反馈预算与生理基线。** [ActiveTL](https://doi.org/10.1016/j.enbuild.2024.114507)以9.8%的反馈预算开展同人适应，约为每人两条训练反馈，并从每人随机留出10条测试。热偏好准确率0.668与全量个人基线0.675提供了一组具体的数据效率对照。

  在相同总反馈数下比较随机问询、主动问询与跨人迁移，再分别测试同人后续时段、新使用者和新季节，可以描绘反馈价值随部署场景的变化。记录每人的适应曲线，也能帮助安排个性化问询频率。

  [24人多模态生理实验](https://doi.org/10.1016/j.buildenv.2026.114914)以中性静息状态构造Δ特征，分别解释热感觉、舒适和偏好。个人基线把个体差异显式带入特征，也引入了校准时长、标签和传感通道等资源需求。

  比较原始值、人口基线与个人基线，并把采集时间计入预算，可以衡量个性化信息的实际价值。将生理变化与主观投票按时间对齐，保留两者的响应时滞，还能支持动态问询和连续舒适预测。


[![把输入组合与特征变换放进资源比较](assets/figures/physiology-hvac-control-review-2023-fig-06.png)](assets/figures/physiology-hvac-control-review-2023-fig-06.png)

**把输入组合与特征变换放进资源比较。** 环境E、生理P、人体与行为AB及特征变换FT形成不同模型样本组。回顾性准确率分布可与采集、佩戴、校准和计算预算联合阅读，并在共同人员划分上检验各组合。

图6 · Dragos-Ioan Bogatu et al. · [Paper](https://doi.org/10.1016/j.buildenv.2023.110418) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **跨人视觉与模态资源。** [面部关键点GAT](https://doi.org/10.1016/j.buildenv.2026.115349)在混合样本划分中取得四类准确率0.97，在LOSO协议下为0.69；同文LOSO的XGBoost为0.61。两组划分展示了同一表征在熟悉人员与留出人员条件下的变化。

  以投票事件关联图像帧，联合报告投票级表现、人体检测覆盖和外部相机结果，可以更完整地描述视觉服务能力。再固定输入，分别调整人员校准与图像特征，有助于定位跨人迁移的有效环节。

  [EEG、HRV与EDA比较](https://doi.org/10.1016/j.bspc.2025.108972)同时报告预测与内存成本，[参与式机器人](https://doi.org/10.1016/j.buildenv.2026.115022)提供身份切换、感知覆盖和人工票。[生理基线校正](https://doi.org/10.1016/j.buildenv.2026.114914)为个人适应增加了可测资源项。

  在同一人员和日期划分下，固定调参次数，形成精度、延迟、佩戴负担、缺失覆盖、基线校准时间和人工反馈的联合面板。再逐项增加模态，比较每单位采集或维护预算带来的收益，按场所选择可持续的配置。


[![将生理通道与模型样本分布联合阅读](assets/figures/physiology-hvac-control-review-2023-fig-05.png)](assets/figures/physiology-hvac-control-review-2023-fig-05.png)

**将生理通道与模型样本分布联合阅读。** HRV与各部位皮温的准确率分布保留均值、离群值和组内n。图中n以模型样本计；传感通道、人员划分和数据规模可在后续同协议比较中逐项固定。

图5 · Dragos-Ioan Bogatu et al. · [Paper](https://doi.org/10.1016/j.buildenv.2023.110418) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **会话覆盖与主观状态。** [Gemma对话偏好研究](https://doi.org/10.1016/j.enbuild.2026.117181)从450条原始轨迹保留411条用于建模，筛选条件涉及四轮后的舒适状态和日志完整性。保留轨迹的温度误差与全会话完成情况共同描述这套交互流程。

  比较对话、固定问卷和主动选样时，同时记录全会话成功率、有效数据覆盖、真人耗时和未来人员表现，可以观察交流成本怎样换取个性化信息。保留完整交互日志，也有助于分析中途退出和重复问询的原因。

  [DC3](https://doi.org/10.1016/j.buildenv.2026.114324)联合热感觉、偏好和可接受性描述21类状态；[个人Oracle](https://arxiv.org/abs/2608.20423)则为冷、保持和暖输出概率。丰富状态与概率表示为主动问询提供不同的接口。

  可设置只有物理传感、允许少量问询、拥有完整主观反馈三种预算，分别评价预测与建议动作。沿每次提问记录状态不确定性下降、人员负担和最终满意度，再按人和建筑留出，让额外反馈的信息价值变得可计量。

- **在线更新与组合留出。** [参与式机器人](https://doi.org/10.1016/j.buildenv.2026.115022)把身份保持与人工票接入长期更新，[多源MLPMixer](https://doi.org/10.1016/j.applthermaleng.2026.133350)用行为伪标签持续调整个人模型。前者提供现场身份与反馈，后者提供源选择和适应机制，二者共同指向持续服务的成本。

  可以固定每周人工票数，分别加入身份修复、相似源选择和在线更新；按完整日期记录覆盖、错配、Macro-F1、校准及人工修正次数。独立保留一组人工评价票，比较伪标签积累、人员变化与时间漂移各自造成的更新需求。

  [五栋大学建筑研究](https://doi.org/10.1016/j.buildenv.2026.114958)的会话ICC为0.163、建筑ICC为0.020；[Shavadan研究](https://doi.org/10.1016/j.enbuild.2026.117242)又展示相同模型在季节与空间组合下的差异。可先按完整会话拆分，再逐步留出建筑、季节和地点，分别比较固定效应、层级模型及少量个人校准。记录来源规模、类别分布与每层新增校准票数，能把泛化表现和适应资源连起来。

  [卧室RuleFit](https://doi.org/10.1016/j.enbuild.2025.116780)以H-statistic及ALE展开温湿风、衣着与代谢之间的交互；[分簇绿化设计](https://doi.org/10.1016/j.buildenv.2026.114664)则按树位、冠幅和覆盖敏感性组织方案。两类任务都适合保留常见组合，并单列新组合测试：固定输入、样本量与搜索预算，比较加性模型和交互模型，再以物理复算或受控暴露测量检查关键组合的响应方向。这样可以把解释图转成下一轮采样和设计实验。

[![传感设备与部署条件](assets/figures/wearable-sensing-actuation-review-2026-fig-10.png)](assets/figures/wearable-sensing-actuation-review-2026-fig-10.png)

**传感设备与部署条件。** 设备家族的出现次数展示实验传感器、商用腕带与其他可穿戴方案的研究分布。

图10 · Yorgos Spanodimitriou et al. · [Paper](https://doi.org/10.3390/s26175640) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 2. 动态暴露：沿整段热历史比较状态变化

- **暴露事件与量表身份。** [日阴边界研究](https://doi.org/10.1016/j.buildenv.2026.115169)用30人、200人次观察响应模式，再预测变化幅度与稳定时间；0.79与0.69对应模式分类结果。动态SET和红外融合则提供了生理状态与多模态表征的连接。

  按整个人和整个事件留出，分别比较日照到遮阴、遮阴到日照的轨迹，可以观察环境切换方向怎样影响适应过程。皮温、热感觉和舒适各自的稳定时间还能为动态采样与控制周期提供依据。

  [降温阶段模型](https://doi.org/10.1016/j.buildenv.2026.114545)将皮温导数与太阳、风联系起来，并同时保留感觉、舒适、可接受性、愉悦和停留意愿。[热应激与感知研究](https://arxiv.org/abs/2607.25850)进一步比较气象驱动对生理指标与主观票的贡献。

  实验可围绕完整升降温事件对齐时间轴，分别分析峰值、滞后、恢复和累计暴露。用同一批人员比较稳态值、导数与事件历史，再把遮阳和气流改动连接到各量表响应，形成设计动作到人的时间过程。


[![沿完整实验链组织动态预测](assets/figures/alliesthesia-aiml-intermittent-cooling-2026-fig-01.png)](assets/figures/alliesthesia-aiml-intermittent-cooling-2026-fig-01.png)

**沿完整实验链组织动态预测。** AIML把实验采集、动态特征、模型比较、SHAP解释和个人校准接成流程。微气候测量、生理状态与主观舒适分别保留自己的时间和量表身份。

图1 · Tongwen Wang et al. · [Paper](https://www.mdpi.com/2076-3298/13/3/147) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **连续时间与轨迹建模。** [16人热泵研究](https://doi.org/10.1016/j.enbuild.2026.118039)报告随机划分准确率96.36%、时间划分65.6%。这一差距让个人历史与后续状态的变化成为模型选择和更新策略的重要研究对象。

  固定训练截止日，分别测试后续时段、新人员与新季节，再记录人体反馈和净能耗，可以建立适应收益随时间衰减的曲线。根据漂移程度安排问询和重训练，有助于把离线模型转为持续运行的服务。

  [冬季骑行研究](https://doi.org/10.1016/j.buildenv.2025.113778)将25人分为18人开发和7人验证，1000米路线串联建筑阴影、树荫与日照。皮温变化率与环境补偿让瞬时状态和历史轨迹进入同一模型。可交叉骑速、遮阴顺序及初始热状态，以整次骑行和整人留出，分别测峰值、转变滞后、恢复时间和累计误差，再把路径改造与穿戴传感配置放入共同预算。


[![按批次保留完整的动态暴露时序](assets/figures/alliesthesia-aiml-intermittent-cooling-2026-fig-03.png)](assets/figures/alliesthesia-aiml-intermittent-cooling-2026-fig-03.png)

**按批次保留完整的动态暴露时序。** 第一批包含准备、制冷与复温，第二批包含准备与制冷，主观投票时刻沿各自暴露段保留。以参与者、批次和完整暴露段为分组键，比较当前状态、固定窗口与热历史表征。

图3 · Tongwen Wang et al. · [Paper](https://www.mdpi.com/2076-3298/13/3/147) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **热历史与可回放记忆。** [RWI-TEH](https://doi.org/10.1016/j.buildenv.2026.114494)保留前一地点温差和同向变化次数，[步行热愉悦](https://doi.org/10.1016/j.buildenv.2026.114434)用蓄热状态连接当前环境与先前暴露。可为每条路径保存“地点—持续时间—环境—活动—投票”序列，在相同终点条件下改变到达顺序及停留时间。按参与者和完整路线留出，分别比较当前状态模型、固定时间窗和累积状态，记录感觉误差、响应延迟、恢复时间与路径接受度。

  [保持动作世界模型](https://arxiv.org/abs/2611.33764)记录延迟热响应，[水力耦合控制](https://arxiv.org/abs/2609.08708)记录设备共享关系，[街谷优化](https://arxiv.org/abs/2609.25953)保留昼夜热事件。可组织“外部条件—先前动作—物理状态—人体活动—响应”的事件记忆，按建筑与完整事件分组。比较固定历史窗、物理隐状态和可检索事件三种表示，在共同观测与计算预算下评价预测、控制及跨建筑迁移；人体反馈用感觉、偏好与接受度分项接入，让序列表示直接对应舒适服务的实际目标。

### 3. 感知与物理：明确测量对象和场景条件

- **数据筛选与量表校准。** [传感配置研究](https://doi.org/10.1016/j.buildenv.2026.114510)从十万余行DBII筛选约1900条完整空调办公记录，在该子集上取得84.51%的成绩。完整记录筛选同时确定了模型接触的人群、气候和传感可得性。

  报告筛选后样本构成，并按建筑与来源留出检验配置，可以把特征贡献转化为有条件的布设建议。现场对照中同时记录设备成本、采集覆盖和预测表现，进一步评价传感配置的实际收益。

  [老年热感觉量表研究](https://doi.org/10.1016/j.buildenv.2026.115325)比较七级、VAS与色温量表，再优化CatBoost。量表决定了标签的分辨率和表达方式，也影响误差统计与模型拟合。

  在同一受试者中交叉安排量表顺序，检验重复性、锚点理解和跨年龄测量一致性，再固定标签及调参预算比较模型，可以将测量质量与算法收益逐项展开。对齐量表后，也更容易组织跨研究的结果汇总。


[![把研究场景和受试构成带入泛化比较](assets/figures/physiology-hvac-control-review-2023-fig-02.png)](assets/figures/physiology-hvac-control-review-2023-fig-02.png)

**把研究场景和受试构成带入泛化比较。** 完整六面板汇总实验类型、衣着、受试规模、年龄、身高以及体重和BMI。各面板保留研究级分布与对应单位，便于为跨场景测试设计共同条件。

图2 · Dragos-Ioan Bogatu et al. · [Paper](https://doi.org/10.1016/j.buildenv.2023.110418) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **生理中间量与辐射暴露。** [生理代理PINN](https://doi.org/10.1016/j.buildenv.2025.113588)把计算生理量引入约束，共同仿真研究则通过固定动作空间评价预测器与PMV控制。中间量让模型的表示、热感觉输出和控制响应之间有了可检查的连接。

  把计算生理量与实测信号对齐，分别统计TSV误差、响应方向和固定控制器下的运行效果，可以追踪物理信息进入模型的具体路径。逐项改变约束权重与测量通道，还能分析可解释性和适应成本的取舍。

  [街景感知研究](https://doi.org/10.1016/j.buildenv.2026.114322)评价观看图像时的热感受，[VisionMRT](https://doi.org/10.1016/j.scs.2026.108016)通过图像几何与辐射模型估计MRT。两条路线分别连接视觉线索和实际辐射环境。

  在同地点、同时间采集照片、辐射测量和独立人体投票，可以研究绿量、颜色与几何遮挡怎样共同影响体验。按天气和活动情景分层，有助于把图像感知模型接入真实空间的舒适设计。


[![把微气候测量对应到实际座位](assets/figures/alliesthesia-aiml-intermittent-cooling-2026-fig-02.png)](assets/figures/alliesthesia-aiml-intermittent-cooling-2026-fig-02.png)

**把微气候测量对应到实际座位。** 实验平面与现场照片共同交代空调位置、座位和仪器部署。结合受试者附近的温湿度、风速、黑球温度与皮温，可以追踪环境暴露怎样进入生理特征。

图2 · Tongwen Wang et al. · [Paper](https://www.mdpi.com/2076-3298/13/3/147) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **视觉情境与昼夜街谷。** [VR办公室研究](https://doi.org/10.1016/j.buildenv.2026.115372)在17°C、50%RH下比较三种视觉版本，[重复热缓解](https://doi.org/10.1016/j.buildenv.2026.114794)同时记录愉悦、缓解和控制程度。两者支持在固定物理暴露下研究情境信息：交叉改变视觉质量、动作选择权和反馈解释，按人保留整段会话。分别预测感觉、偏好、愉悦与缓解，进一步测量下一次自主选择，能把体验变化和控制偏好联系起来。

  [街谷多目标BO](https://arxiv.org/abs/2609.25953)联合搜索峰值气温、最热日后的夜间最低气温与峰值UTCI，墙体热容量、树冠和遮阴在三目标上形成不同组合。可固定街谷方位、天气及水分条件，先用完整热事件评价，再分别加入持续暴露度时和夜间恢复时间。设计比较同时记录50个初始物理评价、自适应采样数与代理不确定度，按相同物理调用预算比较LHS和BO；将建设、灌溉和维护成本接入Pareto筛选，得到可供规划决策选择的配置集合。


[![按季节和运行模式校核辐射代理](assets/figures/sensor-light-pmv-parameters-2026-fig-03.png)](assets/figures/sensor-light-pmv-parameters-2026-fig-03.png)

**按季节和运行模式校核辐射代理。** 六个完整面板比较空气温度与黑球温度的OLS关系，分别保留夏冬季、空调、混合和自然通风条件。两轴均以摄氏度表示，便于将代理误差追踪到后续PMV估计。

图3 · Christos Mountzouris et al. · [Paper](https://www.mdpi.com/2071-1050/18/14/7202) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 4. 预测到控制：追踪反馈如何改变实际动作

- **闭环服务与分层验证。** [穿戴感知综述](https://doi.org/10.3390/s26175640)覆盖117项研究，其中52项建模、5项进入建筑执行；真实部署综述另外整理35项应用。两种范围分别展示了从传感到模型、再到现场执行的研究分布。

  以具体部署流程记录反馈渠道、动作周期、执行设备和独立人体结果，可以把感知精度连接到运行效果。统一比较能耗、舒适、人工干预和服务覆盖，有助于找出闭环中最值得优化的接口。

  [个人—背景协同控制](https://doi.org/10.1016/j.buildenv.2026.114669)连接现场个人模型、辐射末端与模拟冷负荷，[送风逆向设计](https://doi.org/10.1016/j.buildenv.2026.114626)提供CFD代理、策略轨迹和决策树规则，[PET概率模型](https://doi.org/10.1016/j.buildenv.2025.114102)同时描述强度和波动。可在每个接口保留中间输出，分别评价人体投票、代理误差、规则执行、物理场和能源。固定下游控制器，逐项替换预测器或规则，就能定位数据建模怎样影响最终空间服务。


[![连接输入指标、预测评价与自动控制](assets/figures/physiology-hvac-control-review-2023-fig-01.png)](assets/figures/physiology-hvac-control-review-2023-fig-01.png)

**连接输入指标、预测评价与自动控制。** 综述以三列组织个人模型输入、机器学习性能和自动控制。环境、生理、行为与主观反馈可沿预测器和控制接口逐层追踪。

图1 · Dragos-Ioan Bogatu et al. · [Paper](https://doi.org/10.1016/j.buildenv.2023.110418) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **问卷信息与控制接口。** [POUCT控制](https://doi.org/10.1016/j.enbuild.2026.118273)在共同动作与奖励下比较前瞻规划，[六区域残差控制](https://doi.org/10.1016/j.enbuild.2026.117961)复用生理模型策略，[TCI](https://doi.org/10.1155/ina/3317919)提供标准锚定的可解释分数。三者分别显式化规划、区域目标和评价函数。

  可以固定预测器，依次连接代理环境、校准热动态和真实设备，记录概率校准、温度、舒适票、动作切换与电耗。区域目标和个体反馈分别调整，保持共同控制预算，定位收益来自更准的感知、更合适的目标还是更充分的规划。

  [量表信息研究](https://doi.org/10.1016/j.buildenv.2025.114170)用Jensen–Shannon距离比较感觉与偏好分布，再以逻辑信息增益评价量表。三点感觉在原设置中更贴近期望动作，三点与七点的信息量相近。主动问询可以在相同回答预算下，比较直接偏好、三点及七点感觉的条件信息增益、动作方向错误、答题时间和个人重复性。将每次回答带来的决策变化保存下来，可把“多问一条”的价值写成明确的适应曲线。

- **世界模型与执行轨迹。** [ThermoForce](https://arxiv.org/abs/2607.03942)冻结被动预测骨干，用195参数的单调算子学习受迫热响应，并将成对EnergyPlus干预接到BOPTEST闭环。可在相同天气和初态下配对改变设定点，分别评价普通预测、动作效果符号及效果幅度；再固定MPC预算比较干预模型。把激励天数、参数量、闭环越界和耗电一同记录，可以研究少量主动探测如何改善后续决策。

  [ThermoLLM](https://arxiv.org/abs/2606.22911)用空间图和10步历史生成75分钟计划，每15分钟执行当前动作；[在线优化](https://arxiv.org/abs/2611.07777)把每步计算预算接到温度带约束。可固定建筑与扰动，在共同墙钟预算下扫描历史长度、图范围和求解迭代，逐步保存提议动作、校验结果、回退及实际动作。联合记录舒适、能耗和延迟，能定位上下文收益出现于模型决策、执行覆盖还是预算分配。

- **保持动作基线与延迟奖励。** [IEWM–CAL](https://arxiv.org/abs/2611.33764)先预测维持当前动作时的热状态与占用，再对候选动作计算分支优势，并将这条轨迹加入TD-λ目标。可把同一世界模型接入三种控制器：当前状态策略、预测轨迹策略及保持动作参照策略。固定交互步数和天气，分别消融基线输入、训练目标和动作平滑，记录占用预测、提前制冷时机、PPD、耗电与切换次数。按完整占用事件留出，可以研究收益随到达时间误差、热惯性及动作持续时间怎样变化。

### 5. 共享与风险：保留可达上限、联合动作和尾部

- **共享满意与水路耦合。** [群体偏好框架](https://doi.org/10.1016/j.buildenv.2025.113906)用最优温度、敏感性与最大满意率描述群体，并以SAR记录达成程度；[Comfort-Credit](https://doi.org/10.1016/j.buildenv.2026.114922)把工位偏差转为集中式执行优先级。可以固定执行设备和能源预算，逐步增加偏好异质性，联合报告平均满意、最差工位、Gini与SAR。再改变座位分组、局部设备或分区数量，比较每种空间组织能达到的服务上限。

  [水力平衡MPC](https://arxiv.org/abs/2609.08708)让单个阀门动作通过公共水路影响其他散热器流量。可把房间邻接图和设备水路图同时保存，固定传感器、阀门权限与供水上限，逐层加入热耦合、水力耦合及状态估计。预测误差按房间和运行阶段汇总，闭环按最差房间、最大偏差和采样偏差和汇总；再加入房间优先级与阀门切换预算，研究共享资源如何分配给不同舒适需求。

- **局部干预与候选求解。** [局部供热与温度斜坡](https://doi.org/10.1016/j.buildenv.2026.114991)把干预强度与升降温方向交叉，[颈侧送风](https://doi.org/10.1016/j.buildenv.2026.115109)在26/30°C分别评价风感、局部不适和整体接受。可按人建立“整体热状态×局部动作”的响应面，保留热舒适、眼部干涩和部位皮温等分项结果。随后在相同能耗预算下比较恒定动作、状态分段及在线个性化，让模型预测直接连接可接受操作范围和切换频率。

  [层级动作掩码](https://arxiv.org/abs/2603.26050)在动作空间入口限定候选，[在线优化](https://arxiv.org/abs/2611.07777)通过投影组织数值求解，[ThermoLLM](https://arxiv.org/abs/2606.22911)在执行前校验并回退。可在同一环境中逐层组合这些接口，保留候选覆盖、求解可行率、实际动作及舒适越界。按建筑和气候绘制舒适、费用与调用预算曲线，再用人体实验的接受范围独立校准目标，让代理指标和个体反馈都有明确的测量入口。

- **越界时长、幅度与概率。** [DRCC-SAC](https://arxiv.org/abs/2610.25151)把轨迹风险预算与每步动作投影组合起来，表IV同时给出103h/yr越界、0.137°C·h/day偏差幅度和超预算概率。可在相同旅行与天气序列上扫描风险预算、功率上限及投影训练方式，分别画出越界时长、度时和超预算概率随费用的变化。保留投影前后动作、可行动作区间与设备饱和时刻，能将策略选择、执行修正和物理容量连接到同一条轨迹。


[![让允许偏差与覆盖比例成对呈现](assets/figures/sensor-light-pmv-parameters-2026-fig-09.png)](assets/figures/sensor-light-pmv-parameters-2026-fig-09.png)

**让允许偏差与覆盖比例成对呈现。** 横轴为允许的绝对PMV偏差，纵轴为预测落在该范围内的比例。扫描容差可以展开误差覆盖曲线，并与等级准确率及闭环越界时长分别汇报。

图9 · Christos Mountzouris et al. · [Paper](https://www.mdpi.com/2071-1050/18/14/7202) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 6. 决策解释：分别评价概率质量与干预估计

- **有序距离与概率质量。** [有序风险学习](https://doi.org/10.1016/j.buildenv.2026.114426)保留热感觉等级间的距离，概率预测提供每个等级的置信度；控制隔离研究进一步检验预测结果接入执行策略后的作用。它们分别对应方向、幅度和决策风险三个层面。

  固定输入、校准集和报警覆盖率，比较等级距离、冷暖方向错误与尾部风险，再通过同一控制器评价运行收益，可以追踪预测质量怎样转化为动作。对极冷、极热和接近中性的事件分别统计，有助于选择训练代价与控制阈值。


[![从全局与个例联读预测贡献](assets/figures/alliesthesia-aiml-intermittent-cooling-2026-fig-10.png)](assets/figures/alliesthesia-aiml-intermittent-cooling-2026-fig-10.png)

**从全局与个例联读预测贡献。** 决策路径、热图、瀑布图和力图共同保留特征贡献方向与累积预测值。模型归因、主观量表和受控干预效应各有对应的评价协议。

图10 · Tongwen Wang et al. · [Paper](https://www.mdpi.com/2076-3298/13/3/147) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **预测解释与干预效应。** [多季课堂模型](https://doi.org/10.1016/j.enbuild.2026.118138)用SHAP描述室外条件对预测的贡献，室内适应因果图则在给定识别假设下估计暴露效应。两类结果分别帮助理解模型使用的信息和候选干预的作用。

  固定时间尺度、暴露定义和目标人群，分别评价预测误差与干预估计，再通过受控环境变化验证候选机制，可以建立解释到设计的证据链。SET区间按其综合热环境定义报告，并配合空气温度、辐射与风速描述实施条件。

[![把验证设计放进性能解读](assets/figures/wearable-sensing-actuation-review-2026-fig-12.png)](assets/figures/wearable-sensing-actuation-review-2026-fig-12.png)

**把验证设计放进性能解读。** 研究设计、分析选择和报告方式共同影响性能解读，可据此检查样本构成、跨人验证和不确定性。

图12 · Yorgos Spanodimitriou et al. · [Paper](https://doi.org/10.3390/s26175640) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Papers

### 综述

- **[2026-12-01] [Causal inference in indoor thermal comfort research: a scoping review of methods, causal evidence, and reporting](https://doi.org/10.1016/j.buildenv.2026.115323)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115323)

  按PRISMA-ScR梳理61项室内热舒适因果研究，映射干预/输出、因果设计、偏倚控制与透明报告要素。

- **[2026-09-04] [Wearable Sensing for Personal Thermal Comfort in the Built Environment: A Systematic Review of the Gap from Sensing to Actuation](https://doi.org/10.3390/s26175640)** · *Sensors*

  [Paper](https://doi.org/10.3390/s26175640)

  以感知、信号整合、预测和执行四阶段整理117项穿戴研究；其中52项建立预测模型，5项进入建筑执行，3项实现穿戴反馈闭环。

- **[2026-08-04] [Personalized or pragmatic? A critical review of machine learning and metric-based models for indoor thermal comfort estimation](https://doi.org/10.1016/j.buildenv.2026.115080)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115080)

  对照个人机器学习模型与PMV类指标模型，讨论数据、感知和集中式HVAC能力之间的匹配，以及个性化、解释性和可扩展性的取舍。

- **[2026-07-01] [Applications and challenges of machine learning in urban thermal environment: A systematic review](https://doi.org/10.1016/j.scs.2026.107400)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2026.107400)

  按PRISMA从3299项检索文献筛493项研究，归纳热环境预测/模拟、城市空间和建筑形态、热脆弱性/舒适评估等主题及解释/优化趋势。

- **[2026-04-01] [Hybrid Reinforcement Learning for occupant-centric building control: A review and deployment framework for co-optimizing energy, comfort, and indoor air quality](https://doi.org/10.1016/j.apenergy.2026.127392)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2026.127392)

  梳理七十余项RL/混合RL研究的状态、动作、奖励与数据获取，区分系统导向和住户导向，并讨论实楼训练部署。

- **[2026-02-15] [Real-world implementation of personal thermal comfort models in building thermal systems control: A systematic review](https://doi.org/10.1016/j.buildenv.2025.114187)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.114187)

  综合35项真实建筑个人舒适模型控制应用，对照输入、控制逻辑及舒适/能耗结果，并讨论HVAC与PCS分时协作。

- **[2026-01-15] [Physiological-based personal thermal comfort models: A review of sensing systems, data preprocessing, and modeling approaches](https://doi.org/10.1016/j.enbuild.2025.116690)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116690)

  沿传感、预处理和模型建立梳理生理个人舒适模型，强调测量误差与生理—主观体验的自然时滞应区别处理。

- **[2026-01-01] [Thermal comfort assessment based on occupants’ action recognition using computer vision - A review](https://doi.org/10.1016/j.buildenv.2025.113809)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.113809)

  整理视觉采集、热适应动作识别、动作到舒适映射与HVAC接口，讨论多模态、轻量模型和隐私处理。

- **[2025-12] [Developing a taxonomy for vision-based personal thermal comfort: A guiding systematic review for detection, prediction, and control](https://doi.org/10.1016/j.enbuild.2025.116408)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116408)

  以检测、预测和控制组织视觉个人热舒适研究，连接非接触感知、主观反馈与建筑动作的不同证据。

- **[2025-11-19] [Localized thermal control for global impact: A meta-analytical review of thermal comfort and energy performance of personal comfort systems](https://doi.org/10.1016/j.apenergy.2025.127051)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2025.127051)

  综合64项研究，比较PCS对热感觉、总体舒适及温度阈值的影响，提出舒适温度位移系数CCTS，连接个人调节与HVAC设定点范围。

- **[2025-09-01] [Evaluating Personal Comfort Systems Performance – A Design of Experiments based Review](https://doi.org/10.1016/j.buildenv.2025.113415)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.113415)

  从实验计划、实施和分析整理83项包含人体受试者的PCS评价，覆盖设备、主观与生理响应及热愉悦等条件。

- **[2025-06-01] [Progress in data-driven thermal comfort analysis and modeling](https://doi.org/10.1016/j.enbuild.2025.115599)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.115599)

  归纳环境和人体输入、舒适输出、机器学习算法、数据来源及评价指标，为明确模型比较条件提供总览。

- **[2023-07-01] [Off-the-shelf wearable sensing devices for personalized thermal comfort models: A systematic review on their use in scientific research](https://doi.org/10.1016/j.jobe.2023.106379)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2023.106379)

  系统整理35项使用市售穿戴设备的研究，区分生理关联、模型验证、数据采集及HVAC控制四种用途。

- **[2023-07] [Human physiology for personal thermal comfort-based HVAC control – A review](https://doi.org/10.1016/j.buildenv.2023.110418)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2023.110418)

  梳理生理指标、个人舒适模型及自动HVAC控制实例，讨论测量位置、人体差异和环境情境对部署的影响。


[![同时说明主观任务和标签粒度](assets/figures/physiology-hvac-control-review-2023-fig-08.png)](assets/figures/physiology-hvac-control-review-2023-fig-08.png)

**同时说明主观任务和标签粒度。** 热满意、热感觉、热舒适和热偏好分别按等级数汇总模型准确率，n计模型样本。保留任务名称、等级定义与组内样本量，可以组织清楚的跨研究比较。

图8 · Dragos-Ioan Bogatu et al. · [Paper](https://doi.org/10.1016/j.buildenv.2023.110418) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2023-01-15] [Personal thermal comfort models based on physiological measurements – A design of experiments based review](https://doi.org/10.1016/j.buildenv.2022.109919)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2022.109919)

  以实验设计框架拆解2010–2022年的74项生理个人舒适研究，比较计划、实验次序、刺激与变量设置。

- **[2022-06] [Data-driven personal thermal comfort prediction: A literature review](https://doi.org/10.1016/j.rser.2022.112357)** · *Renewable and Sustainable Energy Reviews*

  [Paper](https://doi.org/10.1016/j.rser.2022.112357)

  系统整理25项个人热舒适研究的实验设计、数据收集和建模，讨论个体间/个体内差异及在线学习。

- **[2022-01] [A systematic review of personal thermal comfort models](https://doi.org/10.1016/j.buildenv.2021.108502)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2021.108502)

  系统整理37篇个人舒适模型论文的数据收集、人群、气候、输入输出、算法、指标及最终应用。

- **[2019-04-01] [Human-in-the-loop HVAC operations: A quantitative review on occupancy, comfort, and energy-efficiency dimensions](https://doi.org/10.1016/j.apenergy.2019.01.070)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2019.01.070)

  用五层分类连接占用/舒适模态、楼宇类型、测量技术、感知性能与HVAC运行性能，并区分仿真和现场评价。

- **[2018-03] [Personal comfort models – A new paradigm in thermal comfort for occupant-centric environmental control](https://doi.org/10.1016/j.buildenv.2018.01.023)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2018.01.023)

  将个体作为模型分析单位，组织日常反馈、IoT与机器学习、持续学习以及控制系统集成的研究框架。

- **[2012-04] [Outdoor thermal comfort and outdoor activities: A review of research in the past decade](https://doi.org/10.1016/j.cities.2011.08.006)** · *Cities*

  [Paper](https://doi.org/10.1016/j.cities.2011.08.006)

  从行为视角连接室外热感知与活动/空间使用，讨论常用评估方法及规划预测工具需求，强调气候与行为共同影响户外体验。

- **[1973-10] [Assessment of man's thermal comfort in practice](https://doi.org/10.1136/oem.30.4.313)** · *British Journal of Industrial Medicine*

  [Paper](https://doi.org/10.1136/oem.30.4.313)

  总结生理与环境舒适条件，并以图示和实例讨论热舒适评价在实践中的使用，为传统基线提供历史阅读入口。

### 理论与现场数据

- **[2026-12-01] [Elderly thermal sensation: Determination of the optimal measurement method and establishment of a CatBoost-HHO prediction model](https://doi.org/10.1016/j.buildenv.2026.115325)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115325)

  比较老年人的七级、VAS与色温量表，以偏最小二乘检验客观变量关联，再用HHO优化CatBoost预测热感觉。

  将七级、VAS和色温量表的范围及转换规则随误差列出。固定人员划分与HHO搜索预算，比较量表重复性、客观变量关联和CatBoost预测；按年龄与个体反应差异检查校准。

- **[2026-11-01] [Development of an indoor adaptive thermal comfort model using the causal diagram method](https://doi.org/10.1016/j.enbuild.2026.118097)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118097)

  以ASHRAE DBII和因果图提出并检验室内暴露主导热适应的假设，从完整图简化识别问题并构造室内适应模型。

  先规定室内暴露、混杂集合和时间尺度，再比较因果图简化与模型拟合。19–28°C保留SET量纲；按建筑和气候划分数据，记录效应敏感性、预测误差及SET到实际运行条件的转换。

- **[2026-11-01] [Climatic, environmental and personal determinants of thermal sensation in naturally-ventilated classrooms: Evidence from a multi-season field study using explainable machine learning](https://doi.org/10.1016/j.enbuild.2026.118138)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118138)

  在印度自然通风课堂的多季现场反馈中比较中性/舒适区间，以XGBoost–SHAP研究气候、环境和个人变量。

  1605条现场记录与独立参与人数分列。按季节、人员和教室留出，分别报告TSV误差、中性/可接受区间及SHAP预测归因；气候暴露分析同时记录混杂与输入范围。

- **[2026-09-22] [Analysis of trade-offs in urban heat mitigation using a Bayesian Optimization framework for an urban canopy layer model](https://arxiv.org/abs/2609.25953)** · *arXiv*

  [Paper](https://arxiv.org/abs/2609.25953) · [PDF](https://arxiv.org/pdf/2609.25953) · [Code](https://github.com/Rebwalter/ReSpaceInteraction)

  将UT&C物理模型接到高斯过程、期望改进与增广Tchebycheff标量化，联合搜索昼间峰值气温、最热日后夜间最低气温和峰值UTCI；Pareto曲面连接热储存、遮阴及蒸散。

- **[2026-09-01] [Mixed-effects and clustering approaches to thermal comfort in Indian university buildings](https://doi.org/10.1016/j.buildenv.2026.114958)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114958)

  线性混合效应模型分解建筑与会话差异，PCA整理热负荷、风感和湿感，K-means识别三类当次感知组合。

- **[2026-08-15] [A dynamic thermal comfort model for energy flexibility in buildings with open-source implementation](https://doi.org/10.1016/j.buildenv.2026.114840)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114840)

  基于四节点体温调节构造动态扩展SET，结合渐变、阶跃和周期温度实验，为需求响应提供生理动态对照。

- **[2026-07-28] [From Heat Stress to Perception: Interpretable Data-Driven Models of Human Thermal Sensation](https://arxiv.org/abs/2607.25850)** · *arXiv*

  [Paper](https://arxiv.org/abs/2607.25850) · [PDF](https://arxiv.org/pdf/2607.25850)

  PCE代理支持Sobol方差分解，MLP提供五等级热感觉分类；用共同气象输入比较PET、SET、UTCI和主观票的驱动及交互。

- **[2026-06] [A dual-path model for predicting local thermal sensation of the elderly in cold environments: integrating thermal history and cold load](https://doi.org/10.1016/j.enbuild.2026.117428)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117428)

  以30名老年人的九种温度变化工况，构造区分降温与回暖的局部热感觉双路径非线性模型，纳入热历史与冷负荷。

- **[2026-05-25] [Is there short-term adaptation to repeated thermal stress relief and pleasure? First insights from an experimental study](https://doi.org/10.1016/j.buildenv.2026.114794)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114794)

  以贝叶斯分析关联热应激降低、重复次数及个人控制程度，同时记录热感觉、愉悦、缓解、手部皮温和心率变异。

  60人、八个各15分钟的应激/缓解序列；四个低控制、四个高控制条件，序列属于同一人体实验内的重复。 保留人和序列层级，交叉比较缓解幅度、节奏与可控性；分别建模感觉、愉悦及缓解，记录后续选择与自适应控制偏好。

- **[2026-05-15] [A thermal history-incorporated RWI model for dynamic thermal comfort in transportation-commercial integrated continuous underground spaces](https://doi.org/10.1016/j.buildenv.2026.114494)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114494)

  跟踪热环境、代谢和热感觉，以相邻地点的阶跃温差及同向变化累积次数量化热历史，分步修订RWI并形成RWI-TEH。

  现场连续暴露同时包含温度、相对风速及湿度变化；理论、经验及历史修订是逐级模型。 按参与者与完整路径划分数据，固定当前环境输入，依次加入前序温差、持续时间及同向次数；联合评价TSV误差、转折延迟和路径外泛化。

- **[2026-05-01] [Thermal comfort on the move: Understanding thermal alliesthesia on urban walking routes](https://doi.org/10.1016/j.buildenv.2026.114434)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114434)

  以人体热储存刻画转场中的累积热状态，分析其与舒适投票的分区关系，连接时间顺序和空间微气候。

  研究共51名受试者，数据覆盖三个季节；热储存单位为W/m²，舒适投票与当前气象、前序暴露共同组织。 在同一路径固定站点条件，比较不同顺序及停留时间；按人和季节留出，记录蓄热轨迹、愉悦/舒适峰值、恢复时间和路线接受。

- **[2026-03-27] [A Thermal Comfort Index for Healthy Indoor Environments: An Interpretable, Simulation-Based Mixture-of-Experts Model](https://doi.org/10.1155/ina/3317919)** · *Indoor Air*

  [Paper](https://doi.org/10.1155/ina/3317919)

  混合专家以中性温度偏移为门控，形状受约束的加性模型结合整体热负荷、局部不均匀和暴露过程，输出有界分数与三个等级。

- **[2026-03-01] [Quantifying the consistency and informativity of thermal sensation votes for comfort-driven building control](https://doi.org/10.1016/j.buildenv.2025.114170)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.114170)

  用热偏好票表示期望调整方向，以Jensen–Shannon距离量化感觉量表与偏好的温度分布差异，再用逻辑感知信息增益比较三点及七点量表。

- **[2026-02-15] [Spatiotemporal prediction of thermal comfort in open-plan offices: A data-efficient framework integrating machine learning and modified PMVst model](https://doi.org/10.1016/j.buildenv.2025.114167)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.114167)

  基于武汉开放办公全年现场数据，组合环境时序预测、稀疏空间插值与修正PMVst，区分环境参数和人体热感觉任务。

  武汉单个开放办公室的全年数据同时支撑时间预测和空间插值。环境参数R²、热感觉分类与PMVst误差分别报告；比较可增加位置留出、时间留出和新人员测试。

- **[2025-11-01] [Physics-Informed Neural Networks for robust thermal comfort prediction: Overcoming data quality limitations through physiological constraints](https://doi.org/10.1016/j.buildenv.2025.113588)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.113588)

  由Gagge/JOS-3计算生理代理，将核心/皮温和湿润度等中间输出与TSV联合建模，并加入能量平衡及范围软约束。

- **[2021-01] [Thermoregulation model JOS-3 with new open source code](https://doi.org/10.1016/j.enbuild.2020.110575)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2020.110575) · [Code](https://github.com/TanabeLab/JOS-3)

  JOS-3以17个身体部位及全身热调节模拟皮温、核心体温和出汗，提供非均匀与瞬态边界条件下的Python实现。

- **[2020-07] [pythermalcomfort: A Python package for thermal comfort research](https://doi.org/10.1016/j.softx.2020.100578)** · *SoftwareX*

  [Paper](https://doi.org/10.1016/j.softx.2020.100578) · [Project](https://pythermalcomfort.readthedocs.io/) · [Code](https://github.com/pythermalcomfort/pythermalcomfort)

  以Python实现常用热舒适指标与相关物理量，为PMV/PPD、自适应及其他模型比较提供可复用计算基础。

  以2020软件论文为版本起点，随结果记录库版本、函数、标准选项及输入单位。用相同环境和人体参数交叉计算PMV/PPD、自适应指标与参考算例，检查边界输入、数值一致性和批量处理成本。

- **[2020-05] [Dimension analysis of subjective thermal comfort metrics based on ASHRAE Global Thermal Comfort Database using machine learning](https://doi.org/10.1016/j.jobe.2019.101120)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2019.101120) · [Dataset](https://github.com/CenterForTheBuiltEnvironment/ashrae-db-II)

  以PCA分析主观热体验至少两个主要维度，并用逻辑回归/SVM从热感觉与舒适推断可接受性和偏好，为问卷与交互标签选择提供依据。

- **[2019-04-15] [Analysis of the accuracy on PMV – PPD model using the ASHRAE Global Thermal Comfort Database II](https://doi.org/10.1016/j.buildenv.2019.01.055)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2019.01.055)

  利用ASHRAE Database II评价PMV与PPD的现场预测表现，把传统指标的实测检验与使用条件带入个人建模比较。

- **[2018-09] [Development of the ASHRAE Global Thermal Comfort Database II](https://doi.org/10.1016/j.buildenv.2018.06.022)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2018.06.022) · [Code](https://github.com/CenterForTheBuiltEnvironment/ashrae-db-II) · [Dataset](https://github.com/CenterForTheBuiltEnvironment/ashrae-db-II)

  汇集室内环境实测与同期主观热反应投票，提供多条件字段与开放数据，支持群体和数据驱动模型研究。

- **[2010-02] [Thermal sensation and comfort models for non-uniform and transient environments: Part I: Local sensation of individual body parts](https://doi.org/10.1016/j.buildenv.2009.06.018)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2009.06.018)

  以19个局部身体部位的皮温、平均皮温及动态生理变化建立局部热感觉模型，为非均匀、瞬态环境提供人体响应基线。

- **[2010-02] [Thermal sensation and comfort models for non-uniform and transient environments, part II: Local comfort of individual body parts](https://doi.org/10.1016/j.buildenv.2009.06.015)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2009.06.015)

  在非均匀与瞬态条件下，将局部感觉和整体热状态映射为局部舒适，表示部位间不同的冷暖偏好与非对称响应。

- **[2010-02] [Thermal sensation and comfort models for non-uniform and transient environments, part III: Whole-body sensation and comfort](https://doi.org/10.1016/j.buildenv.2009.06.020)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2009.06.020)

  将局部感觉与舒适聚合为整体响应，区分一致/相反局部热感觉，以及稳态不适主导与瞬态/可控环境的舒适判断。

- **[1998] [Developing an adaptive model of thermal comfort and preference](https://researchers.mq.edu.au/en/publications/developing-an-adaptive-model-of-thermal-comfort-and-preference/)** · *ASHRAE Transactions*

  [Paper](https://researchers.mq.edu.au/en/publications/developing-an-adaptive-model-of-thermal-comfort-and-preference/) · [Project](https://cbe.berkeley.edu/research/adaptive-comfort-model/)

  利用全球现场研究考察背景与热历史对热期望/偏好的影响，发展自适应模型，连接室内接受条件与环境适应过程。

### 个人模型与迁移

- **[2026-12] [Explainable machine learning for thermal comfort modelling in warm-humid mixed-mode buildings](https://doi.org/10.1016/j.enbuild.2026.118298)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118298)

  以印度湿热地区混合运行教学楼的经验数据预测TSV与TPV，关注间歇分体空调、风扇及自然通风下的可解释紧凑模型。

  将TSV与TPV作为独立目标，按间歇空调、风扇及自然通风组织测试。共享特征和调参预算，对照紧凑输入与完整输入，再以整人、日期和建筑留出评价模型迁移及解释稳定性。

- **[2026-11-15] [Scenario-aware thermal discomfort assessment across heterogeneous building operation modes: Evidence from the ASHRAE Global Thermal Comfort Database II](https://doi.org/10.1016/j.scs.2026.108061)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2026.108061) · [Dataset](https://github.com/CenterForTheBuiltEnvironment/ashrae-db-II)

  LightGBM–MLP–逻辑回归集成利用运行模式、气候、季节和建筑类型，20,078记录采用五折建筑分组；模型开发、校准与阈值选择限制在训练折。

  20,078条记录采用建筑分组五折评价，建筑留出BAcc为0.695，严格地理留出为0.540。校准、阈值和模型选择在训练折内进行，运行模式与地区分别构成泛化轴。

- **[2026-11-01] [Transient thermal sensation of pedestrians at sun-shade boundaries: response patterns, predictive factors, and process modeling](https://doi.org/10.1016/j.buildenv.2026.115169)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115169)

  以30人、200人次的日照—遮阴双向过渡实验识别三种响应模式，再回归变化幅度、稳定时间和稳态感觉以重建轨迹。

  30人、200人次构成三种响应模式的评价；0.79/0.69对应按人员分组的模式分类。将日照到遮阴及反向过渡分列，联合比较模式识别、感觉幅度、稳定时间和完整TSV轨迹，并按人及季节留出。

- **[2026-10-01] [Addressing data sparsity in thermal comfort evaluation: A dynamic constraint relaxation framework using large language models](https://doi.org/10.1016/j.buildenv.2026.115106)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115106) · [Dataset](https://github.com/CenterForTheBuiltEnvironment/ashrae-db-II)

  Agentic RAG将自然语言/软件请求统一为查询，动态放松约束检索DBII代理群体，并用代码节点形成群体TSV概率分布。

- **[2026-10] [A dynamic adaptive multi-source aggregated transfer learning framework for individual thermal comfort prediction](https://doi.org/10.1016/j.applthermaleng.2026.133350)** · *Applied Thermal Engineering*

  [Paper](https://doi.org/10.1016/j.applthermaleng.2026.133350)

  TCMLPMixer学习舒适因子交互，相似性选择迁移源，并依目标数据量调整微调策略；行为派生伪标签支持持续在线更新。

  相同模态和相近模型规模下，相对DNN提高7.40个百分点；有限目标数据下，相对DNN迁移模型提高4.82个百分点。在线更新准确率79.63%→92.57%，对应作者的目标域评价过程。 按人员和连续日期划分，在同一反馈预算下消融源选择、交互建模和伪标签；用独立人工票核对更新前后校准与累计错误。

- **[2026-08-19] [From Thermal Preference Prediction to Adaptive Thermal Intervention: A Reinforcement Learning Approach Using Physiological and Environmental Sensing](https://arxiv.org/abs/2608.20423)** · *arXiv*

  [Paper](https://arxiv.org/abs/2608.20423) · [PDF](https://arxiv.org/pdf/2608.20423)

  先为每人选取Comfort Oracle，输出冷、保持和暖三种偏好概率，再比较Contextual Bandit、Q-learning与DQN的干预幅度和稳定性。

- **[2026-07] [Thermal comfort prediction with limited local data utilizing heterogeneous external sources via federated learning](https://doi.org/10.1016/j.jobe.2026.117022)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.117022)

  FedEL用目标主机自身数据评价外部客户端更新，并按对主机的预测效用整合更新，比较本地丰富/有限数据下的非IID多源协作。

  目标主机用自身数据评价外部客户端更新。比较可固定主机标签量、客户端组成与通信轮数，分别报告本地模型、协作模型及新个体或新楼测试的结果。

- **[2026-07] [Prediction of the elderly's occupancy pattern and dynamic thermal sensation in nursing home – A case in Chongqing](https://doi.org/10.1016/j.jobe.2026.117019)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.117019) · [Project](https://discovery.ucl.ac.uk/id/eprint/10229685/)

  在重庆养老院冬夏分别16人的调查中，以Markov链建模房间占用，再结合环境、生理、行为与时空变量预测热感觉。

  冬季与夏季各16人的调查按季节列账，身份对应关系单独记录。占用Markov链和热感觉预测分别评价，重采样在训练折内完成，再测试季节与房间迁移。

- **[2026-06-25] [A machine learning approach for predicting thermal and visual comfort in naturally ventilated hospital buildings in rural regions](https://doi.org/10.1016/j.buildenv.2026.114663)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114663)

  在孟加拉自然通风乡村医院的529条现场反馈上比较六类模型，分别预测热舒适与视觉舒适，并分析环境/建筑变量。

  孟加拉自然通风乡村医院提供529条现场反馈。热舒适与视觉舒适分别建模和评价，比较可按人员与日期分组，并将特征选择与模型调参限制在训练数据内。

- **[2026-06-15] [Deciphering thermal sensation under winter demand response: Physiological-psychological drivers and prediction models](https://doi.org/10.1016/j.enbuild.2026.117461)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117461)

  以42人的稳态—预热—保持—降温气候室实验分析生理/心理响应，结合LASSO热历史与随机森林建立情境化TSV模型。

  42人的实验分稳态、预热、保持和降温阶段，保持温度为25–29°C。比较可在相同温度轨迹下改变1/3/5分钟历史输入，观察各阶段误差、恢复速度与人员差异。

- **[2026-06-01] [Personalized thermal comfort elicitation for human-centric building environments with low-cognitive-load conversational AI](https://doi.org/10.1016/j.buildenv.2026.114586)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114586)

  LTPref-BOUNCE结合多智能体语言模型、主动问询与贝叶斯不确定性缩减，从简短对话推断个人中性温度和敏感度。

  1680组模拟与15名真人的受控实验分别报告，约四轮收敛属于模拟问询结果。比较可固定交互轮数与反馈时间，联合评价中性温度、敏感度、不确定性和用户负担。

- **[2026-06] [Thermal comfort model for exercisers that uses Machine learning with integrated Bayesian optimization and SHAP: A case study of badminton players](https://doi.org/10.1016/j.enbuild.2026.117373)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117373)

  在羽毛球运动现场数据中比较贝叶斯优化后的分类模型，分别预测热感觉与舒适，并用SHAP分析活动情境的输入贡献。

  按预测时刻列出运动前后主观反馈的可用性，固定贝叶斯调参预算。热感觉与舒适分别报告十折、整人和整场馆评价；比较有反馈与仅环境/活动输入的精度及用户负担。

- **[2026-05-01] [A data-driven comparison of thermal comfort in underground and aboveground residential spaces in a hot and semi-humid climate](https://doi.org/10.1016/j.enbuild.2026.117242)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117242)

  将夏冬、地下及地上组合为四组现场数据，Optuna调优六类模型，以五折分层交叉验证比较热感觉分类和不平衡类别表现。

  夏季地上最高准确率约0.89、Shavadan约0.69；冬季地上约0.75–0.77。各场景的响应分布和少数类表现分开记录。 固定每类样本数和搜索次数，比较场景内交叉验证、跨空间与跨季节迁移；联合报告Macro-F1、校准、各类召回及物理温度稳定性。

- **[2026-04-01] [Thermal comfort prediction under summer overheating conditions in naturally ventilated residential buildings in cold regions: A long-term tracking study](https://doi.org/10.1016/j.jobe.2026.115981)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.115981)

  在寒冷地区24处住宅的夏季长期环境与问卷记录中比较aPMV和八类机器学习模型，并考察室外温度输入。

  24处住宅提供7926条夏季跟踪记录。比较可分别记录住户、住宅和投票事件，将客观过热暴露与人体反馈并列，并设置住宅留出和后续时间测试。

- **[2026-04] [Integrating LDA clustering and autoencoder-based transfer learning for thermal comfort prediction](https://doi.org/10.1016/j.buildenv.2026.114325)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114325)

  用LDA潜在主题组织实验个体数据，以公共热舒适数据库训练自编码表示，再为个人热感觉集成分类迁移特征。

  LDA分组、自编码表示与个人适应分别记录拟合数据和目标反馈量。可固定目标个体标签预算，比较公共表示、相近源组选择和个人更新，再以整人及时间留出评价。

- **[2026-04] [Conversational preference learning for personalized thermal comfort control with a lightweight large language model](https://doi.org/10.1016/j.enbuild.2026.117181)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117181)

  从四轮办公温度调整与自然语言反馈构造偏好轨迹，以LoRA微调Gemma-2-2B，将交互历史映射为舒适目标温度。

  450条原始轨迹与411条保留轨迹分别作为分母，四轮交互的目标温度误差随会话完成率列出。按人和日期留出，并共同记录持续不舒适、日志完整性、反馈轮数和目标温度校准。

- **[2026-03-15] [Understanding how data preprocessing pipelines affect machine learning models on feature-rich thermal comfort prediction](https://doi.org/10.1016/j.jobe.2026.115771)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.115771)

  在一个夏季厨房数据集上比较672项预处理配置与RF、XGBoost、SVM、ANN，区分类平衡、缩放、特征约简及其顺序对各模型的影响。

  单个夏季厨房数据集来自12名成人，672项配置属于预处理搜索。比较可在训练折内选择平衡、缩放、特征约简及顺序，保留独立测试，并逐模型报告配置敏感性。

- **[2026-03-01] [Enhancing cross-individual generalizability of thermal sensation prediction in dynamic environments: integrating physiological, emotional, and environmental features](https://doi.org/10.1016/j.buildenv.2026.114210)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114210)

  在动态温度下联合生理、情绪和环境信息建立个人及陌生人员模型，引入温度变化方向并研究精简特征集。

  个人模型与陌生人员模型分别评价，情绪、生理和温度变化方向作为独立输入组。比较可记录情绪反馈的获得时点和成本，再以整人留出及输入消融分析各模态贡献。

- **[2026-02-15] [Limitations of widely used machine learning algorithms for modeling personal thermal preferences](https://doi.org/10.1016/j.enbuild.2025.116889)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116889)

  以ECOBEE恒温器数据比较十类常用算法与ComfortGPT，分别考察未见环境范围、随时间变化及少样本的设定点预测。

- **[2026-02-15] [On-site measurement and machine learning prediction of age-specific outdoor thermal and humidity comfort in urban microclimates in summer](https://doi.org/10.1016/j.buildenv.2026.114199)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114199)

  在12人、12天室外实验中联合环境、生理与投票，比较年龄分组的热舒适和湿感觉模型，并进行贝叶斯调参与类别重采样。

  12人、12天实验包含青年与老年各6人，热舒适和湿感觉的记录分别计量。比较可固定天气与活动条件，按人员和日期留出，同时报告年龄组误差与不确定性。

- **[2026-02-01] [Modeling and prediction of thermal comfort in outpatient hospital settings based on multimodal field-measured data](https://doi.org/10.1016/j.enbuild.2025.116794)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116794)

  基于医院候诊区三个月的11088条有效记录，以CNN-LSTM-MAML进行短时热响应预测，并比较精简输入。

  三个月候诊区数据包含11088条有效记录，短时预测关注30分钟时域。比较可按人员、日期和输入可见时点分组，分别评价元学习适应与精简传感输入。

- **[2026-02-01] [Exploring the main and interaction effects of key factors on bedroom thermal perception using an interpretable machine learning approach](https://doi.org/10.1016/j.enbuild.2025.116780)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116780)

  RuleFit学习卧室热感知，H-statistic与ALE解析温湿风、衣着和代谢率的主效应及交互；按组合水平观察响应方向。

  数据库总量41977条覆盖49城五气候区，实际建模取清洗后的卧室子集；两因子和三因子交互分别比较，总库规模与卧室有效样本各有单位。 按住户、城市与季节留出，固定特征与搜索预算，对照加性、RuleFit及带显式交互模型；在常见组合和稀有组合上分别报告误差及交互稳定性。

- **[2026-01-15] [Advancing thermal and humidity comfort assessment in hot-humid climates in summer through machine learning](https://doi.org/10.1016/j.buildenv.2025.113947)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.113947)

  基于湿热地区夏季现场数据，分别建立自然通风和空调条件下的热感觉、湿感觉模型，以特征消融及MLP迁移比较输入组合。

  分别报告热感觉与湿感觉的输出尺度、错误率和类别分布。共享夏季现场样本，对照自然通风与空调输入组合，再按人员、建筑和地区留出，观察MLP迁移所需的目标标签预算。

- **[2026-01-15] [Dynamic thermal sensation model during speaking behaviours of occupants using machine learning](https://doi.org/10.1016/j.enbuild.2025.116702)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116702)

  在30人、20/24/28°C与静默/演说/交谈实验中比较三类模型，检验行为迁移及显式活动类型输入的作用。

  静默DRF准确率79%、演说43%和交谈45.3%按行为条件分列。将整人留出与跨行为测试交叉，固定生理和环境输入，并单独评价活动识别及显式活动标签带来的收益。

- **[2026-01] [Multi-source domain adaptation for personalized thermal comfort prediction using wearable sensors](https://doi.org/10.1016/j.enbuild.2025.116718)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116718)

  SMAT以CNN–LSTM提取特征，通过LMMD选择和对齐相近源个体，使用无标签目标个体数据完成适应。

  适应阶段使用目标个体的无标签数据。可分别记录无标签时长、源个体选择与更新成本，以同一目标轨迹比较源模型、选择性对齐及目标适应，现场和气候室各自评价。

- **[2025-11-15] [Federated machine learning for indoor thermal comfort: Real-time zone-based personalization and HVAC control](https://doi.org/10.1016/j.jobe.2025.114476)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2025.114476)

  以梯度提升回归为基础，用TSV、服装/代谢及环境输入做客户端增量个性化，利用五客户端模拟比较预测、校准和规则/滞回控制动作。

- **[2025-10-27] [Enhancing thermal comfort in shared building spaces: A group thermal preference framework and optimization strategies](https://doi.org/10.1016/j.buildenv.2025.113906)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.113906)

  用最优温度、热敏感性、最大满意率刻画群体，再随机组合人数与偏好差异；SAR按群体可达满意水平归一化评价结果。

- **[2024-07-03] [Data-efficient comfort modeling: Active transfer learning for predicting personal thermal comfort using limited data](https://doi.org/10.1016/j.enbuild.2024.114507)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2024.114507) · [Code](https://github.com/ideas-lab-nus/ComfortPredict-ActiveTL) · [Dataset](https://github.com/ideas-lab-nus/ComfortPredict-ActiveTL/tree/main/data)

  结合ASHRAE预训练、CNNLSTM迁移与委员会主动选样，在目标数据9.8%的反馈预算下评价热偏好、可接受性和风偏好。

- **[2022-11-25] [Personal comfort models based on a 6‐month experiment using environmental parameters and data from wearables](https://doi.org/10.1111/ina.13160)** · *Indoor Air*

  [Paper](https://doi.org/10.1111/ina.13160) · [Code](https://github.com/FedericoTartarini/dorn-longitudinal-tc-study) · [Dataset](https://github.com/FedericoTartarini/dorn-longitudinal-tc-study)

  跟踪20人在住宅与办公室180天的环境、穿戴信号及即时问卷，逐人比较七类模型和反馈样本量，提供纵向开放数据。

- **[2022-01] [Prediction of individual thermal comfort based on ensemble transfer learning method using wearable and environmental sensors](https://doi.org/10.1016/j.buildenv.2021.108492)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2021.108492)

  将穿戴与环境输入的CNN-SVM预训练模型进行集成迁移，研究少量、不平衡目标数据下的两名目标使用者。

- **[2020-08] [A machine learning approach to predict outdoor thermal comfort using local skin temperatures](https://doi.org/10.1016/j.scs.2020.102216)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2020.102216)

  HMOTSP以SVM结合局部皮温与热负荷比较室外热状态预测，考察单部位与两部位皮温的差异，显示暴露部位和传感组合的作用。

- **[2019-07-18] [Personal thermal comfort models with wearable sensors](https://doi.org/10.1016/j.buildenv.2019.106281)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2019.106281)

  在14人的2–4周日常活动中采集皮温、心率和环境信号，比较逐人热偏好模型，并分析反馈量与传感部位。

- **[2018-02] [Personal comfort models: Predicting individuals' thermal preference using occupant heating and cooling behavior and machine learning](https://doi.org/10.1016/j.buildenv.2017.12.011)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2017.12.011)

  利用个人舒适系统的加热/制冷行为等现场数据，比较6类学习算法预测个人热偏好，推进由群体平均到个体响应的建模。

### 视觉与生理感知

- **[2026-12-01] [A graph attention-based framework for explainable thermal comfort prediction using infrared facial landmarks](https://doi.org/10.1016/j.buildenv.2026.115349)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115349)

  以灰度热像定位面部关键点并构建解剖图，融合局部温度差、姿态与全局环境/个人特征，用多头GAT进行四类热感觉预测。

  混合样本准确率0.97与整人留出0.69对应两种划分。比较可保留相同人员和帧集合，把检测、关键点定位与分类三个阶段的成功率和误差分开，联报完整管线结果。

- **[2026-11-01] [A physics-guided hybrid model for core body temperature estimation: Thermoregulation model with residual learning](https://doi.org/10.1016/j.eswa.2026.133001)** · *Expert Systems with Applications*

  [Paper](https://doi.org/10.1016/j.eswa.2026.133001)

  以心率和头部皮温驱动显式两节点生理模型，再用轻量神经残差纠正核心体温，按参与者划分并测试心率噪声。

- **[2026-10-07] [A virtual reality study on the influence of indoor visual quality on thermal comfort perception](https://doi.org/10.1016/j.buildenv.2026.115372)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115372)

  在相同办公室的Base、Cozy及Industrial视觉版本中比较热感觉、整体舒适和偏好，同时记录皮温及心率。

  30人，在17°C、50%RH舱内经历三个15分钟场景；每5分钟采集主观响应，视觉刺激与物理参数各自固定。 平衡场景顺序并按人留出，联合建模视觉质量、暴露时间和前序场景；分别评价主观效应、皮温/心率及跨场景校准。

- **[2026-10-01] [Multimodal fusion-based dynamic thermal comfort prediction for cross-subject generalization](https://doi.org/10.1016/j.buildenv.2026.115092)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115092)

  将红外全身图像与环境温度融合，在冬季阶跃和渐变温度下评价新受试者预测，并比较CBAM、FiLM等特征与融合方案。

  2005组配对样本来自冬季动态气候室实验。比较可按整人留出固定阶跃和渐变轨迹，分解图像表示、环境输入与融合模块，并单列季节、相机和场景迁移。

- **[2026-10-01] [Real-time thermal comfort monitoring guided by public participation: An adaptive robot system](https://doi.org/10.1016/j.buildenv.2026.115022)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115022)

  抗干扰感知、身份保持、多模态特征、LLM语义核对与在线反馈共同构成机器人监测链。个人偏置、时间权重和滑动窗口更新支持持续适应。

  57天收集1557个有效热感觉票、39181条环境样本和超过1050万处理帧。装饰/复合干扰mAP为0.87/0.82；语义融合后身份切换112→32，工作日/周末±0.5TSV容差准确率88.4%/89.8%。 以完整日期与身份留出，固定反馈票数比较感知、身份修复和在线更新；联合记录帧覆盖、错配、投票预测与人工纠正成本。

- **[2026-09] [Subject-specific baseline correction for multimodal physiological sensing: Revealing distinct physiological associations of thermal sensation, comfort, and preference](https://doi.org/10.1016/j.buildenv.2026.114914)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114914)

  在24名受试者的五档温度实验中采集EEG、ECG和EDA，以相对个人中性静息基线的Δ特征区分TSV、TCV与TPV的生理关联。

  24名受试者在15–27°C的五档温度下接受测量，个人中性静息基线用于构造Δ特征。TSV、TCV和TPV分别分析，比较可同时计入基线采集时间和新个体校准预算。

- **[2026-06-01] [Personalized thermal comfort prediction using occupant features from video recordings](https://doi.org/10.1016/j.buildenv.2026.114321)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114321)

  LSTM结合RGB姿态、服装特征与温湿度预测三类TPV；报告weighted F1 87.8%、AUC 0.92，并按LOSO评价。

  冬季单办公室38人的90分钟实验按LOSO评价三类热偏好，报告weighted F1为87.8%、AUC为0.92。投票事件、独立人员、服装识别和姿态提取各自记录，跨季节与建筑测试单列。

- **[2026-06-01] [From facial expressions to thermal sensation: POMS-validated AI-based mood estimation driving psychology-adaptive HVAC control](https://doi.org/10.1016/j.enbuild.2026.117402)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117402)

  由面部图像深度模型估计情绪，以POMS问卷作验证参照，再将情绪估计送入心理自适应空调设定点调整。

  沿面部情绪估计、POMS一致性、热感觉映射和设定点动作逐层评价。固定天气、设备和人员反馈预算，联合记录情绪识别、舒适投票、动作频率与实测电耗，再按人员及日期比较适应。

- **[2026-06] [Non-invasive thermal sensation prediction using infrared thermography under fan-assisted air conditioning and natural ventilation](https://doi.org/10.1016/j.buildenv.2026.114599)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114599)

  结合OpenPose关键点与红外皮温，比较空调和自然通风模式的TSV预测；模型解释显示重要皮温区域随运行模式改变。

  空调与自然通风模式分别评价TSV，关键皮温区域随运行模式变化。比较可按人员和时段分组，并将关键点提取成功率、分类性能与测量时间联合报告；SHAP用于描述模型归因。

- **[2026-05-15] [Feature selection-based adaptive sensor deployment for indoor thermal comfort prediction](https://doi.org/10.1016/j.buildenv.2026.114510)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114510)

  在DBII完整案例子集上用XGBoost、SHAP与传感组合分析，提出固定传感器的情境优先级及启停策略。

  完整案例筛选得到约1900条空调办公样本，84.51%对应这一子集。比较可在固定传感器位置下改变启停组合，同时记录样本覆盖、采集成本与预测性能。

- **[2026-04-01] [Visual determinants of outdoor thermal comfort: integrating explainable AI and perceptual assessments](https://doi.org/10.1016/j.buildenv.2026.114322)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114322)

  以视觉模型及Maximum Clique选择50组街景/热像，结合317名学生的图像感知评价和随机森林分析视觉元素与热感受。

- **[2026-04] [Benchmarking zero-shot vision-language models against supervised learning for concurrent metabolic rate and clothing insulation estimation](https://doi.org/10.1016/j.buildenv.2026.114408)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114408)

  以2250段UE5合成视频比较多任务监督网络与零样本视觉语言模型的MET/CLO估计，并分析推理延时。

- **[2026-03-23] [Developing a physiological-parameter-based thermal sensation model for warm-biased outdoor settings: Step-down phase of the dynamic part](https://doi.org/10.1016/j.buildenv.2026.114545)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114545) · [PDF](https://ira.lib.polyu.edu.hk/bitstream/10397/118861/1/1-s2.0-S0360132326003513-main.pdf)

  以局部皮温导数划分强、弱动态模式，加入太阳与风联合修正；联系局部皮温、整体热感觉和多种主观量表，构成降温阶段响应模型。

  142人中59男、83女，700个主观调查条件；皮温测量涉及12部位，局部TSV问卷涉及11部位。TSV、TCV、可接受性、愉悦与停留意愿分别记录。首发3月23日、正式卷期6月1日。 按完整降温事件与人员留出，比较皮温水平、导数和日照风修正；按转变后时间报告峰值、恢复和量表变化，并与升温阶段对齐。

- **[2026-03] [Deep learning-based comparative evaluation of EEG, HRV, and EDA biomarkers for personal thermal comfort prediction](https://doi.org/10.1016/j.bspc.2025.108972)** · *Biomedical Signal Processing and Control*

  [Paper](https://doi.org/10.1016/j.bspc.2025.108972)

  分别为脑电频谱、心率变异频域和皮电特征建立处理链，三种专门网络经贝叶斯超参数优化后比较预测表现与计算资源。

  HRV模型报告F-measure0.95、内存0.78MB，相对EEG基线计算成本0.89。模态选择连同预处理、网络结构和优化预算一起构成实验条件。 在相同人员划分和搜索预算下比较三模态，按采集时间、佩戴负担、延迟、校准和Macro-F1形成资源面板；再评估组合模态的增量。

- **[2026-01] [A method of predicting dynamic thermal sensation for e-bike riders under fluctuating solar radiation in winter](https://doi.org/10.1016/j.buildenv.2025.113778)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.113778)

  将UTCI、环境量和皮温变化率用于动态感觉模型，研究建筑遮阴、树荫及日照切换的生理—主观响应；与PMV、DTS及Lai模型对照。

  25名参与者中18人开发、7人验证；约1000米路线包含250米建筑阴影、250米树荫和500米日照。冬季上午暴露、骑速与相对风速共同确定模型条件。 保持路线与相对风速，交叉遮阴顺序及骑速，以整人和整次骑行留出；比较皮温值、导数和环境补偿，记录转换方向、峰值、恢复和TSV轨迹误差。

- **[2025-12-19] [Using facial expression to predict indoor thermal-acoustic comfort](https://doi.org/10.1016/j.buildenv.2025.114154)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.114154) · [Project](https://discovery.ucl.ac.uk/id/eprint/10220248/)

  以六档温度和九档声压的气候室实验分析面部动作单元，用随机森林预测声热交互下的七级舒适。

  气候室设置六档温度和九档声压，面部动作单元用于七级声热舒适预测。比较可分别报告总体舒适、热感觉和声舒适，并按人员及温度—声压组合留出。

- **[2025-11] [Novel dynamic thermal comfort prediction in buildings with single-shot vision-based deep learning method and low-cost thermographic imaging](https://doi.org/10.1016/j.buildenv.2025.113549)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.113549)

  DLPC直接从低成本热图提取预测特征，分别报告个体内与跨个体评价，并与PMV在同一TSV参照下比较。

- **[2025-03-04] [Vision-based personal thermal comfort modeling under facial occlusion scenarios](https://doi.org/10.1016/j.enbuild.2025.115566)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.115566)

  YOLOv8/FaceMesh识别遮挡和可见区域，配准红外皮温并用随机森林预测主观指标；方法明确按受试者划分。

- **[2024-12] [A generalized thermal comfort model using thermographic images and compact convolutional transformers: Towards scalable and adaptive occupant comfort optimization](https://doi.org/10.1016/j.buildenv.2024.112118)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2024.112118) · [Code](https://github.com/Gbouna/Generalized-Thermal-Comfort-Model) · [Dataset](https://github.com/Gbouna/Generalized-Thermal-Comfort-Model)

  采用Compact Convolutional Transformer，以LOSO和LOGO评价新个体热感觉预测，将个人热图建模扩展为受试者独立评价。

- **[2024-12] [Non-invasive vision-based personal comfort model using thermographic images and deep learning](https://doi.org/10.1016/j.autcon.2024.105811)** · *Automation in Construction*

  [Paper](https://doi.org/10.1016/j.autcon.2024.105811) · [Code](https://github.com/Gbouna/Non-invasive-vision-based-personal-comfort-model) · [Dataset](https://github.com/Gbouna/Non-invasive-vision-based-personal-comfort-model)

  直接使用上半身热图训练个人深度模型，减少手工区域特征；分别评价三档与七档TSV。

- **[2020-09] [Thermal comfort measurement using thermal-depth images for robotic monitoring](https://doi.org/10.1016/j.patrec.2019.02.014)** · *Pattern Recognition Letters*

  [Paper](https://doi.org/10.1016/j.patrec.2019.02.014)

  用热像与深度人体识别估计服装热阻并计算PMV，构建移动机器人原型验证服装热阻和指标测量。

- **[2019-10] [Robust non-intrusive interpretation of occupant thermal comfort in built environments with low-cost networked thermal cameras](https://doi.org/10.1016/j.apenergy.2019.113336)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2019.113336) · [Project](https://pfbe.engin.umich.edu/socio-technical-systems/agentic-spaces)

  低成本热像与RGB-D网络在变化距离/角度下采集面部皮温，以16人多使用者实验检验非穿戴连续感知。

- **[2018-06-15] [Personalized thermal comfort inference using RGB video images for distributed HVAC control](https://doi.org/10.1016/j.apenergy.2018.02.049)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2018.02.049)

  结合人脸/皮肤区域提取与Eulerian视频放大，从RGB视频中的面部血流变化推断热调节状态。

- **[2018-02] [Towards unsupervised learning of thermal comfort using infrared thermography](https://doi.org/10.1016/j.apenergy.2017.11.021)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2017.11.021) · [Dataset](https://escholarship.org/uc/item/5xd3h77n)

  以三隐状态HMM和离散面部皮温序列估计冷不适/舒适/暖不适，减少训练中的持续投票需求。

  10人四天、457次投票来自单办公室，四路眼镜架红外点测温形成时间序列。分别评价不适检出与三状态判别；在未来日期或新人测试前固定发射及转移参数，并记录个人校准观测与预测覆盖。

- **[2017-10] [Use of Thermal Point Cloud for Thermal Comfort Measurement and Human Pose Estimation in Robotic Monitoring](https://doi.org/10.1109/iccvw.2017.168)** · *ICCV Workshops 2017 (ACVR)*

  [Paper](https://doi.org/10.1109/iccvw.2017.168)

  融合标定后的热像与深度点云定位人体，估计服装热阻并计算PMV，另研究深度姿态识别。

### 概率与有序学习

- **[2026-05] [From seven points to probabilities: Ordinal learning for risk-aware thermal comfort prediction](https://doi.org/10.1016/j.buildenv.2026.114426)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114426)

  将TSV建模为有序结果，以累积链接模型输出类概率，并以跨语料测试、误差距离和概率校准评价风险。

  七级TSV的类概率、误差距离与校准分别评价。跨语料比较可固定训练标签与类别代价，在独立校准集上选择阈值，并观察相邻错误和远距离错误的分布。

- **[2026-04-01] [Development of a D-centred thermal comfort classification model based on the ASHRAE global thermal comfort database II: an Indian case study](https://doi.org/10.1016/j.buildenv.2026.114324)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114324)

  DC3以中性热感觉为中心，将热感觉、偏好与可接受性编码为21类状态，并以环境量和主观反馈建立随机森林分类框架。状态同时保留诊断与调整方向。

- **[2026-03-01] [Leveraging ordinal information to improve thermal comfort prediction with deep learning models](https://doi.org/10.1016/j.jobe.2026.115654)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.115654) · [Code](https://github.com/kailaisun/Thermal-comfort-predict)

  将TSV多分类拆为累积二分类并结合代价敏感决策，统一比较传统ML、DNN、MLP与Transformer；实验1954记录/12变量，CTCD办公子集4314记录/13变量。

  实验数据1954条/12变量与办公子集4314条/13变量分别列账。比较可固定标签编码，联合评价累积二分类、类别代价和概率校准，同时记录逐人的误差与远距离错判。

- **[2025-09-11] [A probabilistic framework for predicting spatiotemporal intensity and variability of outdoor thermal comfort](https://doi.org/10.1016/j.buildenv.2025.114102)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.114102) · [PDF](https://arxiv.org/pdf/2509.09468v2)

  地面气象与遥感表征输入K-means、XGBoost和Monte Carlo流程，同时预测PET强度与标准差，并将分布用于可接受时段评价。

### 环境干预与控制

- **[2026-12-01] [Probabilistic lookahead HVAC control for thermal comfort](https://doi.org/10.1016/j.enbuild.2026.118273)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118273)

  POMDP将潜在热状态与人员量纳入信念，粒子更新配合POUCT前瞻；Greedy共享动作目录和奖励，PID-PMV提供另一条反馈基线。

- **[2026-12] [Lower peaks, similar growth: Isolating the value and limits of artificial-intelligence-driven thermal sensation modeling for building-grid resilience under future climates](https://doi.org/10.1016/j.engappai.2026.116326)** · *Engineering Applications of Artificial Intelligence*

  [Paper](https://doi.org/10.1016/j.engappai.2026.116326)

  固定三个预测器驱动分支的监督逻辑，比较解析PMV、LightGBM和PINN–VAE，另设固定设定点参照，分离预测器与控制策略的贡献。

- **[2026-12] [Regulating thermal comfort via 2D and 3D urban morphology heterogeneity: Evidence from Beijing's local climate zones](https://doi.org/10.1016/j.cities.2026.107727)** · *Cities*

  [Paper](https://doi.org/10.1016/j.cities.2026.107727)

  结合14项二维/三维形态指标与RFR–SHAP，分析不同LCZ的MTHI响应和形态阈值差异，为城市热环境提供细网格辅助证据。

- **[2026-11-25] [Improving Building Energy Efficiency with an Indoor Environmental World Model and Counterfactual Adaptive Learning](https://arxiv.org/abs/2611.33764)** · *arXiv*

  [Paper](https://arxiv.org/abs/2611.33764) · [PDF](https://arxiv.org/pdf/2611.33764)

  室内环境世界模型预测保持当前动作时的热环境基线及占用，BDQ分支优势相对该基线评分；Held-Action TD-λ将延迟响应加入训练目标，动作变化正则联动舒适、能耗与切换。

- **[2026-11-05] [Online Optimization for Controlling HVAC Systems](https://arxiv.org/abs/2611.07777)** · *arXiv*

  [Paper](https://arxiv.org/abs/2611.07777) · [PDF](https://arxiv.org/pdf/2611.07777)

  经济MPC中比较定制投影的梯度下降与投影原始—对偶更新，将每步求解预算、跟踪和温度约束连接。

- **[2026-11-01] [VisionMRT: Physics-based outdoor thermal exposure and comfort modeling using photographs and 3D reconstruction](https://doi.org/10.1016/j.scs.2026.108016)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2026.108016) · [Project](https://shadelab.asu.edu/VisionMRT/)

  以六向照片的语义分割和单目深度估计重建局部几何，结合表面能量平衡与辐射计算估计MRT、PET和UTCI。

- **[2026-10-18] [Distributionally Robust Chance-Constrained Reinforcement Learning for Home Energy Management under Electric Vehicle Uncertainty](https://arxiv.org/abs/2610.25151)** · *arXiv*

  [Paper](https://arxiv.org/abs/2610.25151) · [PDF](https://arxiv.org/pdf/2610.25151)

  以2-Wasserstein不确定集组织轨迹机会约束，通过收紧期望预算、分布型成本评论家及拉格朗日SAC学习；动作经一步温度和出行可达性预测投影，再在设备功率范围执行。

- **[2026-10-15] [Personal multi-zone body thermal management via residual adaptation of physiological-based reinforcement learning](https://doi.org/10.1016/j.enbuild.2026.117961)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117961)

  SAC基线控制六区域热耦合，DAgger训练有界残差层，适应不同区域温度目标；基线策略复用与目标修订分别组织。

- **[2026-10-01] [Coupled effects of temperature ramps and localized heating on thermal comfort responses and empirical modelling](https://doi.org/10.1016/j.buildenv.2026.114991)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114991)

  交叉研究四档局部辐射强度与恒温、升温及降温条件，联动皮温、整体热感觉和舒适投票，并以经验关系组织分阶段供热。

  20人、四档66.0–256.2W/m²辐射；14°C恒温、14→20°C升温、20→14°C降温，方向和局部强度分别记录。 固定总供热量，比较持续、分阶段与自适应局部供热；按人保留完整轨迹，记录舒适延迟、局部过热、整体投票及切换次数。

- **[2026-10-01] [Airflow acceptability and thermal comfort of neck-side ventilation as a wearable personalized ventilation strategy](https://doi.org/10.1016/j.buildenv.2026.115109)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115109)

  联合评价风感、热感觉、环境接受、面颈部皮温以及眼口鼻咽和面部不适，将送风强度与局部体验连接。

  17人，26/30°C两环境与0/2/4m/s三送风速度；测量额、颊、颈、胸皮温，主观风感与整体热环境接受分列。 按人交叉比较温度和速度，保留部位响应与干涩评分；共同报告热接受、风接受、局部不适及装置功率，构建个体可接受操作区间。

- **[2026-10] [Cross-load thermal comfort prediction in stratified Micro-environments: model enhancement and real-time control](https://doi.org/10.1016/j.enbuild.2026.117931)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117931)

  在六种冷负荷、21种送风条件的验证CFD数据中，联合传感位置和模型调参预测PMV，并构建Python–Fluent规则闭环。

- **[2026-09-15] [Urban spatial sequencing shapes dynamic thermal perception: Causal evidence for psychophysiological responses](https://doi.org/10.1016/j.scs.2026.107611)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2026.107611)

  结合城市步行暴露、生理与问卷，用结构因果、Granger及中介分析研究空间先后顺序、冷却暴露和心理预期。

  将空间先后预测、结构路径和中介效应分别组织，并记录各自的暴露定义与调整变量。固定路线站点后改变顺序和停留时间，比较热浪及遮阴情景中的生理响应、心理预期与完整热感觉轨迹。

- **[2026-09-08] [Model Predictive Control for Dynamic Hydraulic Balancing in Building Radiator Heating Systems: Modeling, Design, and Experimental Validation](https://arxiv.org/abs/2609.08708)** · *arXiv*

  [Paper](https://arxiv.org/abs/2609.08708) · [PDF](https://arxiv.org/pdf/2609.08708)

  灰箱模型联合房间、围护、散热器、阀门与公共水路，描述阀位改变对其他散热器流量的影响；MPC联合调整供水温度和分区设定点，EKF跟踪隐状态。

- **[2026-09-01] [Resource-aware Comfort-Credit control for workstation-differentiated thermal comfort in HVAC–PV–battery office systems](https://doi.org/10.1016/j.buildenv.2026.114922)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114922)

  工位PMV代理偏差形成带方向的优先权重，协调集中送风与能源资源；以FLEXLAB测量A/B为参考，校准虚拟Cell C回放评估。

- **[2026-09] [Towards reliable building interventions: A causal and immersive virtual environment-based framework](https://doi.org/10.1016/j.aei.2026.104614)** · *Advanced Engineering Informatics*

  [Paper](https://doi.org/10.1016/j.aei.2026.104614)

  OCBIF将DNAS知识、因果图与效应估计、反驳检验和沉浸式虚拟环境验证结合，连接环境、热感觉与操作行为。

- **[2026-08-03] [Data-driven control of split heat-pump system based on thermal preference prediction](https://doi.org/10.1016/j.enbuild.2026.118039)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118039)

  在16人办公实验中融合穿戴和环境输入预测热偏好，并将模型接入真实分体热泵动态运行。

  16人办公实验的随机划分准确率为96.36%，时间划分为65.6%。比较可固定用户、输入窗口和热泵权限，按预测、动作和运行结果分层，记录长期舒适、电耗与反馈量。

- **[2026-08-01] [Occupant-centric air conditioning control: Fusing multi-modal sensing and probabilistic model prediction](https://doi.org/10.1016/j.buildenv.2026.114786)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114786)

  由多系统生理信号经XGBoost估计热感觉，再以Copula描述多因素耦合，预测空调启动意图与提前/滞后风险。

  热感觉预测、开机意图和启动时间风险属于三个评价层。比较可固定可见输入与预测提前量，分别记录概率校准、误启动和漏启动，再在控制试验中联合观察舒适与电耗。

- **[2026-07-04] [ThermoForce: A Physics-Structured Interventional World Model for Building HVAC Control](https://arxiv.org/abs/2607.03942)** · *arXiv*

  [Paper](https://arxiv.org/abs/2607.03942) · [PDF](https://arxiv.org/pdf/2607.03942)

  冻结时间序列骨干提供自由响应，195参数的单调受迫响应算子学习HVAC动作作用，再与MPC联合评价；干预对比与普通预测分开。

- **[2026-07-01] [Cooperative control strategy for local and overall thermal environment: Optimizing thermal comfort and energy efficiency in offices](https://doi.org/10.1016/j.buildenv.2026.114669)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114669)

  现场数据训练个人舒适模型，以模型输出协调个体辐射板和背景空调；人体反馈评价与EnergyPlus冷负荷评价形成两个环节。

  相对PMV控制，原文报告中性区投票占比提高29.2%；模拟冷负荷下降24.9–28.4%，25%使用率情景下降38.4–40.0%。人体票和模拟负荷分别保留量纲及场景。 固定个人模型、设备能力与气象，对照集中式、局部式与联合式控制；分别记录每人满意率、投票覆盖、动作及实测电耗，再与模拟负荷对应。

- **[2026-06-22] [ThermoLLM: LLM-Based Multi-Zone HVAC Control with a Spatiotemporal Context](https://arxiv.org/abs/2606.22911)** · *arXiv*

  [Paper](https://arxiv.org/abs/2606.22911) · [PDF](https://arxiv.org/pdf/2606.22911) · [Code](https://github.com/inkwik/ThermoLLM)

  Brick式空间图与近期状态构成提示上下文，生成五区供暖/制冷设定点计划；解析、范围校验和规则回退后执行当前步。

- **[2026-06-15] [Preliminary exploration of heating room temperature regulation method based on perceived-control predictive thermal sensation model](https://doi.org/10.1016/j.jobe.2026.116485)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.116485)

  从可控感心理实验提出预期因子e与PC-PTSM热感觉模型，并在真实供暖房间测试温度调节与心理作用持续时间。

- **[2026-06] [Explainable inverse design of indoor air supply for thermal comfort using reinforcement learning and decision trees](https://doi.org/10.1016/j.buildenv.2026.114626)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114626)

  CFD数据库训练MLP流场代理，对照GA与三种DDPG搜索送风速度/温度；对优化轨迹提取决策树，再以局部Jacobian分析规则闭环中的变量耦合。

- **[2026-06] [A data-driven approach to cluster-specific greening strategies: Optimizing outdoor thermal comfort in traditional village lanes with field measurement, parametric simulation, and interpretable machine learning](https://doi.org/10.1016/j.buildenv.2026.114664)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114664)

  400个LHS参数方案通过Ladybug模拟，Random Forest与SHAP分析巷道及绿化交互，再按树位、冠幅和覆盖敏感性组织设计簇。

- **[2026-04-15] [AI-driven thermal comfort management in public waiting halls: Passive sensing and adaptive HVAC control](https://doi.org/10.1016/j.buildenv.2026.114317)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114317)

  从同步RGB/红外提取活动、速度、服装与皮温相关输入，用轻量序列模型预测PMV/PPD，并将预测映射为空调温度和风速。

- **[2026-03-27] [Hierarchical Control Framework Integrating LLMs with RL for Decarbonized HVAC Operation](https://arxiv.org/abs/2603.26050)** · *arXiv*

  [Paper](https://arxiv.org/abs/2603.26050) · [PDF](https://arxiv.org/pdf/2603.26050)

  微调语言模型依据状态生成可行动作掩码，值函数RL在缩减后的联合动作空间学习，连接语义先验、探索和舒适—能源目标。

- **[2026-02] [A co-simulation methodology for integrating data-driven thermal sensation models with building energy control](https://doi.org/10.1016/j.enbuild.2025.116745)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116745)

  将PMV、LightGBM和PINN-VAE接入EnergyPlus监督控制，以有界离散设定点网格搜索比较舒适与能耗取舍。

- **[2025-03-03] [Improving outdoor thermal environmental quality through kinetic canopy empowered by machine learning and control algorithms](https://doi.org/10.1007/s12273-025-1246-6)** · *Building Simulation*

  [Paper](https://doi.org/10.1007/s12273-025-1246-6)

  将可动遮篷、环境感知、模拟、机器学习与控制结合，比较不同控制算法下的UTCI及年度热中性时长。

- **[2025-02] [A simplified machine learning model to forecast individual thermal comfort in older adults’ residential spaces without relying on wearable devices](https://doi.org/10.1016/j.scs.2024.106085)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2024.106085)

  用个人、环境及时间代理变量替代实时心率，研究老年人住宅场景的个体舒适估计，在8人生活实验室中比较个体活动和环境差异。

