# Google Merchandise Store 电商分析

基于 Google Analytics 360 真实埋点数据（Google Merchandise Store）的电商用户行为与转化分析项目。

## 项目内容

| 文件 | 说明 |
|---|---|
| `Google电商分析.ipynb` | 主分析 notebook（EDA + 用户行为漏斗 + 转化分析） |
| `Google电商分析_SQL版.ipynb` | SQL 版本分析（用 pandas 模拟 SQL 查询） |

## 数据说明

- **数据来源**: [Kaggle - Google Merchandise Store Customer Revenue Prediction](https://www.kaggle.com/c/ga-customer-revenue-prediction)
- **数据文件**: `entire_google_analytics_data.csv`（约 3.1 GB）
- **未上传原因**: 文件过大（超过 GitHub 单文件 100 MB 限制），且受 Kaggle 数据使用条款约束禁止二次分发
- **如何获取**: 请从上述 Kaggle 链接下载，解压后将 `entire_google_analytics_data.csv` 置于本目录下即可复现

## 运行环境

- Python 3.x
- 依赖: `pandas`, `numpy`, `matplotlib`, `seaborn`
- 推荐使用 Anaconda 环境

## 复现步骤

```bash
# 1. 克隆仓库
git clone https://github.com/hahazzzzzzzzzzzzzz/google-analytics-analysis.git
cd google-analytics-analysis

# 2. 下载数据文件放入当前目录
#    entire_google_analytics_data.csv

# 3. 启动 Jupyter
jupyter notebook Google电商分析.ipynb
```

## 分析框架

- 数据加载与字段筛选（仅加载必要列以控制内存）
- 时间维度/地域/设备/渠道分布
- 用户行为漏斗与转化分析
- 商品与品类分析
