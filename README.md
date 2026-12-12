# 银行客户画像分析

这是我的第一个金融数据练习。用 Python 和 pandas 将 Kaggle 的银行客户数据导入 SQLite，再用 SQL 练习条件筛选、分组和汇总。

[打开 Jupyter Notebook](bank_churn_analysis.ipynb) · **状态：进行中，已完成流失率与流失人数对比、年龄数据检查。**

## 已完成

使用 `Customer-Churn-Records.csv` 中的 10,000 条客户记录，完成了三个查询。

| 查询 | 样本结果 |
| --- | --- |
| 年龄大于 40 岁的女性客户 | 1,704 人 |
| 按国家计算平均信用分 | 法国 649.67，德国 651.45，西班牙 651.33 |
| 余额大于 100,000，且使用产品不超过 2 个的客户 | 4,631 人 |

这些结果描述的是样本。平均信用分接近只说明均值接近。筛选人数用于回答有多少客户符合条件。判断信用风险、活跃度或营销需求需要相应的指标。

## 样本流失分析

- 按国家分组后，德国的样本流失率为 **32.44%**（814 / 2,509），西班牙为 **16.67%**（413 / 2,477），法国为 **16.17%**（811 / 5,014）。德国和法国的流失人数接近，客户总人数差异解释了两组比例的差距。
- 在产品数分组中，持有 4 个产品的客户有 **60** 人，60 人均流失，样本流失率为 **100%**。这个组的样本量比持有 1 个或 2 个产品的组小得多。仅凭这组统计无法确定产品数是否导致流失。
- 汇总前核验客户编号非空且唯一、`Exited` 标签完整且只取 0 或 1。两种分组都用 SQLite 计算，再用 pandas 逐值核对。按国家和按产品数分别加总时，均得到 **10,000** 位客户和 **2,038** 位流失客户。

![按产品数比较组内流失率与流失人数](assets/product-churn-rate.png)

图中 `n` 为每组客户总数，深色柱标出各图最大值。持有 4 个产品的组流失率最高，但只占全部流失客户的 **2.94%**（60 / 2,038）。

持有 1 个产品的组流失人数最多。同样是 1,409 人，用两个分母可以回答两个问题。

| 问题 | 分母 | 结果 |
| --- | ---: | ---: |
| 持有 1 个产品的客户中，多少比例流失？ | 该组 5,084 人 | 27.71% |
| 全部流失客户中，多少比例持有 1 个产品？ | 全部流失的 2,038 人 | 69.14% |

## 本地运行

1. 从 [Kaggle Bank Customer Churn](https://www.kaggle.com/datasets/radheshyamkollipara/bank-customer-churn) 下载 `Customer-Churn-Records.csv`，放进仓库根目录的 `data/`。
2. 在仓库根目录安装依赖并启动 JupyterLab。本次用 Python 3.13 验证。

   ```bash
   python -m pip install -r requirements.txt
   python -m jupyterlab
   ```

3. 打开 `bank_churn_analysis.ipynb`，选择 Python 3 内核，从上到下运行。Notebook 使用内存 SQLite，打开 GitHub 页面也可以预览已保存的汇总结果。

需要使用原有命令行流程时，可运行：

   ```bash
   python scripts/import_bank_data.py
   python scripts/query_bank.py
   ```

第一份脚本在本地生成 `my_first_bank.db` 并加载 `Bank_Churn` 表。再次运行导入会替换该表。第二份脚本读取数据库，并打印三项查询的汇总结果。原始 CSV 和本地数据库由 Git 忽略。

## 项目文件

| 文件 | 用途 |
| --- | --- |
| [bank_churn_analysis.ipynb](bank_churn_analysis.ipynb) | 数据检查、客户画像、两种流失率分组及 pandas 核对 |
| [scripts/import_bank_data.py](scripts/import_bank_data.py) | 读取 CSV 并导入 SQLite |
| [scripts/query_bank.py](scripts/query_bank.py) | 运行原有的三项查询 |
| [requirements.txt](requirements.txt) | pandas、Matplotlib 和 JupyterLab 依赖 |

## 学习进度

**2026-12-09｜年龄分组前的数据检查。** 按示例运行 `analysis["Age"].describe()` 和 `analysis["Age"].isna().sum()`。在 10,000 位客户中，年龄缺失 0 条，最小 18 岁，最大 92 岁，中位数 37 岁。第 25 和第 75 百分位分别为 32 岁和 44 岁，可作为选择年龄段时的参考。

## 下一步

下一步定义年龄段及其区间边界，再按年龄段统计样本人数、流失人数和流失率。
