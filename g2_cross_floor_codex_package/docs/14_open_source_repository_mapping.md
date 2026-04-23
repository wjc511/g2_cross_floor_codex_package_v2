# 开源仓库映射表（模块 → 仓库 → 集成方式）
## G2_omnipicker 跨楼层移动操作统一项目

> **文档定位**
>
> 本文件定义项目中每个模块优先复用哪些开源仓库、推荐怎样集成、何时用 `submodule`、何时用 `vendor`、何时只做 `reference`、何时允许 `patch`。
>
> 本文件不是“参考清单”，而是 **Codex 的开源接入决策表**。除非本文件明确允许，Codex 不得自行替换上游仓库来源或改变接入方式。

---

# 1. 总体接入策略

## 1.1 四种接入方式定义

### `reference`
- 含义：只作为上游参考实现或文档来源，不直接放入主仓库构建链。
- 适用：官方算法仓库、论文实现、只需要看配置或接口的仓库。
- 典型场景：FAST-LIVO2 官方算法仓库。

### `submodule`
- 含义：以 Git submodule 形式保持上游仓库独立历史，主仓库只锁定 commit。
- 适用：需要长期跟踪上游更新，且希望最大程度保持源码原样的第三方仓库。
- 优点：可追踪 upstream 版本。
- 缺点：构建和 CI 略复杂。

### `vendor`
- 含义：将第三方仓库或其必要子目录固定放到 `src/third_party/*_vendor/`，由项目直接引用构建。
- 适用：需要稳定可复现、希望减少外部变动影响、并且项目内需要少量 wrapper / launch / remap 的仓库。
- 优点：项目自足性更强。
- 缺点：更新上游要更谨慎。

### `patch`
- 含义：在保持上游源码基本不动的前提下，通过 `patches/` 保存最小修改。
- 适用：上游必须改动、但改动应可审计且尽量最小。
- 优点：改动透明。
- 缺点：维护成本最高，应最后使用。

---

## 1.2 接入优先级

Codex 必须按以下顺序决策：

1. **直接使用官方仓库 + 自己写 wrapper**
2. **官方仓库不够时，使用官方配套工作区/示例仓库**
3. **官方缺少 ROS 2 / Humble 工程接入时，使用社区移植仓库**
4. **只有接口不匹配时，才使用 patch**
5. **不得因为“更方便”就重写已有成熟模块**

---

# 2. 仓库放置约定

## 2.1 `src/third_party/` 下的固定布局

```text
src/third_party/
├── isaac_ros_nvblox_vendor/
├── fast_livo2_ros2_vendor/
├── agibot_sim_eval_vendor/
├── nav2_vendor/                  # 可选，不建议默认 vendor
├── isaacsim_ros_workspaces_ref/  # reference 或脚本化下载
└── optional_helpers/
```

## 2.2 默认策略总览

| 模块 | 默认策略 |
|---|---|
| Isaac Sim 官方 ROS 2 工作区 | `reference` 或外部独立工作区 |
| Nav2 官方仓库 | `reference` 或直接用系统/工作区依赖 |
| Nav2 tutorials | `reference` |
| Isaac ROS nvblox | `vendor` 优先 |
| FAST-LIVO2 官方算法仓库 | `reference` |
| FAST-LIVO2 ROS 2 Humble 移植仓库 | `vendor` 优先 |
| AgiBot genie_sim / sim-evaluation | `reference + selective vendor` |
| MANSION | `reference + asset import` |
| 项目自写 wrapper / adapters | 主仓库内自写，不放 third_party |

---

# 3. 模块级仓库映射总表

