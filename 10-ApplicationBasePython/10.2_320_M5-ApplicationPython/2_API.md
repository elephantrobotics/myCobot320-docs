# MyCobot 320

[toc]

## Python API使用说明

API（Application Programming Interface）又称应用程序编程接口函数，是预先定义好的函数，使用以下函数接口时，请在一开始就导入我们的API库，输入如下代码，否则无法运行成功：

```python
# 示例
from pymycobot import MyCobot320

mc = MyCobot320('COM3', 115200)

# 获取所有关节当前的角度
angles = mc.get_angles()
print(angles)

# 将 1关节移动到 40，速度设置为 20
mc.send_angle(1, 40, 20)
```

### 1. 系统状态

#### 1.1 `get_system_version()`

- **功能:** 获取 Pico 固件版本号。
- **返回值:** `float` Pico 固件版本号。

#### 1.2 `get_atom_version()`

- **功能:** 获取末端 Atom 固件版本号。
- **返回值:** `float` Atom 固件版本号。

#### 1.3 `get_basic_version()`

- **功能:** 获取 M5 底座固件版本号。
- **返回值:** `float` 底座固件版本号。

#### 1.4 `get_reboot_count()`

- **功能:** 获取烧录固件以来的重启次数。
- **返回值:** `int` 重启次数。

### 2. 机器人整体运行状态

#### 2.1 `power_on()`

- **功能:** 机械臂上电并开启 Atom 通信。
- **返回值:** `1`- 上电完成

#### 2.2 `power_off()`

- **功能:** 机械臂掉电。
- **返回值:** `1`- 掉电完成

#### 2.3 `is_power_on()`

- **功能:** 判断机械臂是否上电。
- **返回值:**
  - `1`- 已上电
  - `0`- 未上电
  - `-1`- 错误

#### 2.4 `release_all_servos(data=None)`

- **功能:** 放松全部关节。
- **参数**：
  - `data(int | None)`（可选）: 关节放松方式，默认有阻尼，`1` 为无阻尼。
- **返回值:** `1`- 释放完成

#### 2.5 `is_controller_connected()`

- **功能:** 判断 Atom 通信是否连接。
- **返回值:**
  - `1`- 已连接
  - `0`- 未连接
  - `-1`- 错误

#### 2.6 `get_error_information()`

- **功能:** 获取机械臂的运动报错。
- **返回值:**
  - `0`- 无运动报错
  - `1`～`6`- 对应编号的关节超限
  - `16`～`19`- 触发碰撞保护
  - `32`- 运动学逆解无解
  - `33`～`34`- 直线运动无相邻解
  - `-1`- 读取失败

#### 2.7 `read_next_error()`

- **功能:** 读取各关节的通信和舵机状态。
- **返回值:**
  - `list` 六个关节的状态。
  - `0`- 无异常
  - `1`- 通信断开
  - `2`- 通信不稳定
  - `3`- 舵机异常

#### 2.8 `get_fresh_mode()`

- **功能:** 获取运动模式。
- **返回值:**
  - `0`- 插补模式
  - `1`- 刷新模式

#### 2.9 `set_fresh_mode(mode)`

- **功能:** 设置指令执行模式。
- **参数**：
  - `mode(int)`: `0` 按队列顺序执行，`1` 优先执行最新指令。
- **返回值:** `1`- 表示完成

#### 2.10 `get_robot_status()`

- **功能:** 获取机器人自检状态。
- **返回值:**
  - `list` 按关节排列的自检结果。每项为 `0`（无异常）或异常编号列表。

| 异常编号 | 含义 |
| ---: | --- |
| 0 | 通信异常 |
| 1 | 舵机型号错误 |
| 2 | 舵机固件版本过低 |
| 3 | P 参数异常 |
| 4 | D 参数异常 |
| 5 | I 参数异常 |
| 6 | 顺时针不灵敏区参数异常 |
| 7 | 逆时针不灵敏区参数异常 |
| 8 | 相位异常 |
| 9 | 返回延时异常 |
| 10 | 最小启动力异常 |
| 11 | 舵机异常 |

#### 2.11 `focus_all_servos()`

- **功能:** 上电全部舵机。
- **返回值:** `1`- 表示完成

#### 2.12 `set_vision_mode(flag)`

- **功能:** 设置视觉跟踪模式。开启后限制刷新模式下 `send_coords` 的姿态翻转。
- **参数**：
  - `flag(int)`: `0` 关闭，`1` 开启。
- **返回值:** `1`- 表示完成

### 3. MDI运行与操作

#### 3.1 `get_angles()`

- **功能:** 获取各关节当前角度。
- **返回值:** `list` 六个关节的角度，单位为度。

#### 3.2 `send_angle(id, degree, speed)`

- **功能:** 向指定关节发送目标角度。
- **参数**：
  - `id(int)`: 关节 ID，范围 1 - 6。
  - `degree(int | float)`: 目标角度，范围见下表。
  - `speed(int)`: 运动速度，范围 1 - 100。

  | 关节 | 范围 |
  | --- | --- |
  | J1、J5 | -168～168° |
  | J2 | -135～135° |
  | J3、J4 | -145～145° |
  | J6 | -180～180° |
- **返回值:** `1`- 表示完成

#### 3.3 `send_angles(angles, speed)`

- **功能:** 发送六个关节的目标角度。
- **参数**：
  - `angles(list)`: 六个关节的目标角度，单位为度。
  - `speed(int)`: 运动速度，范围 1 - 100。
- **返回值:** `1`- 表示完成

#### 3.4 `get_radians()`

- **功能:** 获取六个关节的当前弧度。
- **返回值:** `list` 按关节 1 - 6 排列的弧度值，保留三位小数。

#### 3.5 `send_radians(radians, speed)`

