# 阶段验收与排障树
## G2_omnipicker 跨楼层移动操作统一项目

> 本文件是项目级验收与排障规范。
>
> 任何阶段都必须先通过本阶段验收，再进入下一阶段。禁止跳阶段联调。

---

# 1. 总体验收原则
## 1.1 验收等级定义
- PASS
- PASS_WITH_LIMITATIONS
- FAIL_BLOCKING
- FAIL_ENVIRONMENTAL

## 1.2 排障原则
所有问题必须按以下优先级排查，不允许跳级：
1. 资产是否加载正确
2. frame 是否统一、TF 是否连续
3. /clock 与 use_sim_time 是否一致
4. 传感器 topic 是否存在且频率合理
5. /cmd_vel 是否输出并生效
6. 最小 Nav2 闭环是否成立
7. 感知增强是否污染 costmap
8. 定位源是否稳定
9. 操作桥是否获得正确观测
10. mission 状态机是否卡住

## 1.3 禁止的错误排障方式
- 一出问题就同时改 launch、改 topic、改 tf、改参数
- 在没有确认 TF 之前调 MPPI
- 在没有确认定位源之前调 nvblox
- 在没有确认导航到位之前调 VLA
- 在没有确认单层闭环之前调跨楼层任务

## 1.4 阶段验收统一模板
每个阶段必须按以下模板验收：
1. Preconditions
2. Inputs
3. Run Commands
4. Expected Topics / Actions / Services / Frames
5. Visual Checks
6. Functional Checks
7. Success Criteria
8. Failure Tree
9. Rollback Plan
10. Artifacts to Save

---

# 2. 全局快速排障树（总入口）

```text
系统运行失败
├── A. 世界/资产没有正确加载
├── B. ROS 2 基础通信失败
├── C. 定位失败
├── D. 导航失败
├── E. 感知增强失败
├── F. 操作执行失败
├── G. 电梯执行失败
└── H. mission 失败
```

详细细分：
- A1 G2 未出现或姿态异常
- A2 MANSION 未加载或尺度异常
- A3 workcell 未嵌入或位置错误
- A4 机器人/场景碰撞异常
- B1 /clock 不发布
- B2 /tf / /tf_static 缺失
- B3 传感器 topic 缺失
- B4 /cmd_vel 没有消费者或不生效
- C1 /odom 缺失
- C2 /robot_pose 缺失
- C3 map->odom->base_link 不连续
- C4 FAST-LIVO2 输出爆跳
- C5 temporary / fast_livo2 切换冲突
- D1 planner 不出路径
- D2 controller 不出 cmd_vel
- D3 costmap 不更新
- D4 robot 原地抖动或过冲
- D5 collision monitor 误触发或未触发
- E1 nvblox 不启动
- E2 nvblox 输出 costmap 为空
- E3 nvblox 污染 local/global costmap
- E4 depth/pose 不匹配
- F1 manipulation action 不可用
- F2 workcell 观测为空或错误
- F3 VLA 后端不可用
- F4 mock executor 行为异常
- F5 成功判据不正确
- G1 wait pose / inside pose / exit pose 错误
- G2 door state 不可用
- G3 无法入梯
- G4 无法切换楼层上下文
- G5 无法出梯
- H1 task schema 非法
- H2 状态机卡住
- H3 recovery policy 异常
- H4 cancel / timeout 无效
- H5 日志与评估未正确记录

---

# 3. Phase 0 验收：资产审计与工作站抽取
## 3.1 目标
确认：
- G2_omnipicker 资产结构清晰
- MANSION 资产结构清晰
- 智元 VLA 场景/任务已被拆解为 workcell 模板思路
- 可写出后续接入所需的元数据与工作站嵌入规范

## 3.2 Preconditions
- 本地路径存在
- 项目仓库已初始化

## 3.3 Run Commands
```bash
python3 scripts/inspect_robot_asset.py
python3 scripts/inspect_mansion_asset.py
python3 scripts/inspect_vla_assets.py
```

## 3.4 Expected Outputs
必须生成或更新：
- `docs/01_asset_audit_robot.md`
- `docs/02_asset_audit_scene.md`
- `docs/03_workcell_integration_spec.md`
- `assets/metadata/robot_asset_registry.yaml`
- `assets/metadata/scene_asset_registry.yaml`
- `assets/metadata/workcell_registry.yaml` 初稿

## 3.5 Success Criteria
### PASS
- 三份审计文档完整
- 能明确后续 Phase 1 所需资产来源与转换路径
- workcell 嵌入法已形成明确规范