| 项目模块 | 上游仓库 | 推荐集成方式 | 本项目放置位置 | 是否允许 patch | 原因摘要 |
|---|---|---|---|---|---|
| Isaac Sim ROS 2 启动与桥接参考 | `isaac-sim/IsaacSim-ros_workspaces` | `reference` | 外部独立工作区，或 `src/third_party/isaacsim_ros_workspaces_ref/` 保存说明 | 否 | 用于 Isaac Sim 5.1 的 ROS 2 工作区、launch 和示例参考，不建议深度 vendor 到主仓库 |
| 导航主栈 | `ros-navigation/navigation2` | `reference` | 系统依赖或主 ROS 2 工作区直接安装/源码引入 | 否（默认） | Nav2 应作为主依赖使用，不建议在项目里 fork 重写 |
| Nav2 教程参考 | `ros-navigation/navigation2_tutorials` | `reference` | 不进入构建链，可在 docs 中引用 | 否 | 用于参数、bringup、示例参考 |
| 视觉增强障碍图 | `NVIDIA-ISAAC-ROS/isaac_ros_nvblox` 或官方 nvblox 仓库入口 | `vendor` | `src/third_party/isaac_ros_nvblox_vendor/` | 尽量否 | 需要稳定、可复现，并且项目会写 remap/launch/wrapper |
| FAST-LIVO2 算法本体 | `hku-mars/fast-livo2` | `reference` | 不直接进主构建链 | 否 | 保留上游算法参考与参数来源 |
| FAST-LIVO2 ROS 2 Humble 接入 | `VIS4ROB-lab/FAST-LIVO2-ROS2` | `vendor` | `src/third_party/fast_livo2_ros2_vendor/` | 可，且仅最小 patch | 这是工程接入主入口，便于 topic remap、frame 对齐和 CI 固定版本 |
| 智元仿真与评测参考 | `AgibotTech/genie_sim` | `reference` | 不直接并入主导航/任务构建链 | 否（默认） | 主要作为资产、评测、接口来源，不应直接吞并整个项目架构 |
| 智元操作/评测接入子集 | 从上游 AgiBot 仓库挑选必要代码 | `selective vendor` | `src/third_party/agibot_sim_eval_vendor/` | 可，最小 patch | 只抽取 manipulation_bridge 真正需要的代码或接口 |
| 多楼层建筑场景参考 | `AgibotGeneral/MANSION` | `reference + asset import` | `assets/scenes/mansion_usd/` 与 `docs/` | 否 | 作为场景与元数据来源，不作为 ROS 包编译依赖 |

---

# 4. 逐模块详细映射

## 4.1 仿真底座与 ROS 2 桥接

### 模块
- `sim_bringup`
- Isaac Sim 5.1 启动
- ROS 2 bridge
- 场景加载与传感器挂载

### 上游仓库
1. `isaac-sim/IsaacSim-ros_workspaces`
2. Isaac Sim 官方文档与内置 `isaacsim` 启动入口

### 推荐方式
- **首选：`reference`**
- 如果项目需要把少量配套包固定到仓库，可做一个只含说明和辅助脚本的 `reference` 目录，不建议完整 vendor。

### 集成原则
- Isaac Sim ROS 工作区应视为 **外部配套工作区**，不是项目主仓库里长期维护的核心源码。
- 主项目只保存：
  - 如何克隆/下载
  - 使用哪个 release/tag
  - 如何在 `run_sim.sh` 中调用
- 不建议把 Isaac Sim 整个 ROS 工作区复制进主仓库，否则依赖和 Python 3.11 / 3.10 双环境会快速失控。

### 允许的项目内自写内容
- `sim_bringup/launch/*.launch.py`
- `scene_loader.py`
- `sensor_configurator.py`
- `workcell_embedder.py`

### 不允许重写的内容
- 官方 ROS bridge 基础机制
- 官方 Isaac Sim 启动封装

---

## 4.2 导航主栈：Nav2

### 模块
- `nav_bringup`
- planner / controller / BT / costmap / lifecycle

### 上游仓库
1. `ros-navigation/navigation2`
2. `ros-navigation/navigation2_tutorials`

### 推荐方式
- **首选：`reference`**
- 使用系统 ROS 2 包或工作区源码依赖
- 不建议默认 vendor Nav2 整仓

### 集成原则
- 项目侧只写：
  - launch
  - YAML
  - BT XML
  - RViz 配置
