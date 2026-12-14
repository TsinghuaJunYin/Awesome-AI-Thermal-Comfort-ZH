# 方法、设置与研究比较

将方法与原文研究设置同具体实验比较配对。比较列描述后续可开展的研究设计。

## Scenario-aware thermal discomfort assessment across heterogeneous building operation modes: Evidence from the ASHRAE Global Thermal Comfort Database II

[Paper](https://doi.org/10.1016/j.scs.2026.108061) · 发表／会期: 2026-11-15

LightGBM–MLP–逻辑回归集成利用运行模式、气候、季节和建筑类型，20,078记录采用五折建筑分组；模型开发、校准与阈值选择限制在训练折。

**研究设置：** 建筑分组BAcc0.695在严格地理留出降至0.540；跨情境样本覆盖不等全球代表性，校准和上下文收益不等真实控制收益。

**比较设计：** 分别测试建筑分组、地域、运行方式与季节；校准及阈值只用训练数据。

## Addressing data sparsity in thermal comfort evaluation: A dynamic constraint relaxation framework using large language models

[Paper](https://doi.org/10.1016/j.buildenv.2026.115106) · 发表／会期: 2026-10-01

Agentic RAG将自然语言/软件请求统一为查询，动态放松约束检索DBII代理群体，并用代码节点形成群体TSV概率分布。

**研究设置：** 恢复群体不等于预测特定个人；原文明确节能示例来自能耗敏感性代理，非建筑性能仿真或现场验证。非空检索也不保证样本充分或代理适切。

**比较设计：** 固定群体最低规模，比较严格检索与逐步放松，量化群体偏移及分布质量。

## Thermal comfort prediction with limited local data utilizing heterogeneous external sources via federated learning

[Paper](https://doi.org/10.1016/j.jobe.2026.117022) · 发表／会期: 2026-07

FedEL用目标主机自身数据评价外部客户端更新，并按对主机的预测效用整合更新，比较本地丰富/有限数据下的非IID多源协作。

**研究设置：** 主机依赖自身数据评价更新；机构划分与新个体或新楼留出不同，分散更新本身不提供形式隐私保证。

**比较设计：** 将主机标签分别分配给拟合、更新选择及最终测试，增加整人和整楼留出。

## Personalized thermal comfort prediction using occupant features from video recordings

[Paper](https://doi.org/10.1016/j.buildenv.2026.114321) · 发表／会期: 2026-06-01

LSTM结合RGB姿态、服装特征与温湿度预测三类TPV；报告weighted F1 87.8%、AUC 0.92，并按LOSO评价。

**研究设置：** 冬季单办公室38人的90分钟实验；按投票事件、人员、季节与建筑分别组织评价。

**比较设计：** 在帧或分钟展开前按原始投票事件分组，再测试未见人员及后续季节。

## From seven points to probabilities: Ordinal learning for risk-aware thermal comfort prediction

[Paper](https://doi.org/10.1016/j.buildenv.2026.114426) · 发表／会期: 2026-05

将TSV建模为有序结果，以累积链接模型输出类概率，并以跨语料测试、误差距离和概率校准评价风险。

**研究设置：** 有序模型改善远距离错误不表示所有尾部风险或校准指标最优；校准和决策阈值须与训练/测试分离。

**比较设计：** 固定标签尺度和校准预算，同时比较分类、远距离错误及阈值决策风险。

## Benchmarking zero-shot vision-language models against supervised learning for concurrent metabolic rate and clothing insulation estimation

[Paper](https://doi.org/10.1016/j.buildenv.2026.114408) · 发表／会期: 2026-04

以2250段UE5合成视频比较多任务监督网络与零样本视觉语言模型的MET/CLO估计，并分析推理延时。

**研究设置：** 合成专家标注不等于真实代谢测量；MET/CLO估计误差不能直接当人体舒适预测效果，真实建筑迁移另需验证。

**比较设计：** 在对齐感知条件下，将合成参数标签与独立真实人体参数估计测试配对。

## Understanding how data preprocessing pipelines affect machine learning models on feature-rich thermal comfort prediction

[Paper](https://doi.org/10.1016/j.jobe.2026.115771) · 发表／会期: 2026-03-15

在一个夏季厨房数据集上比较672项预处理配置与RF、XGBoost、SVM、ANN，区分类平衡、缩放、特征约简及其顺序对各模型的影响。

**研究设置：** 单厨房/12成人的模型特定收益不等其他人群或场景通用；672配置不是672个独立外部验证，选管线和测试须分开。

**比较设计：** 在嵌套训练折选择完整预处理管线，按人员报告不确定性。

## Leveraging ordinal information to improve thermal comfort prediction with deep learning models

[Paper](https://doi.org/10.1016/j.jobe.2026.115654) · 发表／会期: 2026-03-01

将TSV多分类拆为累积二分类并结合代价敏感决策，统一比较传统ML、DNN、MLP与Transformer；实验1954记录/12变量，CTCD办公子集4314记录/13变量。

**研究设置：** 记录数不是独立人数；两库指标和任务设置不能拼成统一排名，最高17%不作全部模型/人群普遍收益；类别代价与概率校准需分开验证。

**比较设计：** 固定数据及调参预算，分别改变有序表示、概率校准和决策代价。

## Multi-source domain adaptation for personalized thermal comfort prediction using wearable sensors

[Paper](https://doi.org/10.1016/j.enbuild.2025.116718) · 发表／会期: 2026-01

SMAT以CNN–LSTM提取特征，通过LMMD选择和对齐相近源个体，使用无标签目标个体数据完成适应。

**研究设置：** 无目标标签不等于无需目标数据；气候室另一次评价不能直接当作现场训练模型零调整迁往气候室。

**比较设计：** 比较完全零目标访问、仅部署前段无标签适应和全序列无标签适应。

## Vision-based personal thermal comfort modeling under facial occlusion scenarios

[Paper](https://doi.org/10.1016/j.enbuild.2025.115566) · 首次上线: 2025-03-04 · 发表／会期: 2025-05

YOLOv8/FaceMesh识别遮挡和可见区域，配准红外皮温并用随机森林预测主观指标；方法明确按受试者划分。

**研究设置：** 研究定义的总体成绩组合识别与分类结果；须保留原指标公式，不能直接与标准accuracy或F1混排；实验人群/房间外泛化待检验。

**比较设计：** 将每次采集贯穿检测和预测，按人报告覆盖率及成功提取后的分类。

## A generalized thermal comfort model using thermographic images and compact convolutional transformers: Towards scalable and adaptive occupant comfort optimization

[Paper](https://doi.org/10.1016/j.buildenv.2024.112118) · 发表／会期: 2024-12

采用Compact Convolutional Transformer，以LOSO和LOGO评价新个体热感觉预测，将个人热图建模扩展为受试者独立评价。

**研究设置：** LOSO与LOGO明确测试对象；口罩条件按真实人员身份分组，并记录设备、房间及采集覆盖。

**比较设计：** 对齐人员及口罩条件划分，在同一成像设备下比较采集覆盖。

## Development of the ASHRAE Global Thermal Comfort Database II

[Paper](https://doi.org/10.1016/j.buildenv.2018.06.022) · 发表／会期: 2018-09

汇集室内环境实测与同期主观热反应投票，提供多条件字段与开放数据，支持群体和数据驱动模型研究。

**研究设置：** 数据行数不等于人数/建筑数；历史论文与更新版本不能混用，缺失值及来源研究差异会影响机器学习划分和结论。

**比较设计：** 按来源研究、建筑、人员及投票事件分组，保留缺失模式与数据库版本。

## Personalized thermal comfort inference using RGB video images for distributed HVAC control

[Paper](https://doi.org/10.1016/j.apenergy.2018.02.049) · 发表／会期: 2018-06-15

结合人脸/皮肤区域提取与Eulerian视频放大，从RGB视频中的面部血流变化推断热调节状态。

**研究设置：** 21人在20°C和30°C条件下的可行性研究；16/18显著案例成功所得89%并非七级TSV分类准确率，未覆盖整个室内温度连续范围。

**比较设计：** 报告信号提取及主观预测时，同时保留全部人员和温度工况的分母。

## Towards unsupervised learning of thermal comfort using infrared thermography

[Paper](https://doi.org/10.1016/j.apenergy.2017.11.021) · 发表／会期: 2018-02

以三隐状态HMM和离散面部皮温序列估计冷不适/舒适/暖不适，减少训练中的持续投票需求。

**研究设置：** 10人四天、457投票的单办公室研究；四个红外传感器装在眼镜架上。参数及发射分布在本研究数据中设定，不等外部零标签部署保证。

**比较设计：** 在未来日期或新人测试前冻结发射参数，并统计校准观测。

## Subject-specific baseline correction for multimodal physiological sensing: Revealing distinct physiological associations of thermal sensation, comfort, and preference

[Paper](https://doi.org/10.1016/j.buildenv.2026.114914) · 发表／会期: 2026-09

在24名受试者的五档温度实验中采集EEG、ECG和EDA，以相对个人中性静息基线的Δ特征区分TSV、TCV与TPV的生理关联。

**研究设置：** 个体基线需要额外校准；寒冷地区年轻健康受试者与15–27°C实验范围限制外推，关联差异不等于零校准跨人能力。

**比较设计：** 固定校准时长，比较原值、群体基线及个人中性基线差值。

## Multimodal fusion-based dynamic thermal comfort prediction for cross-subject generalization

[Paper](https://doi.org/10.1016/j.buildenv.2026.115092) · 发表／会期: 2026-10-01

将红外全身图像与环境温度融合，在冬季阶跃和渐变温度下评价新受试者预测，并比较CBAM、FiLM等特征与融合方案。

**研究设置：** 2005组配对样本来自气候室；样本数不等受试者数，跨人结果也需另行验证跨季节、相机与真实办公环境的迁移。

**比较设计：** 按完整人员和暴露事件留出，比较快照、仅用过去的序列及融合模型。

## Personal thermal comfort models with wearable sensors

[Paper](https://doi.org/10.1016/j.buildenv.2019.106281) · 首次上线: 2019-07-18 · 发表／会期: 2019-09

在14人的2–4周日常活动中采集皮温、心率和环境信号，比较逐人热偏好模型，并分析反馈量与传感部位。

**研究设置：** 原文采用重复交叉验证；个人数据内部表现不同于新使用者或未来整段时序测试，实验级穿戴设备成本也需计入。

**比较设计：** 固定反馈及传感预算，比较同人重复交叉验证与完整未来时段。

## Data-efficient comfort modeling: Active transfer learning for predicting personal thermal comfort using limited data

[Paper](https://doi.org/10.1016/j.enbuild.2024.114507) · 首次上线: 2024-07-03 · 发表／会期: 2024-09-15

结合ASHRAE预训练、CNNLSTM迁移与委员会主动选样，在目标数据9.8%的反馈预算下评价热偏好、可接受性和风偏好。

**研究设置：** 每人随机留出10条测试，9.8%约为每人两条训练反馈、AC/NV各一条；这是同人目标适应，不能解读为整人留出或零反馈预测。

**比较设计：** 对齐总反馈和空调、自然通风覆盖，比较随机及主动问询，再加未来时段测试。

## Personalized thermal comfort elicitation for human-centric building environments with low-cognitive-load conversational AI

[Paper](https://doi.org/10.1016/j.buildenv.2026.114586) · 发表／会期: 2026-06-01

LTPref-BOUNCE结合多智能体语言模型、主动问询与贝叶斯不确定性缩减，从简短对话推断个人中性温度和敏感度。

**研究设置：** 约四轮收敛来自1680组模拟；人体证据是15人的受控实验，可比满意度不等于已在现场实现长期HVAC节能。

**比较设计：** 固定提问数量，对照固定问卷、非语言主动选择及对话，并统计真人耗时。

## A graph attention-based framework for explainable thermal comfort prediction using infrared facial landmarks

[Paper](https://doi.org/10.1016/j.buildenv.2026.115349) · 发表／会期: 2026-12-01

以灰度热像定位面部关键点并构建解剖图，融合局部温度差、姿态与全局环境/个人特征，用多头GAT进行四类热感觉预测。

**研究设置：** 混合样本准确率0.97、整人留出0.69；二者对应不同泛化任务，且成功提取后的分类结果需与检测和关键点失败分别评价。

**比较设计：** 将检测失败保留在端到端分母中，在LOSO下比较图模型与非图模型。

## Feature selection-based adaptive sensor deployment for indoor thermal comfort prediction

[Paper](https://doi.org/10.1016/j.buildenv.2026.114510) · 发表／会期: 2026-05-15

在DBII完整案例子集上用XGBoost、SHAP与传感组合分析，提出固定传感器的情境优先级及启停策略。

**研究设置：** 十万余行源库过滤后约1900条空调办公样本，不能把子集84.51%称作全库成绩；软件策略也不同于传感器物理迁移。

**比较设计：** 在拟合前冻结完整案例筛选，显式比较缺失模式与运行方式分层。

## Personal comfort models based on a 6‐month experiment using environmental parameters and data from wearables

[Paper](https://doi.org/10.1111/ina.13160) · 首次上线: 2022-11-25 · 发表／会期: 2022-11

跟踪20人在住宅与办公室180天的环境、穿戴信号及即时问卷，逐人比较七类模型和反馈样本量，提供纵向开放数据。

**研究设置：** 同人模型的数据量曲线不保证新人的相同需求；长期采集也不自动等于训练在先、未来整段留出的部署验证。

**比较设计：** 设定部署日训练截止点，按人员重采样评价未来整段表现。

## Physics-Informed Neural Networks for robust thermal comfort prediction: Overcoming data quality limitations through physiological constraints

[Paper](https://doi.org/10.1016/j.buildenv.2025.113588) · 发表／会期: 2025-11-01

由Gagge/JOS-3计算生理代理，将核心/皮温和湿润度等中间输出与TSV联合建模，并加入能量平衡及范围软约束。

**研究设置：** 计算的生理代理不同于独立人体测量；物理合理性、各误差指标和控制收益分别评价，本文另有正式更正。

**比较设计：** 在同调参预算下配对无约束、计算生理约束及实测生理模型。

## Limitations of widely used machine learning algorithms for modeling personal thermal preferences

[Paper](https://doi.org/10.1016/j.enbuild.2025.116889) · 发表／会期: 2026-02-15

以ECOBEE恒温器数据比较十类常用算法与ComfortGPT，分别考察未见环境范围、随时间变化及少样本的设定点预测。

**研究设置：** 预测对象为偏好设定点，不能直接当人体TSV或舒适投票；源库十万余用户也不等于逐一完成相同泛化实验。

**比较设计：** 分别测试环境范围外推、时间漂移及少样本适应，并保留恒温器操作情境。

## Spatiotemporal prediction of thermal comfort in open-plan offices: A data-efficient framework integrating machine learning and modified PMVst model

[Paper](https://doi.org/10.1016/j.buildenv.2025.114167) · 发表／会期: 2026-02-15

基于武汉开放办公全年现场数据，组合环境时序预测、稀疏空间插值与修正PMVst，区分环境参数和人体热感觉任务。

**研究设置：** 环境预测R²不同于主观分类准确率；单办公室插值与时序建模需另测新位置、新人员和外部建筑。

**比较设计：** 将未来时刻、未见位置及外部建筑分别留出。

## A machine learning approach for predicting thermal and visual comfort in naturally ventilated hospital buildings in rural regions

[Paper](https://doi.org/10.1016/j.buildenv.2026.114663) · 发表／会期: 2026-06-25

在孟加拉自然通风乡村医院的529条现场反馈上比较六类模型，分别预测热舒适与视觉舒适，并分析环境/建筑变量。

**研究设置：** 单院反馈记录不等独立受试者数；热与视觉输出、特征选择和外部医院泛化分别检验，不能合并准确率。

**比较设计：** 仅在训练内选择特征，分别组织热与视觉标签、人员及外部医院测试。

## Visual determinants of outdoor thermal comfort: integrating explainable AI and perceptual assessments

[Paper](https://doi.org/10.1016/j.buildenv.2026.114322) · 发表／会期: 2026-04-01

以视觉模型及Maximum Clique选择50组街景/热像，结合317名学生的图像感知评价和随机森林分析视觉元素与热感受。

**研究设置：** 图像感知、现场物理暴露与空间改造效应不同；色彩和绿量的SHAP关联不能当作实际降温的因果结论。

**比较设计：** 在同地点、同时间配对照片、辐射暴露及独立人体投票。

## Modeling and prediction of thermal comfort in outpatient hospital settings based on multimodal field-measured data

[Paper](https://doi.org/10.1016/j.enbuild.2025.116794) · 发表／会期: 2026-02-01

基于医院候诊区三个月的11088条有效记录，以CNN-LSTM-MAML进行短时热响应预测，并比较精简输入。

**研究设置：** 记录数不等独立病人数；30分钟预测需区分人员、日期及输入可见时点，单候诊区结果不自动外推其他医院。

**比较设计：** 在预测时刻冻结输入可见性，按病人和日期组织重复记录。

## Thermal comfort prediction under summer overheating conditions in naturally ventilated residential buildings in cold regions: A long-term tracking study

[Paper](https://doi.org/10.1016/j.jobe.2026.115981) · 发表／会期: 2026-04-01

在寒冷地区24处住宅的夏季长期环境与问卷记录中比较aPMV和八类机器学习模型，并考察室外温度输入。

**研究设置：** 7926条记录不等独立住户数；客观过热与人体反馈存在差别，单季长期监测也不自动证明跨人、跨城或未来气候泛化。

**比较设计：** 区分住宅、住户或人员及未来时段留出，并保留标签来源。

## Prediction of the elderly's occupancy pattern and dynamic thermal sensation in nursing home – A case in Chongqing

[Paper](https://doi.org/10.1016/j.jobe.2026.117019) · 发表／会期: 2026-07

在重庆养老院冬夏分别16人的调查中，以Markov链建模房间占用，再结合环境、生理、行为与时空变量预测热感觉。

**研究设置：** 每季16人不等32个独立个体；占用模式和热感觉需分别检验，重采样应仅在训练折进行，跨季节外推另测。

**比较设计：** 保留跨季身份，仅在训练折重采样，分别测试占用与热感觉模块。

## Deciphering thermal sensation under winter demand response: Physiological-psychological drivers and prediction models

[Paper](https://doi.org/10.1016/j.enbuild.2026.117461) · 发表／会期: 2026-06-15

以42人的稳态—预热—保持—降温气候室实验分析生理/心理响应，结合LASSO热历史与随机森林建立情境化TSV模型。

**研究设置：** 保持温度25–29°C的冬季预热实验是特定情境；1/3/5分钟前历史的作用不等跨季节或现场电网削峰收益。

**比较设计：** 留出完整暴露事件，构造热历史特征时仅使用此前观测。

## A dual-path model for predicting local thermal sensation of the elderly in cold environments: integrating thermal history and cold load

[Paper](https://doi.org/10.1016/j.enbuild.2026.117428) · 发表／会期: 2026-06

以30名老年人的九种温度变化工况，构造区分降温与回暖的局部热感觉双路径非线性模型，纳入热历史与冷负荷。

**研究设置：** 局部感觉与整体舒适/偏好不同；模型拟合和新人员外部验证分开，回暖路径的皮温稳定也不保证感觉稳定。

**比较设计：** 在同局部标签尺度下，以整人留出比较降温和回暖路径。

## A co-simulation methodology for integrating data-driven thermal sensation models with building energy control

[Paper](https://doi.org/10.1016/j.enbuild.2025.116745) · 发表／会期: 2026-02

将PMV、LightGBM和PINN-VAE接入EnergyPlus监督控制，以有界离散设定点网格搜索比较舒适与能耗取舍。

**研究设置：** 单变量离散控制下优化传统PMV已带来收益，复杂预测器增益有限；仿真舒适指标不等独立人体长期反馈。

**比较设计：** 先固定控制逻辑替换预测器，再固定预测器改变控制策略。

## Data-driven control of split heat-pump system based on thermal preference prediction

[Paper](https://doi.org/10.1016/j.enbuild.2026.118039) · 首次上线: 2026-08-03 · 发表／会期: 2026-11

在16人办公实验中融合穿戴和环境输入预测热偏好，并将模型接入真实分体热泵动态运行。

**研究设置：** 随机划分准确率96.36%，时间划分65.6%；现场可行性不等长期量化节能，季节与用户独立验证的下降需单独解释。

**比较设计：** 用独立未来时段评价既定适应日程，分别评价动作及净能耗。

## VisionMRT: Physics-based outdoor thermal exposure and comfort modeling using photographs and 3D reconstruction

[Paper](https://doi.org/10.1016/j.scs.2026.108016) · 发表／会期: 2026-11-01

以六向照片的语义分割和单目深度估计重建局部几何，结合表面能量平衡与辐射计算估计MRT、PET和UTCI。

**研究设置：** 在Phoenix夏季132地点1174记录验证的是辐射暴露；MRT的摄氏误差不能当人体TSV/TCV分类表现，其他城市季节需另测。

**比较设计：** 按遮阴、视角、天气及新地点分层物理暴露误差，并配对人体反应。

## On-site measurement and machine learning prediction of age-specific outdoor thermal and humidity comfort in urban microclimates in summer

[Paper](https://doi.org/10.1016/j.buildenv.2026.114199) · 发表／会期: 2026-02-15

在12人、12天室外实验中联合环境、生理与投票，比较年龄分组的热舒适和湿感觉模型，并进行贝叶斯调参与类别重采样。

**研究设置：** 青年与老年各6人的探索性结果不能代表整个人群；不同输出的记录数不能相加成人数，年龄特征收益也不是公平性保证。

**比较设计：** 按人重采样并保留各输出的记录数，在同特征预算下比较年龄组。

## Transient thermal sensation of pedestrians at sun-shade boundaries: response patterns, predictive factors, and process modeling

[Paper](https://doi.org/10.1016/j.buildenv.2026.115169) · 发表／会期: 2026-11-01

以30人、200人次的日照—遮阴双向过渡实验识别三种响应模式，再回归变化幅度、稳定时间和稳态感觉以重建轨迹。

**研究设置：** 0.79/0.69是按人员分组的响应模式分类，非七级TSV准确率；健康年轻人的夏季过渡不自动覆盖老年或其他气候。

**比较设计：** 以整人留出评价完整日阴轨迹，并分别报告过渡方向误差。

## Cross-load thermal comfort prediction in stratified Micro-environments: model enhancement and real-time control

[Paper](https://doi.org/10.1016/j.enbuild.2026.117931) · 发表／会期: 2026-10

在六种冷负荷、21种送风条件的验证CFD数据中，联合传感位置和模型调参预测PMV，并构建Python–Fluent规则闭环。

**研究设置：** 430个候选传感位置不是430名受试者；热人偶/CFD与计算PMV闭环不等人体热感觉、真实设备或新负荷的独立实测验证。

**比较设计：** 将传感位置搜索与留出负荷分开，在模拟测试后独立评价真实动作。

## Conversational preference learning for personalized thermal comfort control with a lightweight large language model

[Paper](https://doi.org/10.1016/j.enbuild.2026.117181) · 发表／会期: 2026-04

从四轮办公温度调整与自然语言反馈构造偏好轨迹，以LoRA微调Gemma-2-2B，将交互历史映射为舒适目标温度。

**研究设置：** 450条原始轨迹仅保留411条，持续不舒适或日志缺失可被排除；入模轨迹误差不能替代全部会话的成功率与反馈负担。

**比较设计：** 同时报告全部启动会话、有效轨迹误差、持续不舒适、缺失日志及用户负担。

## Dynamic thermal sensation model during speaking behaviours of occupants using machine learning

[Paper](https://doi.org/10.1016/j.enbuild.2025.116702) · 发表／会期: 2026-01-15

在30人、20/24/28°C与静默/演说/交谈实验中比较三类模型，检验行为迁移及显式活动类型输入的作用。

**研究设置：** 静默DRF准确率79%到演说/交谈43%/45.3%属于跨行为测试；它不等跨人性能，输入行为类别也需有独立可靠识别。

**比较设计：** 交叉整人留出与静默、演说、交谈迁移，单列活动识别。

## Development of an indoor adaptive thermal comfort model using the causal diagram method

[Paper](https://doi.org/10.1016/j.enbuild.2026.118097) · 发表／会期: 2026-11-01

以ASHRAE DBII和因果图提出并检验室内暴露主导热适应的假设，从完整图简化识别问题并构造室内适应模型。

**研究设置：** 观察性数据的因果解释依赖图结构、混杂控制及暴露定义；19–28°C是SET指标区域，不能直接作为任何建筑的空气温度设定规则。

**比较设计：** 先规定暴露、因果图、时间尺度及敏感性分析，再比较预测重要度与效应。

## Climatic, environmental and personal determinants of thermal sensation in naturally-ventilated classrooms: Evidence from a multi-season field study using explainable machine learning

[Paper](https://doi.org/10.1016/j.enbuild.2026.118138) · 发表／会期: 2026-11-01

在印度自然通风课堂的多季现场反馈中比较中性/舒适区间，以XGBoost–SHAP研究气候、环境和个人变量。

**研究设置：** 1605条记录不同于独立人数；多季采样不等留季验证，SHAP反映模型预测关联而非室外气候的因果效应。

**比较设计：** 增加留季和留人测试，分别组织预测归因与暴露效应。

## A physics-guided hybrid model for core body temperature estimation: Thermoregulation model with residual learning

[Paper](https://doi.org/10.1016/j.eswa.2026.133001) · 发表／会期: 2026-11-01

以心率和头部皮温驱动显式两节点生理模型，再用轻量神经残差纠正核心体温，按参与者划分并测试心率噪声。

**研究设置：** 目标是核心体温与热健康监测，不是人体舒适投票；残差修正不同于微分方程损失PINN，合成心率噪声不等全部真实传感失效。

**比较设计：** 使用整人留出与实测生理参照，再分别改变真实传感噪声条件。

## Thermal sensation and comfort models for non-uniform and transient environments: Part I: Local sensation of individual body parts

[Paper](https://doi.org/10.1016/j.buildenv.2009.06.018) · 发表／会期: 2010-02

以19个局部身体部位的皮温、平均皮温及动态生理变化建立局部热感觉模型，为非均匀、瞬态环境提供人体响应基线。

**研究设置：** 局部实验及扩展九级感知量表与七级个人投票任务不同；系列三篇分别处理局部感觉、局部舒适与整体聚合。

**比较设计：** 保留局部量表锚点，分别比较生理量、主观映射及聚合误差。

## Thermoregulation model JOS-3 with new open source code

[Paper](https://doi.org/10.1016/j.enbuild.2020.110575) · 发表／会期: 2021-01

JOS-3以17个身体部位及全身热调节模拟皮温、核心体温和出汗，提供非均匀与瞬态边界条件下的Python实现。

**研究设置：** 生理模拟输出不同于主观感觉/偏好真值；个体参数、服装、边界条件和代码版本决定物理代理的适用条件。

**比较设计：** 记录个人参数与边界输入，再用独立测量比较生理输出。


## 适应、标签与控制接口

| 研究 | 表征与机制 | 可开展的控制比较 |
| --- | --- | --- |
| [Real-time thermal comfort monitoring guided by public participation: An adaptive robot system](https://doi.org/10.1016/j.buildenv.2026.115022) | 抗干扰感知、身份保持、多模态特征、LLM语义核对与在线反馈共同构成机器人监测链。个人偏置、时间权重和滑动窗口更新支持持续适应。 | 以完整日期与身份留出，固定反馈票数比较感知、身份修复和在线更新；联合记录帧覆盖、错配、投票预测与人工纠正成本。 |
| [A dynamic adaptive multi-source aggregated transfer learning framework for individual thermal comfort prediction](https://doi.org/10.1016/j.applthermaleng.2026.133350) | TCMLPMixer学习舒适因子交互，相似性选择迁移源，并依目标数据量调整微调策略；行为派生伪标签支持持续在线更新。 | 按人员和连续日期划分，在同一反馈预算下消融源选择、交互建模和伪标签；用独立人工票核对更新前后校准与累计错误。 |
| [Developing a physiological-parameter-based thermal sensation model for warm-biased outdoor settings: Step-down phase of the dynamic part](https://doi.org/10.1016/j.buildenv.2026.114545) | 以局部皮温导数划分强、弱动态模式，加入太阳与风联合修正；联系局部皮温、整体热感觉和多种主观量表，构成降温阶段响应模型。 | 按完整降温事件与人员留出，比较皮温水平、导数和日照风修正；按转变后时间报告峰值、恢复和量表变化，并与升温阶段对齐。 |
| [Deep learning-based comparative evaluation of EEG, HRV, and EDA biomarkers for personal thermal comfort prediction](https://doi.org/10.1016/j.bspc.2025.108972) | 分别为脑电频谱、心率变异频域和皮电特征建立处理链，三种专门网络经贝叶斯超参数优化后比较预测表现与计算资源。 | 在相同人员划分和搜索预算下比较三模态，按采集时间、佩戴负担、延迟、校准和Macro-F1形成资源面板；再评估组合模态的增量。 |
| [Development of a D-centred thermal comfort classification model based on the ASHRAE global thermal comfort database II: an Indian case study](https://doi.org/10.1016/j.buildenv.2026.114324) | DC3以中性热感觉为中心，将热感觉、偏好与可接受性编码为21类状态，并以环境量和主观反馈建立随机森林分类框架。状态同时保留诊断与调整方向。 | 先区分物理输入、主动问询与已获得主观票三种信息预算，再评估各自的状态预测和动作建议；按源研究与建筑分组留出。 |
| [A Thermal Comfort Index for Healthy Indoor Environments: An Interpretable, Simulation-Based Mixture-of-Experts Model](https://doi.org/10.1155/ina/3317919) | 混合专家以中性温度偏移为门控，形状受约束的加性模型结合整体热负荷、局部不均匀和暴露过程，输出有界分数与三个等级。 | 把标准派生标签与独立人员反馈分列，在同一温湿风扰动下比较变化方向与校准；按人群和空间检验冷暖分区门控及局部惩罚。 |
| [Probabilistic lookahead HVAC control for thermal comfort](https://doi.org/10.1016/j.enbuild.2026.118273) | POMDP将潜在热状态与人员量纳入信念，粒子更新配合POUCT前瞻；Greedy共享动作目录和奖励，PID-PMV提供另一条反馈基线。 | 固定动作、初始状态和奖励，逐步增加观测缺失、噪声与人员变化，比较规划深度、计算预算、舒适和动作平滑性；物理能耗另接设备模型。 |
| [Personal multi-zone body thermal management via residual adaptation of physiological-based reinforcement learning](https://doi.org/10.1016/j.enbuild.2026.117961) | SAC基线控制六区域热耦合，DAgger训练有界残差层，适应不同区域温度目标；基线策略复用与目标修订分别组织。 | 共享基线策略，按区域目标变化比较全量再训练与残差适应；将温度跟踪、人工舒适票与加热功率分别评价，并记录每区域资源分配。 |
| [From Thermal Preference Prediction to Adaptive Thermal Intervention: A Reinforcement Learning Approach Using Physiological and Environmental Sensing](https://arxiv.org/abs/2608.20423) | 先为每人选取Comfort Oracle，输出冷、保持和暖三种偏好概率，再比较Contextual Bandit、Q-learning与DQN的干预幅度和稳定性。 | 保持同一预测器和反馈预算，逐步加入已校准热动态与设备执行；分别报告偏好概率、动作、实测温度和电耗，使代理收益与物理响应对应。 |
| [From Heat Stress to Perception: Interpretable Data-Driven Models of Human Thermal Sensation](https://arxiv.org/abs/2607.25850) | PCE代理支持Sobol方差分解，MLP提供五等级热感觉分类；用共同气象输入比较PET、SET、UTCI和主观票的驱动及交互。 | 对共同气象范围和重加权分布分别计算敏感性，再留出城市与季节；把风、遮阳和湿度干预映射到应激指标和主观票两个目标。 |


## 构件、修改与验证

| 研究 | 表征与机制 | 可开展的控制比较 |
| --- | --- | --- |
| [Cooperative control strategy for local and overall thermal environment: Optimizing thermal comfort and energy efficiency in offices](https://doi.org/10.1016/j.buildenv.2026.114669) | 现场数据训练个人舒适模型，以模型输出协调个体辐射板和背景空调；人体反馈评价与EnergyPlus冷负荷评价形成两个环节。 | 固定个人模型、设备能力与气象，对照集中式、局部式与联合式控制；分别记录每人满意率、投票覆盖、动作及实测电耗，再与模拟负荷对应。 |
| [Mixed-effects and clustering approaches to thermal comfort in Indian university buildings](https://doi.org/10.1016/j.buildenv.2026.114958) | 线性混合效应模型分解建筑与会话差异，PCA整理热负荷、风感和湿感，K-means识别三类当次感知组合。 | 按整次会话、建筑和季节留出，对照固定效应、随机截距与个人校准；在相同温度范围比较湿感、风感的增量，并报告层级置信区间。 |
| [Quantifying the consistency and informativity of thermal sensation votes for comfort-driven building control](https://doi.org/10.1016/j.buildenv.2025.114170) | 用热偏好票表示期望调整方向，以Jensen–Shannon距离量化感觉量表与偏好的温度分布差异，再用逻辑感知信息增益比较三点及七点量表。 | 固定回答次数和控制器，交叉安排三点感觉、七点感觉与直接偏好；比较条件信息增益、动作方向错误、重复性和答题耗时，并按人员与来源留出。 |
| [Enhancing thermal comfort in shared building spaces: A group thermal preference framework and optimization strategies](https://doi.org/10.1016/j.buildenv.2025.113906) | 用最优温度、热敏感性、最大满意率刻画群体，再随机组合人数与偏好差异；SAR按群体可达满意水平归一化评价结果。 | 保持个人偏好曲线与总能量预算，比较平均满意率、最差人群、SAR及群体规模；改变分区或座位分组，记录可达上限和实际达到比例。 |
| [Explainable inverse design of indoor air supply for thermal comfort using reinforcement learning and decision trees](https://doi.org/10.1016/j.buildenv.2026.114626) | CFD数据库训练MLP流场代理，对照GA与三种DDPG搜索送风速度/温度；对优化轨迹提取决策树，再以局部Jacobian分析规则闭环中的变量耦合。 | 固定CFD案例和调用预算，逐项比较搜索方法、轨迹选择与树深；在新初值和负荷下记录目标偏差、规则一致性、调用量及闭环收敛。 |
| [A probabilistic framework for predicting spatiotemporal intensity and variability of outdoor thermal comfort](https://doi.org/10.1016/j.buildenv.2025.114102) | 地面气象与遥感表征输入K-means、XGBoost和Monte Carlo流程，同时预测PET强度与标准差，并将分布用于可接受时段评价。 | 固定气象分布和地点划分，比较均值代理、均值—方差代理与完整分布；报告校准、区间覆盖和尾部暴露，并以独立人体票连接热感觉。 |
| [A data-driven approach to cluster-specific greening strategies: Optimizing outdoor thermal comfort in traditional village lanes with field measurement, parametric simulation, and interpretable machine learning](https://doi.org/10.1016/j.buildenv.2026.114664) | 400个LHS参数方案通过Ladybug模拟，Random Forest与SHAP分析巷道及绿化交互，再按树位、冠幅和覆盖敏感性组织设计簇。 | 固定天气和街巷约束，比较统一绿化与分簇策略；按新街巷形态留出，用物理复算及现场微气象检验，再结合行人暴露与独立偏好调查。 |
| [Resource-aware Comfort-Credit control for workstation-differentiated thermal comfort in HVAC–PV–battery office systems](https://doi.org/10.1016/j.buildenv.2026.114922) | 工位PMV代理偏差形成带方向的优先权重，协调集中送风与能源资源；以FLEXLAB测量A/B为参考，校准虚拟Cell C回放评估。 | 固定集中式执行能力与气象，消融优先权重和PV/电池资源；报告每工位舒适时长、最差偏差、Gini、总电耗及净购电，并扫描偏好差异。 |
| [A method of predicting dynamic thermal sensation for e-bike riders under fluctuating solar radiation in winter](https://doi.org/10.1016/j.buildenv.2025.113778) | 将UTCI、环境量和皮温变化率用于动态感觉模型，研究建筑遮阴、树荫及日照切换的生理—主观响应；与PMV、DTS及Lai模型对照。 | 保持路线与相对风速，交叉遮阴顺序及骑速，以整人和整次骑行留出；比较皮温值、导数和环境补偿，记录转换方向、峰值、恢复和TSV轨迹误差。 |
| [Exploring the main and interaction effects of key factors on bedroom thermal perception using an interpretable machine learning approach](https://doi.org/10.1016/j.enbuild.2025.116780) | RuleFit学习卧室热感知，H-statistic与ALE解析温湿风、衣着和代谢率的主效应及交互；按组合水平观察响应方向。 | 按住户、城市与季节留出，固定特征与搜索预算，对照加性、RuleFit及带显式交互模型；在常见组合和稀有组合上分别报告误差及交互稳定性。 |
| [A data-driven comparison of thermal comfort in underground and aboveground residential spaces in a hot and semi-humid climate](https://doi.org/10.1016/j.enbuild.2026.117242) | 将夏冬、地下及地上组合为四组现场数据，Optuna调优六类模型，以五折分层交叉验证比较热感觉分类和不平衡类别表现。 | 固定每类样本数和搜索次数，比较场景内交叉验证、跨空间与跨季节迁移；联合报告Macro-F1、校准、各类召回及物理温度稳定性。 |


## 动态体验与控制接口

| 研究 | 机制 | 比较设计 |
| --- | --- | --- |
| [A thermal history-incorporated RWI model for dynamic thermal comfort in transportation-commercial integrated continuous underground spaces](https://doi.org/10.1016/j.buildenv.2026.114494) | 跟踪热环境、代谢和热感觉，以相邻地点的阶跃温差及同向变化累积次数量化热历史，分步修订RWI并形成RWI-TEH。 | 按参与者与完整路径划分数据，固定当前环境输入，依次加入前序温差、持续时间及同向次数；联合评价TSV误差、转折延迟和路径外泛化。 |
| [Coupled effects of temperature ramps and localized heating on thermal comfort responses and empirical modelling](https://doi.org/10.1016/j.buildenv.2026.114991) | 交叉研究四档局部辐射强度与恒温、升温及降温条件，联动皮温、整体热感觉和舒适投票，并以经验关系组织分阶段供热。 | 固定总供热量，比较持续、分阶段与自适应局部供热；按人保留完整轨迹，记录舒适延迟、局部过热、整体投票及切换次数。 |
| [Thermal comfort on the move: Understanding thermal alliesthesia on urban walking routes](https://doi.org/10.1016/j.buildenv.2026.114434) | 以人体热储存刻画转场中的累积热状态，分析其与舒适投票的分区关系，连接时间顺序和空间微气候。 | 在同一路径固定站点条件，比较不同顺序及停留时间；按人和季节留出，记录蓄热轨迹、愉悦/舒适峰值、恢复时间和路线接受。 |
| [Airflow acceptability and thermal comfort of neck-side ventilation as a wearable personalized ventilation strategy](https://doi.org/10.1016/j.buildenv.2026.115109) | 联合评价风感、热感觉、环境接受、面颈部皮温以及眼口鼻咽和面部不适，将送风强度与局部体验连接。 | 按人交叉比较温度和速度，保留部位响应与干涩评分；共同报告热接受、风接受、局部不适及装置功率，构建个体可接受操作区间。 |
| [A virtual reality study on the influence of indoor visual quality on thermal comfort perception](https://doi.org/10.1016/j.buildenv.2026.115372) | 在相同办公室的Base、Cozy及Industrial视觉版本中比较热感觉、整体舒适和偏好，同时记录皮温及心率。 | 平衡场景顺序并按人留出，联合建模视觉质量、暴露时间和前序场景；分别评价主观效应、皮温/心率及跨场景校准。 |
| [Is there short-term adaptation to repeated thermal stress relief and pleasure? First insights from an experimental study](https://doi.org/10.1016/j.buildenv.2026.114794) | 以贝叶斯分析关联热应激降低、重复次数及个人控制程度，同时记录热感觉、愉悦、缓解、手部皮温和心率变异。 | 保留人和序列层级，交叉比较缓解幅度、节奏与可控性；分别建模感觉、愉悦及缓解，记录后续选择与自适应控制偏好。 |
| [ThermoForce: A Physics-Structured Interventional World Model for Building HVAC Control](https://arxiv.org/abs/2607.03942) | 冻结时间序列骨干提供自由响应，195参数的单调受迫响应算子学习HVAC动作作用，再与MPC联合评价；干预对比与普通预测分开。 | 固定被动骨干、激励天数和控制预算，比较单体协变量模型与自由/受迫分解；同时报告效果符号、干预误差、闭环越界和能耗。 |
| [Online Optimization for Controlling HVAC Systems](https://arxiv.org/abs/2611.07777) | 经济MPC中比较定制投影的梯度下降与投影原始—对偶更新，将每步求解预算、跟踪和温度约束连接。 | 固定模型、初值及扰动，扫描迭代数和墙钟预算；同时报告目标次优性、越界幅度/时长、跟踪误差及能耗。 |
| [Hierarchical Control Framework Integrating LLMs with RL for Decarbonized HVAC Operation](https://arxiv.org/abs/2603.26050) | 微调语言模型依据状态生成可行动作掩码，值函数RL在缩减后的联合动作空间学习，连接语义先验、探索和舒适—能源目标。 | 保持语言模型、RL及训练交互预算一致，比较固定/状态相关掩码；按扰动与占用变化评价探索效率、可行动作覆盖、PPD和费用。 |
| [ThermoLLM: LLM-Based Multi-Zone HVAC Control with a Spatiotemporal Context](https://arxiv.org/abs/2606.22911) | Brick式空间图与近期状态构成提示上下文，生成五区供暖/制冷设定点计划；解析、范围校验和规则回退后执行当前步。 | 固定模型和总调用预算，消融空间图、历史长度及规划时域；分项报告PMV越界、耗电、时延、回退率及实际语言模型动作采用率。 |


## 热基线、耦合关系与事件级设计

| 研究 | 机制 | 比较设计 |
| --- | --- | --- |
| [Improving Building Energy Efficiency with an Indoor Environmental World Model and Counterfactual Adaptive Learning](https://arxiv.org/abs/2611.33764) | 室内环境世界模型预测保持当前动作时的热环境基线及占用，BDQ分支优势相对该基线评分；Held-Action TD-λ将延迟响应加入训练目标，动作变化正则联动舒适、能耗与切换。 | 固定世界模型、训练步数和扰动，交叉比较保持动作基线、普通历史编码及TD目标；逐项记录占用预测误差、PPD、kWh和风机模式变化，再扫描时域与平滑权重。 |
| [Model Predictive Control for Dynamic Hydraulic Balancing in Building Radiator Heating Systems: Modeling, Design, and Experimental Validation](https://arxiv.org/abs/2609.08708) | 灰箱模型联合房间、围护、散热器、阀门与公共水路，描述阀位改变对其他散热器流量的影响；MPC联合调整供水温度和分区设定点，EKF跟踪隐状态。 | 固定阀门权限、控制权重、观测器和暖机流程，比较水力耦合与标称流量模型；将模拟配对轨迹与现场逐夜结果分列，同时报告采样偏差和、最大偏差及供水温度序列。 |
| [Analysis of trade-offs in urban heat mitigation using a Bayesian Optimization framework for an urban canopy layer model](https://arxiv.org/abs/2609.25953) | 将UT&C物理模型接到高斯过程、期望改进与增广Tchebycheff标量化，联合搜索昼间峰值气温、最热日后夜间最低气温和峰值UTCI；Pareto曲面连接热储存、遮阴及蒸散。 | 共享天气、方位、物理评价次数及超体积参考点，比较自适应采样与LHS；按完整热事件和街谷留出，联合展示三指标、代理不确定度、水分情景和建设成本。 |
| [Distributionally Robust Chance-Constrained Reinforcement Learning for Home Energy Management under Electric Vehicle Uncertainty](https://arxiv.org/abs/2610.25151) | 以2-Wasserstein不确定集组织轨迹机会约束，通过收紧期望预算、分布型成本评论家及拉格朗日SAC学习；动作经一步温度和出行可达性预测投影，再在设备功率范围执行。 | 固定旅行序列、预测误差和功率范围，交叉消融预算收紧、对抗增强与动作投影；分别记录越界时数、度时、超预算概率、EV目标及费用，并区分训练含投影和仅部署投影。 |
