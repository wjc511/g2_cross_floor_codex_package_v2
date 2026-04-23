# 接口定义总表（topics / actions / services / frames / params）
## G2_omnipicker 跨楼层移动操作统一项目

> 本文档是项目级接口规范总表，用于约束整个系统的通信接口、坐标系、参数命名和模块边界。

---

# 1. 总原则
## 1.1 接口设计原则
1. 统一世界，统一命名，统一出口。
2. 内部可 remap，外部统一对项目暴露标准接口。
3. 所有跨包通信必须优先使用标准 topic / action / service，而不是 Python 直接 import 调用。
4. 定位源、障碍图源、操作执行器必须可替换，因此必须通过统一接口抽象。
5. 任何第三方接口都不得直接暴露给 mission_manager，必须经过项目桥接层标准化。

## 1.2 接口分层
1. 仿真基础接口：clock / tf / sensor / cmd_vel
2. 定位与导航接口：odom / pose / costmap / nav actions
3. 操作接口：execute_manipulation
4. 电梯与跨层接口：execute_elevator_transit / switch_floor_context
5. 任务接口：submit_mission / cancel_mission / mission_status

---

# 2. Topic 总表
## 2.1 Topic 命名规则
- 所有项目级 topic 必须以 `/` 开头。
- 不允许不同模式下改 topic 名称，只允许改背后 producer。
- `temporary localization` 和 `fast_livo2 localization` 必须输出到统一 topic。
- `mock manipulation` 和 `real manipulation` 必须输出统一结果接口。

## 2.2 仿真基础 Topic
| Topic | 类型 | Producer | Consumer | 必选 | Phase | 说明 |
|---|---|---|---|---|---|---|
| `/clock` | `rosgraph_msgs/msg/Clock` | `sim_bringup` | 全系统 | 是 | 1+ | 仿真时间基准 |
| `/tf` | `tf2_msgs/msg/TFMessage` | `robot_state_publisher` / localization / sim bridge | 全系统 | 是 | 1+ | 动态变换 |
| `/tf_static` | `tf2_msgs/msg/TFMessage` | `robot_state_publisher` / static tf publishers | 全系统 | 是 | 1+ | 静态变换 |
| `/cmd_vel` | `geometry_msgs/msg/Twist` | `nav_bringup` | `sim_bringup` | 是 | 2+ | 底盘控制标准输出 |
| `/joint_states` | `sensor_msgs/msg/JointState` | `sim_bringup` 或驱动桥 | `robot_state_publisher`, RViz | 建议 | 1+ | articulation 发布 |
| `/robot_pose` | `geometry_msgs/msg/PoseStamped` 或桥接自 odom | `localization_bringup` | `perception_bringup`, `mission_manager`, debug | 是 | 2+ | 项目统一机器人位姿 |
| `/odom` | `nav_msgs/msg/Odometry` | `localization_bringup` | `nav_bringup`, `perception_bringup` | 是 | 2+ | 项目统一里程计输出 |
| `/sim/world_state` | 自定义或 `std_msgs/msg/String` + JSON | `sim_bringup` | `mission_manager`, `elevator_executor` | 可选 | 6+ | 场景状态摘要 |