- 不 fork Nav2、不改 planner/controller 核心源码作为默认方案。
- 如遇上游 bug 或项目必需改动，先在 `docs/16_known_issues.md` 记录，再判断是否需要极小 patch。

### 允许 patch 的条件
仅当满足全部条件时才允许：
1. 上游参数无法解决
2. bug 可稳定复现
3. patch 范围小
4. 能写清楚 diff 与原因

### 默认不 patch 的模块
- Smac Planner
- MPPI Controller
- Collision Monitor
- BT Navigator

---

## 4.3 感知增强：nvblox

### 模块
- `perception_bringup`
- 视觉增强障碍图
- depth + pose -> 2D costmap

### 上游仓库
- Isaac ROS nvblox 官方仓库（文档入口对应官方 Isaac ROS nvblox 页面）

### 推荐方式
- **首选：`vendor`**
- 放到：`src/third_party/isaac_ros_nvblox_vendor/`

### 为什么用 vendor
- 项目需要长期稳定复现
- nvblox 与项目的话题、pose source、costmap 接入关系紧密
- 通常需要本项目写 wrapper / remap / launch
- 相比 submodule，vendor 更适合固定版本并减少团队环境波动

### 集成规则
- 上游源码尽量保持原样
- 项目在 `perception_bringup/` 写：
  - `nvblox.launch.py`
  - `nvblox.yaml`
  - `costmap_mux.py`
- 任何 patch 必须进 `patches/`，不得直接手改 vendor 源码后不留记录

### 允许 patch 的条件
- 仅限 Humble / Isaac Sim 5.1 兼容性问题
- 或项目必须做的极小 topic/frame 修复

---

## 4.4 定位：FAST-LIVO2

### 模块
- `localization_bringup`
- `fast_livo2` 最终定位源
- pose / odom / tf 标准化输出

### 上游仓库
1. `hku-mars/fast-livo2`（算法本体）
2. `VIS4ROB-lab/FAST-LIVO2-ROS2`（ROS 2 工程接入入口）

### 推荐方式
- 官方算法仓库：**`reference`**
- ROS 2 移植仓库：**`vendor`**

### 为什么这样分
- 官方仓库用于：
  - 追踪算法说明
  - 参数依据
  - 上游更新
- ROS 2 移植仓库用于：
  - 实际在 Humble 中构建
  - 实际接入 LiDAR / IMU / image topics
  - 实际对接 `localization_bringup`

### 放置方式
- `src/third_party/fast_livo2_ros2_vendor/`

### 集成规则
- 项目侧必须自写：
  - `fast_livo2.launch.py`
  - `fast_livo2.yaml`
  - `pose_bridge.py`
  - `tf_sanity_checker.py`
- 不允许让 FAST-LIVO2 原生话题命名和 tf 命名直接泄漏到整个项目。
- 必须通过 `localization_bringup` 统一成：
  - `/odom`
  - `/robot_pose`
  - `map -> odom -> base_link`

### patch 策略
- **允许最小 patch**
- patch 原因只允许：
  - ROS 2 Humble 编译修复
  - topic remap 不足
  - frame 名硬编码与项目冲突
- patch 必须记录：
  - patch 文件名
  - 上游 commit
  - 适用版本
  - 删除 patch 的条件

---

## 4.5 操作执行：智元 sim-evaluation / Genie Sim

### 模块
- `manipulation_bridge`
- VLA / 操作评测后端
- mock / real_vla 切换

### 上游仓库
- `AgibotTech/genie_sim`
- 智元公开的 sim-evaluation / VLA 相关代码与文档入口

### 推荐方式
- **默认：`reference + selective vendor`**
- 不允许整仓直接吞进主项目构建链

### 为什么不能整仓 vendor
- 你的项目已有：
  - Isaac Sim 世界底座
  - Nav2 导航主栈
  - mission_manager 任务系统