- **功能:** 发送六个关节的目标弧度。
- **参数**：
  - `radians(list)`: 按关节 1 - 6 排列的目标弧度。
  - `speed(int)`: 运动速度，范围 1 - 100。
- **返回值:** `1`- 表示完成

#### 3.6 `go_home()`

- **功能:** 以速度 10 将六个关节移至 0°。
- **返回值:** `1`- 表示完成

#### 3.7 `get_coords(angles=None)`

- **功能:** 获取基坐标系下的机械臂坐标。
- **参数**：
  - `angles(list | None)`（可选）: 六个关节的角度，默认读取当前坐标。
- **返回值:** `list` 坐标列表 [x, y, z, rx, ry, rz]，前三项单位为毫米，后三项单位为度。

#### 3.8 `send_coord(id, coord, speed)`

- **功能:** 发送指定坐标轴的目标值。
- **参数**：
  - `id(int)`: 坐标 ID，1 - 6 依次对应 x、y、z、rx、ry、rz。
  - `coord(int | float)`: 目标坐标值，范围见下表。
  - `speed(int)`: 运动速度，范围 1 - 100。

  | 坐标轴 | 范围 |
  | --- | --- |
  | x、y | -350～350 mm |
  | z | -41～523.9 mm |
  | rx、ry、rz | -180～180° |
- **返回值:** `1`- 表示完成

#### 3.9 `send_coords(coords, speed, mode=None)`

- **功能:** 发送整体坐标和姿态。
- **参数**：
  - `coords(list)`: 坐标列表 [x, y, z, rx, ry, rz]，前三项单位为毫米，后三项单位为度。
  - `speed(int)`: 运动速度，范围 1 - 100。
  - `mode(int | None)`: `0` 为非线性运动，`1` 为直线运动，默认 `None`。
- **返回值:** `1`- 表示完成

#### 3.10 `get_angles_plan()`

- **功能:** 获取各关节的规划角度。
- **返回值:** `list` 六个关节的规划角度，单位为度。

#### 3.11 `get_coords_plan()`

- **功能:** 获取基坐标系下的规划坐标。
- **返回值:** `list` 坐标列表 [x, y, z, rx, ry, rz]，前三项单位为毫米，后三项单位为度。

#### 3.12 `wait(t)`

- **功能:** 等待指定时间。
- **参数**：
  - `t(int | float)`: 等待秒数，须大于或等于 0。
- **返回值：** 当前机械臂实例

#### 3.13 `pause()`

- **功能:** 暂停机械臂运动。
- **返回值:**
  - `1`- 已停止
  - `0`- 未停止
  - `-1`- 错误

#### 3.14 `sync_send_angles(degrees, speed, timeout=15)`

- **功能:** 发送目标角度，等待到位或超时。
- **参数**：
  - `degrees(list)`: 六个关节的目标角度，单位为度。
  - `speed(int)`: 运动速度，范围 1 - 100。
  - `timeout(int | float)`: 等待时间，单位为秒，默认 15。
- **返回值:** `1`- 等待结束

#### 3.15 `sync_send_coords(coords, speed, mode=0, timeout=15)`

- **功能:** 发送目标坐标和姿态，等待到位或超时。
- **参数**：
  - `coords(list)`: 坐标列表 [x, y, z, rx, ry, rz]，前三项单位为毫米，后三项单位为度。
  - `speed(int)`: 运动速度，范围 1 - 100。
  - `mode(int)`: 运动方式，`0` 为非线性运动，`1` 为直线运动。
  - `timeout(int | float)`: 等待时间，单位为秒，默认 15。
- **返回值:** `1`- 等待结束

#### 3.16 `get_angles_coords()`

- **功能:** 获取当前关节角度和坐标。
- **返回值:** `list` 共 12 项：前 6 项为关节角度（度），随后为 `x、y、z`（毫米）和 `rx、ry、rz`（度）。

#### 3.17 `is_paused()`

- **功能:** 检查机械臂运动是否暂停。
- **返回值:**
  - `1`- 已暂停
  - `0`- 未暂停
  - `-1`- 错误

#### 3.18 `resume()`

- **功能:** 恢复机械臂运动。
- **返回值:** `1`- 表示完成

#### 3.19 `stop()`

- **功能:** 停止机械臂运动。
- **返回值:**
  - `1`- 已停止
  - `0`- 未停止
  - `-1`- 错误

#### 3.20 `is_in_position(data, id=0)`

- **功能:** 判断机械臂是否到达目标位置。
- **参数**：
  - `data(list)`: 六个关节的角度或六项坐标值。
  - `id(int)`: `0` 为角度（默认），`1` 为坐标。
- **返回值:**
  - `1`- 已到达
  - `0`- 未到达
  - `-1`- 错误

#### 3.21 `is_moving()`

- **功能:** 判断机械臂是否正在运动。
- **返回值:**
  - `1`- 运动中
  - `0`- 静止
  - `-1`- 错误

#### 3.22 `angles_to_coords(angles)`

- **功能:** 将关节角度转换为坐标。
- **参数**：
  - `angles(list)`: 六个关节的角度，单位为度。
- **返回值:** `list` 坐标列表 [x, y, z, rx, ry, rz]，前三项单位为毫米，后三项单位为度。

#### 3.23 `solve_inv_kinematics(target_coords, current_angles)`

- **功能:** 计算目标坐标对应的关节角度。
- **参数**：
  - `target_coords(list)`: 坐标列表 [x, y, z, rx, ry, rz]，前三项单位为毫米，后三项单位为度。
  - `current_angles(list)`: 六个关节的当前角度，单位为度。
- **返回值:**
  - `list` 求得的六个关节角度。
  - `str` 无解时返回 `No solution for conversion`。
  - `-1`- 读取失败

### 4. JOG运行与操作

