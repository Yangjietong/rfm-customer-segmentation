# RFM 客户分群与生命周期价值分析

基于 RFM 模型（Recency-Frequency-Monetary）的电商客户分群分析，结合 BG/NBD 和 Gamma-Gamma 模型预测客户生命周期价值（CLV），为营销策略提供数据支持。

## 📊 项目概述

本项目旨在解决电商业务中的关键问题：**当用户注册量和订单量增长，但销售额却停滞不前时，如何诊断原因并制定针对性的营销策略？**

通过 RFM 模型对用户进行分群，并利用概率模型预测用户未来的购买行为和价值贡献，识别高价值用户、流失风险用户和增长潜力用户，从而优化营销资源分配。

## 🎯 核心功能

### 1. 探索性数据分析（EDA）
- 用户注册趋势分析
- 订单量与销售额趋势对比
- 产品类别销售分布
- 会员等级与性别分布

### 2. RFM 客户分群
基于三个核心指标将用户分为 8 个群体：
- **R (Recency)**: 最近一次购买距今天数
- **F (Frequency)**: 历史购买次数
- **M (Monetary)**: 平均订单金额

**8 个用户分群**：
- 重要价值用户（高频高价值，最近活跃）
- 重要深耕用户（低频高价值，最近活跃）
- 潜力用户（高频低价值，最近活跃）
- 新用户（低频低价值，最近活跃）
- 重要唤回用户（高频高价值，最近未活跃）
- 重要挽回用户（低频高价值，最近未活跃）
- 一般维持用户（高频低价值，最近未活跃）
- 流失用户（低频低价值，最近未活跃）

### 3. 客户生命周期价值（CLV）预测
- **BG/NBD 模型**：预测用户未来购买频次和存活概率
- **Gamma-Gamma 模型**：预测用户平均交易价值
- **CLV 计算**：结合两个模型预测未来 90/180 天的客户价值

### 4. 分群价值对比与可视化
- 各分群的平均 CLV 对比
- 各分群的 CLV 贡献占比
- 用户规模 vs 平均 CLV 散点图
- 存活概率对比

## 📁 项目结构

```
.
├── RFM.ipynb                 # 主分析 Notebook
├── data/
│   └── rfm_data/
│       ├── customers.csv      # 客户基本信息
│       ├── orders.csv         # 订单明细数据
│       ├── product_summary.csv  # 产品汇总统计
│       └── monthly_revenue.csv  # 月度收入汇总
├── pyproject.toml            # 项目依赖配置
├── uv.lock                   # 依赖锁定文件
└── README.md                 # 项目说明文档
```

## 🛠️ 技术栈

- **Python 3.11+**
- **数据处理**: pandas, numpy
- **可视化**: matplotlib, plotnine (ggplot2 for Python)
- **预测模型**: lifetimes (BG/NBD, Gamma-Gamma)
- **开发环境**: Jupyter Notebook

## 🚀 快速开始

### 1. 克隆项目

```bash
git clone https://github.com/Yangjietong/rfm-customer-segmentation.git
cd rfm-customer-segmentation
```

### 2. 安装依赖

