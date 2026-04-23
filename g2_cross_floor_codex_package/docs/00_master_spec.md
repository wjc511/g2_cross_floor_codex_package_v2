# G2_omnipicker 跨楼层移动操作统一项目
## 项目级总规范（Codex 主执行文档）

> 这不是 Demo 文档，也不是概念介绍文档。
>
> 这是一个项目级主规范（Master Specification），目标是让 Codex 依据本文件，完成一个可交付、可复现、可扩展、可验收的完整工程项目。

---

# 1. 项目定义

## 1.1 项目名称
**G2_omnipicker 跨楼层移动操作统一系统**

英文可用名：
**G2 Cross-Floor Mobile Manipulation Unified System**

## 1.2 项目目标
在 Isaac Sim 5.1 中，以 G2_omnipicker 轮式双臂机器人为执行主体，以 MANSION 多楼层建筑场景为统一世界底座，以智元 VLA/操作评测链路为操作能力来源，构建一个支持以下能力的完整系统：

1. 多楼层场景加载与任务点建模
2. 3D LiDAR + 双目/深度相机 + IMU 多传感器仿真
3. 单楼层自主导航与实时避障
4. 电梯交互与跨楼层任务迁移
5. 起点/终点双臂操作
6. 统一任务编排、恢复、重试、取消、日志记录与评估

## 1.3 项目不是 Demo 的具体含义
Codex 交付的结果必须满足以下项目级要求：
- 有统一仓库结构，而不是零散脚本
- 有阶段化实施顺序，而不是一堆 launch 拼接
- 有模块边界，而不是导航、操作、任务混写
- 有文档、配置、脚本、验收标准，而不是只能本机手工跑通
- 有可替换能力（temporary localization -> FAST-LIVO2、mock manipulation -> real VLA），而不是一次性硬编码
- 有失败排查路径，而不是“跑不通再看”

---

# 2. 固定输入与不可变约束

## 2.1 固定机器人资产
本地路径：
`/home/weijincheng/genie_sim/source/geniesim/assets/robot/G2_omnipicker`

约束：
- 必须以此机器人资产为唯一主体模型
- 不允许替换为其他通用底盘/机械臂模型作为主方案
- 所有导航、操作、碰撞、传感器、任务配置均围绕该模型展开

## 2.2 固定场景资产
本地路径：
`/home/weijincheng/mansion`

约束：
- MANSION 必须是项目的唯一统一世界底座
- 不允许再并行维护第二套“导航世界”与“操作世界”
- 所有操作任务站点必须嵌入 MANSION，而不是在另一个独立操作场景中完成

## 2.3 固定操作模型来源
来源：智元公开 sim-evaluation / VLA 评测与操作链路

约束：
- VLA/操作链路用于操作执行层
- 不用于替代整个导航栈、任务栈或场景管理栈
- 必须通过项目自己的 bridge 接入，不得让其直接接管全系统控制

---

# 3. 最关键问题一：智元 VLA 场景如何融入 MANSION 而不冲突

## 3.1 根本原则
**MANSION 是唯一世界坐标系、唯一物理世界、唯一任务空间底座。**

智元 VLA 所依赖的“场景”不能作为第二个独立 world 存在，而应被拆解为以下几类元素：
1. 操作工作站几何体
2. 操作任务语义
3. 操作观测接口
4. 操作评测规则

这些元素必须被重新组织为：
- 几何体与交互物体：作为 MANSION 内的任务工作站资产
- 任务语义与评测规则：作为 manipulation_bridge / evaluation_tools 的配置
- 观测接口：从 MANSION 内统一挂载的机器人传感器获取

### 结论
不要把“智元操作场景”整体搬进来，而是把它拆成“工作站模板 + 操作任务模板 + 评测模板”，再嵌入 MANSION。

## 3.2 为什么不能让 VLA 场景与 MANSION 并列存在
会产生以下严重冲突：
- 世界坐标系冲突
- 物理世界冲突
- 机器人定义冲突
- 任务闭环断裂
- 评测口径不一致

## 3.3 正确的融合方法：工作站嵌入法
### 方案名称
**Task Workcell Embedding into Mansion**

### 方法定义
将智元 VLA 场景中的操作部分抽象为“工作站（workcell）模板”，然后把这些工作站作为 MANSION 场景中的语义任务点嵌入进去。

### 一个工作站应包含什么
1. 几何模板
2. 交互物体模板
3. 观测区域定义
4. 任务模板
5. 评测模板

### 在 MANSION 中如何放置
例如：
- 起点楼层某个房间内嵌入一个 `source_pick_workcell`
- 电梯外控制面板作为 `elevator_button_workcell`
- 目标楼层某个房间内嵌入一个 `target_place_workcell`

这样，整个任务链就是连续的：

```text
MANSION 内移动
-> 到达 source_pick_workcell
-> 执行 pick
-> 移动到 elevator_button_workcell
-> 执行 press button（如需要）
-> 乘电梯
-> 到达 target_place_workcell
-> 执行 place
```

