# 协议与实现参考（永佳盛 Web-hub 示例）

本文档与具体固件绑定；其它方案商仅作流程类比。

## 数据类型

`MouseConfigInfo` 含 `light_mode: number`（灯效枚举）。

## 读当前配置（含 `light_mode`）

- 请求：`sendDeviceData` 65 字节缓冲，典型首部包含 `0x55, 0x0e, 0x01, 0x0b, 0x30`（见 `MouseDevice.getMouseConfigInfo`）。
- 应答：在成功解析分支中 **`light_mode = data[9]`**（`data` 为设备返回缓冲区）。
- 无效应答时实现可能返回默认对象，其中 `light_mode: 0`（见 `getMouseConfigInfo` 对 `data[13..15]` 的判断）。

## 写配置（写入 `light_mode`）

- `setMouseConfigData` 构建 65 字节：`buffer[0]` 常为报告 ID `0x00`。
- 命令头示例：`buffer[1..8] = 0x55, 0x0f, 0xae, 0x0a, 0x2f, 0x01, 0x01, 0x01`；`buffer[9] = 0x00`。
- **灯效字节：`buffer[10] = data.light_mode`**。
- 同帧还写入 `report_rate`、`dpi_*`、`scroll_flag`、`sleep_light`、`wakeup_flag`/`move_light_flag` 等（见 `MouseDevice.ts` 内赋值序列）。

## 设备主动上报（灯效）

输入报告解析（`DeviceComm.addListeners`）：

- 条件：`data[0] == 0xaa && data[1] == 0xfa` 且 **`data[8] == 0x11`**。
- 灯效：**`data[9]`** 作为当前 light 值；回调名示例：`mouse_light`。

## UI 枚举示例（非协议强制）

`PerformanceSetting.tsx` 中 `lightModes` 将文案映射到 `value: 0..13`（或经 `slice` 截断的子集）。**固件以数值为准**；若 `deviceProductName.includes("")` 等条件写错，可能导致选项列表与固件能力不一致，联调时需核对。

## 传输层

- `WebHidAPI.sendDeviceData` → `webhid_write_command`：填充 65 字节 → `hid_write` → `read` 应答。
- 非浏览器环境需实现等价的「feature report 写 + 读应答」队列，避免并发写导致应答错位。

## Mermaid：数据流

```mermaid
sequenceDiagram
  participant UI
  participant State
  participant Device
  participant HID

  Device->>HID: getMouseConfigInfo
  HID-->>Device: data[9] = light_mode
  Device-->>State: MouseConfigInfo
  State-->>UI: 同步选中项

  UI->>State: light_mode := n, persist profile
  UI->>Device: setMouseConfigData(full config)
  Device->>HID: buffer[10]=light_mode + 其余字段
```