## 2.3 传感器 Topic
| Topic | 类型 | Producer | Consumer | 必选 | Phase | 说明 |
|---|---|---|---|---|---|---|
| `/points_raw` | `sensor_msgs/msg/PointCloud2` | `sim_bringup` | `perception_bringup`, `localization_bringup` | 是 | 1+ | 3D LiDAR 主点云输入 |
| `/imu/data` | `sensor_msgs/msg/Imu` | `sim_bringup` | `localization_bringup` | 是 | 1+ | IMU 主输入 |
| `/camera/depth/image_rect_raw` | `sensor_msgs/msg/Image` | `sim_bringup` | `perception_bringup`, `manipulation_bridge` | 是 | 1+ | 深度图主输入 |
| `/camera/depth/camera_info` | `sensor_msgs/msg/CameraInfo` | `sim_bringup` | `perception_bringup`, `manipulation_bridge` | 是 | 1+ | 深度相机内参 |
| `/camera/rgb/image_raw` | `sensor_msgs/msg/Image` | `sim_bringup` | `manipulation_bridge` | 建议 | 1+ | RGB 主视角 |
| `/camera/rgb/camera_info` | `sensor_msgs/msg/CameraInfo` | `sim_bringup` | `manipulation_bridge` | 建议 | 1+ | RGB 内参 |
| `/stereo/left/image_raw` | `sensor_msgs/msg/Image` | `sim_bringup` | `manipulation_bridge` | 可选 | 1+ | 双目左相机 |
| `/stereo/right/image_raw` | `sensor_msgs/msg/Image` | `sim_bringup` | `manipulation_bridge` | 可选 | 1+ | 双目右相机 |
| `/stereo/left/camera_info` | `sensor_msgs/msg/CameraInfo` | `sim_bringup` | `manipulation_bridge` | 可选 | 1+ | 双目左内参 |
| `/stereo/right/camera_info` | `sensor_msgs/msg/CameraInfo` | `sim_bringup` | `manipulation_bridge` | 可选 | 1+ | 双目右内参 |
| `/manipulation/ee_rgb/image_raw` | `sensor_msgs/msg/Image` | `sim_bringup` | `manipulation_bridge` | 可选 | 6+ | 末端相机 |
| `/manipulation/ee_depth/image_raw` | `sensor_msgs/msg/Image` | `sim_bringup` | `manipulation_bridge` | 可选 | 6+ | 末端深度 |

## 2.4 导航与感知 Topic
| Topic | 类型 | Producer | Consumer | 必选 | Phase | 说明 |
|---|---|---|---|---|---|---|
| `/plan` | `nav_msgs/msg/Path` | `nav_bringup` planner | RViz / debug | 建议 | 2+ | 全局路径 |
| `/local_plan` | `nav_msgs/msg/Path` | `nav_bringup` controller | RViz / debug | 建议 | 2+ | 局部轨迹 |
| `/global_costmap/costmap` | `nav2_msgs/msg/Costmap` 或插件内部 | `nav_bringup` | RViz / debug | 建议 | 2+ | 全局代价地图 |
| `/local_costmap/costmap` | `nav2_msgs/msg/Costmap` 或插件内部 | `nav_bringup` | RViz / debug | 建议 | 2+ | 局部代价地图 |
| `/local_costmap/footprint` | `geometry_msgs/msg/PolygonStamped` | `nav_bringup` | RViz / debug | 建议 | 2+ | 当前 footprint |
| `/collision_monitor/state` | `std_msgs/msg/String` 或自定义 | `nav_bringup` | `mission_manager`, debug | 建议 | 3+ | 安全层状态 |
| `/nvblox_node/costmap` | 依实际实现 | `perception_bringup` | `nav_bringup` | 可选 | 4+ | nvblox 增强 costmap |
| `/perception/status` | `std_msgs/msg/String` 或自定义 | `perception_bringup` | `mission_manager` | 建议 | 4+ | 感知子系统状态 |

## 2.5 操作与任务 Topic
| Topic | 类型 | Producer | Consumer | 必选 | Phase | 说明 |
|---|---|---|---|---|---|---|
| `/manipulation_bridge/status` | `std_msgs/msg/String` 或自定义 | `manipulation_bridge` | `mission_manager` | 建议 | 6+ | 操作桥状态 |
| `/mission_status` | `mission_manager/msg/MissionStatus` | `mission_manager` | RViz / debug / evaluation | 是 | 7+ | 统一任务状态 |
| `/mission_events` | `std_msgs/msg/String` 或自定义 | `mission_manager` | `evaluation_tools` | 建议 | 7+ | 事件流 |
| `/elevator_executor/status` | `std_msgs/msg/String` 或自定义 | `elevator_executor` | `mission_manager` | 建议 | 7+ | 电梯执行器状态 |
| `/evaluation/metrics` | `std_msgs/msg/String` 或自定义 | `evaluation_tools` | 记录/可视化 | 可选 | 8+ | 评估输出 |

---

