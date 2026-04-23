# 项目实施细则（Codex 逐包逐文件执行版）
## G2_omnipicker 跨楼层移动操作统一项目

> 本文件是项目实施细则，不是方案介绍，不是 demo 指南，不是技术摘要。
>
> Codex 必须按本文件逐包、逐文件、逐阶段实施项目。

---

# 0. 总体执行原则

## 0.1 项目总体目标
完成一个以 G2_omnipicker 为主体、以 MANSION 为统一世界底座、以智元 VLA/操作链路为操作能力来源的跨楼层移动操作系统，具备以下端到端能力：
1. 加载统一世界（楼宇、多楼层、电梯、工作站）
2. 发布统一传感器流（3D LiDAR + 双目/深度 + IMU）
3. 单楼层移动导航
4. 实时避障与安全兜底
5. workcell 到位后的双臂操作
6. 电梯任务与跨楼层迁移
7. 统一任务编排、恢复、重试、取消、日志与验收

## 0.2 项目必须遵守的最高约束
1. MANSION 是唯一世界底座。
2. 智元 VLA 场景不能作为第二个独立 world 引入。
3. 智元场景必须被拆解为 workcell 资产与任务模板，再嵌入 MANSION。
4. FAST-LIVO2 是最终定位源升级，不是第一阶段基础依赖。
5. VLA 必须通过 manipulation_bridge 接入，不得直接接管导航或任务系统。
6. 电梯必须独立为 elevator_executor，不得被简化为普通 waypoint。
7. 先做单层闭环，再做操作，再做跨楼层。
8. 所有模块必须参数化，禁止多处硬编码路径、topic、frame、task id。

## 0.3 开源优先策略
### 直接复用，不重写
- Isaac Sim 5.1 官方 ROS 2 bridge 与 launch 入口
- Nav2 官方导航栈
- Isaac ROS nvblox
- FAST-LIVO2 官方算法仓库
- FAST-LIVO2 ROS 2 Humble 移植仓库
- 智元公开 sim-evaluation / Genie Sim evaluation 相关上游代码

### 仅做 wrapper / bringup / adapter
- Nav2 参数、launch、BT
- nvblox remap、costmap 接入
- FAST-LIVO2 topic remap 与 frame 对齐
- 智元 VLA 任务输入输出包装

### 允许自写，但只限项目必要逻辑
- mission_manager
- elevator_executor
- manipulation_bridge
- assets/workcells 的嵌入脚本
- 构建/启动/录包/验收脚本

---