#### 4.1 `jog_angle(joint_id, direction, speed)`

- **功能:** 点动指定关节。
- **参数**：
  - `joint_id(int)`: 关节 ID，范围 1 - 6。
  - `direction(int)`: `0` 为负方向，`1` 为正方向。
  - `speed(int)`: 运动速度，范围 1 - 100。
- **返回值:** `1`- 表示完成

#### 4.2 `jog_coord(coord_id, direction, speed)`

- **功能:** 沿指定坐标轴点动。
- **参数**：
  - `coord_id(int)`: 坐标 ID，范围 1 - 6。
  - `direction(int)`: `0` 为负方向，`1` 为正方向。
  - `speed(int)`: 运动速度，范围 1 - 100。
- **返回值:** `1`- 表示完成

#### 4.3 `jog_rpy(end_direction, direction, speed)`

- **功能:** 让末端绕基坐标系的固定轴转动。
- **参数**：
  - `end_direction(int)`: `1`～`3` 分别对应 Roll、Pitch、Yaw。
  - `direction(int)`: `0` 为反转，`1` 为正转。
  - `speed(int)`: 运动速度，范围 1 - 100。
- **返回值:** `1`- 表示完成

#### 4.4 `jog_increment_angle(joint_id, increment, speed)`

- **功能:** 按角度增量移动指定关节。
- **参数**：
  - `joint_id(int)`: 关节 ID，范围 1 - 6。
  - `increment(int | float)`: 角度增量，单位为度。
  - `speed(int)`: 运动速度，范围 1 - 100。
- **返回值:** `1`- 表示完成

#### 4.5 `jog_increment_coord(id, increment, speed)`

- **功能:** 按坐标增量沿指定轴移动。
- **参数**：
  - `id(int)`: 坐标 ID，范围 1 - 6。
  - `increment(int | float)`: 坐标增量。
  - `speed(int)`: 运动速度，范围 1 - 100。
- **返回值:** `1`- 表示完成

#### 4.6 `set_encoder(joint_id, encoder, speed)`

- **功能:** 设置指定关节的编码器目标值。
- **参数**：
  - `joint_id(int)`: 关节 ID，范围 1 - 6。
  - `encoder(int)`: 关节编码器值，范围 0 - 4096。
  - `speed(int)`: 运动速度，范围 1 - 100。

#### 4.7 `get_encoder(joint_id)`

- **功能:** 获取指定关节的编码器值。
- **参数**：
  - `joint_id(int)`: 关节 ID，范围 1 - 6。
- **返回值:** `int` 关节编码器值。

#### 4.8 `set_encoders(encoders, sp)`

- **功能:** 设置六个关节的编码器目标值。
- **参数**：
  - `encoders(list)`: 六个关节的编码器值，每项范围 0 - 4096。
  - `sp(int)`: 运动速度，范围 1 - 100。

#### 4.9 `get_encoders()`

- **功能:** 获取六个关节的编码器值。
- **返回值:** `list` 六个关节的编码器值。

### 5. 运行状态及设置

#### 5.1 `get_joint_min_angle(joint_id)`

- **功能:** 获取指定关节的最小运动角度。
- **参数**：
  - `joint_id(int)`: 关节 ID，范围 1 - 6。
- **返回值:** `float` 最小角度，单位为度。

#### 5.2 `get_joint_max_angle(joint_id)`

- **功能:** 获取指定关节的最大运动角度。
- **参数**：
  - `joint_id(int)`: 关节 ID，范围 1 - 6。
- **返回值:** `float` 最大角度，单位为度。

#### 5.3 `set_joint_min(id, angle)`

- **功能:** 设置指定关节的最小角度限制。
- **参数**：
  - `id(int)`: 关节 ID，范围 1 - 6。
  - `angle(int)`: 最小角度，单位为度，取值须在该关节的运动范围内。
- **返回值:** `1`- 表示完成

#### 5.4 `set_joint_max(id, angle)`

- **功能:** 设置指定关节的最大角度限制。
- **参数**：
  - `id(int)`: 关节 ID，范围 1 - 6。
  - `angle(int)`: 最大角度，单位为度，取值须在该关节的运动范围内。
- **返回值:** `1`- 表示完成

### 6. 关节电机控制

#### 6.1 `is_servo_enable(servo_id)`

- **功能:** 检查指定舵机的连接状态。
- **参数**：
  - `servo_id(int)`: 舵机 ID，范围 1 - 6。
- **返回值:**
  - `1`- 连接成功
  - `0`- 未连接
  - `-1`- 错误

#### 6.2 `is_all_servo_enable()`

- **功能:** 检查全部舵机的连接状态。
- **返回值:**
  - `1`- 全部连接
  - `0`- 连接不完整
  - `-1`- 错误

#### 6.3 `set_servo_calibration(servo_id)`

- **功能:** 将指定关节当前位置校准为角度零点，对应编码器值 2048。
- **参数**：
  - `servo_id(int)`: 舵机 ID，范围 1 - 6。
- **返回值:** `1`- 表示完成

#### 6.4 `release_servo(servo_id, mode=None)`

- **功能:** 放松指定舵机。
- **参数**：
  - `servo_id(int)`: 舵机 ID，范围 1 - 6。
  - `mode(int | None)`: 关节放松方式，默认有阻尼，`1` 为无阻尼。
- **返回值:**
  - `1`- 放松成功
  - `0`- 放松失败
  - `-1`- 错误

#### 6.5 `focus_servo(servo_id)`

- **功能:** 上电指定舵机。
- **参数**：
  - `servo_id(int)`: 舵机 ID，范围 1 - 6。
- **返回值:**
  - `1`- 上电成功
  - `0`- 上电失败
  - `-1`- 错误

#### 6.6 `set_servo_data(servo_id, data_id, value, mode=None)`

