# 代码、模型与数据

## Scenario-aware thermal discomfort assessment across heterogeneous building operation modes: Evidence from the ASHRAE Global Thermal Comfort Database II

[Paper](https://doi.org/10.1016/j.scs.2026.108061) · [Dataset](https://github.com/CenterForTheBuiltEnvironment/ashrae-db-II)

LightGBM–MLP–逻辑回归集成利用运行模式、气候、季节和建筑类型，20,078记录采用五折建筑分组；模型开发、校准与阈值选择限制在训练折。

## Addressing data sparsity in thermal comfort evaluation: A dynamic constraint relaxation framework using large language models

[Paper](https://doi.org/10.1016/j.buildenv.2026.115106) · [Dataset](https://github.com/CenterForTheBuiltEnvironment/ashrae-db-II)

Agentic RAG将自然语言/软件请求统一为查询，动态放松约束检索DBII代理群体，并用代码节点形成群体TSV概率分布。

## Leveraging ordinal information to improve thermal comfort prediction with deep learning models

[Paper](https://doi.org/10.1016/j.jobe.2026.115654) · [Code](https://github.com/kailaisun/Thermal-comfort-predict)

将TSV多分类拆为累积二分类并结合代价敏感决策，统一比较传统ML、DNN、MLP与Transformer；实验1954记录/12变量，CTCD办公子集4314记录/13变量。

## A generalized thermal comfort model using thermographic images and compact convolutional transformers: Towards scalable and adaptive occupant comfort optimization

[Paper](https://doi.org/10.1016/j.buildenv.2024.112118) · [Code](https://github.com/Gbouna/Generalized-Thermal-Comfort-Model) · [Dataset](https://github.com/Gbouna/Generalized-Thermal-Comfort-Model)

采用Compact Convolutional Transformer，以LOSO和LOGO评价新个体热感觉预测，将个人热图建模扩展为受试者独立评价。

## Non-invasive vision-based personal comfort model using thermographic images and deep learning

[Paper](https://doi.org/10.1016/j.autcon.2024.105811) · [Code](https://github.com/Gbouna/Non-invasive-vision-based-personal-comfort-model) · [Dataset](https://github.com/Gbouna/Non-invasive-vision-based-personal-comfort-model)

直接使用上半身热图训练个人深度模型，减少手工区域特征；分别评价三档与七档TSV。

## pythermalcomfort: A Python package for thermal comfort research

[Paper](https://doi.org/10.1016/j.softx.2020.100578) · [Project](https://pythermalcomfort.readthedocs.io/) · [Code](https://github.com/pythermalcomfort/pythermalcomfort)

以Python实现常用热舒适指标与相关物理量，为PMV/PPD、自适应及其他模型比较提供可复用计算基础。

## Dimension analysis of subjective thermal comfort metrics based on ASHRAE Global Thermal Comfort Database using machine learning

[Paper](https://doi.org/10.1016/j.jobe.2019.101120) · [Dataset](https://github.com/CenterForTheBuiltEnvironment/ashrae-db-II)

以PCA分析主观热体验至少两个主要维度，并用逻辑回归/SVM从热感觉与舒适推断可接受性和偏好，为问卷与交互标签选择提供依据。

## Robust non-intrusive interpretation of occupant thermal comfort in built environments with low-cost networked thermal cameras

[Paper](https://doi.org/10.1016/j.apenergy.2019.113336) · [Project](https://pfbe.engin.umich.edu/socio-technical-systems/agentic-spaces)

低成本热像与RGB-D网络在变化距离/角度下采集面部皮温，以16人多使用者实验检验非穿戴连续感知。

## Development of the ASHRAE Global Thermal Comfort Database II

[Paper](https://doi.org/10.1016/j.buildenv.2018.06.022) · [Code](https://github.com/CenterForTheBuiltEnvironment/ashrae-db-II) · [Dataset](https://github.com/CenterForTheBuiltEnvironment/ashrae-db-II)

汇集室内环境实测与同期主观热反应投票，提供多条件字段与开放数据，支持群体和数据驱动模型研究。

## Towards unsupervised learning of thermal comfort using infrared thermography

[Paper](https://doi.org/10.1016/j.apenergy.2017.11.021) · [Dataset](https://escholarship.org/uc/item/5xd3h77n)

以三隐状态HMM和离散面部皮温序列估计冷不适/舒适/暖不适，减少训练中的持续投票需求。

## Developing an adaptive model of thermal comfort and preference

[Paper](https://researchers.mq.edu.au/en/publications/developing-an-adaptive-model-of-thermal-comfort-and-preference/) · [Project](https://cbe.berkeley.edu/research/adaptive-comfort-model/)

利用全球现场研究考察背景与热历史对热期望/偏好的影响，发展自适应模型，连接室内接受条件与环境适应过程。

## Data-efficient comfort modeling: Active transfer learning for predicting personal thermal comfort using limited data

[Paper](https://doi.org/10.1016/j.enbuild.2024.114507) · [Code](https://github.com/ideas-lab-nus/ComfortPredict-ActiveTL) · [Dataset](https://github.com/ideas-lab-nus/ComfortPredict-ActiveTL/tree/main/data)

结合ASHRAE预训练、CNNLSTM迁移与委员会主动选样，在目标数据9.8%的反馈预算下评价热偏好、可接受性和风偏好。

## Personal comfort models based on a 6‐month experiment using environmental parameters and data from wearables

[Paper](https://doi.org/10.1111/ina.13160) · [Code](https://github.com/FedericoTartarini/dorn-longitudinal-tc-study) · [Dataset](https://github.com/FedericoTartarini/dorn-longitudinal-tc-study)

跟踪20人在住宅与办公室180天的环境、穿戴信号及即时问卷，逐人比较七类模型和反馈样本量，提供纵向开放数据。

## Using facial expression to predict indoor thermal-acoustic comfort

[Paper](https://doi.org/10.1016/j.buildenv.2025.114154) · [Project](https://discovery.ucl.ac.uk/id/eprint/10220248/)

以六档温度和九档声压的气候室实验分析面部动作单元，用随机森林预测声热交互下的七级舒适。

## Prediction of the elderly's occupancy pattern and dynamic thermal sensation in nursing home – A case in Chongqing

[Paper](https://doi.org/10.1016/j.jobe.2026.117019) · [Project](https://discovery.ucl.ac.uk/id/eprint/10229685/)

在重庆养老院冬夏分别16人的调查中，以Markov链建模房间占用，再结合环境、生理、行为与时空变量预测热感觉。

## VisionMRT: Physics-based outdoor thermal exposure and comfort modeling using photographs and 3D reconstruction

[Paper](https://doi.org/10.1016/j.scs.2026.108016) · [Project](https://shadelab.asu.edu/VisionMRT/)

以六向照片的语义分割和单目深度估计重建局部几何，结合表面能量平衡与辐射计算估计MRT、PET和UTCI。

## Thermoregulation model JOS-3 with new open source code

[Paper](https://doi.org/10.1016/j.enbuild.2020.110575) · [Code](https://github.com/TanabeLab/JOS-3)

JOS-3以17个身体部位及全身热调节模拟皮温、核心体温和出汗，提供非均匀与瞬态边界条件下的Python实现。


## ThermoLLM: LLM-Based Multi-Zone HVAC Control with a Spatiotemporal Context

[Paper](https://arxiv.org/abs/2606.22911) · [PDF](https://arxiv.org/pdf/2606.22911) · [Code](https://github.com/inkwik/ThermoLLM)

作者仓库提供控制器、基线、共享评价工具及定制Sinergym环境入口，适合比较空间图、滚动历史和执行回退。


## Analysis of trade-offs in urban heat mitigation using a Bayesian Optimization framework for an urban canopy layer model

[Paper](https://arxiv.org/abs/2609.25953) · [PDF](https://arxiv.org/pdf/2609.25953) · [Code](https://github.com/Rebwalter/ReSpaceInteraction)

作者的Urban Climate Design Explorer提供交互式Notebook及输入/输出表，用于探索街谷参数与三项热环境指标的关系。