# 3. Action 总表
## 3.1 标准导航 Action
| Action 名称 | 类型 | Server | Client | 必选 | Phase | 说明 |
|---|---|---|---|---|---|---|
| `/navigate_to_pose` | `nav2_msgs/action/NavigateToPose` | `nav_bringup` | `mission_manager`, `elevator_executor`, 手工测试 | 是 | 2+ | 单目标导航 |
| `/navigate_through_poses` | `nav2_msgs/action/NavigateThroughPoses` | `nav_bringup` | `mission_manager` | 建议 | 2+ | 多中间点导航 |

## 3.2 操作 Action
| Action 名称 | 类型 | Server | Client | 必选 | Phase | 说明 |
|---|---|---|---|---|---|---|
| `/execute_manipulation` | `manipulation_bridge/action/ExecuteManipulation` | `manipulation_bridge` | `mission_manager` | 是 | 6+ | 执行 workcell 操作任务 |

### `ExecuteManipulation.action`
```text
string task_id
string workcell_id
string skill_type
string object_id
string task_config_yaml
---
bool success
string result_code
string message
float32 confidence
---
string state
```

### `skill_type` 约定值
- `pick_object`
- `place_object`
- `press_button`
- `open_drawer`
- `close_drawer`
- `custom_skill`

### `result_code` 约定值
- `SUCCESS`
- `FAILED_TIMEOUT`
- `FAILED_NO_OBSERVATION`
- `FAILED_GRASP`
- `FAILED_PLACE`
- `FAILED_BUTTON_NOT_PRESSED`
- `FAILED_SKILL_NOT_SUPPORTED`
- `FAILED_EXECUTOR_UNAVAILABLE`

## 3.3 电梯 Action
| Action 名称 | 类型 | Server | Client | 必选 | Phase | 说明 |
|---|---|---|---|---|---|---|
| `/execute_elevator_transit` | `elevator_executor/action/ExecuteElevatorTransit` | `elevator_executor` | `mission_manager` | 是 | 7+ | 跨楼层电梯迁移 |

### `ExecuteElevatorTransit.action`
```text
string elevator_id
string source_floor
string target_floor
string wait_pose_id
string inside_pose_id
string exit_pose_id
---
bool success
string result_code
string message
---
string state
```

### `result_code` 约定值
- `SUCCESS`
- `FAILED_WAIT_TIMEOUT`
- `FAILED_ENTER_ELEVATOR`
- `FAILED_SWITCH_FLOOR_CONTEXT`
- `FAILED_EXIT_ELEVATOR`
- `FAILED_ELEVATOR_UNAVAILABLE`

---

# 4. Service 总表
## 4.1 核心 Service
| Service 名称 | 类型 | Server | Client | 必选 | Phase | 说明 |
|---|---|---|---|---|---|---|
| `/submit_mission` | `mission_manager/srv/SubmitMission` | `mission_manager` | CLI / UI / test tools | 是 | 7+ | 提交任务 |
| `/cancel_mission` | `mission_manager/srv/CancelMission` | `mission_manager` | CLI / UI / test tools | 是 | 7+ | 取消任务 |
| `/switch_floor_context` | `elevator_executor/srv/SwitchFloorContext` | `elevator_executor` 或 `mission_manager` | `elevator_executor` / `mission_manager` | 是 | 7+ | 切换楼层上下文 |
| `/reload_workcell_layout` | 自定义 | `sim_bringup` | tools / debug | 可选 | 1+ | 重新加载 workcell 布局 |
| `/set_localization_mode` | 自定义 | `localization_bringup` | tools / debug | 可选 | 5+ | 切换定位模式 |
| `/set_manipulation_mode` | 自定义 | `manipulation_bridge` | tools / debug | 可选 | 6+ | 切换 mock / real_vla |

### `SubmitMission.srv`
```text
string mission_yaml
---
bool accepted
string mission_id
string message
```

### `CancelMission.srv`
```text
string mission_id
---
bool success
string message
```

### `SwitchFloorContext.srv`
```text
string source_floor
string target_floor
string elevator_id
---
bool success
string message
```

---