- **功能:** 设置舵机指定地址的数据。
- **参数**：
  - `servo_id(int)`: 舵机 ID，范围 1 - 7。
  - `data_id(int)`: 舵机数据地址。
  - `value(int)`: 参数值，范围 0 - 4096。
  - `mode(int | None)`: `None`（默认）或 `0` 为单字节，`1` 为双字节。
- **返回值:** `1`- 表示完成

#### 6.7 `get_servo_data(servo_id, data_id, mode=None)`

- **功能:** 读取舵机指定地址的数据。
- **参数**：
  - `servo_id(int)`: 舵机 ID，范围 1 - 7。
  - `data_id(int)`: 舵机数据地址。
  - `mode(int | None)`: `None`（默认）或 `0` 为单字节，`1` 为双字节。
- **返回值:**
  - `int` 读取成功时的参数值，范围 0 - 4096。
  - `-1`- 读取失败

#### 6.8 `joint_brake(joint_id)`

- **功能:** 让指定关节在运动中停止。速度越高，制动距离越长。
- **参数**：
  - `joint_id(int)`: 关节 ID，范围 1 - 6。
- **返回值:** `1`- 表示完成

### 7. 伺服状态值

#### 7.1 `get_servo_speeds()`

- **功能:** 获取各关节的运动速度。
- **返回值:** `list` 各关节的速度。

#### 7.2 `get_servo_currents()`

- **功能:** 获取各关节的电流。
- **返回值:** `list` 各关节的电流，范围 0 - 3250 mA。

#### 7.3 `get_servo_voltages()`

- **功能:** 获取各关节的电压。
- **返回值:** `list` 各关节的电压，小于 24 V。

#### 7.4 `get_servo_status()`

- **功能:** 获取各关节的舵机异常状态。
- **返回值:**
  - `list` 按关节排列的状态。每项为 `0`（无异常）或异常编号列表。

| 异常编号 | 含义 |
| --- | --- |
| 0 | 欠压或过压 |
| 1 | 磁编码异常 |
| 2 | 过温 |
| 3 | 过流 |
| 5 | 过载 |

#### 7.5 `get_servo_temps()`

- **功能:** 获取各关节的温度。
- **返回值:** `list` 各关节的温度，单位为摄氏度。

#### 7.6 `set_void_compensate(mode)`

- **功能:** 设置运动结束后的关节虚位补偿。
- **参数**：
  - `mode(int)`: `0` 关闭补偿，`1` 开启补偿。

### 8. 机械臂末端IO控制

#### 8.1 `set_color(r=0, g=0, b=0)`

- **功能:** 设置机械臂末端灯光颜色。
- **参数**：
  - `r(int)`: 红色分量，范围 0 - 255。
  - `g(int)`: 绿色分量，范围 0 - 255。
  - `b(int)`: 蓝色分量，范围 0 - 255。
- **返回值:** `1`- 表示完成

#### 8.2 `set_digital_output(pin_no, pin_signal)`

- **功能:** 设置 Atom 输出引脚的电平。
- **参数**：
  - `pin_no(int)`: 输出引脚，`23` 或 `33`。
  - `pin_signal(int)`: `0` 为低电平，`1` 为高电平。
- **返回值:** `1`- 表示完成

#### 8.3 `get_digital_input(pin_no)`

- **功能:** 读取 Atom 输入引脚的电平。
- **参数**：
  - `pin_no(int)`: 输入引脚，`19` 或 `22`。
- **返回值:**
  - `0`- 低电平
  - `1`- 高电平

### 9. 机械臂末端夹爪控制

#### 9.1 `set_gripper_state(flag, speed, _type_1=None)`

- **功能:** 按指定速度打开或关闭夹爪。
- **参数**：
  - `flag(int)`: `0` 打开，`1` 关闭。
  - `speed(int)`: 夹爪速度，范围 1 - 100。
  - `_type_1(int | None)`: `1` 自适应夹爪，`2` 五指灵巧手，`3` 平行夹爪，`4` 柔性夹爪。
- **返回值:** `1`- 表示完成

#### 9.2 `set_gripper_value(gripper_value, speed, gripper_type=None)`

- **功能:** 按指定速度将夹爪移至目标位置。
- **参数**：
  - `gripper_value(int)`: 目标位置，范围 0 - 100。
  - `speed(int)`: 夹爪速度，范围 1 - 100。
  - `gripper_type(int | None)`: `1` 自适应夹爪，`3` 平行夹爪，`4` 柔性夹爪。
- **返回值:** `1`- 表示完成

#### 9.3 `set_gripper_calibration()`

- **功能:** 将夹爪当前位置设为零位。
- **返回值:** `1`- 表示完成

#### 9.4 `init_electric_gripper()`

- **功能:** 初始化电动夹爪。连接或移除夹爪后需执行一次。
- **返回值:** `1`- 表示完成

#### 9.5 `set_electric_gripper(status)`

- **功能:** 打开或关闭电动夹爪。
- **参数**：
  - `status(int)`: `0` 打开，`1` 关闭。
- **返回值:** `1`- 表示完成

#### 9.6 `set_gripper_mode(mode)`

- **功能:** 设置夹爪通信模式。
- **参数**：
  - `mode(int)`: `0` 为透明传输，`1` 为端口模式。
- **返回值:** `1`- 表示完成

#### 9.7 `get_gripper_mode()`

- **功能:** 获取夹爪通信模式。
- **返回值:**
  - `0`- 透明传输
  - `1`- 端口模式

### 10. 设置底部IO输入/输出状态

#### 10.1 `set_basic_output(pin_no, pin_signal)`

- **功能:** 设置底座输出引脚的电平。
- **参数**：
  - `pin_no(int)`: 底座引脚编号，范围 1 - 6。
  - `pin_signal(int)`: `0` 为低电平，`1` 为高电平。