本项目使用 [uv](https://github.com/astral-sh/uv) 进行依赖管理：

```bash
# 安装 uv（如果尚未安装）
pip install uv

# 安装项目依赖
uv sync
```

或使用传统方式：

```bash
pip install pandas numpy matplotlib plotnine lifetimes jupyter
```

### 3. 运行分析

```bash
jupyter notebook RFM.ipynb
```

## 📈 核心发现

基于示例数据集的分析结果：

### 问题诊断

1. **新用户质量下降**
   - 新用户占比 25.09%（最高），但平均 CLV 仅 $34.35
   - 大量新用户涌入，但未来价值预期很低

2. **用户购买频次极低**
   - 所有分群的预测购买次数：90 天仅 0.13 次，180 天仅 0.26 次
   - 历史平均购买频次仅 2.5-2.7 次
   - **这解释了为什么订单量增加但销售额不增长**

3. **高价值用户分群失效**
   - "重要价值用户" CLV 贡献仅 8.29%
   - 用户结构趋于同质化，缺乏真正的高价值用户分层

### 战略建议

#### 立即行动
1. **停止盲目追求注册量** - 重新评估各获客渠道的用户质量
2. **紧急提升新用户复购率** - 首单后 7 天定向优惠券，新用户专属权益
3. **重新定义高价值用户标准** - 调整 RFM 阈值以有效区分用户价值

#### 中期优化
1. **按 CLV 贡献重新分配营销预算**
   - 新用户：40% 预算（提升复购率）
   - 潜力用户：20% 预算（提升客单价）
   - 流失用户：10% 预算（低成本召回）

2. **产品策略调整**
   - 推出订阅制商品
   - 设计会员等级制度
   - 限时促销活动

## 📊 数据说明

### 数据来源

数据集来自 Kaggle：https://www.kaggle.com/datasets/meruvakodandasuraj/e-commerce-customer-behavior-and-sales-20202026/data

**注意**：`customers.csv` 和 `orders.csv` 是独立生成的模拟数据，两者的统计字段并非同一套事实基础。本项目的 CLV 分析完全基于 `orders.csv` 的实际订单记录计算。

### 数据字段

#### customers.csv (8,000 行)
- `customer_id`: 客户唯一标识
- `age`, `gender`, `country`: 人口统计信息
- `membership_tier`: 会员等级 (Free/Silver/Gold/Platinum)
- `registration_date`: 注册日期
- `total_orders`, `total_spend_usd`, `avg_order_value_usd`: 交易统计（**仅供参考，非订单真实聚合**）
- `preferred_category`, `preferred_device`, `preferred_payment_method`: 偏好信息
- `acquisition_channel`: 获客渠道

#### orders.csv (~17,000 行)
- `order_id`, `customer_id`: 订单和客户标识
- `order_date`: 订单日期（2020-2026）
- `product_name`, `category`: 商品信息
- `total_amount_usd`: 订单金额
- `payment_method`, `device_used`: 支付和设备信息
- `returned`, `customer_rating`: 订单状态和评分

## 🔬 方法论

### RFM 分群逻辑

用户按 R/F/M 三个维度与均值对比，产生 2³ = 8 种组合：

```python
r_high = days_since_last_purchase < 平均值  # 最近活跃
f_high = frequency > 平均值                # 购买频次高
m_high = monetary_value > 平均值           # 客单价高
```

### CLV 预测流程

1. **数据准备**：从订单数据聚合出每个用户的 `frequency`, `recency`, `T` (用户年龄)
2. **BG/NBD 模型**：
   ```python
   bgf = BetaGeoFitter(penalizer_coef=0.001)
   bgf.fit(frequency, recency, T)
   predicted_purchases = bgf.conditional_expected_number_of_purchases_up_to_time(t)
   ```
3. **Gamma-Gamma 模型**：
   ```python
   ggf = GammaGammaFitter(penalizer_coef=0.001)
   ggf.fit(frequency, monetary_value)
   predicted_avg_value = ggf.conditional_expected_average_profit(frequency, monetary_value)
   ```
4. **CLV 计算**：
   ```
   CLV = predicted_purchases × predicted_avg_value
   ```

## 📖 参考资料

- [Lifetimes 库文档](https://lifetimes.readthedocs.io/)
- [BG/NBD 模型论文](http://brucehardie.com/papers/018/fader_et_al_mksc_05.pdf)
- [RFM 分析最佳实践](https://en.wikipedia.org/wiki/RFM_(market_research))

## 📝 许可证

本项目仅用于学习和研究目的。数据集版权归原作者所有。

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📧 联系方式

如有问题或建议，请通过 GitHub Issues 联系。

---

**最后更新**: 2026-07-30
