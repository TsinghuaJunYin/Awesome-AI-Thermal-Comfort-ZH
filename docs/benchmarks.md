# 热舒适预测：数据、划分与指标

| 工作 | 数据与标签 | 评价协议 | 数据入口 |
| --- | --- | --- | --- |
| [ASHRAE DBII 2018](https://doi.org/10.1016/j.buildenv.2018.06.022) | 环境测量配对人体反馈 | 历史论文与维护版本分开，按来源研究/建筑/个体隔离 | [CBE官方维护](https://github.com/CenterForTheBuiltEnvironment/ashrae-db-II) |
| [个人偏好 2018](https://doi.org/10.1016/j.buildenv.2017.12.011) | 38名办公人员的环境、PCS操作与热偏好 | 同一人的未来预测与新用户泛化分开 ||
| [SMAT 2026](https://doi.org/10.1016/j.enbuild.2025.116718) | 16人现场1919有效样本，另12人气候室 | 目标无标签但参与适应；不同数据集的算法评价不等同模型直接跨域迁移 |  |
| [遮挡 2025](https://doi.org/10.1016/j.enbuild.2025.115566) | 28人、四种遮挡、3029清理后样本；多种主观指标 | 21/5/2按人划分；识别与分类成绩分开，保留原公式 |  |
| [有序概率 2026](https://doi.org/10.1016/j.buildenv.2026.114426) | DBII与中国现场语料；七级TSV | 折内预处理、跨语料测试、校准及尾部误报分别评价 | 基础数据与论文处理产物分别记录 |
| [MET/CLO视觉基准 2026](https://doi.org/10.1016/j.buildenv.2026.114408) | 2250段UE5视频、专家参数标签 | 合成人体参数估计；不是人体舒适问卷真值 |  |

## 图像数据的额外分组

[CCT 2024](https://doi.org/10.1016/j.buildenv.2024.112118)采用LOSO/LOGO；[DLPC 2025](https://doi.org/10.1016/j.buildenv.2025.113549)分别报告个体内/跨个体MAE。图像帧、人体投票事件与受试者是不同计数单位；同一投票关联帧整体分组，按人和投票事件报告误差，避免把帧数当独立人体样本量。

## 结果表应保留的信息

每组结果同时给出标签量表、人数/建筑/时段、可用输入、目标个体观测及反馈预算、训练和测试的隔离规则。按人报告不确定性；同一人相邻时刻不能仅按独立行重采样。

TSV保留有序误差，偏好保留方向错误；可接受性是另一标签。识别率、标准accuracy、原文特定分类公式和端到端成功率分别列名。概率输出增加校准指标，阈值在验证集确定；运行评价同时给出舒适约束和能耗，不能由单个预测分数替代。

[论文目录](papers.md) · [原文证据与可检验问题](evidence.md)。

## 城市环境与设备效果

| 研究 | 对象与协议 | 需要保留的区别 |
| --- | --- | --- |
| [JBE有序学习2026](https://doi.org/10.1016/j.jobe.2026.115654) | 实验1954记录/12变量，CTCD办公4314记录/13变量 | 记录与人数、有序模型与代价规则、跨库字段与同协议比较 |
| [SCS情境不适2026](https://doi.org/10.1016/j.scs.2026.108061) | 20,078记录/411楼，建筑分组与地理留出 | 校准与地理迁移、运行/气候信息与注意力复杂度、不适标签与独立偏好 |
| [Cities MTHI2026](https://doi.org/10.1016/j.cities.2026.107727) | 北京夏季100米网格，RFR–SHAP | 计算热指标与人体投票、空间相关性与独立地区、关联阈值与干预效应 |
| [Applied Energy PCS综述2026](https://doi.org/10.1016/j.apenergy.2025.127051) | 64项研究，量表规范化与设备效应汇总 | 温度位移不是预测误差、设备效应不是模型收益、PCS耗电与整房净能耗 |

## 数据管线与联邦方法的独立单位

| 来源 | 数据/比较单位 | 应单列的证据 |
| --- | --- | --- |
| [预处理2026](https://doi.org/10.1016/j.jobe.2026.115771) | 12人厨房实验，672配置/4模型 | 配置数、受试人数和外部验证次数；内折选择与外折测试 |
| [FedEL2026](https://doi.org/10.1016/j.jobe.2026.117022) | CTCD七机构/主机特定聚合 | 拟合、更新选择和最终测试的目标标签预算；机构/人/楼隔离 |
| [分区联邦2025](https://doi.org/10.1016/j.jobe.2025.114476) | DBII全局与CTCD五客户端模拟 | 预测误差、校准、离线动作诊断与物理/现场闭环结果 |
| [老年非穿戴2025](https://doi.org/10.1016/j.scs.2024.106085) | 8人长期生活实验室 | 计算指标/PMV归类与独立主观标签；按人与未来时段留出 |

## 主观标签结构与室外人体前序

| 来源 | 数据/任务 | 比较时的关键边界 |
| --- | --- | --- |
| [HMOTSP2020](https://doi.org/10.1016/j.scs.2020.102216) | 天津/West Lafayette人体实验，局部皮温/热负荷到三类热状态 | 传感器预算、TSV合并规则、部位内折选择与新人员/地点留出 |
| [维度分析2020](https://doi.org/10.1016/j.jobe.2019.101120) | DBII主观指标PCA及投票间条件预测 | 输入已有反馈与无反馈感知预测分别评价，感觉/舒适/偏好不互换 |
| [城市ML综述2026](https://doi.org/10.1016/j.scs.2026.107400) | 493项跨尺度UTE研究 | 文献数不等人体数据集数；LST、空气/辐射环境与人的标签分层 |
| [行为综述2012](https://doi.org/10.1016/j.cities.2011.08.006) | 户外感知与活动/空间使用 | 活动选择与舒适反馈、环境关联与干预因果分开 |

## 视觉前序的分母与实施条件

| 来源 | 独立单位/装置 | 不能混用的指标 |
| --- | --- | --- |
| [HMM2018](https://doi.org/10.1016/j.apenergy.2017.11.021) | 10人、四天、457投票；眼镜架四红外点传感器 | 不适票specificity与总体三分类准确率；参数分析与外部无标签部署 |
| [RGB2018](https://doi.org/10.1016/j.apenergy.2018.02.049) | 21人、20/30°C；视频放大/面部血流代理 | 16/18显著案例成功与个人TSV/偏好预测准确率 |
| [多相机2019](https://doi.org/10.1016/j.apenergy.2019.113336) | 16人多使用者，热像/RGB-D网络 | 皮温关系、采集覆盖、主观预测泛化和运行收益 |
| [人参与综述2019](https://doi.org/10.1016/j.apenergy.2019.01.070) | 住宅/办公、感知/运行、仿真/现场分层 | 跨任务、跨设备、跨评价阶段的百分比不直接排名 |

## 2026行为与检索方法的独立单位

| 来源 | 数据与任务 | 必须单列 |
| --- | --- | --- |
| [RGB姿态/服装](https://doi.org/10.1016/j.buildenv.2026.114321) | 38人冬季单办公室；3420分钟展开标签；三类TPV | 真实投票事件、人员与分钟样本；方法与结果的LOSO计数表述不一致；跨季节/楼宇另测 |
| [DCR群体检索](https://doi.org/10.1016/j.buildenv.2026.115106) | DBII稀疏条件检索与群体PMF | 完成/非空/达样本阈值；代理群体偏移；个体预测与能耗示例分开 |

## 个人反馈、动态感知与主动采集

| 论文 | 独立单位与测试 | 数据或实现 |
| --- | --- | --- |
| [穿戴现场2019](https://doi.org/10.1016/j.buildenv.2019.106281) | 14人、2–4周；逐人重复交叉验证 | [作者正文](https://www.hariprasanna.com/papers/pdf/personal_tc_models.pdf) |
| [六个月现场2022](https://doi.org/10.1111/ina.13160) | 20人，住宅与办公180天；个人模型与反馈量曲线 | [Dorn仓库](https://github.com/FedericoTartarini/dorn-longitudinal-tc-study) |
| [ActiveTL2024](https://doi.org/10.1016/j.enbuild.2024.114507) | ASHRAE预训练到BCA；每人留10条测试，不是整人留出 | [作者代码/数据](https://github.com/ideas-lab-nus/ComfortPredict-ActiveTL) |
| [生理基线2026](https://doi.org/10.1016/j.buildenv.2026.114914) | 24名大学生、五档温度；个人中性静息校准 | EEG/ECG/EDA与TSV/TCV/TPV分别记录 |
| [关键点GAT2026](https://doi.org/10.1016/j.buildenv.2026.115349) | 四类热感觉；混合样本与LOSO分开 | 检测、关键点与预测三种分母分别记录 |
| [动态多模态2026](https://doi.org/10.1016/j.buildenv.2026.115092) | 冬季气候室；阶跃和渐变；2005组配对样本 | IR、环境温度和人体投票；样本数不等人数 |
| [传感配置2026](https://doi.org/10.1016/j.buildenv.2026.114510) | DBII筛选后约1900条完整空调办公记录 | 原始库与分析子集分别记录 |
| [LTPref-BOUNCE2026](https://doi.org/10.1016/j.buildenv.2026.114586) | 1680组模拟与15人气候室分开 | 对话轮数、真人负担与独立满意度分别记录 |

## 时间测试、设定点代理与动态局部标签

| 工作 | 数据或标签 | 协议与限制 |
| --- | --- | --- |
| [分体热泵2026](https://doi.org/10.1016/j.enbuild.2026.118039) | 16人办公实验；热偏好 | 随机与时间划分分别列，真实运行与长期净能耗分别验证 |
| [ComfortGPT2026](https://doi.org/10.1016/j.enbuild.2025.116889) | ECOBEE恒温器偏好设定点 | 用户数、示例数、环境范围与标签代理性质分别解释 |
| [冬季需求响应2026](https://doi.org/10.1016/j.enbuild.2026.117461) | 42人，25/27/29°C保持工况 | 稳态—预热—保持—降温为特定时序；热历史仅用过去输入 |
| [老年局部双路径2026](https://doi.org/10.1016/j.enbuild.2026.117428) | 局部LTS、热历史及冷负荷 | 降温与回暖分开；局部/整体标签、均值拟合/独立人员分开 |
| [VisionMRT2026](https://doi.org/10.1016/j.scs.2026.108016) | 照片、气象和辐射实测 | 132地点1174记录；MRT/PET/UTCI不替代人体标签 |

## 量表与行为迁移

| 论文 | 独立单位与目标 | 协议提示 |
| --- | --- | --- |
| [老年量表](https://doi.org/10.1016/j.buildenv.2026.115325) | 七级、VAS、CTS分别比较 | 固定量表与归一化；效度不由模型拟合单独决定 |
| [日阴过渡](https://doi.org/10.1016/j.buildenv.2026.115169) | 30人、200人次；响应模式与轨迹 | participant-grouped分类，模式准确率不当TSV准确率 |
| [说话行为](https://doi.org/10.1016/j.enbuild.2025.116702) | 30人，静默/演说/交谈 | 跨行为和跨人测试分别列 |
| [Gemma对话](https://doi.org/10.1016/j.enbuild.2026.117181) | 原始450、有效411轨迹 | 记录持续不舒适/日志缺失筛选；全部会话和有效轨迹分别评价 |
| [分层跨负荷](https://doi.org/10.1016/j.enbuild.2026.117931) | 6负荷、21送风、430候选位置 | CFD/热人偶与人体数据分开，传感位置不是人数 |
| [JOS-3](https://doi.org/10.1016/j.enbuild.2020.110575) | 17部位生理模拟 | 记录个体参数、边界与代码版本；不以计算量当人体主观真值 |


## 结构化研究协议

[JSON](../data/study-protocols.json) · [CSV](../data/study-protocols.csv)

按任务、输入输出、原始规模单位、来源、标注、划分、泛化、泄漏、指标、基线、预算、版本、入口与许可组织。原文报告指标与建议比较分别列字段，人员、投票、图像帧、会话及模拟案例各用对应计数单位。


## 人员响应与控制协议

人员、投票、帧、记录、事件与模拟分别计量；主观标签、标准派生标签与代理目标按来源组织。

| 研究 | 任务与标签来源 | 规模单位 | 指标 |
| --- | --- | --- | --- |
| [Real-time thermal comfort monitoring guided by public participation: An adaptive robot system](https://doi.org/10.1016/j.buildenv.2026.115022) | 长期多人感知与在线热感觉更新; 有效主观热感觉票 | 57 deployment_days; 1557 valid_votes; 39181 environmental_samples; 10500000 processed_frames_lower_bound | mAP; identity switches; ±0.5 TSV accuracy |
| [A dynamic adaptive multi-source aggregated transfer learning framework for individual thermal comfort prediction](https://doi.org/10.1016/j.applthermaleng.2026.133350) | 多源选择、因子交互与行为伪标签适应; 主观数据与行为派生伪标签分别组织 |  | Accuracy; transfer gain (percentage points) |
| [Developing a physiological-parameter-based thermal sensation model for warm-biased outdoor settings: Step-down phase of the dynamic part](https://doi.org/10.1016/j.buildenv.2026.114545) | 降温过渡中的局部与整体热感觉; TSV; TCV; TA; TP; TSW | 142 participants; 59 male_participants; 83 female_participants; 700 survey_conditions; 12 skin_measurement_sites; 11 local_TSV_question_sites | TSV prediction; temperature derivatives; scale associations |
| [Deep learning-based comparative evaluation of EEG, HRV, and EDA biomarkers for personal thermal comfort prediction](https://doi.org/10.1016/j.bspc.2025.108972) | 单一生理模态的预测与资源比较; 舒适满意度标签 | 3 physiological_modalities | F-measure; memory(MB); relative compute cost |
| [Development of a D-centred thermal comfort classification model based on the ASHRAE global thermal comfort database II: an Indian case study](https://doi.org/10.1016/j.buildenv.2026.114324) | 感觉、偏好与可接受性的联合状态编码; 感觉、偏好、可接受性派生编码 | 12116 Indian_observations; 21 joint_states | State classification; feature-information budget |
| [A Thermal Comfort Index for Healthy Indoor Environments: An Interpretable, Simulation-Based Mixture-of-Experts Model](https://doi.org/10.1155/ina/3317919) | 标准合成场景的可解释舒适代理; ASHRAE/ISO准则派生标签 | 13 input_variables; 3 output_classes | Scenario checks; sensitivity; counterfactual response |
| [Probabilistic lookahead HVAC control for thermal comfort](https://doi.org/10.1016/j.enbuild.2026.118273) | 部分观测PMV规划与配对控制比较; ISO7730 PMV目标 | 50 runs_per_controller; 3 controllers | Mean absolute PMV; comfort residence; commanded speed(m/s) |
| [Personal multi-zone body thermal management via residual adaptation of physiological-based reinforcement learning](https://doi.org/10.1016/j.enbuild.2026.117961) | 生理模型下六身体区域的残差控制; 预设温度画像作为偏好代理 | 6 body_regions | Tracking error; target-band coverage; power; training transitions |
| [From Thermal Preference Prediction to Adaptive Thermal Intervention: A Reinforcement Learning Approach Using Physiological and Environmental Sensing](https://arxiv.org/abs/2608.20423) | 个人偏好概率到代理环境干预; 冷/保持/暖偏好 | 14 participants | Accuracy; Macro-F1; Cohen kappa; proxy reward; switching |
| [From Heat Stress to Perception: Interpretable Data-Driven Models of Human Thermal Sensation](https://arxiv.org/abs/2607.25850) | 热应激与主观热感觉的敏感性比较; 五级TSV与独立热应激指标 | 9028 analysis_records; 9271 full_archive_records; 5 European_countries; 4 seasons | Accuracy; F1; Sobol indices; stress-surrogate rRMSE |


## 建筑几何与工程评价协议

场景、建筑、构件、运行和候选数量各有单位。混合领域基准保留建筑子集，论文、数据与软件权限分别组织。

| 研究 | 任务与参照 | 规模单位 | 指标 |
| --- | --- | --- | --- |
| [Cooperative control strategy for local and overall thermal environment: Optimizing thermal comfort and energy efficiency in offices](https://doi.org/10.1016/j.buildenv.2026.114669) | 个人热感觉到局部—背景协同控制; 现场个人舒适数据与EnergyPlus |  | Neutral-zone vote share;cooling load;occupancy;person-level satisfaction |
| [Mixed-effects and clustering approaches to thermal comfort in Indian university buildings](https://doi.org/10.1016/j.buildenv.2026.114958) | 会话与建筑层级的热感知异质性; Hyderabad自然通风大学现场 | 1139 survey_records; 5 buildings; 2 monsoon_seasons; 3 perceptual_clusters | ICC;regression coefficients;silhouette;neutral temperature |
| [Quantifying the consistency and informativity of thermal sensation votes for comfort-driven building control](https://doi.org/10.1016/j.buildenv.2025.114170) | 量表到调整方向的一致性和信息量; 两套既有热舒适数据库 | 2 existing_databases; 3 coarse_scale_points; 7 fine_scale_points | Jensen–Shannon distance;logic-aware information gain;action-direction agreement |
| [Enhancing thermal comfort in shared building spaces: A group thermal preference framework and optimization strategies](https://doi.org/10.1016/j.buildenv.2025.113906) | 共享空间群体偏好与可达满意度; ASHRAE DBII热偏好 | 10 small_simulated_group_size; 50 large_simulated_group_min; 500 large_simulated_group_max | Optimal temperature;thermal sensitivity;maximum satisfaction;SAR |
| [Explainable inverse design of indoor air supply for thermal comfort using reinforcement learning and decision trees](https://doi.org/10.1016/j.buildenv.2026.114626) | 送风逆向设计与可执行规则提取; 实验校核CFD与MLP代理 | 3 DDPG_strategy_variants; 5 surrogate_output_fields | Field MSE;R2;relative error;rule fidelity;execution cost;Jacobian convergence |
| [A probabilistic framework for predicting spatiotemporal intensity and variability of outdoor thermal comfort](https://doi.org/10.1016/j.buildenv.2025.114102) | 户外PET均值和波动的概率预测; 地面观测和遥感；PET物理目标 | 2 predicted_PET_moments | PET mean/std R2;RMSE;SMAPE;distribution coverage;NATC |
| [A data-driven approach to cluster-specific greening strategies: Optimizing outdoor thermal comfort in traditional village lanes with field measurement, parametric simulation, and interpretable machine learning](https://doi.org/10.1016/j.buildenv.2026.114664) | 街巷绿化的敏感性分组与设计; Ladybug参数模拟及现场测量 | 400 LHS_parametric_designs | Surrogate error;SHAP interactions;thermal-proxy response;field exposure |
| [Resource-aware Comfort-Credit control for workstation-differentiated thermal comfort in HVAC–PV–battery office systems](https://doi.org/10.1016/j.buildenv.2026.114922) | 资源约束下工位舒适优先级分配; LBNL FLEXLAB Dataset5测量回放 | 3 operation_window_types | Mean PMV-proxy deviation;worst desk;Gini;comfort ratio;HVAC energy proxy;grid import |
| [A method of predicting dynamic thermal sensation for e-bike riders under fluctuating solar radiation in winter](https://doi.org/10.1016/j.buildenv.2025.113778) | 风与日射切换中的动态热感觉; 南京初冬校园户外实验 | 25 participants; 18 development_participants; 7 validation_participants; 1000 route_length_m; 250 building_shade_m; 250 tree_shade_m; 500 sunlit_m | TSV prediction error;trajectory response;skin-temperature rate;UTCI;wind/solar conditions |
| [Exploring the main and interaction effects of key factors on bedroom thermal perception using an interpretable machine learning approach](https://doi.org/10.1016/j.enbuild.2025.116780) | 卧室感觉预测中的主效应和交互; 中国热舒适数据库卧室子集 | 41977 source_archive_records; 49 source_archive_cities; 5 source_archive_climate_zones; 5 analyzed_primary_factors | Prediction error;H-statistic;ALE;two/three-factor interaction stability |
| [A data-driven comparison of thermal comfort in underground and aboveground residential spaces in a hot and semi-humid climate](https://doi.org/10.1016/j.enbuild.2026.117242) | 地下—地上及跨季节热感觉建模; Dezful地下及地上夏冬现场 | 4 season_space_datasets; 6 model_families; 5 stratified_CV_folds | Accuracy;Macro-F1;minority-class recall;calibration;PMV agreement |


## 暴露、干预与控制协议

| 研究 | 样本与单位 | 输出 | 指标 |
| --- | --- | --- | --- |
| [A thermal history-incorporated RWI model for dynamic thermal comfort in transportation-commercial integrated continuous underground spaces](https://doi.org/10.1016/j.buildenv.2026.114494) |  | 历史指标及RWI-TEH预测 | TSV RMSE;transition response;neutral-condition shift |
| [Coupled effects of temperature ramps and localized heating on thermal comfort responses and empirical modelling](https://doi.org/10.1016/j.buildenv.2026.114991) | 20 participants; 4 radiation_levels; 3 ambient_conditions | 局部皮温、整体感觉和舒适 | OTSV;OTCV;local skin temperature;response delay |
| [Thermal comfort on the move: Understanding thermal alliesthesia on urban walking routes](https://doi.org/10.1016/j.buildenv.2026.114434) | 51 participants; 3 seasons | 人体蓄热与舒适投票关系 | TCV;heat storage W/m²;transition response;recovery |
| [Airflow acceptability and thermal comfort of neck-side ventilation as a wearable personalized ventilation strategy](https://doi.org/10.1016/j.buildenv.2026.115109) | 17 participants; 2 ambient_temperatures; 3 supply_velocities | 局部皮温、热/风接受和不适 | Thermal sensation;airflow acceptance;thermal acceptance;local discomfort |
| [A virtual reality study on the influence of indoor visual quality on thermal comfort perception](https://doi.org/10.1016/j.buildenv.2026.115372) | 30 participants; 3 visual_scenarios; 15 minutes_per_scenario; 5 subjective_interval_minutes | 舒适、感觉、偏好及生理响应 | GCV;TSV;TPV;visual preference;skin temperature;heart rate |
| [Is there short-term adaptation to repeated thermal stress relief and pleasure? First insights from an experimental study](https://doi.org/10.1016/j.buildenv.2026.114794) | 60 participants; 8 sequences; 15 minutes_per_sequence | 感觉、愉悦、缓解及生理响应 | Sensation;pleasure;relief;skin temperature;HRV;posterior uncertainty |
| [ThermoForce: A Physics-Structured Interventional World Model for Building HVAC Control](https://arxiv.org/abs/2607.03942) | 195 trainable_operator_parameters; 3 closed_loop_windows; 14 days_per_control_window | 自由/受迫响应及MPC结果 | Forecast RMSE;effect sign/error;degree-hour discomfort;energy |
| [Online Optimization for Controlling HVAC Systems](https://arxiv.org/abs/2611.07777) | 24 simulation_hours; 15 sampling_minutes; 20 comfort_lower_C; 24 comfort_upper_C | 预算约束控制输入 | Suboptimality;temperature violations;tracking error;energy;runtime |
| [Hierarchical Control Framework Integrating LLMs with RL for Decarbonized HVAC Operation](https://arxiv.org/abs/2603.26050) | 7 office_zones | 动作掩码及RL控制 | PPD;electricity;action coverage;sample efficiency |
| [ThermoLLM: LLM-Based Multi-Zone HVAC Control with a Spatiotemporal Context](https://arxiv.org/abs/2606.22911) | 5 zones; 10 action_dimensions; 15 decision_minutes; 75 planning_minutes; 10 history_steps; 6 climate_season_scenarios | 校验后的五区设定点 | PMV violations;energy;latency;tokens;fallback;action-application rate |


## 跨尺度热事件协议

| 研究 | 单位与规模 | 输出 | 指标 |
| --- | --- | --- | --- |
| [Improving Building Energy Efficiency with an Indoor Environmental World Model and Counterfactual Adaptive Learning](https://arxiv.org/abs/2611.33764) | 7 office_zones; 4 modes_per_FCU; 3 table2_seeds; 2 data_center_zones | 保持动作热基线、分支动作及闭环轨迹 | PPD%;absolute PMV;energy kWh;action fluctuation;prediction error |
| [Model Predictive Control for Dynamic Hydraulic Balancing in Building Radiator Heating Systems: Modeling, Design, and Experimental Validation](https://arxiv.org/abs/2609.08708) | 6 modeled_zones; 5 control_inputs; 15 sampling_minutes; 15 horizon_steps | 联合供水/分区设定点及舒适带轨迹 | Sampled violation sum K;maximum deviation K;supply-temperature sum;realized objective |
| [Analysis of trade-offs in urban heat mitigation using a Bayesian Optimization framework for an urban canopy layer model](https://arxiv.org/abs/2609.25953) | 2 validation_streets; 3 sensor_height_m; 5 measurement_interval_minutes; 50 initial_LHS_designs; 10 independent_BO_runs; 50000 candidates_per_iteration | 三目标Pareto解与交互式参数探索 | T_peak;T_night minimum after hottest day;UTCI_peak;hypervolume;temperature/RH RMSE |
| [Distributionally Robust Chance-Constrained Reinforcement Learning for Home Energy Management under Electric Vehicle Uncertainty](https://arxiv.org/abs/2610.25151) | 2024 case_study_year; 1 sampling_hours; 5 controllers; 5 learned_controller_seeds; 20 occupied_lower_C; 24 occupied_upper_C; 16 away_lower_C; 28 away_upper_C | 投影后的热泵/储能动作与风险分项 | Comfort h/yr;degree-hour/day;empirical chance rate;EV target days;NZD |


## 人员、时间与反馈的评价单位

以下比较分别计量人员、重复投票、轨迹与预处理配置，将校准和反馈预算接入整人及时间留出评价。比较列描述可开展的研究设计。

| 研究 | 输入→输出 | 规模与单位 | 指标 | 比较设计 |
| --- | --- | --- | --- | --- |
| [Scenario-aware thermal discomfort assessment across heterogeneous building operation modes: Evidence from the ASHRAE Global Thermal Comfort Database II](https://doi.org/10.1016/j.scs.2026.108061) | 环境与运行情境字段 → 热不适概率与决策阈值 | 20078 records | Balanced accuracy; calibration; geographical holdout | 20,078条记录采用建筑分组五折评价，建筑留出BAcc为0.695，严格地理留出为0.540。校准、阈值和模型选择在训练折内进行，运行模式与地区分别构成泛化轴。 |
| [Thermal comfort prediction with limited local data utilizing heterogeneous external sources via federated learning](https://doi.org/10.1016/j.jobe.2026.117022) | 本地主机标签及外部客户端更新 → 目标主机热舒适反应预测 |  | Host forecast error; target-label budget; communication | 目标主机用自身数据评价外部客户端更新。比较可固定主机标签量、客户端组成与通信轮数，分别报告本地模型、协作模型及新个体或新楼测试的结果。 |
| [Personalized thermal comfort prediction using occupant features from video recordings](https://doi.org/10.1016/j.buildenv.2026.114321) | RGB姿态、服装、温度与湿度 → 偏暖、保持不变、偏凉三类TPV | 38 participants; 90 experiment minutes | Weighted F1; AUC; LOSO | 冬季单办公室38人的90分钟实验按LOSO评价三类热偏好，报告weighted F1为87.8%、AUC为0.92。投票事件、独立人员、服装识别和姿态提取各自记录，跨季节与建筑测试单列。 |
| [Non-invasive thermal sensation prediction using infrared thermography under fan-assisted air conditioning and natural ventilation](https://doi.org/10.1016/j.buildenv.2026.114599) | 红外皮温、身体关键点与空调/自然通风模式 → 热感觉TSV |  | TSV prediction; keypoint success; sensing time | 空调与自然通风模式分别评价TSV，关键皮温区域随运行模式变化。比较可按人员和时段分组，并将关键点提取成功率、分类性能与测量时间联合报告；SHAP用于描述模型归因。 |
| [From seven points to probabilities: Ordinal learning for risk-aware thermal comfort prediction](https://doi.org/10.1016/j.buildenv.2026.114426) | 舒适语料输入与七级TSV → 七级TSV概率及尾部风险 | 7 TSV levels | Ordinal error; probability calibration; cross-corpus performance | 七级TSV的类概率、误差距离与校准分别评价。跨语料比较可固定训练标签与类别代价，在独立校准集上选择阈值，并观察相邻错误和远距离错误的分布。 |
| [Integrating LDA clustering and autoencoder-based transfer learning for thermal comfort prediction](https://doi.org/10.1016/j.buildenv.2026.114325) | 公共热舒适数据、源个体分组与个人适应数据 → 个人热感觉分类 |  | Personal prediction error; target-label budget; grouped holdout | LDA分组、自编码表示与个人适应分别记录拟合数据和目标反馈量。可固定目标个体标签预算，比较公共表示、相近源组选择和个人更新，再以整人及时间留出评价。 |
| [Understanding how data preprocessing pipelines affect machine learning models on feature-rich thermal comfort prediction](https://doi.org/10.1016/j.jobe.2026.115771) | 特征丰富的厨房实验记录 → 特征丰富的热舒适/感觉预测 | 12 adult participants; 672 preprocessing configurations | Prediction performance; pipeline sensitivity; independent test | 单个夏季厨房数据集来自12名成人，672项配置属于预处理搜索。比较可在训练折内选择平衡、缩放、特征约简及顺序，保留独立测试，并逐模型报告配置敏感性。 |
| [Leveraging ordinal information to improve thermal comfort prediction with deep learning models](https://doi.org/10.1016/j.jobe.2026.115654) | 实验与办公室舒适特征 → 有序TSV类别及不均衡类别表现 | 1954 experimental records; 12 experimental variables; 4314 office records; 13 office variables | Ordinal error; calibration; class-sensitive performance | 实验数据1954条/12变量与办公子集4314条/13变量分别列账。比较可固定标签编码，联合评价累积二分类、类别代价和概率校准，同时记录逐人的误差与远距离错判。 |
| [Multi-source domain adaptation for personalized thermal comfort prediction using wearable sensors](https://doi.org/10.1016/j.enbuild.2025.116718) | 穿戴与环境数据、无标签目标观测 → 更冷/保持/更暖的热偏好 |  | Target-person error; unlabeled-data budget; adaptation cost | 适应阶段使用目标个体的无标签数据。可分别记录无标签时长、源个体选择与更新成本，以同一目标轨迹比较源模型、选择性对齐及目标适应，现场和气候室各自评价。 |
| [Subject-specific baseline correction for multimodal physiological sensing: Revealing distinct physiological associations of thermal sensation, comfort, and preference](https://doi.org/10.1016/j.buildenv.2026.114914) | EEG、ECG、EDA及个人中性基线 → TSV、TCV、TPV分别建模 | 24 participants; 5 temperature settings | TSV/TCV/TPV associations; baseline calibration budget | 24名受试者在15–27°C的五档温度下接受测量，个人中性静息基线用于构造Δ特征。TSV、TCV和TPV分别分析，比较可同时计入基线采集时间和新个体校准预算。 |
| [Multimodal fusion-based dynamic thermal comfort prediction for cross-subject generalization](https://doi.org/10.1016/j.buildenv.2026.115092) | 全身红外图像与环境温度 → 热感觉与热舒适投票 | 2005 paired samples | Cross-subject prediction; modality/fusion ablation; transfer | 2005组配对样本来自冬季动态气候室实验。比较可按整人留出固定阶跃和渐变轨迹，分解图像表示、环境输入与融合模块，并单列季节、相机和场景迁移。 |
| [Personalized thermal comfort elicitation for human-centric building environments with low-cognitive-load conversational AI](https://doi.org/10.1016/j.buildenv.2026.114586) | 对话与主动问题 → 个人中性温度、敏感度及舒适区间 | 1680 simulations; 15 human participants | Parameter estimation; uncertainty; interaction rounds; user effort | 1680组模拟与15名真人的受控实验分别报告，约四轮收敛属于模拟问询结果。比较可固定交互轮数与反馈时间，联合评价中性温度、敏感度、不确定性和用户负担。 |
| [A graph attention-based framework for explainable thermal comfort prediction using infrared facial landmarks](https://doi.org/10.1016/j.buildenv.2026.115349) | 面部热关键点、姿态与全局特征 → 四类热感觉 |  | Accuracy by split; detection/landmark coverage; end-to-end performance | 混合样本准确率0.97与整人留出0.69对应两种划分。比较可保留相同人员和帧集合，把检测、关键点定位与分类三个阶段的成功率和误差分开，联报完整管线结果。 |
| [Feature selection-based adaptive sensor deployment for indoor thermal comfort prediction](https://doi.org/10.1016/j.buildenv.2026.114510) | 完整办公案例的环境与个人字段 → 整数七级TSV与传感组合 | 1900 approximate complete-case samples | Subset prediction performance; coverage; sensing cost | 完整案例筛选得到约1900条空调办公样本，84.51%对应这一子集。比较可在固定传感器位置下改变启停组合，同时记录样本覆盖、采集成本与预测性能。 |
| [Enhancing cross-individual generalizability of thermal sensation prediction in dynamic environments: integrating physiological, emotional, and environmental features](https://doi.org/10.1016/j.buildenv.2026.114210) | 生理、情绪、环境与温度变化方向 → 个人及陌生人员热感觉预测 |  | Personal/new-person prediction; modality contribution; feedback cost | 个人模型与陌生人员模型分别评价，情绪、生理和温度变化方向作为独立输入组。比较可记录情绪反馈的获得时点和成本，再以整人留出及输入消融分析各模态贡献。 |
| [Spatiotemporal prediction of thermal comfort in open-plan offices: A data-efficient framework integrating machine learning and modified PMVst model](https://doi.org/10.1016/j.buildenv.2025.114167) | 办公环境时序与稀疏位置 → 环境参数、空间热图与人体热感觉 | 1 offices | Environmental R2; subjective classification; PMVst error | 武汉单个开放办公室的全年数据同时支撑时间预测和空间插值。环境参数R²、热感觉分类与PMVst误差分别报告；比较可增加位置留出、时间留出和新人员测试。 |
| [A machine learning approach for predicting thermal and visual comfort in naturally ventilated hospital buildings in rural regions](https://doi.org/10.1016/j.buildenv.2026.114663) | 医院环境及建筑特征 → 热舒适与视觉舒适分别分类 | 529 field responses | Thermal comfort prediction; visual comfort prediction; grouped evaluation | 孟加拉自然通风乡村医院提供529条现场反馈。热舒适与视觉舒适分别建模和评价，比较可按人员与日期分组，并将特征选择与模型调参限制在训练数据内。 |
| [Using facial expression to predict indoor thermal-acoustic comfort](https://doi.org/10.1016/j.buildenv.2025.114154) | 面部动作单元、温度与声压条件 → 七级声热舒适 | 6 temperature settings; 9 sound-pressure settings; 7 comfort levels | Thermal-acoustic comfort; person/condition holdout | 气候室设置六档温度和九档声压，面部动作单元用于七级声热舒适预测。比较可分别报告总体舒适、热感觉和声舒适，并按人员及温度—声压组合留出。 |
| [Occupant-centric air conditioning control: Fusing multi-modal sensing and probabilistic model prediction](https://doi.org/10.1016/j.buildenv.2026.114786) | 多系统生理信号及热感觉估计 → 空调启动意图及提前/滞后风险 |  | Intention calibration; false/missed activations; control outcomes | 热感觉预测、开机意图和启动时间风险属于三个评价层。比较可固定可见输入与预测提前量，分别记录概率校准、误启动和漏启动，再在控制试验中联合观察舒适与电耗。 |
| [Modeling and prediction of thermal comfort in outpatient hospital settings based on multimodal field-measured data](https://doi.org/10.1016/j.enbuild.2025.116794) | 预测时刻可见的候诊区时序 → 短期人体热响应与30分钟前瞻 | 11088 valid records; 3 observation months; 30 forecast horizon minutes | Short-horizon response prediction; adaptation; sensor reduction | 三个月候诊区数据包含11088条有效记录，短时预测关注30分钟时域。比较可按人员、日期和输入可见时点分组，分别评价元学习适应与精简传感输入。 |
| [Thermal comfort prediction under summer overheating conditions in naturally ventilated residential buildings in cold regions: A long-term tracking study](https://doi.org/10.1016/j.jobe.2026.115981) | 住宅环境与问卷 → 主观热感觉及客观过热分别评价 | 24 residences; 7926 tracking records | Overheating exposure; subjective prediction; dwelling/time holdout | 24处住宅提供7926条夏季跟踪记录。比较可分别记录住户、住宅和投票事件，将客观过热暴露与人体反馈并列，并设置住宅留出和后续时间测试。 |
| [Prediction of the elderly's occupancy pattern and dynamic thermal sensation in nursing home – A case in Chongqing](https://doi.org/10.1016/j.jobe.2026.117019) | 占用、环境、生理及行为 → 功能房间占用及人体热感觉 | 16 winter participants; 16 summer participants | Occupancy prediction; dynamic sensation; seasonal transfer | 冬季与夏季各16人的调查按季节列账，身份对应关系单独记录。占用Markov链和热感觉预测分别评价，重采样在训练折内完成，再测试季节与房间迁移。 |
| [Deciphering thermal sensation under winter demand response: Physiological-psychological drivers and prediction models](https://doi.org/10.1016/j.enbuild.2026.117461) | 过去热历史及生理、心理响应 → TSV与生理/心理响应 | 42 participants | Phase-specific TSV error; recovery; thermal-history ablation | 42人的实验分稳态、预热、保持和降温阶段，保持温度为25–29°C。比较可在相同温度轨迹下改变1/3/5分钟历史输入，观察各阶段误差、恢复速度与人员差异。 |
| [Data-driven control of split heat-pump system based on thermal preference prediction](https://doi.org/10.1016/j.enbuild.2026.118039) | 穿戴、环境及真实热泵接口 → 热偏好分类与设备运行可行性 | 16 participants | Accuracy by split; comfort; electricity; feedback burden | 16人办公实验的随机划分准确率为96.36%，时间划分为65.6%。比较可固定用户、输入窗口和热泵权限，按预测、动作和运行结果分层，记录长期舒适、电耗与反馈量。 |
| [On-site measurement and machine learning prediction of age-specific outdoor thermal and humidity comfort in urban microclimates in summer](https://doi.org/10.1016/j.buildenv.2026.114199) | 室外环境、生理及主观反馈 → TCV与干/湿HSV分别评价 | 12 participants; 12 days; 6 younger participants; 6 older participants | Thermal/humidity prediction; group error; uncertainty | 12人、12天实验包含青年与老年各6人，热舒适和湿感觉的记录分别计量。比较可固定天气与活动条件，按人员和日期留出，同时报告年龄组误差与不确定性。 |


## 量表、暴露顺序与决策接口

以下比较分别计量人员、重复投票、轨迹与预处理配置，将校准和反馈预算接入整人及时间留出评价。比较列描述可开展的研究设计。

| 研究 | 输入→输出 | 规模与单位 | 指标 | 比较设计 |
| --- | --- | --- | --- | --- |
| [Advancing thermal and humidity comfort assessment in hot-humid climates in summer through machine learning](https://doi.org/10.1016/j.buildenv.2025.113947) | 湿热地区环境、人体参数及运行模式 → 独立的TSV与湿感觉预测 |  | Sensation error; humidity-sensation error; transfer label budget | 分别报告热感觉与湿感觉的输出尺度、错误率和类别分布。共享夏季现场样本，对照自然通风与空调输入组合，再按人员、建筑和地区留出，观察MLP迁移所需的目标标签预算。 |
| [Elderly thermal sensation: Determination of the optimal measurement method and establishment of a CatBoost-HHO prediction model](https://doi.org/10.1016/j.buildenv.2026.115325) | 老年人多量表反馈与客观环境/人体参数 → 量表关联与热感觉预测 |  | Scale-specific error; repeatability; calibration; tuning budget | 将七级、VAS和色温量表的范围及转换规则随误差列出。固定人员划分与HHO搜索预算，比较量表重复性、客观变量关联和CatBoost预测；按年龄与个体反应差异检查校准。 |
| [Transient thermal sensation of pedestrians at sun-shade boundaries: response patterns, predictive factors, and process modeling](https://doi.org/10.1016/j.buildenv.2026.115169) | 日照与遮阴暴露事件 → 模式归属、过程参数与TSV轨迹 | 30 participants; 200 person_trials; 3 response_patterns | Response-pattern accuracy; amplitude; settling time | 30人、200人次构成三种响应模式的评价；0.79/0.69对应按人员分组的模式分类。将日照到遮阴及反向过渡分列，联合比较模式识别、感觉幅度、稳定时间和完整TSV轨迹，并按人及季节留出。 |
| [Explainable machine learning for thermal comfort modelling in warm-humid mixed-mode buildings](https://doi.org/10.1016/j.enbuild.2026.118298) | 教学楼环境、个体特征与空调/风扇/通风模式 → TSV与TPV |  | Sensation/preference error; mode transfer; attribution stability | 将TSV与TPV作为独立目标，按间歇空调、风扇及自然通风组织测试。共享特征和调参预算，对照紧凑输入与完整输入，再以整人、日期和建筑留出评价模型迁移及解释稳定性。 |
| [Thermal comfort model for exercisers that uses Machine learning with integrated Bayesian optimization and SHAP: A case study of badminton players](https://doi.org/10.1016/j.enbuild.2026.117373) | 运动场环境、活动与预测时可用反馈 → 独立的热感觉与舒适类别 |  | Classification performance; person/venue transfer; feedback burden | 按预测时刻列出运动前后主观反馈的可用性，固定贝叶斯调参预算。热感觉与舒适分别报告十折、整人和整场馆评价；比较有反馈与仅环境/活动输入的精度及用户负担。 |
| [Conversational preference learning for personalized thermal comfort control with a lightweight large language model](https://doi.org/10.1016/j.enbuild.2026.117181) | 四轮温度调节及语言历史 → 由交互历史推得的舒适目标温度 | 450 original_trajectories; 411 retained_trajectories; 4 interaction_turns | Preferred target-temperature error | 450条原始轨迹与411条保留轨迹分别作为分母，四轮交互的目标温度误差随会话完成率列出。按人和日期留出，并共同记录持续不舒适、日志完整性、反馈轮数和目标温度校准。 |
| [Dynamic thermal sensation model during speaking behaviours of occupants using machine learning](https://doi.org/10.1016/j.enbuild.2025.116702) | 生理、环境及活动条件 → TSV，行为内与跨行为分别测试 | 30 participants; 3 temperature_levels; 3 behavior_conditions | Within-behavior and cross-behavior accuracy | 静默DRF准确率79%、演说43%和交谈45.3%按行为条件分列。将整人留出与跨行为测试交叉，固定生理和环境输入，并单独评价活动识别及显式活动标签带来的收益。 |
| [Development of an indoor adaptive thermal comfort model using the causal diagram method](https://doi.org/10.1016/j.enbuild.2026.118097) | 观察性DBII暴露、情境及因果图 → 室内热条件对TSV的效应及SET舒适区 |  | Adaptive thermal response; SET interval | 先规定室内暴露、混杂集合和时间尺度，再比较因果图简化与模型拟合。19–28°C保留SET量纲；按建筑和气候划分数据，记录效应敏感性、预测误差及SET到实际运行条件的转换。 |
| [Climatic, environmental and personal determinants of thermal sensation in naturally-ventilated classrooms: Evidence from a multi-season field study using explainable machine learning](https://doi.org/10.1016/j.enbuild.2026.118138) | 课堂气候、环境及个人字段 → TSV、中性与可接受区间 | 1605 field_records | Thermal sensation; neutral/comfort ranges; SHAP | 1605条现场记录与独立参与人数分列。按季节、人员和教室留出，分别报告TSV误差、中性/可接受区间及SHAP预测归因；气候暴露分析同时记录混杂与输入范围。 |
| [From facial expressions to thermal sensation: POMS-validated AI-based mood estimation driving psychology-adaptive HVAC control](https://doi.org/10.1016/j.enbuild.2026.117402) | 面部图像、POMS参照、环境及设备状态 → 情绪、舒适估计与HVAC设定点 |  | POMS agreement; comfort votes; action frequency; measured electricity | 沿面部情绪估计、POMS一致性、热感觉映射和设定点动作逐层评价。固定天气、设备和人员反馈预算，联合记录情绪识别、舒适投票、动作频率与实测电耗，再按人员及日期比较适应。 |
| [Urban spatial sequencing shapes dynamic thermal perception: Causal evidence for psychophysiological responses](https://doi.org/10.1016/j.scs.2026.107611) | 步行路线、暴露顺序、生理与主观反馈 → 顺序响应、结构路径与中介效应 |  | Exposure-response trajectories; path/mediation estimates; order sensitivity | 将空间先后预测、结构路径和中介效应分别组织，并记录各自的暴露定义与调整变量。固定路线站点后改变顺序和停留时间，比较热浪及遮阴情景中的生理响应、心理预期与完整热感觉轨迹。 |
| [Real-time thermal comfort monitoring guided by public participation: An adaptive robot system](https://doi.org/10.1016/j.buildenv.2026.115022) | 视频、环境与人员反馈 → 身份一致热感觉预测 | 57 deployment_days; 1557 valid_votes; 39181 environmental_samples; 10500000 processed_frames_lower_bound | mAP; identity switches; ±0.5 TSV accuracy | 57天收集1557个有效热感觉票、39181条环境样本和超过1050万处理帧。装饰/复合干扰mAP为0.87/0.82；语义融合后身份切换112→32，工作日/周末±0.5TSV容差准确率88.4%/89.8%。 以完整日期与身份留出，固定反馈票数比较感知、身份修复和在线更新；联合记录帧覆盖、错配、投票预测与人工纠正成本。 |
| [A dynamic adaptive multi-source aggregated transfer learning framework for individual thermal comfort prediction](https://doi.org/10.1016/j.applthermaleng.2026.133350) | 多源舒适因子与行为 → 个人舒适分类及在线更新 |  | Accuracy; transfer gain (percentage points) | 相同模态和相近模型规模下，相对DNN提高7.40个百分点；有限目标数据下，相对DNN迁移模型提高4.82个百分点。在线更新准确率79.63%→92.57%，对应作者的目标域评价过程。 按人员和连续日期划分，在同一反馈预算下消融源选择、交互建模和伪标签；用独立人工票核对更新前后校准与累计错误。 |
| [Developing a physiological-parameter-based thermal sensation model for warm-biased outdoor settings: Step-down phase of the dynamic part](https://doi.org/10.1016/j.buildenv.2026.114545) | 环境、局部皮温与时间 → 局部/整体TSV及多量表响应 | 142 participants; 59 male_participants; 83 female_participants; 700 survey_conditions; 12 skin_measurement_sites; 11 local_TSV_question_sites | TSV prediction; temperature derivatives; scale associations | 142人中59男、83女，700个主观调查条件；皮温测量涉及12部位，局部TSV问卷涉及11部位。TSV、TCV、可接受性、愉悦与停留意愿分别记录。首发3月23日、正式卷期6月1日。 按完整降温事件与人员留出，比较皮温水平、导数和日照风修正；按转变后时间报告峰值、恢复和量表变化，并与升温阶段对齐。 |
| [Deep learning-based comparative evaluation of EEG, HRV, and EDA biomarkers for personal thermal comfort prediction](https://doi.org/10.1016/j.bspc.2025.108972) | EEG、HRV或EDA → 舒适分类与计算成本 | 3 physiological_modalities | F-measure; memory(MB); relative compute cost | HRV模型报告F-measure0.95、内存0.78MB，相对EEG基线计算成本0.89。模态选择连同预处理、网络结构和优化预算一起构成实验条件。 在相同人员划分和搜索预算下比较三模态，按采集时间、佩戴负担、延迟、校准和Macro-F1形成资源面板；再评估组合模态的增量。 |
| [Cooperative control strategy for local and overall thermal environment: Optimizing thermal comfort and energy efficiency in offices](https://doi.org/10.1016/j.buildenv.2026.114669) | 环境量、个人反馈与设备状态 → 个人热感觉、辐射板与HVAC动作 |  | Neutral-zone vote share;cooling load;occupancy;person-level satisfaction | 相对PMV控制，原文报告中性区投票占比提高29.2%；模拟冷负荷下降24.9–28.4%，25%使用率情景下降38.4–40.0%。人体票和模拟负荷分别保留量纲及场景。 固定个人模型、设备能力与气象，对照集中式、局部式与联合式控制；分别记录每人满意率、投票覆盖、动作及实测电耗，再与模拟负荷对应。 |
| [A method of predicting dynamic thermal sensation for e-bike riders under fluctuating solar radiation in winter](https://doi.org/10.1016/j.buildenv.2025.113778) | 气象、骑速、皮温及感觉票 → 动态TSV轨迹 | 25 participants; 18 development_participants; 7 validation_participants; 1000 route_length_m; 250 building_shade_m; 250 tree_shade_m; 500 sunlit_m | TSV prediction error;trajectory response;skin-temperature rate;UTCI;wind/solar conditions | 25名参与者中18人开发、7人验证；约1000米路线包含250米建筑阴影、250米树荫和500米日照。冬季上午暴露、骑速与相对风速共同确定模型条件。 保持路线与相对风速，交叉遮阴顺序及骑速，以整人和整次骑行留出；比较皮温值、导数和环境补偿，记录转换方向、峰值、恢复和TSV轨迹误差。 |
| [Exploring the main and interaction effects of key factors on bedroom thermal perception using an interpretable machine learning approach](https://doi.org/10.1016/j.enbuild.2025.116780) | 卧室环境、衣着、代谢与主观票 → 热感知预测及交互函数 | 41977 source_archive_records; 49 source_archive_cities; 5 source_archive_climate_zones; 5 analyzed_primary_factors | Prediction error;H-statistic;ALE;two/three-factor interaction stability | 数据库总量41977条覆盖49城五气候区，实际建模取清洗后的卧室子集；两因子和三因子交互分别比较，总库规模与卧室有效样本各有单位。 按住户、城市与季节留出，固定特征与搜索预算，对照加性、RuleFit及带显式交互模型；在常见组合和稀有组合上分别报告误差及交互稳定性。 |
| [A data-driven comparison of thermal comfort in underground and aboveground residential spaces in a hot and semi-humid climate](https://doi.org/10.1016/j.enbuild.2026.117242) | 环境、个人参数与ASHRAE感觉票 → 场景化热感觉类别 | 4 season_space_datasets; 6 model_families; 5 stratified_CV_folds | Accuracy;Macro-F1;minority-class recall;calibration;PMV agreement | 夏季地上最高准确率约0.89、Shavadan约0.69；冬季地上约0.75–0.77。各场景的响应分布和少数类表现分开记录。 固定每类样本数和搜索次数，比较场景内交叉验证、跨空间与跨季节迁移；联合报告Macro-F1、校准、各类召回及物理温度稳定性。 |
| [A thermal history-incorporated RWI model for dynamic thermal comfort in transportation-commercial integrated continuous underground spaces](https://doi.org/10.1016/j.buildenv.2026.114494) | 连续路径环境、代谢与热感觉 → 历史指标及RWI-TEH预测 |  | TSV RMSE;transition response;neutral-condition shift | 现场连续暴露同时包含温度、相对风速及湿度变化；理论、经验及历史修订是逐级模型。 按参与者与完整路径划分数据，固定当前环境输入，依次加入前序温差、持续时间及同向次数；联合评价TSV误差、转折延迟和路径外泛化。 |
| [Coupled effects of temperature ramps and localized heating on thermal comfort responses and empirical modelling](https://doi.org/10.1016/j.buildenv.2026.114991) | 环境温度轨迹与局部辐射 → 局部皮温、整体感觉和舒适 | 20 participants; 4 radiation_levels; 3 ambient_conditions | OTSV;OTCV;local skin temperature;response delay | 20人、四档66.0–256.2W/m²辐射；14°C恒温、14→20°C升温、20→14°C降温，方向和局部强度分别记录。 固定总供热量，比较持续、分阶段与自适应局部供热；按人保留完整轨迹，记录舒适延迟、局部过热、整体投票及切换次数。 |
| [Thermal comfort on the move: Understanding thermal alliesthesia on urban walking routes](https://doi.org/10.1016/j.buildenv.2026.114434) | 路径微气候、活动与前序暴露 → 人体蓄热与舒适投票关系 | 51 participants; 3 seasons | TCV;heat storage W/m²;transition response;recovery | 研究共51名受试者，数据覆盖三个季节；热储存单位为W/m²，舒适投票与当前气象、前序暴露共同组织。 在同一路径固定站点条件，比较不同顺序及停留时间；按人和季节留出，记录蓄热轨迹、愉悦/舒适峰值、恢复时间和路线接受。 |
| [Airflow acceptability and thermal comfort of neck-side ventilation as a wearable personalized ventilation strategy](https://doi.org/10.1016/j.buildenv.2026.115109) | 环境温度及颈侧送风 → 局部皮温、热/风接受和不适 | 17 participants; 2 ambient_temperatures; 3 supply_velocities | Thermal sensation;airflow acceptance;thermal acceptance;local discomfort | 17人，26/30°C两环境与0/2/4m/s三送风速度；测量额、颊、颈、胸皮温，主观风感与整体热环境接受分列。 按人交叉比较温度和速度，保留部位响应与干涩评分；共同报告热接受、风接受、局部不适及装置功率，构建个体可接受操作区间。 |
| [A virtual reality study on the influence of indoor visual quality on thermal comfort perception](https://doi.org/10.1016/j.buildenv.2026.115372) | 三种办公室视觉版本与恒温暴露 → 舒适、感觉、偏好及生理响应 | 30 participants; 3 visual_scenarios; 15 minutes_per_scenario; 5 subjective_interval_minutes | GCV;TSV;TPV;visual preference;skin temperature;heart rate | 30人，在17°C、50%RH舱内经历三个15分钟场景；每5分钟采集主观响应，视觉刺激与物理参数各自固定。 平衡场景顺序并按人留出，联合建模视觉质量、暴露时间和前序场景；分别评价主观效应、皮温/心率及跨场景校准。 |
| [Is there short-term adaptation to repeated thermal stress relief and pleasure? First insights from an experimental study](https://doi.org/10.1016/j.buildenv.2026.114794) | 重复应激/缓解与控制条件 → 感觉、愉悦、缓解及生理响应 | 60 participants; 8 sequences; 15 minutes_per_sequence | Sensation;pleasure;relief;skin temperature;HRV;posterior uncertainty | 60人、八个各15分钟的应激/缓解序列；四个低控制、四个高控制条件，序列属于同一人体实验内的重复。 保留人和序列层级，交叉比较缓解幅度、节奏与可控性；分别建模感觉、愉悦及缓解，记录后续选择与自适应控制偏好。 |
| [pythermalcomfort: A Python package for thermal comfort research](https://doi.org/10.1016/j.softx.2020.100578) | 带单位的环境、衣着、代谢及标准选项 → PMV/PPD、自适应及相关物理量 |  | Reference-case agreement; numerical stability; batch computation cost | 以2020软件论文为版本起点，随结果记录库版本、函数、标准选项及输入单位。用相同环境和人体参数交叉计算PMV/PPD、自适应指标与参考算例，检查边界输入、数值一致性和批量处理成本。 |
| [Towards unsupervised learning of thermal comfort using infrared thermography](https://doi.org/10.1016/j.apenergy.2017.11.021) | 四路面部红外点温度序列 → 三合并热舒适状态；重点评价不适检出 | 10 participants; 4 office_days; 457 votes; 4 infrared_point_sensors | Discomfort specificity; three-state interpretation | 10人四天、457次投票来自单办公室，四路眼镜架红外点测温形成时间序列。分别评价不适检出与三状态判别；在未来日期或新人测试前固定发射及转移参数，并记录个人校准观测与预测覆盖。 |