- **返回值:** `1`- 表示完成

#### 10.2 `get_basic_input(pin_no)`

- **功能:** 读取底座输入引脚的电平。
- **参数**：
  - `pin_no(int)`: 底座引脚编号，范围 1 - 6。
- **返回值:**
  - `0`- 低电平
  - `1`- 高电平

### 11. WLAN 设置

#### 11.1 `set_ssid_pwd(account, password)`

- **功能:** 设置 M5 的 Wi-Fi 网络和密码。
- **参数**：
  - `account(str)`: Wi-Fi 网络名称。
  - `password(str)`: Wi-Fi 密码。
- **返回值:** `1`- 表示完成

#### 11.2 `get_ssid_pwd()`

- **功能:** 获取 M5 的 Wi-Fi 网络名称和密码。
- **返回值:** `tuple` Wi-Fi 网络名称和密码 `(account, password)`。

#### 11.3 `set_server_port(port)`

- **功能:** 设置控制器的服务端连接端口。
- **参数**：
  - `port(int)`: 新的端口号。
- **返回值:** `1`- 表示完成

### 12. TOF

#### 12.1 `get_tof_distance()`

- **功能:** 读取外接 TOF 传感器测得的距离。
- **返回值:** `int` 检测距离，单位为毫米。

### 13. 坐标变换

#### 13.1 `set_tool_reference(coords)`

- **功能:** 设置工具坐标系。
- **参数**：
  - `coords(list)`: 坐标列表 [x, y, z, rx, ry, rz]，前三项单位为毫米，后三项单位为度。
- **返回值:** `1`- 表示完成

#### 13.2 `get_tool_reference()`

- **功能:** 获取工具坐标系。
- **返回值:** `list` 坐标列表 [x, y, z, rx, ry, rz]，前三项单位为毫米，后三项单位为度。

#### 13.3 `set_world_reference(coords)`

- **功能:** 设置世界坐标系。
- **参数**：
  - `coords(list)`: 坐标列表 [x, y, z, rx, ry, rz]，前三项单位为毫米，后三项单位为度。
- **返回值:** `1`- 表示完成

#### 13.4 `get_world_reference()`

- **功能:** 获取世界坐标系。
- **返回值:** `list` 坐标列表 [x, y, z, rx, ry, rz]，前三项单位为毫米，后三项单位为度。

#### 13.5 `set_reference_frame(rftype)`

- **功能:** 设置参考坐标系。
- **参数**：
  - `rftype(int)`: `0` 为基坐标系，`1` 为工具坐标系。
- **返回值:** `1`- 表示完成

#### 13.6 `get_reference_frame()`

- **功能:** 获取参考坐标系。
- **返回值:**
  - `0`- 基坐标系
  - `1`- 工具坐标系

#### 13.7 `set_movement_type(move_type)`

- **功能:** 设置运动方式。
- **参数**：
  - `move_type(int)`: `0` 为关节运动，`1` 为直线运动。
- **返回值:** `1`- 表示完成

#### 13.8 `get_movement_type()`

- **功能:** 获取运动方式。
- **返回值:**
  - `0`- 关节运动
  - `1`- 直线运动

#### 13.9 `set_end_type(end)`

- **功能:** 设置末端坐标系。
- **参数**：
  - `end(int)`: `0` 为法兰，`1` 为工具。
- **返回值:** `1`- 表示完成

#### 13.10 `get_end_type()`

- **功能:** 获取末端坐标系。
- **返回值:**
  - `0`- 法兰
  - `1`- 工具

### 14. 本地 GPIO

以下接口操作运行 Python 的主机 GPIO，运行环境须支持 `RPi.GPIO`。

#### 14.1 `gpio_init()`

- **功能:** 初始化本地 GPIO，设置 BCM 编号模式。
- **返回值:** `None`- 无返回值

#### 14.2 `gpio_output(pin, v)`

- **功能:** 设置本地 GPIO 输出电平。
- **参数**：
  - `pin(int)`: GPIO 引脚编号。
  - `v(int)`: `0` 为低电平，`1` 为高电平。
- **返回值:** `None`- 无返回值

### 15. utils（模块）

该模块支持一些帮助方法，使用之前在文件开头输入代码导入模块：

```python
from pymycobot import utils
```

#### 15.1 `utils.get_port_list()`

- **功能:** 获取当前可用的串口。
- **返回值:** `list` 串口号列表。

#### 15.2 `utils.detect_port_of_basic()`

- **功能:** 获取第一个检测到的 M5 Basic 串口。
- **返回值:**
  - `str` 检测到的串口号。
  - `None`- 未检测到串口

### 16. Pro 力控夹爪

#### 16.1 `set_pro_gripper(address, value, gripper_id=14)`

- **功能:** 按指令序号设置 Pro 力控夹爪参数。
- **参数**：
  - `address(int)`: 指令序号。
  - `value(int)`: 对应指令的参数值。
  - `gripper_id(int)`: 夹爪 ID，范围 1 - 254，默认 14。

  | 功能 | gripper_id | address | value|
  | ---- | ---- |---- |----- |
  | 设置夹爪ID | 14 | 3 | 1 ~ 254 |
  | 设置夹爪使能状态 | 14 | 10 | 0或者1, 0 - 掉使能; 1 - 上使能 |
  | 设置夹爪顺时针可运行误差 | 14 | 21 | 0 ~ 16 |
  | 设置夹爪逆时针可运行误差 | 14 | 23 | 0 ~ 16 |
  | 设置夹爪最小启动力 | 14 | 25 | 0 ~ 254 |
  | IO输出设置 | 14 | 29 | 0, 1, 16, 17 |
  | 设置IO张开角度 | 14 | 30 | 0 ~ 100 |
  | 设置IO闭合角度 | 14 | 31 | 0 ~ 100 |
  | 设置舵机虚位数值 | 14 | 41 | 0 ~ 100 |
  | 设置夹持电流 | 14 | 43 | 1 ~ 254 |
