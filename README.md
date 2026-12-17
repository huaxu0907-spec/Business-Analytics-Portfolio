# 梁笑涵｜AI 产品与商业分析作品集

## 01　加油业务 · 产品设计与实习复盘

> **复现声明**　以下 PRD、项目说明和 Demo 均由我根据在滴滴实习期间的记忆重新整理和制作，非滴滴内部原版文档或产品。部分功能为个人延伸设计。演示使用模拟数据与本地规则，未连接内部系统、真实交易或在线模型。

| 项目 | 我解决的问题 | 阅读与演示 |
| --- | --- | --- |
| 加油优惠推荐 | “加 180 元”和“最多付 180 元”会得到不同报价。设计金额澄清、权益筛选与确认前核价，核对了 1,500 组模拟预算与会员状态组合。 | [需求文档 · 3 页](pricing-prd.pdf) · 演示选「最优价推荐」 |
| AI 周会填报助手 | 看板显示全选，却漏掉一组用户。通过分组重查、指标复算和人工复核，避免把漏查写成零。 | [项目与技术说明 · 6 页](weekly-assistant.pdf) · 演示选「周会助手」 |
| 新用户召回 | 根据预算和优惠券配置经历，设计发券超预算与漏选投放终端的提交前检查。 | 演示选「用户召回」 |

**[下载产品演示合集 · HTML](https://github.com/huaxu0907-spec/Business-Analytics-Portfolio/raw/refs/heads/main/demo.html)**　包含三个交互原型和上面两份 PDF。保存后用 Chrome 或 Edge 打开即可离线体验。

## 02　电商经营分析 · 商家 GMV 下滑诊断

2018 年 4 月至 7 月，样本商家的 GMV 下降 52.1%，订单量从 118 单降至 65 单，客单价从 118.61 降至 103.19 巴西雷亚尔。订单量下降是主要影响因素。分析进一步比较同行表现和商品结构，区分可观察的变化与仍需验证的原因。

**[阅读分析报告](analysis/deliverables/Business_Analysis_Report.pdf)** · **[打开在线应用](https://huaxu0907-spec-business-analytics-portfolio-app-9hxbax.streamlit.app)** · **[下载分析资料包 · ZIP](https://github.com/huaxu0907-spec/Business-Analytics-Portfolio/raw/refs/heads/main/analysis/deliverables/merchant-analysis.zip)**

| 模块 | 用途 | 项目文件 |
| --- | --- | --- |
| 商家诊断 | 查看分析过程、指标计算和对标结果 | [SQL](analysis/merchant_anomaly_analysis.sql) · [Notebook](analysis/merchant_anomaly_analysis.ipynb) · [图表](analysis/figures/) |
| 经营看板 | 按商家和月份查看 GMV、订单与客单价 | [截图](assets/dashboard.png) · [代码](dashboard/) |
| 异常识别 | 结合订单变化、延迟履约和低评分排查异常 | [截图](assets/anomaly_detection.png) · [代码](anomaly_detection/) |
| 经营周报 | 汇总电商经营指标，生成周期报告 | [截图](assets/weekly_report.png) · [代码](weekly_report/) |

<details>
<summary>技术目录与本地运行</summary>

[分析资料](analysis/) 包含项目简报、报告、图表、计算结果及分析代码。下载包收录同一套资料。在线应用从 [app.py](app.py) 启动，由 [app_core.py](app_core.py) 组织页面，读取 [data](data/) 中的预处理数据。[shared](shared/) 存放公共计算和图表逻辑，[scripts](scripts/) 用于准备数据。

```bash
python -m pip install -r requirements.txt
streamlit run app.py
```

</details>

<details>
<summary>项目摘要、简历与联系方式</summary>

[产品方向摘要](executive/Executive_Product_Final.docx) · [商业分析摘要](executive/Executive_Business_Final.docx) · [产品简历](resume/Resume_Product_Final.docx) · [商业分析简历](resume/Resume_Business_Final.docx)

[GitHub](https://github.com/huaxu0907-spec) · 3080622230@163.com

</details>