## 3.4 资产层具体如何做
Codex 必须把“智元 VLA 场景”拆为三类资产：
- 几何和交互物体资产 -> `assets/workcells/`
- 任务模板配置 -> `assets/tasks/workcell_tasks/`
- 评测模板配置 -> `src/evaluation_tools/config/`

## 3.5 场景融合的具体步骤
1. 审计 VLA 场景资产
2. 抽取“工作站最小子集”
3. 在 MANSION 中定义挂载点
4. 在 Isaac Sim 中将工作站实例化到 MANSION
5. 定义“导航到位 -> 操作对齐 -> VLA 执行”接口
6. 将工作站接入 mission_manager

## 3.6 融合后的职责边界
### MANSION 负责
- 整栋楼空间布局
- 楼层连通关系
- 电梯、走廊、房间
- 工作站实例所在的位置

### Workcell 负责
- 局部操作几何与交互物体
- 可操作区域
- 操作任务语义

### manipulation_bridge 负责
- 调用智元 VLA/操作能力
- 将 workcell 任务翻译成模型输入
- 将模型输出翻译成双臂执行命令或执行结果

### mission_manager 负责
- 决定何时去哪个 workcell
- 调导航 executor 到达 workcell
- 调操作 executor 完成任务
- 接电梯 executor 做跨楼层迁移

## 3.7 第一版最务实方案
如果智元 VLA 场景难以完整抽取，第一版允许：
- 只抽取最小工作站
- 只支持两类任务：`pick_object`、`place_object`
- 电梯按钮任务可以先做成简化版 `press_button`
- 复杂门把手/抽屉可延后

---

# 4. 最关键问题二：文档必须是成熟项目级文档，而不是 Demo 文档

## 4.1 成熟项目级文档的标准
Codex 能根据文档完成整个项目，意味着文档必须同时满足 8 类功能：
1. 总目标定义
2. 架构边界定义
3. 资产接入规范
4. 模块职责规范
5. 实施顺序规范
6. 接口与配置规范
7. 验收与排障规范
8. 交付物规范

## 4.2 本项目文档体系必须包含的层级
最终必须形成：
- 总规范
- 机器人资产审计
- 场景资产审计
- workcell 融合规范
- 仿真架构
- 导航架构
- 定位架构
- 感知架构
- 操作架构
- 任务架构
- 接口规范
- 仓库结构规范
- 构建与运行手册
- 调参指南
- 验收计划
- 失败排查树
- 已知问题

## 4.3 项目级文档应具备哪些“硬约束”
- 每个模块必须有输入、输出、依赖、边界
- 每个阶段必须有 Done 定义
- 每个文件和目录都必须有职责
- 每个外部依赖都必须有接入策略
- 必须写清楚替代方案和降级路径

---

# 5. 项目级总架构（成熟版）

本项目必须被组织成 7 个一级域：
1. 资产域
2. 仿真域
3. 定位域
4. 感知导航域
5. 操作域
6. 任务域
7. 评测域

### 资产域
- G2_omnipicker 机器人主资产
- MANSION 场景主资产
- workcell 资产
- 任务点元数据

### 仿真域
- Isaac Sim 5.1 启动
- ROS 2 bridge
- 传感器仿真
- 世界装配

### 定位域
- temporary localization
- FAST-LIVO2
- 定位模式切换

### 感知导航域
- LiDAR obstacle layer
- nvblox
- Nav2
- Smac
- MPPI
- Collision Monitor

### 操作域
- 智元 VLA/操作模型调用
- 双臂操作任务执行
- workcell 观测与任务映射

### 任务域
- mission_manager
- elevator_executor
- 跨楼层状态机
- 恢复、取消、重试、超时

### 评测域
- 日志采集
- bag 录制
- 成功/失败评估
- 整链路任务统计

---

# 6. 成熟项目仓库结构（必须这样做）

```text
g2_cross_floor_mobile_manipulation/
├── README.md
├── docs/
│   ├── 00_master_spec.md
│   ├── 01_asset_audit_robot.md
│   ├── 02_asset_audit_scene.md
│   ├── 03_workcell_integration_spec.md
│   ├── 04_sim_architecture.md
│   ├── 05_navigation_architecture.md
│   ├── 06_localization_architecture.md
│   ├── 07_perception_architecture.md
│   ├── 08_manipulation_architecture.md
│   ├── 09_mission_architecture.md
│   ├── 10_interfaces.md
│   ├── 11_repo_layout.md
│   ├── 12_build_and_runbook.md
│   ├── 13_tuning_guide.md
│   ├── 14_acceptance_plan.md
│   ├── 15_failure_diagnosis.md
│   └── 16_known_issues.md
├── assets/
│   ├── robots/
│   │   └── G2_omnipicker/
│   ├── scenes/
│   │   └── mansion_usd/
│   ├── workcells/
│   │   ├── source_pick_station/
│   │   ├── target_place_station/
│   │   ├── elevator_panel_station/
│   │   └── metadata/
│   ├── tasks/
│   │   ├── floor_maps/
│   │   ├── demo_tasks/
│   │   └── workcell_tasks/
│   └── metadata/
├── src/
│   ├── robot_description/
│   ├── sim_bringup/
│   ├── nav_bringup/
│   ├── perception_bringup/
│   ├── localization_bringup/
│   ├── manipulation_bridge/
│   ├── mission_manager/
│   ├── elevator_executor/
│   ├── evaluation_tools/
│   └── third_party/
└── scripts/
```