### FAIL_BLOCKING
- 无法确定 G2 资产基本结构
- 无法确定 mansion 是否可转可用
- 无法抽取最小 workcell 模板

## 3.6 Failure Tree
### P0-F1：inspect_robot_asset.py 失败
排查：路径、权限、脚本格式识别。

### P0-F2：inspect_mansion_asset.py 失败
排查：目录是否为空、格式是否复杂、先输出文件格式统计。

### P0-F3：VLA 资产无法直接抽取
处理：先只保留概念级 workcell 模板，将真实 VLA 接口延后到 Phase 6。

## 3.7 Rollback Plan
- 不做 VLA 真实接入
- 先只保留 workcell 模板与 mock task 定义

---

# 4. Phase 1 验收：统一世界装配
## 4.1 目标
在 Isaac Sim 5.1 中形成一个统一世界：
- MANSION 为底座
- G2 为唯一机器人
- workcell 嵌入到 MANSION
- ROS 2 bridge 可正常工作

## 4.2 Run Commands
```bash
bash scripts/run_sim.sh
```

## 4.3 Expected Topics / Frames
必须存在：
- `/clock`
- `/tf`
- `/tf_static`
- `/points_raw`
- `/imu/data`
- `/camera/depth/image_rect_raw`
- `/cmd_vel` 订阅端准备就绪

## 4.4 Visual Checks
- MANSION 正常加载
- G2 正常出现在世界中
- workcell 正常出现在对应楼层/房间
- 机器人没有深陷地面或漂浮
- 传感器方向合理

## 4.5 Success Criteria
### PASS
- 世界完整加载
- 传感器 topic 正常
- tf 树完整
- `/clock` 稳定

### FAIL_BLOCKING
- MANSION 与 G2 无法同世界加载
- workcell 未嵌入或 pose 全错
- `/clock` 缺失
- tf 主链断裂

## 4.6 Failure Tree
- P1-F1：G2 没出现 / 姿态异常 -> 检查 robot_asset_path、spawn pose、asset format、articulation
- P1-F2：MANSION 未加载 / 尺度异常 -> 检查 scene_usd_path、USD 输出、scale、原点
- P1-F3：workcell 未出现 / 错位 -> 检查 workcell_layout、registry、嵌入脚本
- P1-F4：/clock 不发布 -> 检查 ROS bridge 与 use_sim_time
- P1-F5：tf 树断裂 -> 检查 robot_state_publisher、joint_states、static tf、传感器挂载

## 4.7 Rollback Plan
- 暂时只保留 1 个最小 workcell
- 暂时只保留 IMU + depth + lidar 最小传感器集

---

# 5. Phase 2 验收：单层最小导航闭环
## 5.1 目标
在单层环境中，用 temporary localization 跑通 Nav2 最小闭环。

## 5.2 Run Commands
```bash
bash scripts/run_localization.sh --mode temporary
bash scripts/run_nav.sh --mode minimal
ros2 action send_goal /navigate_to_pose nav2_msgs/action/NavigateToPose ...
```

## 5.3 Expected Topics / Actions
必须存在：
- `/odom`
- `/robot_pose`
- `/navigate_to_pose`
- `/global_costmap/*`
- `/local_costmap/*`
- `/cmd_vel`

## 5.4 Success Criteria
### PASS
- 单层目标可达
- `/cmd_vel` 正常
- 规划器与控制器正常工作

### FAIL_BLOCKING
- planner 无法出路径
- controller 无法输出速度
- `/odom` 缺失或明显跳变
- 机器人不动或反向运动

## 5.5 Failure Tree
- P2-F1：/odom 不存在 -> temporary localization 是否启动、topic 名是否一致
- P2-F2：planner 无路径 -> global frame、costmap、goal、footprint
- P2-F3：controller 不出 /cmd_vel -> local costmap、goal checker、controller server、remap
- P2-F4：机器人原地抖动 -> 模型朝向、footprint、/odom 稳定性、transform tolerance

## 5.6 Rollback Plan
- 暂时使用更保守的默认 controller 参数
- 暂时只在开阔区域测试

---

# 6. Phase 3 验收：单层增强导航（Smac + MPPI + Collision Monitor）
## 6.1 目标
将导航升级到正式主方案：Smac Hybrid-A*、MPPI、Collision Monitor。

## 6.2 Run Commands
```bash
bash scripts/run_nav.sh --mode full --planner smac_hybrid --controller mppi --collision-monitor on
```