# 1. 目录与仓库总结构（必须照此创建）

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
│   │   ├── door_handle_station/
│   │   └── metadata/
│   ├── tasks/
│   │   ├── floor_maps/
│   │   ├── workcell_tasks/
│   │   ├── elevator_tasks/
│   │   └── mission_tasks/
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
├── scripts/
│   ├── inspect_robot_asset.py
│   ├── inspect_mansion_asset.py
│   ├── inspect_vla_assets.py
│   ├── convert_mansion_to_usd.sh
│   ├── embed_workcells_into_mansion.py
│   ├── build_all.sh
│   ├── source_all.sh
│   ├── run_sim.sh
│   ├── run_nav.sh
│   ├── run_perception.sh
│   ├── run_localization.sh
│   ├── run_manipulation.sh
│   ├── run_mission.sh
│   ├── run_full_stack.sh
│   └── record_bag.sh
└── patches/
```

---

# 2. 固定路径与本地资产接入策略

## 2.1 固定本地路径
### 机器人模型
`/home/weijincheng/genie_sim/source/geniesim/assets/robot/G2_omnipicker`

### 场景资源
`/home/weijincheng/mansion`

## 2.2 资产接入方式
默认采用软链接 + 显式配置：
- `assets/robots/G2_omnipicker/linked_source`
- `assets/scenes/mansion_usd/linked_source`

若需要转换 USD，则输出到：
- `assets/scenes/mansion_usd/generated/`

## 2.3 必须生成的资产元数据文件
- `assets/metadata/robot_asset_registry.yaml`
- `assets/metadata/scene_asset_registry.yaml`
- `assets/metadata/workcell_registry.yaml`

---

# 3. 阶段化实施顺序（强约束）
## Phase 0：资产审计与工作站抽取
必须完成：
1. 审计 G2 机器人资产
2. 审计 mansion 场景资产
3. 审计智元 VLA 场景/任务资产
4. 抽取最小 workcell 模板
5. 形成资产审计文档

交付物：
- `scripts/inspect_robot_asset.py`
- `scripts/inspect_mansion_asset.py`
- `scripts/inspect_vla_assets.py`
- `docs/01_asset_audit_robot.md`
- `docs/02_asset_audit_scene.md`
- `docs/03_workcell_integration_spec.md`

## Phase 1：统一世界装配
必须完成：
1. MANSION 转 USD（若需要）
2. G2 机器人加载
3. workcell 嵌入 MANSION
4. 传感器挂载
5. ROS 2 话题桥接

## Phase 2：单层最小导航闭环
用临时定位源跑通 Nav2 单层闭环。

## Phase 3：单层增强导航
Smac Hybrid-A* + MPPI + Collision Monitor。

## Phase 4：障碍图增强
nvblox 接入到 local/global costmap。

## Phase 5：FAST-LIVO2 接入
替换临时定位源。

## Phase 6：操作执行接入
manipulation_bridge 能在 workcell 上执行任务。

## Phase 7：跨楼层任务接入
mission_manager + elevator_executor 跑通完整任务。

## Phase 8：验收与交付
一键启动、录包、日志、排障、验收。

---

# 4. 包级实施细则

## 4.1 `robot_description/`
### 角色
统一机器人 frame、几何体、碰撞、关节命名与可视化配置。

### 目录结构
```text
src/robot_description/
├── package.xml
├── CMakeLists.txt
├── launch/
│   ├── view_robot.launch.py
│   └── publish_robot_description.launch.py
├── urdf/
│   ├── g2_omnipicker.urdf.xacro
│   ├── sensors.xacro
│   ├── arms.xacro
│   └── base.xacro
├── rviz/
│   └── robot_description.rviz
├── config/
│   ├── frames.yaml
│   ├── joints.yaml
│   └── collision.yaml
└── meshes/
```

### 必须创建的文件与作用
- `urdf/g2_omnipicker.urdf.xacro`: 项目级机器人描述统一入口
- `urdf/base.xacro`: 底盘定义
- `urdf/arms.xacro`: 左右臂、夹爪、末端执行器定义
- `urdf/sensors.xacro`: lidar/imu/camera/stereo 挂载定义
- `config/frames.yaml`: 统一 frame 名称表
- `config/collision.yaml`: footprint 与收拢态碰撞定义

### Done 标准
- `view_frames` 可生成完整 tf 树
- RViz 中机器人几何与 frame 正确

## 4.2 `sim_bringup/`
### 角色
统一启动 Isaac Sim 5.1、加载 G2、加载 MANSION、嵌入 workcell、挂载传感器、开启 ROS bridge。

### 目录结构
```text
src/sim_bringup/
├── package.xml
├── setup.py
├── sim_bringup/
│   ├── scene_loader.py
│   ├── sensor_configurator.py
│   ├── workcell_embedder.py
│   └── topic_registry.py
├── launch/
│   ├── sim_world.launch.py
│   ├── sim_world_headless.launch.py
│   └── sensors_only.launch.py
├── config/
│   ├── sim_world.yaml
│   ├── sensors.yaml
│   ├── ros_topics.yaml
│   └── workcell_layout.yaml
└── resource/
```

### 必须创建的配置
- `sim_world.yaml`
- `sensors.yaml`
- `ros_topics.yaml`
- `workcell_layout.yaml`

### Done 标准
- G2 和 MANSION 能在同一世界加载
- workcell 出现在 MANSION 中
- `/clock`、`/tf`、传感器 topic 正常

## 4.3 `nav_bringup/`
### 角色
提供单层移动导航栈：Nav2 + Smac + MPPI + Collision Monitor + BT Navigator。

### 目录结构
```text
src/nav_bringup/
├── package.xml
├── setup.py
├── launch/
│   ├── nav_minimal.launch.py
│   ├── nav_full.launch.py
│   ├── planner_only.launch.py
│   └── controller_only.launch.py
├── config/
│   ├── nav2_common.yaml
│   ├── planner_server.yaml
│   ├── controller_server.yaml
│   ├── bt_navigator.yaml
│   ├── behavior_server.yaml
│   ├── local_costmap.yaml
│   ├── global_costmap.yaml
│   ├── collision_monitor.yaml
│   ├── lifecycle_manager.yaml
│   └── velocity_smoother.yaml
├── behavior_trees/
│   ├── navigate_to_pose_project.xml
│   ├── navigate_through_poses_project.xml
│   └── recovery_only.xml
└── rviz/
    └── nav_project.rviz
