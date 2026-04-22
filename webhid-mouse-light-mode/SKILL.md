---
name: webhid-mouse-light-mode
description: Implements or ports mouse RGB/light mode switching over vendor HID feature reports (WebHID write-read pattern, config block with light_mode byte). Use when integrating gaming mouse lighting, replicating yongjiasheng-style 0x55 command frames, mapping UI presets to firmware enums, or debugging light_mode sync with device notifications.
---

# WebHID 鼠标灯光模式（方案商协议）

## 何时阅读 reference

需要完整命令头、缓冲区索引、与示例代码路径时，阅读 [reference.md](reference.md)。

## 核心模型

- 业务字段：**`light_mode`（number）** 表示固件枚举的一种灯效；UI 文案与数值的映射由产品定义，必须与固件一致。
- 本方案（永佳盛类 Web 端）把灯效放在**整块鼠标配置**里：**读配置**时从应答解析 `light_mode`；**写配置**时与其它字段（回报率、DPI 等）同一帧下发。单独改灯时仍应携带当前已知的完整配置，避免用全 0 覆盖其它项。

## 端到端流程（实现清单）

1. **连接后拉配置**  
   发查询帧 → 解析应答 → 得到 `light_mode` → 更新全局/本地状态 → UI 选中项与 `light_mode` 一致。

2. **用户切换灯效**  
   更新本地选中值 → 合并 `config.light_mode = 枚举值` → 持久化（若有多方案）→ 调用设备层的「写整块配置」。

3. **设备推送（可选）**  
   若固件通过输入报告上报灯效变化，解析后更新 `light_mode` 与 UI（与步骤 2 并行数据源，注意去抖或以后写为准）。

4. **迁移到其它项目**  
   对齐：报告长度、报告 ID、读写命令头、**读应答中 `light_mode` 的字节偏移**、**写缓冲中 `light_mode` 的字节偏移**。MCU 或方案商不同则必须以新文档为准，不可照搬命令头。

## 与参考实现的对照（本仓库）

| 环节 | 位置 |
|------|------|
| UI 下拉、合并 `light_mode`、`setMouseConfigData` | `src/components/Mouse/PerformanceSetting.tsx` |
| 读写缓冲、`getMouseConfigInfo` / `setMouseConfigData` | `src/devices/MouseDevice.ts` |
| HID 写后读 | `src/devices/WebHidAPI.ts`（`webhid_write_command`） |
| 类型 | `src/types/types.d.ts`（`MouseConfigInfo.light_mode`） |

## 常见陷阱

- **只改一个字节**：若写配置帧会整片覆盖固件 RAM/Flash 中的配置区，必须先读或缓存完整配置再改 `light_mode` 回写。
- **枚举不一致**：UI 的 `value` 必须与固件表一致；换方案商后仅保留「字段名 + 流程」，数值需重新对表。
- **无效读应答**：协议层可能对「全 0 / 全 FF」等判定为无效而返回默认 `light_mode`，需在联调时确认。

## 附加资源

- [reference.md](reference.md)：字节偏移、示例帧、设备通知格式。