- **返回值:**
  - `0`- 失败
  - `1`- 成功

#### 16.2 `get_pro_gripper(address, gripper_id=14)`

- **功能:** 按指令序号读取 Pro 力控夹爪参数。
- **参数**：
  - `address(int)`: 指令序号。
  - `gripper_id(int)`: 夹爪 ID，范围 1 - 254，默认 14。

  | 功能 | gripper_id | address |
  | ---- | ---- |---- |
  | 读取固件主版本号 | 14 | 1 |
  | 读取固件次版本号 | 14 | 2 |
  | 读取夹爪ID | 14 | 4 |
  | 读取夹爪顺时针可运行误差 | 14 | 22 |
  | 读取夹爪逆时针可运行误差 | 14 | 24 |
  | 读取夹爪最小启动力 | 14 | 26 |
  | 读取IO张开角度 | 14 | 34 |
  | 读取IO闭合角度 | 14 | 35 |
  | 获取当前队列的数据量 | 14 | 40 |
  | 读取舵机虚位数值 | 14 | 42 |
  | 读取夹持电流 | 14 | 44 |
- **返回值:**
  - `-1`- 未读取到数据

  | 功能 | 返回值 |
  | ---- | ---- |
  | 读取固件主版本号 | 主版本号 |
  | 读取固件次版本号 | 次版本号 |
  | 读取夹爪ID | 1 ~ 254 |
  | 读取夹爪顺时针可运行误差 | 0 ~ 254 |
  | 读取夹爪逆时针可运行误差 | 0 ~ 254 |
  | 读取夹爪最小启动力 | 0 ~ 254 |
  | 读取IO张开角度 | 0 ~ 100 |
  | 读取IO闭合角度 | 0 ~ 100 |
  | 获取当前队列的数据量 | 返回当前绝对控制队列中的数据量 |
  | 读取舵机虚位数值 | 0 ~ 100 |
  | 读取夹持电流 | 1 ~ 254 |

#### 16.3 `set_pro_gripper_angle(gripper_angle, gripper_id=14)`

- **功能:** 设置力控夹爪角度。
- **参数**：
  - `gripper_angle(int)`: 夹爪角度，取值范围 0 - 100。
  - `gripper_id(int)`: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:**
  - `0`- 失败
  - `1`- 成功

#### 16.4 `get_pro_gripper_angle(gripper_id=14)`

- **功能:** 读取力控夹爪角度。
- **参数**：
  - `gripper_id(int)`（可选）: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:** `int` 夹爪角度，范围 0 - 100。

#### 16.5 `set_pro_gripper_open(gripper_id=14)`

- **功能:** 打开力控夹爪。
- **参数**：
  - `gripper_id(int)`（可选）: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:**
  - `0`- 失败
  - `1`- 成功

#### 16.6 `set_pro_gripper_close(gripper_id=14)`

- **功能:** 关闭力控夹爪。
- **参数**：
  - `gripper_id(int)`（可选）: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:**
  - `0`- 失败
  - `1`- 成功

#### 16.7 `set_pro_gripper_calibration(gripper_id=14)`

- **功能:** 设置力控夹爪零位。（首次使用需要先设置零位）。
- **参数**：
  - `gripper_id(int)`（可选）: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:**
  - `0`- 失败
  - `1`- 成功

#### 16.8 `get_pro_gripper_status(gripper_id=14)`

- **功能:** 读取力控夹爪夹持状态。
- **参数**：
  - `gripper_id(int)`（可选）: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:**
  - `0`- 正在运动
  - `1`- 已停止，未夹持物体
  - `2`- 已停止，已夹持物体
  - `3`- 夹持的物体掉落

#### 16.9 `set_pro_gripper_torque(torque_value, gripper_id=14)`

- **功能:** 设置力控夹爪扭矩。
- **参数**：
  - `torque_value(int)`: 扭矩值，取值范围 100 - 300。
  - `gripper_id(int)`: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:**
  - `0`- 失败
  - `1`- 成功

#### 16.10 `get_pro_gripper_torque(gripper_id=14)`

- **功能:** 读取力控夹爪扭矩。
- **参数**：
  - `gripper_id(int)`（可选）: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:** `int` 夹爪扭矩，范围 100 - 300。

#### 16.11 `set_pro_gripper_speed(speed, gripper_id=14)`

- **功能:** 设置力控夹爪速度。
- **参数**：
  - `speed(int)`: 夹爪运动速度，取值范围 1 - 100。
  - `gripper_id(int)`: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:**
  - `0`- 失败
  - `1`- 成功

#### 16.12 `get_pro_gripper_speed(gripper_id=14)`

- **功能:** 读取力控夹爪默认速度。
- **参数**：
  - `gripper_id(int)`（可选）: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:** `int` 夹爪默认运动速度，范围 1 - 100。

#### 16.13 `set_pro_gripper_abs_angle(gripper_angle, gripper_id=14)`

- **功能:** 设置力控夹爪绝对角度。
- **参数**：
  - `gripper_angle(int)`: 夹爪角度，取值范围 0 - 100。
  - `gripper_id(int)`: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:**
  - `0`- 失败
  - `1`- 成功

#### 16.14 `set_pro_gripper_pause(gripper_id=14)`

- **功能:** 暂停运动。
- **参数**：
  - `gripper_id(int)`（可选）: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:**
  - `0`- 失败
  - `1`- 成功

#### 16.15 `set_pro_gripper_resume(gripper_id=14)`