```

### 必须暴露的接口
- `/navigate_to_pose`
- `/navigate_through_poses`
- `/cmd_vel`
- `/global_costmap/*`
- `/local_costmap/*`

### Done 标准
- 单层 goal 可达
- 窄通道、90° 转角、靠近电梯口稳定
- MPPI 无明显振荡
- Collision Monitor 可紧急停车

## 4.4 `perception_bringup/`
### 角色
负责障碍图增强，保留 LiDAR obstacle layer，同时引入 nvblox 生成视觉增强 2D costmap。

### 目录结构
```text
src/perception_bringup/
├── package.xml
├── setup.py
├── launch/
│   ├── perception_minimal.launch.py
│   └── nvblox.launch.py
├── config/
│   ├── nvblox.yaml
│   ├── lidar_obstacle_layer.yaml
│   └── perception_topics.yaml
└── perception_bringup/
    ├── costmap_mux.py
    └── health_monitor.py
```

### Done 标准
- nvblox 启用后，近场/低矮障碍表达增强
- 关闭后系统仍可运行

## 4.5 `localization_bringup/`
### 角色
统一管理临时定位和 FAST-LIVO2 两种定位模式，并对导航/感知模块提供一致位姿接口。

### 目录结构
```text
src/localization_bringup/
├── package.xml
├── setup.py
├── launch/
│   ├── temporary_localization.launch.py
│   ├── fast_livo2.launch.py
│   └── localization_switch.launch.py
├── config/
│   ├── temporary_localization.yaml
│   ├── fast_livo2.yaml
│   └── remap_rules.yaml
└── localization_bringup/
    ├── pose_bridge.py
    └── tf_sanity_checker.py
```

### Done 标准
- 可一键切换定位模式
- Nav2 与 nvblox 无需改主配置即可跟随新位姿源工作

## 4.6 `manipulation_bridge/`
### 角色
把 workcell 任务翻译为智元 VLA/操作执行请求；若真实接口未完成，必须提供 mock executor。

### 目录结构
```text
src/manipulation_bridge/
├── package.xml
├── setup.py
├── launch/
│   ├── manipulation_bridge.launch.py
│   └── manipulation_mock.launch.py
├── config/
│   ├── manipulation_bridge.yaml
│   ├── workcell_task_mappings.yaml
│   └── observation_topics.yaml
├── manipulation_bridge/
│   ├── bridge_node.py
│   ├── task_adapter.py
│   ├── observation_builder.py
│   ├── result_parser.py
│   └── mock_executor.py
└── action/
    └── ExecuteManipulation.action
```

### Done 标准
- mission_manager 可通过 action 调起操作
- 支持真实执行器或 mock 执行器二选一
- 可对 pick/place/press_button 至少三类技能统一返回结果

## 4.7 `mission_manager/`
### 角色
全任务总控。负责串联导航、操作、电梯、楼层切换和恢复逻辑。

### 目录结构
```text
src/mission_manager/
├── package.xml
├── setup.py
├── launch/
│   └── mission_manager.launch.py
├── config/
│   ├── mission_manager.yaml
│   ├── state_machine.yaml
│   └── retry_policy.yaml
├── mission_manager/
│   ├── manager_node.py
│   ├── task_loader.py
│   ├── state_machine.py
│   ├── nav_client.py
│   ├── manipulation_client.py
│   ├── elevator_client.py
│   ├── recovery_policy.py
│   └── event_logger.py
├── srv/
│   ├── SubmitMission.srv
│   └── CancelMission.srv
└── msg/
    └── MissionStatus.msg
```

### 状态机至少支持
- `IDLE`
- `LOAD_TASK`
- `NAV_TO_SOURCE_APPROACH`
- `ALIGN_SOURCE`
- `EXECUTE_SOURCE_MANIP`
- `NAV_TO_ELEVATOR`
- `WAIT_ELEVATOR`
- `ENTER_ELEVATOR`
- `SWITCH_FLOOR_CONTEXT`
- `EXIT_ELEVATOR`
- `NAV_TO_TARGET_APPROACH`
- `ALIGN_TARGET`
- `EXECUTE_TARGET_MANIP`
- `COMPLETE`
- `FAILED`
- `CANCELLED`

## 4.8 `elevator_executor/`
### 角色
把“跨楼层迁移”从普通导航中剥离出来，单独作为任务执行器管理。

### 目录结构
```text
src/elevator_executor/
├── package.xml
├── setup.py
├── launch/
│   └── elevator_executor.launch.py
├── config/
│   ├── elevator_map.yaml
│   ├── elevator_behavior.yaml
│   └── elevator_mock.yaml
├── elevator_executor/
│   ├── executor_node.py
│   ├── elevator_state.py
│   ├── door_monitor.py
│   ├── floor_switcher.py
│   └── mock_elevator_backend.py
├── action/
│   └── ExecuteElevatorTransit.action
└── srv/
    └── SwitchFloorContext.srv
```

### Done 标准
- 电梯流程能单独被调用
- 任务失败可明确分为等待失败、入梯失败、出梯失败、上下文切换失败

## 4.9 `evaluation_tools/`
### 角色
负责日志、录包、任务评分与结果导出。

### 目录结构
```text
src/evaluation_tools/
├── package.xml
├── setup.py
├── launch/
│   └── evaluation.launch.py
├── config/
│   ├── success_criteria.yaml
│   ├── logging.yaml
│   └── metrics.yaml
└── evaluation_tools/
    ├── task_scorer.py
    ├── bag_recorder.py
    ├── mission_reporter.py
    └── event_exporter.py
```

---

# 5. 脚本级实施细则

必须实现以下脚本：
- `inspect_robot_asset.py`
- `inspect_mansion_asset.py`
- `inspect_vla_assets.py`
- `convert_mansion_to_usd.sh`
- `embed_workcells_into_mansion.py`
- `build_all.sh`
- `source_all.sh`
- `run_sim.sh`
- `run_nav.sh`
- `run_perception.sh`
- `run_localization.sh`
- `run_manipulation.sh`
- `run_mission.sh`
- `run_full_stack.sh`
- `record_bag.sh`

其中 `run_full_stack.sh` 必须按顺序启动：
1. sim
2. localization
3. nav
4. perception
5. manipulation
6. elevator
7. mission

---

# 6. 接口级实施细则
必须统一使用以下主 topic：
- `/clock`
- `/tf`
- `/tf_static`
- `/odom`
- `/robot_pose`
- `/imu/data`
- `/points_raw`
- `/camera/depth/image_rect_raw`
- `/camera/depth/camera_info`
- `/stereo/left/image_raw`
- `/stereo/right/image_raw`
- `/cmd_vel`
- `/mission_status`

必须至少有这些 action：
- `/navigate_to_pose`
- `/navigate_through_poses`
- `/execute_manipulation`
- `/execute_elevator_transit`

必须至少有这些 service：
- `/submit_mission`
- `/cancel_mission`
- `/switch_floor_context`

必须至少有这些 frame：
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

---

# 7. 任务与 workcell 数据规范
## workcell 模板定义
放入：`assets/workcells/<template_name>/metadata.yaml`

## mission task 定义
放入：`assets/tasks/mission_tasks/*.yaml`

## 楼层映射定义
放入：`assets/tasks/floor_maps/floor_contexts.yaml`

---

# 8. 每阶段必须创建/修改的文件清单
## Phase 0
- `scripts/inspect_robot_asset.py`
- `scripts/inspect_mansion_asset.py`
- `scripts/inspect_vla_assets.py`
- `docs/01_asset_audit_robot.md`
- `docs/02_asset_audit_scene.md`
- `docs/03_workcell_integration_spec.md`

## Phase 1
- `src/sim_bringup/...`
- `scripts/convert_mansion_to_usd.sh`
- `scripts/embed_workcells_into_mansion.py`
- `assets/metadata/workcell_registry.yaml`

## Phase 2
- `src/nav_bringup/launch/nav_minimal.launch.py`
- `src/nav_bringup/config/nav2_common.yaml`
- `src/nav_bringup/config/planner_server.yaml`
- `src/nav_bringup/config/controller_server.yaml`

## Phase 3
- `src/nav_bringup/config/collision_monitor.yaml`
- `src/nav_bringup/behavior_trees/navigate_to_pose_project.xml`

## Phase 4
- `src/perception_bringup/launch/nvblox.launch.py`
- `src/perception_bringup/config/nvblox.yaml`

## Phase 5
- `src/localization_bringup/launch/fast_livo2.launch.py`
- `src/localization_bringup/config/fast_livo2.yaml`
- `src/localization_bringup/config/remap_rules.yaml`

## Phase 6
- `src/manipulation_bridge/action/ExecuteManipulation.action`
- `src/manipulation_bridge/manipulation_bridge/mock_executor.py`
- `src/manipulation_bridge/config/workcell_task_mappings.yaml`

## Phase 7
- `src/mission_manager/srv/SubmitMission.srv`
- `src/mission_manager/msg/MissionStatus.msg`
- `src/elevator_executor/action/ExecuteElevatorTransit.action`

## Phase 8
- `docs/10_interfaces.md`
- `docs/12_build_and_runbook.md`
- `docs/13_tuning_guide.md`
- `docs/14_acceptance_plan.md`
- `docs/15_failure_diagnosis.md`
- `scripts/run_full_stack.sh`
- `scripts/record_bag.sh`

---

# 9. 验收与失败排查要求
每个阶段文档都必须包含：
1. Preconditions
2. Inputs
3. Commands to Run
4. Topics/Actions/Services Expected
5. Visual Checks
6. Success Criteria
7. Known Risks
8. Rollback

全局排查优先级：
1. 资产是否加载正确
2. frame 是否统一
3. `/clock` / `use_sim_time` 是否一致
4. 传感器 topic 是否存在
5. `/cmd_vel` 是否有效
6. Nav2 最小闭环是否成立
7. nvblox 是否污染 costmap
8. FAST-LIVO2 是否输出稳定 pose
9. manipulation_bridge 是否拿到正确观测
10. mission_manager 是否卡状态机

---

# 10. 最终执行要求（给 Codex）
1. 不允许把智元 VLA 场景整体并列到 MANSION 之外。
2. 必须先做资产审计，再做任何大规模 launch 编排。
3. 每个包先建目录和空文件，再逐步填逻辑，保证结构稳定。
4. 每个阶段提交时都必须列出：
   - Added files
   - Changed files
   - Run commands
   - Verification commands
   - Known issues
   - Next-stage risks
5. 所有降级路径必须可用：
   - temporary localization
   - mock manipulation executor
   - mock elevator backend
6. 最终交付必须是成熟项目，不是 demo。
