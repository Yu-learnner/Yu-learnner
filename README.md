# Yu-learnner

我学地质，平时用 Python 和 JavaScript 解决数据处理和网页交互中的问题，也用 AI 辅助开发和测试。

[试用网页脱敏](https://snapcloak.link/#demo) · [读 Python 源码](https://github.com/Yu-learnner/geoorigin-mcp) · [查看异常报告](https://github.com/Yu-learnner/labtrace/blob/main/examples/diagnosis_report_B05.md) · [做一次地层实验](https://terraquest-okmxfeopb7j.qoder.website/)

## SnapCloak · 共享屏幕时，怎样保护新加载的数据？

`JavaScript` `Chrome Extensions MV3` `MutationObserver`

屏幕共享过程中，滚动列表可能露出新加载的手机号或银行卡号。扩展在浏览器本地识别 7 类信息，支持遮挡、替换和还原。页面连续更新时，先合并变化，再扫描受影响的节点。

在 5,000 行模拟列表中追加 5 行，增量扫描只访问了新增的 5 行，原有 50 处遮挡保持不变。这个场景是 33 项本地自动化测试中的一项。

[GitHub 展示仓库](https://github.com/Yu-learnner/snapcloak) · [在线演示](https://snapcloak.link/#demo) · [Chrome 应用商店](https://chromewebstore.google.com/detail/snapcloak-%E2%80%94-screen-blur-d/paaenbheldbgpmnjnfcaecepkhllelfn)

## GeoOrigin MCP · 把地学数据交给 OriginPro 绘图

`Python` `MCP` `unittest`

把读表、归一化、绘图和导出拆成可调用的工具。Mac 上的文件传给 Windows 虚拟机时，按最长路径前缀匹配共享目录，再把输出路径映射回来。

10 项离线测试覆盖中文表格、缺失值、路径往返和模拟绘图流程。没有安装 OriginPro 也能运行这些测试。

[GitHub 源码仓库](https://github.com/Yu-learnner/geoorigin-mcp) · [数据处理](https://github.com/Yu-learnner/geoorigin-mcp/blob/main/src/geoorigin_mcp/geology.py) · [模拟绘图测试](https://github.com/Yu-learnner/geoorigin-mcp/blob/main/tests/test_mock_backend.py)

## LabTrace（团队项目） · 如何避免把模型建议写到错误的样品下？

`Python` `Pillow` `Z-score`

我参与设计了从导入 CSV 到生成复核报告的流程。统计规则先确定需要复核的样品，程序再按批次和样品编号关联日志与图片。模型返回的编号集合必须与告警集合一致，每条建议都要有内容。校验失败或请求超时时，报告保留本地规则结果。

在合成批次 B05 中，4 个样品里仅 S07 触发告警。它的前处理时长为 35 分钟，低于历史 4 批共 20 条记录的均值 59.8 分钟。操作日志也记载了提前结束，因此建议优先复核处理时长，具体原因仍需复测。

[GitHub 展示仓库](https://github.com/Yu-learnner/labtrace) · [B05 报告示例](https://github.com/Yu-learnner/labtrace/blob/main/examples/diagnosis_report_B05.md)

## 知野 TerraQuest · 拖动滑块，观察岩层怎样变形

`React` `TypeScript` `Canvas 2D`

在教学模型里分别调节缩短量和断层滑距，观察地层厚度与错动。React 管理参数，Canvas 重绘剖面。同一轮实验重复保存时更新原记录，刷新后仍保留一份档案。

进入「简化构造变形实验」后，先把滑距设为零，只调缩短量。再固定缩短量，观察滑距如何改变岩层的相对位置。

[GitHub 展示仓库](https://github.com/Yu-learnner/terraquest) · [在线实验](https://terraquest-okmxfeopb7j.qoder.website/)