## 6.3 Functional Checks
- 场景 1：90° 转角
- 场景 2：窄通道
- 场景 3：近障碍急停

## 6.4 Success Criteria
### PASS
- Hybrid-A* 稳定出路径
- MPPI 无明显振荡
- Collision Monitor 在需要时触发

### FAIL_BLOCKING
- planner 频繁失败
- MPPI 抖动严重
- collision monitor 完全不触发或一直误触发

## 6.5 Failure Tree
- P3-F1：Hybrid-A* 出路径慢或失败 -> turning radius、angle bins、costmap 分辨率、goal 贴边
- P3-F2：MPPI 振荡 -> motion model、critics、/odom、footprint
- P3-F3：Collision Monitor 误触发 -> polygon 过大、噪声、机器人自身点云

## 6.6 Rollback Plan
- 关闭 slowdown polygon，仅保留 stop polygon
- MPPI 先用低速 conservative 参数

---

# 7. Phase 4 验收：障碍图增强（nvblox）
## 7.1 目标
在保留 LiDAR obstacle layer 的基础上，引入 nvblox 增强近场与三维障碍表达。

## 7.2 Run Commands
```bash
bash scripts/run_perception.sh --enable-nvblox
```

## 7.3 Functional Checks
- 场景 1：低矮障碍
- 场景 2：近场临时障碍
- 场景 3：禁用 nvblox 回归

## 7.4 Success Criteria
### PASS
- nvblox 输出 costmap 可被 Nav2 使用
- 开启后障碍表达增强
- 关闭后系统仍可运行

### FAIL_BLOCKING
- nvblox 启动后 costmap 发散
- 开启 nvblox 后导航整体失效

## 7.5 Failure Tree
- P4-F1：nvblox 不启动 -> depth topic、camera_info、pose source、vendor 构建
- P4-F2：costmap 为空 -> depth 是否有值、pose 是否更新、voxel 参数
- P4-F3：开启后规划异常 -> nvblox 与 LiDAR 冲突、costmap 订阅错误、时间不同步

## 7.6 Rollback Plan
- 关闭 nvblox，仅保留 LiDAR obstacle layer

---

# 8. Phase 5 验收：FAST-LIVO2 接入与定位替换
## 8.1 目标
将定位源从 temporary localization 切换到 FAST-LIVO2，且不破坏主导航链路。

## 8.2 Run Commands
```bash
bash scripts/run_localization.sh --mode fast_livo2
```

## 8.3 Functional Checks
1. `/odom` 是否持续发布
2. `/robot_pose` 是否持续发布
3. `map -> odom -> base_link` 是否连续
4. 导航是否仍能完成单层目标

## 8.4 Success Criteria
### PASS
- FAST-LIVO2 模式下导航成功率不低于 temporary
- pose 稳定，无明显爆跳

### FAIL_BLOCKING
- 切换后 tf 冲突
- pose 频繁跳变
- Nav2 直接失效

## 8.5 Failure Tree
- P5-F1：FAST-LIVO2 启动失败 -> LiDAR、IMU、image、参数文件、ROS2 构建
- P5-F2：/odom 有但不稳定 -> 时间同步、外参、frame、传感器频率
- P5-F3：tf 冲突 -> temporary localization 是否仍在发布、publish_tf 重复、pose_bridge 重复桥接

## 8.6 Rollback Plan
- 切回 `temporary` 模式
- 保留 FAST-LIVO2 独立验证 launch，不直接接主链路

---

# 9. Phase 6 验收：操作执行接入
## 9.1 目标
通过 manipulation_bridge 在 workcell 上执行操作任务；允许 mock 或 real_vla 两种模式。

## 9.2 Run Commands
```bash
bash scripts/run_manipulation.sh --mode mock
```
或
```bash
bash scripts/run_manipulation.sh --mode real_vla
```

## 9.3 Functional Checks
- source_pick_station 上的 `pick_object`
- target_place_station 上的 `place_object`
- elevator_panel_station 上的 `press_button`

## 9.4 Success Criteria
### PASS
- `/execute_manipulation` action 可用
- workcell task 可被执行
- 正确返回 success/failure/result_code

### PASS_WITH_LIMITATIONS
- 仅 mock 模式可用，但真实接口未接通不阻塞 Phase 7（前提是 mock 语义正确）

### FAIL_BLOCKING
- 无法从 workcell 构造观测
- manipulation action 完全不可用

