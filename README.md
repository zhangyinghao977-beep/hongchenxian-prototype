# Hongchenxian prototype / 红尘仙纯净原型

Python 3.10+, standard library only. Run from this directory or from the root of the extracted ZIP. No install, API key, server, or model required. All inputs are synthetic, and actions are simulated.

只需 Python 3.10+ 标准库。在本目录或 ZIP 解压目录运行；无需安装依赖、配置 API key、启用服务或加载模型。所有输入为合成数据，动作仅模拟。

| Example / 示例 | Command / 命令 |
| --- | --- |
| Base prototype / 基础原型 | `python demo.py` |
| DLC 01 / 局部重建与补丁 | `python dlc01/short_memory.py` |
| DLC 01 / 单独查询补丁 | `python dlc01/rebuild.py --query 周四` |
| DLC 02 / 可见索引图 | `python dlc02/index_map.py` |
| DLC 03 / 事件链协议与反射 | `python dlc03/protocol.py` |

Run `python -m unittest -v` separately in this directory and each of `dlc01`, `dlc02`, and `dlc03`. The three extensions run independently. On Windows, `py -3` also works in place of `python`.

测试：分别进入本目录及 `dlc01`、`dlc02`、`dlc03`，运行 `python -m unittest -v`。三个扩展各自独立运行。Windows 可用 `py -3` 代替 `python`。

[Architecture diagrams / 四阶段架构图](architecture/README.md)

## Resource pool monitoring / 资源池监控

**设计说明，位于 FSM 与反射之间。** 即使逻辑在处理别的事，身体也要持续接收现场信号与动作回执，维护资源的当前状态和占用，并把变化送到依赖该资源的事件链。观测应注明对象、时间和出处；看不见就保留未知，不能把旧记录当成当前状态。

- **持续值守与跨链调度。** 常规变化只更新相关链，不必打断逻辑。资源未释放时，新到请求仍在同一轮竞争；资源池监控按已登记的规则调度。同优先级且规则无法裁决的竞争，交逻辑确认。
- **警告和反射。** 事件链可以按已登记规则自行发警告，不用等逻辑提问。比如替补已派出或已到场，仍不能算轮换完成，须等确认开工。满足已登记保护条件时，FSM 才执行对应反射，并回读结果。警告不等于执行动作，发出动作也不等于生效。
- **逻辑与记忆库的职责。** 逻辑根据警告和现况决定继续、等待、换方案或补看现场；记忆库保留依据、供回查，不负责触发现场警告。

**原型边界：** [DLC 03](dlc03/protocol.py) 用合成输入展示条件匹配、反射触发和动作回读。它不包含持续的真实感知或完整的共享资源调度。

**Design boundary, between the FSM and reflexes.** While reasoning is occupied elsewhere, the body keeps receiving observations and action receipts, tracks resource state and occupancy, and routes changes to dependent event chains. Record the subject, time, and source; missing observations stay unknown. Routine updates need not interrupt reasoning. While a resource is held, later requests still compete for it; the monitor applies registered scheduling rules and hands unresolved equal-priority conflicts to reasoning.

An event chain can raise a warning from registered rules and current receipts. For example, a replacement worker being dispatched or arriving does not confirm that work has started. The FSM executes a registered protective reflex only when its conditions hold, then checks the outcome. Reasoning decides what to do next; memory provides the supporting record, not the trigger. [DLC 03](dlc03/protocol.py) demonstrates triggering and readback with synthetic inputs, not continuous live sensing or a full shared-resource scheduler.
