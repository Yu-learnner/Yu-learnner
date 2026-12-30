# Yu-learnner

我学地质，平时用 Python 和 JavaScript 解决数据处理和网页交互中的问题，也用 AI 辅助开发和测试。

[试用网页脱敏](https://snapcloak.link/#demo) · [读 Python 源码](https://github.com/Yu-learnner/geoorigin-mcp) · [做一次地层实验](https://terraquest-okmxfeopb7j.qoder.website/)

## SnapCloak · 共享屏幕时，怎样保护新加载的数据？

`JavaScript` `Chrome Extensions MV3` `MutationObserver`

屏幕共享过程中，滚动列表可能露出新加载的手机号或银行卡号。扩展在浏览器本地识别 7 类信息，支持遮挡、替换和还原。页面连续更新时，先合并变化，再扫描受影响的节点。

在 5,000 行模拟列表中追加 5 行，增量扫描只访问了新增的 5 行，原有 50 处遮挡保持不变。这个场景是 33 项本地自动化测试中的一项。

[切换示例页面的显示模式](https://snapcloak.link/#demo) · [Chrome 应用商店](https://chromewebstore.google.com/detail/snapcloak-%E2%80%94-screen-blur-d/paaenbheldbgpmnjnfcaecepkhllelfn)

## GeoOrigin MCP · 把地学数据交给 OriginPro 绘图

`Python` `MCP` `unittest`

把读表、归一化、绘图和导出拆成可调用的工具。Mac 上的文件传给 Windows 虚拟机时，按最长路径前缀匹配共享目录，再把输出路径映射回来。

10 项离线测试覆盖中文表格、缺失值、路径往返和模拟绘图流程。没有安装 OriginPro 也能运行这些测试。

[项目仓库](https://github.com/Yu-learnner/geoorigin-mcp) · [数据处理](https://github.com/Yu-learnner/geoorigin-mcp/blob/main/src/geoorigin_mcp/geology.py) · [模拟绘图测试](https://github.com/Yu-learnner/geoorigin-mcp/blob/main/tests/test_mock_backend.py)

## 知野 TerraQuest · 拖动滑块，观察岩层怎样变形

`React` `TypeScript` `Canvas 2D`

在教学模型里分别调节缩短量和断层滑距，观察地层厚度与错动。React 管理参数，Canvas 重绘剖面。同一轮实验重复保存时更新原记录，刷新后仍保留一份档案。

[打开实验](https://terraquest-okmxfeopb7j.qoder.website/) 后选「直接进入简化构造变形实验」，先保持滑距为零，只调缩短量，再试试反过来操作。

<details>
<summary><strong>LabTrace（团队项目） · 如何避免把 AI 的建议写到错误的样品下？</strong></summary>

我参与设计了从导入 CSV 到生成复核报告的流程。程序用 Python 计算历史基线，按批次和样品编号查找日志与图片。统计规则先确定需要复核的样品，模型只补充排查建议。返回的样品编号集合必须与告警集合一致，每条建议还必须有内容。校验失败时，报告只使用本地规则。

在一组模拟数据中，历史 4 批共 20 条记录的平均处理时长为 59.8 分钟。新批次的 4 个样品中，仅 S07 触发告警。它的处理时长为 35 分钟，日志也记载了提前结束。两条记录相互印证，读数偏离的原因仍需复测。

</details>
