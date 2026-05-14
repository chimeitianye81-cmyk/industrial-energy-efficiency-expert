# Industrial Energy Efficiency Expert

中文工业节能专家 Skill，用于工业节能诊断、项目资料自动识别、节能方案路径匹配、蒸汽/余热/电机系统分析、节能量和投资回收期粗估。

这个 Skill 的设计目标是：先用本地知识库形成结构化初判，再结合公开资料、政策标准、行业案例和供应商资料做拓展校准，避免只被本地知识库框住。

## 适用场景

- 工厂节能诊断和节能改造建议
- 蒸汽系统、冷凝水、疏水阀、闪蒸汽、外购蒸汽优化
- 余热回收、工业热泵、MVR/TVR、ORC、热水中心
- 电机、泵、风机、变频、永磁电机和系统优化
- 能源审计、用能结构梳理、能源管理体系思路
- 节能量、费用节约、静态投资回收期粗估
- 面向管理层的机会矩阵、实施优先级和数据缺口清单

## 安装方式

把本仓库克隆到 Codex/Agents 的 skills 目录：

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/chimeitianye81-cmyk/industrial-energy-efficiency-expert.git \
  ~/.agents/skills/industrial-energy-efficiency-expert
```

也可以下载 ZIP 后，将解压后的目录放到：

```text
~/.agents/skills/industrial-energy-efficiency-expert
```

安装后，新会话中当你询问工业节能、蒸汽节能、余热回收、电机节能、能源审计、节能方案、ROI 等问题时，Codex 会自动匹配这个 Skill。

## 使用示例

```text
帮我分析这个化工厂蒸汽系统有没有节能空间，给出优先级和需要补充的数据。
```

```text
这是一个废水蒸馏项目：一车间二次蒸汽110℃、0.5t/h，三车间真空蒸汽55℃、0.8t/h，外购蒸汽300元/t。有没有适合的MVR或余热回收方案？
```

```text
根据这些设备清单，判断电机系统节能机会，估算节电量和回收期。
```

## 知识库结构

```text
.
├── SKILL.md
├── agents/
│   └── openai.yaml
├── references/
│   ├── calculation-guide.md
│   ├── project-intake-router.md
│   ├── public-source-fusion.md
│   ├── standards-and-sources.md
│   ├── system-playbooks.md
│   └── knowledge-base/
│       ├── README.md
│       ├── motor-efficiency-diagnostics.md
│       ├── steam-system-diagnostics.md
│       └── waste-heat-decarbonization.md
└── test-prompts.json
```

## 核心能力

- 自动识别项目资料中的行业、能源品种、主要用能系统、痛点和数据完整度。
- 根据输入内容路由到电机系统、蒸汽系统、余热与热泵、冷站、空压或综合能源路径。
- 输出机会矩阵、估算口径、数据缺口和下一步行动。
- 支持“本地知识库打底 + 公开资料拓展校准”的双通道判断。
- 对政策、标准、电价、补贴、设备参数、同类案例等会变化的信息，要求查询公开资料并给出来源。
- 对安全、环保、压力容器、电气、防爆、化学品、工艺品质等边界，要求明确专业复核。

## 注意事项

这个 Skill 用于节能诊断、售前分析和方案初筛，不替代正式工程设计、安评、环评、能评、压力容器设计或第三方检测报告。

在数据不足时，Skill 会给出假设、区间和验证方法，不应把经验节能率当作项目承诺。

## License

MIT License. See [LICENSE](LICENSE).