- 若把 genie_sim 或其评测体系整仓并入，极易造成：
  - 世界/资产重叠
  - 场景定义冲突
  - 控制接口冲突
  - 任务编排重复

### 正确做法
- 先把智元侧内容拆成：
  - 可复用 workcell 资产模板
  - 任务模板
  - 评测逻辑
  - 推理/执行调用入口
- 只把 manipulation_bridge 需要的最小子集抽出来 vendor，放入：
  - `src/third_party/agibot_sim_eval_vendor/`

### 项目侧必须自写
- `bridge_node.py`
- `task_adapter.py`
- `observation_builder.py`
- `result_parser.py`
- `mock_executor.py`

### selective vendor 的边界
可以 vendor：
- 任务模板解析
- 观测构造参考
- 评测辅助代码
- 调用入口

不应该 vendor：
- 第二套完整 world / demo app / 平台级流程控制

### patch 策略
- 允许最小 patch，但只用于：
  - 接口适配
  - Python 包导入修复
  - 去除与本项目 world 冲突的默认假设

---

## 4.6 场景：MANSION

### 模块
- `assets/scenes/mansion_usd/`
- workcell 嵌入
- 楼层元数据与任务点位

### 上游仓库
- `AgibotGeneral/MANSION`

### 推荐方式
- **`reference + asset import`**
- 不作为 ROS 包或算法依赖 vendor 到 `src/third_party/`

### 正确集成方式
- 将场景资源转换 / 导入到：
  - `assets/scenes/mansion_usd/`
- 将元数据整理到：
  - `assets/tasks/floor_maps/`
  - `assets/metadata/`

### 不推荐方式
- 不要把 MANSION 当作需要编译的第三方 ROS 依赖
- 不要把整套场景生成逻辑和项目运行逻辑硬耦合

### patch 策略
- 通常不 patch 上游仓库
- 项目只维护自己的转换脚本和元数据提取脚本

---

## 4.7 OpenAI / Codex 项目规则文件

### 模块
- `AGENTS.md`
- `.codex/config.toml`

### 上游来源
- OpenAI Codex 官方文档关于 `AGENTS.md` 与项目配置

### 推荐方式
- **主仓库内自写**
- 不需要 third-party vendor

### 作用
- 让 Codex 先读哪些文档
- 固定实施顺序
- 固定输出格式
- 固定不能破坏的项目约束

---

# 5. submodule / vendor / patch 的具体建议

## 5.1 推荐为 `submodule` 的候选
仅在你团队已经明确使用 git submodule 工作流时考虑：

1. `VIS4ROB-lab/FAST-LIVO2-ROS2`
2. `NVIDIA-ISAAC-ROS/isaac_ros_nvblox`

### 何时选 submodule 而不是 vendor
- 你希望频繁跟踪 upstream
- CI/CD 对 submodule 管理成熟
- 团队能接受初始化稍复杂

### 当前项目默认不选 submodule 的原因
你现在更需要：
- 快速稳定
- 固定版本
- 让 Codex 直接工作
- 减少“子模块没拉下来”的环境问题

所以**默认仍建议 vendor 优先**。

---

## 5.2 推荐为 `vendor` 的清单（默认）
1. `fast_livo2_ros2_vendor/`
2. `isaac_ros_nvblox_vendor/`
3. `agibot_sim_eval_vendor/`（只放最小必要子集）

### vendor 的实施要求
- 在 `docs/11_repo_layout.md` 记录来源仓库和 commit/tag
- 在 vendor 根目录保留 `UPSTREAM.md`
- 在 `UPSTREAM.md` 记录：
  - source repo url
  - commit/tag
  - vendored date
  - local modifications
  - patch list

---

## 5.3 推荐为 `reference` 的清单（默认）
1. `isaac-sim/IsaacSim-ros_workspaces`
2. `ros-navigation/navigation2`
3. `ros-navigation/navigation2_tutorials`
4. `hku-mars/fast-livo2`
5. `AgibotGeneral/MANSION`
6. `AgibotTech/genie_sim`（整体）

