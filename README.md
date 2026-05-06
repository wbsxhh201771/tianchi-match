# 天池-用户贷款违约预测

## 赛题简介

本赛题以预测用户贷款是否违约为目标，数据集来源于某信贷平台的真实贷款记录。总数据量超过 **120万** 条，包含 **47列** 变量信息（其中15列为匿名变量）。

### 数据划分

| 数据集    | 样本量 | 说明           |
| --------- | ------ | -------------- |
| 训练集    | 80万   | 带标签，用于模型训练 |
| 测试集A   | 20万   | 初赛排名使用       |
| 测试集B   | 20万   | 最终排名使用       |

> 为保证公平性，`employmentTitle`、`purpose`、`postCode`、`title` 等字段已进行脱敏处理。

## 字段说明

| 字段 | 描述 |
| --- | --- |
| `id` | 贷款清单唯一标识 |
| `loanAmnt` | 贷款金额 |
| `term` | 贷款期限（年） |
| `interestRate` | 贷款利率 |
| `installment` | 分期付款金额 |
| `grade` | 贷款等级 |
| `subGrade` | 贷款等级之子级 |
| `employmentTitle` | 就业职称（脱敏） |
| `employmentLength` | 就业年限（年） |
| `homeOwnership` | 房屋所有权状况 |
| `annualIncome` | 年收入 |
| `verificationStatus` | 验证状态 |
| `issueDate` | 贷款发放月份 |
| `purpose` | 贷款用途类别（脱敏） |
| `postCode` | 邮政编码前3位（脱敏） |
| `regionCode` | 地区编码 |
| `dti` | 债务收入比 |
| `delinquency_2years` | 过去2年逾期30天以上违约事件数 |
| `ficoRangeLow` | FICO分数下限范围 |
| `ficoRangeHigh` | FICO分数上限范围 |
| `openAcc` | 未结信用额度数量 |
| `pubRec` | 贬损公共记录数量 |
| `pubRecBankruptcies` | 公开记录清除数量 |
| `revolBal` | 信贷周转余额合计 |
| `revolUtil` | 循环额度利用率 |
| `totalAcc` | 当前信用额度总数 |
| `initialListStatus` | 贷款初始列表状态 |
| `applicationType` | 个人申请 / 联合申请 |
| `earliesCreditLine` | 最早信用额度开立月份 |
| `title` | 贷款名称（脱敏） |
| `policyCode` | 公开可用策略代码 |
| `n0` ~ `n14` | 15个匿名特征（贷款人行为计数特征） |

## 评测标准

- **评价指标**：AUC（Area Under Curve），越大越好
- **提交格式**：预测每个测试样本 `isDefault = 1` 的概率值，格式与 `sample_submit.csv` 一致
- **文件格式**：`.csv`

### 提交示例

```csv
id,isDefault
800000,0.5
800001,0.5
800002,0.5
800003,0.5
```

## 项目结构

```
tianchi-match/
├── README.md              # 项目说明（本文件）
├── data/                  # 数据集目录
│   ├── train.csv          # 训练集（80万条）
│   ├── testA.csv          # 测试集A（20万条）
│   ├── testB.csv          # 测试集B（20万条）
│   └── sample_submit.csv  # 提交格式样例
├── baseline.py            # Baseline 模型
└── submission.csv         # 最终提交文件
```

## 快速开始

### 1. 环境准备

```bash
pip install pandas numpy scikit-learn lightgbm xgboost
```

### 2. 运行 Baseline

```bash
python baseline.py
```

### 3. 提交结果

运行后会生成 `submission.csv`，确保格式与 `sample_submit.csv` 一致后提交至比赛平台。

## Baseline 思路

1. **数据探索与预处理**：缺失值填充、异常值处理、类别特征编码
2. **特征工程**：衍生特征构造、特征交叉、统计特征
3. **模型训练**：LightGBM / XGBoost 等树模型，K折交叉验证
4. **模型融合**：多模型加权 / Stacking 提升泛化能力
5. **结果输出**：输出测试集预测概率，生成提交文件

## 参考资料

- 比赛论坛：可查看往期选手发布的 Baseline，交流解题思路
- LightGBM 文档：https://lightgbm.readthedocs.io/
- XGBoost 文档：https://xgboost.readthedocs.io/