---

# 7. 模块级具体职责（Codex 必须严格执行）

## robot_description
统一 frame 命名、机器人几何与碰撞定义、底盘/双臂/末端/传感器命名。

## sim_bringup
启动 Isaac Sim 5.1、加载 G2、加载 MANSION、挂载 workcells、发布传感器话题和 /clock。

## nav_bringup
负责 Nav2 bringup、Smac planner、MPPI controller、Collision Monitor、costmap、BT navigator。

## perception_bringup
负责 LiDAR obstacle layer、nvblox 集成、障碍图增强。

## localization_bringup
负责 temporary localization、FAST-LIVO2 接入、模式切换。

## manipulation_bridge
负责 workcell task -> 智元 VLA/操作调用、观测输入整理、结果返回、mock fallback。

## mission_manager
负责总任务状态机、调导航 action、调操作 action、调电梯 executor、retry/cancel/timeout、全链路日志。

## elevator_executor
负责导航到电梯等待点、等待电梯、进入轿厢、楼层切换触发、退出轿厢。

---

# 8. 实施顺序（项目级强约束）
1. Phase 0：资产审计与工作站抽取
2. Phase 1：统一世界装配
3. Phase 2：单层最小导航闭环
4. Phase 3：单层增强导航
5. Phase 4：障碍图增强
6. Phase 5：FAST-LIVO2 接入
7. Phase 6：操作执行接入
8. Phase 7：跨楼层任务接入
9. Phase 8：验收与交付

---

# 9. 每个阶段的 Done 标准必须这样写
每个阶段文档都必须显式包含：
1. Prerequisites
2. Inputs
3. Implementation Steps
4. Files Added/Changed
5. Run Commands
6. Verification Commands
7. Expected Outputs
8. Done Criteria
9. Known Risks
10. Rollback Plan

---

# 10. 接口规范（必须写进后续详细文档）

## Frame 统一规范
至少统一以下 frame：
- `map`
- `odom`
- `base_link`
- `base_footprint`
- `imu_link`
- `lidar_link`
- `depth_camera_link`
- `stereo_left_link`
- `stereo_right_link`
- `left_arm_base_link`
- `right_arm_base_link`
- `left_ee_link`
- `right_ee_link`

## 统一 launch 参数
至少支持：
- `use_sim_time`
- `robot_asset_path`
- `scene_usd_path`
- `workcell_layout_path`
- `enable_nvblox`
- `enable_collision_monitor`
- `planner_type`
- `controller_type`
- `localization_mode`
- `enable_manipulation`
- `enable_mission`
- `rviz`
- `record_bag`

## 统一任务 schema
示例：
```yaml
task_id: demo_cross_floor_001
task_type: cross_floor_mobile_manipulation
source_floor: F1
source_workcell: source_pick_station_01
source_skill: pick_object
transit_mode: elevator
transit_elevator_id: elevator_A
target_floor: F3
target_workcell: target_place_station_02
target_skill: place_object
payload:
  object_id: item_box_001
```

---

# 11. 交付物规范（项目级）
Codex 最终必须交付：
- 完整仓库
- 可构建脚本
- 可启动脚本
- 可录包脚本
- docs 体系
- Nav2 / nvblox / FAST-LIVO2 / workcell / 任务 / 电梯配置
- 至少 1 条单层任务、1 条跨楼层任务、1 条含起点/终点操作任务

---

# 12. 项目级排障原则
排障优先级必须是：
1. 资产是否正确加载
2. 世界坐标与 frame 是否一致
3. `/clock` 与 `use_sim_time` 是否正常
4. 传感器 topic 是否存在
5. `/cmd_vel` 是否驱动机器人
6. Nav2 最小闭环是否成立
7. nvblox 是否污染了 costmap
8. FAST-LIVO2 是否输出稳定位姿
9. manipulation_bridge 是否获得正确观测
10. mission_manager 状态机是否卡住

---

# 13. 最后给 Codex 的主执行原则
1. 绝对不要把智元 VLA 场景作为第二个独立 world 引入。
2. 必须把智元场景拆成 workcell 模板后嵌入 MANSION。
3. MANSION 必须是唯一统一世界底座。
4. 先做单层稳定移动，再做操作，再做跨层。
5. FAST-LIVO2 只作为定位源升级，不作为第一阶段依赖。
6. VLA 必须通过 manipulation_bridge 接入，不得直接耦合 Nav2。
7. 电梯必须独立成 elevator_executor，不得把跨楼层简化为单个导航 goal。
8. 最终文档必须是项目级文档体系，而不是单份 demo 指南。
