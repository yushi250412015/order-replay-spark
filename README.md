# 列表为什么又跳回去了？

订单查询回放台 · HER Hack-Astron #10 · Spark-X2.6 × SparkACEHarness

**北辰的列表和海棠的统计同时出现在屏幕上。** 只查最后返回的请求，很难确定页面到底写入了哪一批数据。把 R01、R02、R03 放在一起看，响应都回来了，最后的写入、丢弃或日志缺失让答案完全不同。

[观看 2 分 10 秒演示](https://github.com/yushi250412015/order-replay-spark/raw/refs/heads/main/demo.mp4) · [下载交互回放台](https://github.com/yushi250412015/order-replay-spark/raw/refs/heads/main/index.html) · [下载完整源码、样例及测试](https://github.com/yushi250412015/order-replay-spark/raw/refs/heads/main/replay.zip)

下载 index.html 后在本机浏览器打开。六张虚构工单和两轮模型回答已内嵌。展开“查看 Spark 两轮原始回答与复核依据”，再拖动进度条或点击行号。试一下“模拟丢弃过期响应”，原始证据一直保留。仅以事件序号还原前端状态，无法验证后端数据内容。

## 先核对一张工单

每次查询有列表、统计两条请求。第二次搜索词为海棠。

| R01 事件 | 处理动作 | 列表 | 统计 |
| --- | --- | --- | --- |
| 第 8 行 | 写入新列表 | 海棠 | 尚未写入 |
| 第 12 行 | 写入新统计 | 海棠 | 海棠 |
| 第 13 行 | 收到旧列表 | 海棠 | 海棠 |
| 第 14 行 | 写入旧列表 | 北辰 | 海棠 |

参赛者对上述关键事件给出的[人工复核结果](manual.json)是列表北辰、统计海棠，与[回放结果](review.json)一致。人工核对限此一例。换成 R02，到第 14 行丢弃旧列表，最后写入行号变成 8 和 12。R03 只有返回记录，无法判断后续处理，保留给人补证。

## 模型读诉求，程序查证据

- 首轮 Spark 同时提取栏目和原文，6 条中有 2 条选对栏目，连同逐字引文检查只通过 1 条。改用中文单选，由程序直接保留原话，原 6 条命中 5 条，额外 8 条命中 5 条。可核对[第二轮本机原始回答](model.json)和[两轮逐条对照](harness.json)。
- R05、T04、T07 三条双栏异常均被模型漏掉统计。事后增加的双栏提示共命中 7 条，需额外复核 4 条只质疑单栏的工单。没有用提示覆盖模型原始答案。T08 的模糊描述依然被误分。
- 本地宿主调用 SparkACEHarness 的 taskState 跟踪读取与交付。故意先缺一份 handoff.md，任务状态报告缺件，宿主补齐再验。对调两张工单的证据行号，文件数量没变，Python 校验器仍会拒绝。结果见[交付检查](harness.json)及[复核单](handoff.md)。
- JavaScript 正向回放和 Python 独立核验对 19,806 组记录的判定与证据一致。枚举 2,520 种合法的返回与写入交错顺序，按最后返回判断会误判 700 种。属于有限枚举，不能推算线上故障率。

## 复现与分工

下载 replay.zip 并进入解压后的 replay 目录。使用 Python 3.11+、Node.js 24.11+，读取已有实测结果无需模型或联网。

~~~text
python -B verify_all.py
node live_test.cjs
node host.mjs
node build.cjs
node test_ui.cjs
~~~

重新运行模型和生成视频的步骤、哈希与运行参数均在压缩包 README 中。权重不随包分发。Windows x64，RTX 5060 Laptop，Ollama 0.40.26，Spark-X2.6-1.7B Q4_K_M，温度 0，种子 42，上下文 2048，最多生成 128 token，请求关闭思考。实际使用 [ModelScope 官方文件](https://www.modelscope.cn/models/XHToken/Spark-X2.6-1.7B-GGUF)修订 d975b0a516dc8246432468178e28bc32d1ba52dc，与 [Hugging Face 同名模型](https://huggingface.co/XHToken/Spark-X2.6-1.7B-GGUF/blob/main/Spark-X2.6-1.7B-Q4_K_M.gguf)的 SHA-256 相符。使用 [SparkACEHarness 上游任务状态组件](https://github.com/XHToken/spark-ace-harness/tree/c0a82c0daec68be692b8feb52cf0c1d5a4240a30/packages/core/src/policy)，源码包保留其 LICENSE 和 NOTICE。

个人参赛者 [yushi250412015](https://github.com/yushi250412015) 确定实验方向和本地运行范围，核对 R01 最终快照。Codex 协助细化方案、编程、构造虚构样例、执行测试、整理演示和投稿。Spark 只承担本机工单分类。全部订单和日志均为虚构，不涉及真实商户数据。