# 5. Message 总表
| Message 名称 | 用途 | Producer | Consumer | 必选 | Phase |
|---|---|---|---|---|---|
| `mission_manager/msg/MissionStatus` | 当前任务状态摘要 | `mission_manager` | tools / evaluation / UI | 是 | 7+ |
| 可选 `elevator_executor/msg/ElevatorStatus` | 电梯状态摘要 | `elevator_executor` | `mission_manager`, evaluation | 可选 | 7+ |
| 可选 `manipulation_bridge/msg/ManipulationStatus` | 操作子系统状态摘要 | `manipulation_bridge` | `mission_manager` | 可选 | 6+ |

### `MissionStatus.msg`
```text
string mission_id
string state
string active_subtask
bool success
string error_code
string message
```

---

# 6. Frame 总表
## 6.1 主 Frame 表
| Frame 名称 | 父节点 | 类型 | 必选 | Producer | Consumer | 说明 |
|---|---|---|---|---|---|---|
| `map` | 无 | 全局固定 | 是 | localization / mission context | 全系统 | 全局世界坐标 |
| `odom` | `map` | 漂移连续 | 是 | localization_bringup | nav/perception | 里程计层 |
| `base_link` | `odom` | 机器人主体 | 是 | localization_bringup / robot_state_publisher | 全系统 | 机器人主体 frame |
| `base_footprint` | `base_link` | 平面投影 | 建议 | robot_description | nav | 2D footprint 参考 |
| `imu_link` | `base_link` | 传感器 | 是 | robot_description | localization | IMU frame |
| `lidar_link` | `base_link` | 传感器 | 是 | robot_description | localization/perception | LiDAR frame |
| `depth_camera_link` | `base_link` 或 mast link | 传感器 | 是 | robot_description | perception/manipulation | 深度相机 frame |
| `stereo_left_link` | 机器人相机支架 | 传感器 | 可选 | robot_description | manipulation | 双目左 |
| `stereo_right_link` | 同上 | 传感器 | 可选 | robot_description | manipulation | 双目右 |
| `left_arm_base_link` | `base_link` | 机械臂 | 是 | robot_description | manipulation | 左臂基座 |
| `right_arm_base_link` | `base_link` | 机械臂 | 是 | robot_description | manipulation | 右臂基座 |
| `left_ee_link` | 左臂末端链 | 机械臂 | 是 | robot_description | manipulation | 左末端 |
| `right_ee_link` | 右臂末端链 | 机械臂 | 是 | robot_description | manipulation | 右末端 |

### 强约束
- `map -> odom` 只能有一个有效 producer
- `odom -> base_link` 只能有一个有效 producer
- workcell 不发布独立 tf 树

---

# 7. Params 总表
## 7.1 全局 Launch 参数
| 参数名 | 类型 | 默认值建议 | 必选 | 所属模块 | 说明 |
|---|---|---|---|---|---|
| `use_sim_time` | bool | `true` | 是 | 全局 | 使用仿真时间 |
| `robot_asset_path` | string | 项目配置 | 是 | sim_bringup | G2 资产路径 |
| `scene_usd_path` | string | 项目配置 | 是 | sim_bringup | MANSION USD 路径 |
| `workcell_layout_path` | string | 项目配置 | 是 | sim_bringup | workcell 布局配置 |
| `headless` | bool | `false` | 建议 | sim_bringup | Isaac Sim 是否无头 |
| `planner_type` | string | `smac_hybrid` | 是 | nav_bringup | 规划器选择 |
| `controller_type` | string | `mppi` | 是 | nav_bringup | 控制器选择 |
| `enable_collision_monitor` | bool | `true` | 是 | nav_bringup | 安全层开关 |
| `enable_nvblox` | bool | `true` | 建议 | perception_bringup | nvblox 开关 |
| `localization_mode` | string | `temporary` | 是 | localization_bringup | 定位模式 |
| `enable_manipulation` | bool | `true` | 建议 | manipulation_bridge | 操作子系统开关 |
| `manipulation_mode` | string | `mock` | 是 | manipulation_bridge | `mock` / `real_vla` |
| `enable_mission` | bool | `true` | 建议 | mission_manager | 是否启用任务系统 |
| `record_bag` | bool | `false` | 可选 | evaluation_tools | 是否录包 |
| `rviz` | bool | `true` | 可选 | nav_bringup | 是否启动 RViz |