## 9.5 Failure Tree
- P6-F1：action server 不存在 -> launch 是否启动、action 是否构建、mode 参数
- P6-F2：观测为空 -> workcell 配置、RGB/Depth topic、相机 frame、对齐 pose
- P6-F3：real_vla 模式失败 -> 后端依赖、输入格式，必要时切回 mock

## 9.6 Rollback Plan
- 切回 mock executor
- 保留真实模式问题清单，后续单独修复

---

# 10. Phase 7 验收：跨楼层任务编排
## 10.1 目标
跑通完整任务链：source 操作 -> 去电梯 -> 乘电梯跨楼层 -> target 操作。

## 10.2 Run Commands
```bash
bash scripts/run_mission.sh --mission assets/tasks/mission_tasks/mission_cfmm_001.yaml
```

## 10.3 Functional Checks
1. mission submit
2. 导航到 source approach pose
3. source manipulation success
4. 导航到 elevator wait pose
5. execute elevator transit
6. 楼层上下文切换
7. 导航到 target approach pose
8. target manipulation success
9. mission complete

## 10.4 Success Criteria
### PASS
- 完整任务链闭合
- `mission_status` 正确流转
- 支持 cancel / timeout / retry

### PASS_WITH_LIMITATIONS
- 电梯后端是 mock，但状态机正确
- 操作是 mock，但任务编排正确

### FAIL_BLOCKING
- 状态机卡死
- 电梯阶段无法切换楼层上下文
- 任务结果无法归因

## 10.5 Failure Tree
- P7-F1：mission 提交失败 -> mission yaml、service、task_loader
- P7-F2：状态机卡住 -> 最后 state、executor 是否回结果、timeout/retry policy
- P7-F3：电梯阶段失败 -> wait/inside/exit pose、backend、switch_floor_context
- P7-F4：到 target floor 后导航失败 -> floor context、target workcell 是否属于当前楼层、旧楼层数据未切换

## 10.6 Rollback Plan
- 先用 mock elevator backend
- 先固定一条最短任务链，不做复杂恢复

---

# 11. Phase 8 验收：最终交付与回归
## 11.1 目标
形成项目级可交付物：一键启动、回归测试、文档完整、评估结果导出。

## 11.2 Run Commands
```bash
bash scripts/build_all.sh
bash scripts/source_all.sh
bash scripts/run_full_stack.sh
bash scripts/record_bag.sh
```

## 11.3 Final Acceptance Checklist
### 系统级
- [ ] 一键启动有效
- [ ] 统一 topic/action/service/frames 名称符合接口规范
- [ ] 所有 launch 参数齐全

### 文档级
- [ ] docs 体系完整
- [ ] runbook 可复现
- [ ] failure diagnosis 可指导排障

### 功能级
- [ ] 单层导航通过
- [ ] 增强导航通过
- [ ] nvblox 可开关
- [ ] FAST-LIVO2 可切换
- [ ] manipulation mock/real 至少一种稳定
- [ ] 跨楼层任务可跑通

## 11.4 Failure Tree
- P8-F1：一键启动失败 -> 子脚本顺序、source 环境、vendor 构建
- P8-F2：文档与代码不一致 -> 更新接口文档、runbook、known issues

## 11.5 Rollback Plan
- 拆回分阶段启动，逐一验证
- 先保证 runbook 正确，再优化 one-click

---

# 12. 全局失败归因表（简版）
| 现象 | 第一怀疑对象 | 第二怀疑对象 | 禁止先动的地方 |
|---|---|---|---|
| 世界加载异常 | 资产路径/格式 | spawn pose / scaling | Nav2 参数 |
| TF 异常 | robot_description / localization | static tf | MPPI |
| 机器人不动 | /cmd_vel 没消费者 | controller 未输出 | FAST-LIVO2 |
| 导航抖动 | odom 不稳 | footprint / MPPI critics | mission_manager |
| 开启 nvblox 后失效 | depth/pose 不匹配 | costmap 融合方式 | planner 本身 |
| 切 FAST-LIVO2 后失效 | tf 冲突 | 时间同步 / 外参 | BT |
| manipulation 失败 | observation 错误 | workcell 配置 | Nav2 |
| 跨层任务失败 | elevator config | floor context 切换 | MPPI |

---

# 13. 最后给 Codex 的执行规则
1. 每完成一个阶段，必须生成该阶段验收记录。
2. 每个 FAIL 必须归到本文件的 failure tree 节点之一。
3. 不能归因的问题，必须新增到 `16_known_issues.md`，并写出复现步骤。
4. 任何阶段未通过，不允许继续叠加新模块。
5. 验收文档不是可选项，是交付物的一部分。
