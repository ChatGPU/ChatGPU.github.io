# Physical AI Atlas

[打开第 01 期 · 交通与具身智能研究手记](https://chatgpu.github.io/physical-ai-atlas/)

公开发行仓库包含完整交互网页、可核对的数值与出处。研究代码、工作记录和候选池单独管理。

[![装载机与料堆，AI 场景插画](docs/physical-ai-atlas/cover.webp)](https://chatgpu.github.io/physical-ai-atlas/)

| 选题 | 证据类型 | 这一轮知道了什么 |
|---|---|---|
| [装卸恢复](https://chatgpu.github.io/physical-ai-atlas/?topic=yard#lab) | 配对离散事件仿真 | 六车短途工况下，固定回放时补救每百循环多交付 4.73 份。重算车辆往返后少交付 4.76 份。原先那条“有人等就走”的联合规则没过吞吐门槛。 |
| [对接误判](https://chatgpu.github.io/physical-ai-atlas/?topic=verdict#lab) | 论文数值复核与解析反例 | 五步独立模型中，每步成功率 80%，每步最多尝试五次，评估准确率 93%。错误方向不同可得到 65.73% 或 99.28%。这些数值来自计算。 |
| [接触反馈](https://chatgpu.github.io/physical-ai-atlas/?topic=sensor#lab) | 实机压力记录的离线代理任务 | 1 秒主窗口上，均值和峰值比两点采样只高 0.11 个百分点。预设门槛是 5 点。两秒窗口的收益不能替换主结果。 |

[Agent 入口](https://chatgpu.github.io/physical-ai-atlas/llms.txt) · [研究问题](https://chatgpu.github.io/physical-ai-atlas/atlas.json) · [结果与口径](https://chatgpu.github.io/physical-ai-atlas/experiments.json) · [合成日志格式](https://chatgpu.github.io/physical-ai-atlas/field-example.csv)

压力数据取自 [Linjama 等（2024）](https://doi.org/10.5281/zenodo.10639199)，遵循 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)，取单通道后量化切窗。仅供离线研究。