- **功能:** 运动恢复。
- **参数**：
  - `gripper_id(int)`（可选）: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:**
  - `0`- 失败
  - `1`- 成功

#### 16.16 `set_pro_gripper_stop(gripper_id=14)`

- **功能:** 停止运动。
- **参数**：
  - `gripper_id(int)`（可选）: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:**
  - `0`- 失败
  - `1`- 成功

### 17. myGripper H100 三指夹爪

#### 17.1 `get_hand_firmware_major_version(gripper_id=14)`

- **功能:** 读取夹爪固件主版本号。
- **参数**：
  - `gripper_id(int)`（可选）: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:** `float` 夹爪固件主版本号。

#### 17.2 `get_hand_firmware_minor_version(gripper_id=14)`

- **功能:** 读取夹爪固件次版本号。
- **参数**：
  - `gripper_id(int)`（可选）: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:** `int` 夹爪固件次版本号。

#### 17.3 `set_hand_gripper_id(id_value, gripper_id=14)`

- **功能:** 设置夹爪的 ID。
- **参数**：
  - `id_value(int)`: 新 ID，范围 1 - 254。
  - `gripper_id(int)`: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:**
  - `0`- 失败
  - `1`- 成功

#### 17.4 `get_hand_gripper_id(gripper_id=14)`

- **功能:** 获取夹爪的 ID。
- **参数**：
  - `gripper_id(int)`（可选）: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:** `int` 夹爪 ID。

#### 17.5 `set_hand_gripper_angle(joint_id, gripper_angle, gripper_id=14)`

- **功能:** 设置单个关节的角度。
- **参数**：
  - `joint_id(int)`: 夹爪关节 ID，范围 1 - 6。
  - `gripper_angle(int)`: 夹爪角度，范围 0 - 100。
  - `gripper_id(int)`: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:**
  - `0`- 失败
  - `1`- 成功

#### 17.6 `get_hand_gripper_angle(joint_id, gripper_id=14)`

- **功能:** 读取单个关节的角度。
- **参数**：
  - `joint_id(int)`: 夹爪关节 ID，范围 1 - 6。
  - `gripper_id(int)`: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:** `int` 指定关节的角度，范围 0 - 100。

#### 17.7 `set_hand_gripper_angles(gripper_angles, speed, gripper_id=14)`

- **功能:** 设置所有关节的角度。
- **参数**：
  - `gripper_angles(list)`: 含 6 个角度值，范围 0 - 100。
  - `speed(int)`: 夹爪速度，范围 1 - 100。
  - `gripper_id(int)`: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:**
  - `0`- 失败
  - `1`- 成功

#### 17.8 `get_hand_gripper_angles(gripper_id=14)`

- **功能:** 读取所有关节的角度。
- **参数**：
  - `gripper_id(int)`（可选）: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:** `list` 六个关节的角度，每项范围 0 - 100。

#### 17.9 `set_hand_gripper_torque(joint_id, torque_value, gripper_id=14)`

- **功能:** 设置某关节的力矩。
- **参数**：
  - `joint_id(int)`: 夹爪关节 ID，范围 1 - 6。
  - `torque_value(int)`: 夹爪关节力矩，范围 100 - 300。
  - `gripper_id(int)`: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:**
  - `0`- 失败
  - `1`- 成功

#### 17.10 `get_hand_gripper_torque(joint_id, gripper_id=14)`

- **功能:** 获取某关节的力矩。
- **参数**：
  - `joint_id(int)`: 夹爪关节 ID，范围 1 - 6。
  - `gripper_id(int)`: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:** `int` 指定关节的力矩，范围 100 - 300。

#### 17.11 `set_hand_gripper_calibrate(joint_id, gripper_id=14)`

- **功能:** 校准某个关节的零点位置。
- **参数**：
  - `joint_id(int)`: 夹爪关节 ID，范围 1 - 6。
  - `gripper_id(int)`: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:**
  - `0`- 失败
  - `1`- 成功

#### 17.12 `get_hand_gripper_status(gripper_id=14)`

- **功能:** 获取夹爪夹持状态。
- **参数**：
  - `gripper_id(int)`（可选）: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:**
  - `0`- 正在移动
  - `1`- 已停止，未夹持物体
  - `2`- 已停止，已夹持物体
  - `3`- 夹持的物体掉落

#### 17.13 `set_hand_gripper_enabled(flag, gripper_id=14)`

- **功能:** 设置夹爪的使能状态。
- **参数**：
  - `flag(int)`: 使能状态，取值 `0` 或 `1`。
  - `gripper_id(int)`: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:**
  - `0`- 失败
  - `1`- 成功

#### 17.14 `set_hand_gripper_speed(joint_id, speed, gripper_id=14)`

- **功能:** 设置某关节的移动速度。
- **参数**：
  - `joint_id(int)`: 夹爪关节 ID，范围 1 - 6。
  - `speed(int)`: 夹爪速度，范围 1 - 100。
  - `gripper_id(int)`: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:**
  - `0`- 失败
  - `1`- 成功

#### 17.15 `get_hand_gripper_default_speed(joint_id, gripper_id=14)`

- **功能:** 读取某关节的默认速度。
- **参数**：
  - `joint_id(int)`: 夹爪关节 ID，范围 1 - 6。
  - `gripper_id(int)`: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:** `int` 指定关节的默认速度，范围 1 - 100。

#### 17.16 `set_hand_gripper_p(joint_id, value, gripper_id=14)`

- **功能:** 设置某关节的 P 值。
- **参数**：
  - `joint_id(int)`: 夹爪关节 ID，范围 1 - 6。
  - `value(int)`: 参数值，范围 0 - 254。
  - `gripper_id(int)`: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:**
  - `0`- 失败
  - `1`- 成功

#### 17.17 `get_hand_gripper_p(joint_id, gripper_id=14)`

