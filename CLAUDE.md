# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

天池竞赛：**用户贷款违约预测**。目标是预测用户是否会贷款违约，评价指标为 **AUC**（越大越好）。数据总量超过 120 万条，包含 47 个特征（其中 n0~n14 为 15 个匿名特征）。

## 目录结构

```
tianchi-match/
├── README.md              # 赛题说明与字段文档
├── exp7_work.ipynb        # 主要工作笔记本（数据 → 特征 → 模型）
├── dataset/
│   ├── train.csv          # 训练集（80 万条带标签样本）
│   ├── testA.csv          # 测试集 A（20 万条，初赛排名）
│   ├── sample_submit.csv  # 提交格式模板
└── tianchi-match.code-workspace
```

> **注意**：README.md 中引用的是 `data/` 和 `baseline.py`，但实际数据目录为 `dataset/`，且不存在 `baseline.py`。唯一的代码文件是 `exp7_work.ipynb`。

## 常用命令

- **运行笔记本**：`jupyter notebook exp7_work.ipynb` 或使用 VS Code Jupyter 插件
- **安装依赖**：`pip install pandas numpy scikit-learn lightgbm xgboost`

## 笔记本结构（`exp7_work.ipynb`）

笔记本按标准机器学习流程分为 6 个 Cell：
1. **导包** — 导入数据科学相关库
2. **加载数据** — 从 `dataset/` 读取训练集和测试集
3. **数据探索与可视化** — 特征分析与目标变量分布探索
4. **数据清洗与预处理** — 缺失值填充、异常值处理、类别特征编码
5. **特征选择与特征工程** — 衍生特征、特征交叉、统计特征
6. **模型构建、训练与结果输出** — 树模型（LightGBM/XGBoost）、K 折交叉验证、输出预测 CSV

## 提交格式

输出包含 `id` 和 `isDefault` 两列的 CSV 文件（默认违约概率），格式需与 `dataset/sample_submit.csv` 一致：

```csv
id,isDefault
800000,0.5
800001,0.5
```

## 特征类别

- **数值型**：`loanAmnt`、`interestRate`、`installment`、`annualIncome`、`dti`、`revolBal` 等
- **类别型**：`grade`、`subGrade`、`homeOwnership`、`verificationStatus`、`purpose`、`applicationType` 等
- **日期型**：`issueDate`、`earliesCreditLine`（需要解析/编码）
- **匿名特征**：`n0` ~ `n14`（15 个借款人行为计数特征）
- **脱敏字段**：`employmentTitle`、`purpose`、`postCode`、`title`

## Baseline 思路

1. 缺失值填充、异常值处理、类别特征编码
2. 特征工程：衍生特征、特征交叉、统计聚合特征
3. LightGBM / XGBoost + K 折交叉验证
4. 多模型加权融合 / Stacking 提升泛化能力
5. 输出测试集预测概率，生成提交 CSV