## 7.2 sim_bringup 参数
- `world.scene_usd_path`
- `world.robot_asset_path`
- `world.robot_spawn_pose`
- `world.robot_spawn_yaw_deg`
- `world.gravity`
- `world.physics_dt`
- `world.render_dt`
- `lidar.enabled`
- `lidar.topic`
- `imu.enabled`
- `depth.enabled`
- `stereo.enabled`

## 7.3 nav_bringup 参数
### 公共
- `frames.global`
- `frames.odom`
- `frames.base`
- `robot.footprint`
- `robot.radius`
- `transform_tolerance`

### planner
- `planner.plugin`
- `planner.allow_unknown`
- `planner.tolerance`
- `planner.minimum_turning_radius`
- `planner.angle_quantization_bins`
- `planner.downsample_costmap`

### controller
- `controller.plugin`
- `controller.motion_model`
- `controller.time_steps`
- `controller.model_dt`
- `controller.batch_size`
- `controller.vx_max`
- `controller.vx_min`
- `controller.wz_max`
- `controller.critics`

### collision monitor
- `collision_monitor.enabled`
- `collision_monitor.stop_polygon`
- `collision_monitor.slowdown_polygon`
- `collision_monitor.source_topic`

## 7.4 perception_bringup 参数
- `nvblox.enabled`
- `nvblox.depth_topic`
- `nvblox.camera_info_topic`
- `nvblox.pose_source`
- `nvblox.output_costmap_topic`
- `nvblox.voxel_size`
- `lidar_obstacle.topic`

## 7.5 localization_bringup 参数
- `localization.mode`
- `temporary.pose_source`
- `fast_livo2.lidar_topic`
- `fast_livo2.imu_topic`
- `fast_livo2.image_topic`
- `fast_livo2.publish_tf`
- `fast_livo2.output_odom_topic`
- `fast_livo2.base_frame`
- `fast_livo2.lidar_frame`
- `fast_livo2.imu_frame`

## 7.6 manipulation_bridge 参数
- `manipulation.mode`
- `manipulation.workcell_mapping_file`
- `manipulation.observation_mode`
- `manipulation.timeout_sec`
- `manipulation.mock_success_rate`
- `manipulation.real_backend_name`

## 7.7 mission_manager 参数
- `mission.retry.max_nav_retries`
- `mission.retry.max_manip_retries`
- `mission.retry.max_elevator_retries`
- `mission.timeout.nav_sec`
- `mission.timeout.manip_sec`
- `mission.timeout.elevator_sec`
- `mission.default_floor_context_file`

---

# 8. 模式切换规则
## 8.1 定位模式切换
### `temporary`
- Producer：temporary localization
- 对外统一输出：`/odom`, `/robot_pose`, 主 tf 链

### `fast_livo2`
- Producer：FAST-LIVO2 bridge
- 对外统一输出：`/odom`, `/robot_pose`, 主 tf 链

### 强约束
切换模式后，以下接口名称不得变化：
- `/odom`
- `/robot_pose`
- `map -> odom -> base_link`

## 8.2 操作模式切换
### `mock`
- Producer：`mock_executor.py`
- 对外 action：`/execute_manipulation`

### `real_vla`
- Producer：真实 VLA bridge
- 对外 action：`/execute_manipulation`

### 强约束
切换模式后，以下接口不得变化：
- `/execute_manipulation`
- `ExecuteManipulation.action` 结构
- `result_code` 语义集合

---

# 9. 接口冲突处理规范
- 允许冲突的位置：`src/third_party/*` 内部
- 不允许冲突的位置：`mission_manager`、`nav_bringup`、`manipulation_bridge`、`localization_bringup` 对外接口、文档与验收脚本
- 冲突解决优先级：remap -> bridge node -> adapter/wrapper -> patch 第三方源码

---

# 10. 最终执行要求（给 Codex）
1. 所有包必须以本文定义的标准接口作为对外输出。
2. 第三方仓库内部接口不一致时，必须用 bridge / wrapper 统一，不得把上游命名扩散到整个项目。
3. 在实现任何包之前，先对照本文确定：topic、action、service、frame、params。
4. 所有后续文档都必须引用本文中的接口名，不得另起新名。