### reference 的实施要求
- 在 `docs/14_open_source_repository_mapping.md` 记录来源和用途
- 若需要脚本自动拉取，可在 `scripts/bootstrap_references.sh` 中实现
- 不纳入主工作区编译链，除非本文件另行批准

---

## 5.4 patch 的使用规范

### patch 目录结构建议
```text
patches/
├── fast_livo2_ros2/
│   ├── 0001-humble-build-fix.patch
│   └── 0002-frame-remap-fix.patch
├── isaac_ros_nvblox/
│   └── 0001-topic-remap-fix.patch
└── agibot_sim_eval/
    └── 0001-import-path-fix.patch
```

### patch 文件命名规则
`NNNN-short-purpose.patch`

### patch 记录要求
每个 patch 必须在同目录附带 `PATCHES.md`，说明：
- 对应 upstream repo
- 对应 upstream commit/tag
- patch 原因
- 风险
- 删除条件

---

# 6. 逐阶段仓库接入顺序

## Phase 0
只允许接入：
- `AgibotGeneral/MANSION`（reference）
- `AgibotTech/genie_sim` / sim-evaluation（reference）
- 本地 G2 资产（local link/reference）

目的：
- 资产审计
- workcell 抽取
- 形成 world / workcell 边界

## Phase 1
接入：
- Isaac Sim 官方 ROS 2 工作区（reference）
- 项目自写 `sim_bringup`

目的：
- 统一世界装配
- ROS 2 bridge
- 传感器输出

## Phase 2~3
接入：
- Nav2（reference/system dependency）
- 项目自写 `nav_bringup`

目的：
- 最小单层闭环
- 再升级到 Smac + MPPI + Collision Monitor

## Phase 4
接入：
- `isaac_ros_nvblox_vendor`

目的：
- 增强障碍图

## Phase 5
接入：
- `fast_livo2_ros2_vendor`
- `hku-mars/fast-livo2`（reference）

目的：
- 定位源升级

## Phase 6
接入：
- `agibot_sim_eval_vendor`（最小子集）
- 项目自写 `manipulation_bridge`

目的：
- 真正把操作执行器接进统一项目

## Phase 7+
接入：
- 不新增大型第三方仓库
- 重点写 `mission_manager`、`elevator_executor`、`evaluation_tools`

目的：
- 跑通系统级任务链

---

# 7. Codex 必须生成的配套文件

## 7.1 `docs/14_open_source_repository_mapping.md`
当前文件本身

## 7.2 `docs/11_repo_layout.md` 中必须补充
- 哪些目录是 vendor
- 哪些是 reference
- 哪些是 generated assets
- 哪些目录严禁直接修改

## 7.3 每个 vendor 目录必须补充
- `UPSTREAM.md`

### `UPSTREAM.md` 模板
```md
# UPSTREAM

- Source repo:
- Upstream URL:
- Upstream commit/tag:
- Vendored date:
- Why vendored:
- Local patches:
- Maintainer notes:
```

## 7.4 若使用 patch
- 必须在 `patches/<repo>/PATCHES.md` 记录 patch 清单

---

# 8. 最终执行规则（给 Codex）

1. 默认不要整仓 fork 第三方项目。
2. 默认不要把第三方整仓改成“本项目风格”。
3. 对外接口统一由本项目 wrapper 提供。
4. 优先通过 launch / YAML / remap / adapter 解决集成问题。
5. 只有在上游确实挡路时才写 patch。
6. 任一新增第三方仓库时，必须先在本文件中登记：
   - 模块
   - 来源仓库
   - 集成方式
   - 放置位置
   - patch 允许性
   - 风险等级

---

# 9. 一句话结论

本项目的开源接入策略必须做到：**官方优先、参考优先、wrapper 优先、vendor 稳定、patch 最后**。这样才能让 G2_omnipicker + MANSION + 智元 VLA + Nav2 + nvblox + FAST-LIVO2 在一个统一项目中既可复现，又可维护，又不会因为第三方源码失控而崩盘。