- **功能:** 读取某关节的 P 值。
- **参数**：
  - `joint_id(int)`: 夹爪关节 ID，范围 1 - 6。
  - `gripper_id(int)`: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:** `int` 指定关节的 P 值，范围 0 - 254。

#### 17.18 `set_hand_gripper_d(joint_id, value, gripper_id=14)`

- **功能:** 设置某关节的 D 值。
- **参数**：
  - `joint_id(int)`: 夹爪关节 ID，范围 1 - 6。
  - `value(int)`: 参数值，范围 0 - 254。
  - `gripper_id(int)`: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:**
  - `0`- 失败
  - `1`- 成功

#### 17.19 `get_hand_gripper_d(joint_id, gripper_id=14)`

- **功能:** 读取某关节的 D 值。
- **参数**：
  - `joint_id(int)`: 夹爪关节 ID，范围 1 - 6。
  - `gripper_id(int)`: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:** `int` 指定关节的 D 值，范围 0 - 254。

#### 17.20 `set_hand_gripper_i(joint_id, value, gripper_id=14)`

- **功能:** 设置某关节的 I 值。
- **参数**：
  - `joint_id(int)`: 夹爪关节 ID，范围 1 - 6。
  - `value(int)`: 参数值，范围 0 - 254。
  - `gripper_id(int)`: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:**
  - `0`- 失败
  - `1`- 成功

#### 17.21 `get_hand_gripper_i(joint_id, gripper_id=14)`

- **功能:** 读取某关节的 I 值。
- **参数**：
  - `joint_id(int)`: 夹爪关节 ID，范围 1 - 6。
  - `gripper_id(int)`: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:** `int` 指定关节的 I 值，范围 0 - 254。

#### 17.22 `set_hand_gripper_min_pressure(joint_id, value, gripper_id=14)`

- **功能:** 设置某关节的最小启动力。
- **参数**：
  - `joint_id(int)`: 夹爪关节 ID，范围 1 - 6。
  - `value(int)`: 参数值，范围 0 - 254。
  - `gripper_id(int)`: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:**
  - `0`- 失败
  - `1`- 成功

#### 17.23 `get_hand_gripper_min_pressure(joint_id, gripper_id=14)`

- **功能:** 获取某关节的最小启动力。
- **参数**：
  - `joint_id(int)`: 夹爪关节 ID，范围 1 - 6。
  - `gripper_id(int)`: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:** `int` 指定关节的最小启动力，范围 0 - 254。

#### 17.24 `set_hand_gripper_clockwise(joint_id, value, gripper_id=14)`

- **功能:** 设置某关节的顺时针误差范围。
- **参数**：
  - `joint_id(int)`: 夹爪关节 ID，范围 1 - 6。
  - `value(int)`: 参数值，范围 0 - 16。
  - `gripper_id(int)`: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:**
  - `0`- 失败
  - `1`- 成功

#### 17.25 `get_hand_gripper_clockwise(joint_id, gripper_id=14)`

- **功能:** 获取某关节的顺时针误差范围。
- **参数**：
  - `joint_id(int)`: 夹爪关节 ID，范围 1 - 6。
  - `gripper_id(int)`: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:** `int` 指定关节的顺时针误差范围，0 - 16。

#### 17.26 `set_hand_gripper_counterclockwise(joint_id, value, gripper_id=14)`

- **功能:** 设置某关节的逆时针误差范围。
- **参数**：
  - `joint_id(int)`: 夹爪关节 ID，范围 1 - 6。
  - `value(int)`: 参数值，范围 0 - 16。
  - `gripper_id(int)`: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:**
  - `0`- 失败
  - `1`- 成功

#### 17.27 `get_hand_gripper_counterclockwise(joint_id, gripper_id=14)`

- **功能:** 获取某关节的逆时针误差范围。
- **参数**：
  - `joint_id(int)`: 夹爪关节 ID，范围 1 - 6。
  - `gripper_id(int)`: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:** `int` 指定关节的逆时针误差范围，0 - 16。

#### 17.28 `set_hand_gripper_pinch_action(pinch_pose, rank_mode, idle_flag=False, gripper_id=14)`

- **功能:** 设置夹爪配合动作及速度。
- **参数**：
  - `pinch_pose(int)`: 夹持动作，取值见下表。
  - `rank_mode(int)`: 闭合档位，一般为 0 - 5。三指夹持时为 1 - 20。
  - `idle_flag(bool)`: 空闲手指控制，默认 `False`。设为 `True` 时，空闲手指可自由控制。
  - `gripper_id(int)`: 夹爪 ID，范围 1 - 254，默认 14。

| pinch_pose | 夹持动作 |
| --- | --- |
| 0 | 全部关节归零 |
| 1 | 食指与拇指夹持 |
| 2 | 中指与拇指夹持 |
| 3 | 食指与中指夹持 |
| 4 | 三指夹持 |

- **返回值:**
  - `0`- 失败
  - `1`- 成功

#### 17.29 `get_hand_gripper_type(gripper_id=14)`

- **功能:** 获取设备类型（左右手）。
- **参数**：
  - `gripper_id(int)`（可选）: 夹爪 ID，范围 1 - 254，默认 14。
- **返回值:**
  - `0`- 左手
  - `1`- 右手

## MyCobot 320 Socket

通过 TCP/IP 控制机械臂。使用 `MyCobot320Socket` 前，先启动对应的服务端。

### 1. 客户端

```python
# 示例
from pymycobot import MyCobot320Socket
# 默认使用端口 9000
mc = MyCobot320Socket("192.168.10.10",9000)

res = mc.get_angles()
print(res)

mc.send_angles([0,0,0,0,0,0],20)
...
```

### 2. 服务端

连接步骤见 [TCP/IP](3_TCPIP.md)。
