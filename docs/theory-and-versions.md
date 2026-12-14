# 热舒适理论、比较对象与版本

## PMV的历史来源

Fanger的《Thermal comfort: analysis and applications in environmental engineering》1970年由Danish Technical Press出版，见[书目记录](https://openlibrary.org/works/OL6088777W/Thermal_comfort?edition=thermalcomfortan0000fang)与[DTU实验室历史](https://orbit.dtu.dk/files/5639613/Lab-historie-uk-2.pdf)。它作为理论背景引用，不增加本目录论文篇数。

[1973实践综述](https://doi.org/10.1136/oem.30.4.313)是后续的评价与应用总结，不改写为PMV的首次提出文献。其当年原刊名为British Journal of Industrial Medicine；Crossref显示后继期刊名时仍保留历史书目信息。

## 三种比较对象

| 路径 | 代表出处 | 评价对象 | 比较时须对齐 |
| --- | --- | --- | --- |
| 热平衡与传统指标 | Fanger理论及[计算实现](https://doi.org/10.1016/j.softx.2020.100578) | 基于环境、代谢与服装等条件的计算指标 | 输入假设、输出尺度、适用条件和软件版本 |
| 自适应模型 | [de Dear与Brager，1998](https://researchers.mq.edu.au/en/publications/developing-an-adaptive-model-of-thermal-comfort-and-preference/) | 背景、热历史及行为适应下的群体热反应 | 建筑运行方式、室外气候、环境控制机会与现场样本范围 |
| 个人学习模型 | [PCS偏好研究，2018](https://doi.org/10.1016/j.buildenv.2017.12.011)；[迁移学习，2026](https://doi.org/10.1016/j.buildenv.2026.114325) | 特定个体的热偏好或热感觉 | 标签定义、个人反馈预算、个体内与新个体任务 |

将一个指标映射到主观分类时，应公布映射规则及阈值，并只在训练数据内确定需要拟合的转换。不同输出不直接共用一个“准确率”。

## 自适应把热历史与情境纳入比较

[作者机构摘要](https://researchers.mq.edu.au/en/publications/developing-an-adaptive-model-of-thermal-comfort-and-preference/)及[CBE项目说明](https://cbe.berkeley.edu/research/adaptive-comfort-model/)区分机械调节与自然通风情境，讨论行为及心理适应。这个历史结果支持把情境作为实验条件，不能简化成任何数据集上“自适应必胜PMV”。

**可检验设计**：在相同人员、相同输入预算下，分别比较按运行方式分层的群体模型和个体模型；再留出季节或建筑。记录服装、活动及个人控制机会能否在预测时获得。这样可检验改善来自模型形式还是输入信息差异。

## 书目与实现版本

1998正式论文由de Dear和Brager署名，不能与1997项目报告或含discussion的引用合并作者。作者机构PDF标明预印本，正式卷页以机构书目为准。2020 pythermalcomfort论文与今天的库版本分别记录，不把当前函数接口写成历史论文已提供的能力。

## 局部、动态与生理模型

2010年非均匀/瞬态系列分别给出[局部感觉](https://doi.org/10.1016/j.buildenv.2009.06.018)、[局部舒适](https://doi.org/10.1016/j.buildenv.2009.06.015)与[整体感觉/舒适](https://doi.org/10.1016/j.buildenv.2009.06.020)。三篇属于同一系列，输出与聚合规则互相连接；扩展九级感知量表不直接等同七级整体TSV。

[JOS-3正式2021](https://doi.org/10.1016/j.enbuild.2020.110575)及[作者实现](https://github.com/TanabeLab/JOS-3)提供人体生理模拟。服装、活动、个体参数和局部环境影响输出；这些生理量可以作为主观模型输入，但不能替代独立人体投票。论文来源年、DOI年及软件版本分别记录。
