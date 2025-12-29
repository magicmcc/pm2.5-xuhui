# 上海徐汇区 PM2.5 未来1小时预测：GBDT vs LSTM（2013–2015）

## 1 项目简介
本项目使用 UCI Machine Learning Repository 的上海（徐汇区）小时级 PM2.5 数据，构建“前24小时 → 预测下一小时”的监督学习数据集，
对比两类模型的短期预测表现：
- GBDT（Gradient Boosting Decision Tree）
- LSTM（Long Short-Term Memory Network）

输出包含：清洗后的数据、可复现代码（.py）、图表（自动保存）、PDF 报告。

## 2 数据说明
- 数据来源（UCI）：https://archive.ics.uci.edu
- 原始数据：`data/raw/shanghaiPM2.5.csv`
- 处理后数据：`data/processed/shanghaiPM2.5_2013_2015_clean.csv`
- 处理规则说明：见 `data/processed/README.md`

## 3 运行环境
建议环境（你也可以按自己电脑实际版本填写）：
- Python: 3.10+
- numpy / pandas / matplotlib
- scikit-learn
- tensorflow（用于 LSTM）

安装依赖：
```bash
pip install -r requirements.txt
