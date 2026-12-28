# 澎湃充电加速助手 KernelSU 模块

澎湃充电加速助手（设备端）：**仅原装/快充头生效**的可逆充电加速（v0.9.5 四挡预设 `BOOST_MODE`：**原厂**不改动 / **均衡**=buck 12000mA + CP 22000mA + 恒压 4560mV + CP 启动 x8 / **狂暴**（默认，最快速）=buck 14000mA + CP 26000mA + 恒压 4600mV + CP 启动 x8 + chgctl.ko 全程 hook 全开 / **自定义**=自行调参数并带上下限；MCA 投票 + chgctl.ko，参考 chgctl-17Pro）+ 过温监控 + 满电保护 + **设备端可视化控制台（WebUI）**。开机自动启动守护进程。

> **v0.7.0 起已移除电量/温度伪装功能**（framework `dumpsys` 上报值伪装与 sysfs 深度层覆盖均已删除）；升级安装会自动清理旧版本残留的伪装状态与挂载点。
>
> **v0.8.0 新增「全程保持快充」**：启用 chgctl.ko 的全程内核 hook（关闭 CP taper、强制 FCC 电流、压平阶梯充电、锁定恒压线、忽略温控投票）。
>
> **v0.8.1 改为挡位预设**：单参数收拢进 `BOOST_MODE` 预设。
>
> **v0.8.2 四挡调整**：`BOOST_MODE=stock|balanced|berserk|custom`（原厂 / 均衡 / 狂暴 / 自定义），原“激进 aggressive”更名为“均衡 balanced”（旧配置 `aggressive` 自动兼容为 `balanced`）；新增 **自定义 custom** 挡位，可在上下限内单独调整 buck / CP / 恒压 / CP 启动倍率 / 温控解除 / 全程快充 / 温度阈值。
>
> **v0.8.3 修复**：`BOOST_ENABLE` 作为充电加速唯一总开关，关闭后守护进程不再重新加载 `chgctl.ko`，CP 启动加速与全程快充一并停用；`chgctl.ko` 采用加载前写所有权标记、仅卸载本模块加载的实例；关闭后状态与 WebUI 会明确提示 CP 内核加速未启用。
>
> **v0.8.5 项目更名**：模块显示名正式改为 **澎湃充电加速助手**（WebUI 标题、页眉、页脚与安装提示同步更新）；模块 id、脚本路径与配置目录（`charge-booster` / `/data/adb/charge-booster`）保持不变，升级无需迁移。

> **v0.9.0 多机型兼容**：找不到 MCA 节点（`business-votable` / `wired_thermal_remove`）的**小米 13 及以后机型**自动切换到**通用 sysfs 兼容通道**：写入 `constant_charge_current_max`（≤12000mA）、`input_current_limit`（≤6000mA）、把 `charge_control_limit` 提到节点自身上限；适配器判定也增加 `usb/{real_type,type,voltage_now,current_max}` 回退。写入均回读校验，关闭 / 拔电 / 满电 / 过温自动还原原值；`status` / WebUI 显示“加速通道: MCA 投票 / 通用 sysfs / 未检测到”。该通道未在旧机型逐一实测，属实验性兼容。
>
> **v0.9.1 机型范围收紧**：通用 sysfs 通道**仅限小米 13 及以后机型**（`ro.product.first_api_level ≥ 33`，缺失时按市场名匹配 Xiaomi 13/14/15/17、Redmi K60/K70/K80/K90、Redmi Note 13/14/15、Redmi Turbo、POCO F5/F6/F7）；早于小米 13 的机型直接判定为 `none`，不写任何节点。
>
> **v0.9.2 机型方案判定**：新增 `device_family`，按机型家族决定快充方案：**小米 17 系列**只走 MCA 投票 + chgctl.ko（找不到 MCA 节点时不降级到 legacy）；**小米 13~15 / Redmi K60~K90 / Redmi Note 13~15 / Redmi Turbo / POCO F5~F7** 走通用 sysfs；更早机型不支持。同时删除早于小米 13 时代的 `apply_plan` 启动写入 `charge_control_limit` 逻辑。`status` 新增“机型方案”，`web-status` 输出 `device_family` / `device_family_label`。
>
> **v0.9.3 多 chgctl.ko 池**：支持把针对不同内核编译的模块放在 `bin/` 下，命名为 `chgctl.ko` 或 `chgctl-<内核版本>.ko`（如 `chgctl-6.12.69-android16-6-xxx-4k.ko`），守护进程按 `vermagic` 与本机 `uname -r` 自动挑选匹配的那个加载；都不匹配时回落到 `bin/chgctl.ko` 并按原有逻辑回退用户态。`web-status` 输出 `cpboost_ko` 显示当前选中的文件。**模块不会在手机上自动编译或改写 `chgctl.ko`**（原因见下文“关于 chgctl.ko 适配”）。
>
> **v0.9.4 通用 sysfs 通道与诊断增强**：针对小米 13 澎湃 OS4 实测日志中 `constant_charge_current_max` 写入被驱动夹断/忽略、`charge_control_limit` 与 `input_current_limit` 不可写的问题：① 电流/输入节点改为**多候选依次探测**（`constant_charge_current_max` / `constant_charge_current`、`usb/input_current_limit` / `battery/input_current_limit` / `usb/current_max` / `usb|battery/input_current_max`），驱动把值夹断到低于目标但高于原值时**按实际值视为生效**；② 不再写 `charge_control_limit`（它是限流挡位而非加速接口）；③ 未挂载 debugfs 的机型自动**临时挂载 debugfs 探测 `business-votable`**（按内核版本只试一次，找到则保留并优先走 MCA，找不到立即卸载）；④ 适配器判定修正 `real_type=Unknown` 大小写归一、`power_max` 以 W 为单位（33/67）时自动换算为 mW；⑤ 新增 `diag` 命令，导出报告自动附带节点诊断（节点名/值/权限/候选/失败原因），写入全部被忽略时 `status` 显示具体原因而不再反复刷 WARN。
>
> **v0.9.5 WebUI 翻页式改版**：控制台不再是一条长页，改为**底部导航栏 + 三页翻页**（参考移动端应用底栏样式）：**首页**显示充电主要信息（实时指标、实时曲线、监控守护、设备与适配诊断）；**模式**页显示四挡预设/自定义参数与运行日志、导出报告；**关于**页显示开发者信息（酷安 `@酷安lll000`）、GitHub 开源地址与反馈群链接（点击可打开）。顶栏新增提示“加速效果在电量低于 70% 最明显，电量越高（尤其 80% / 90% 以上）进入恒压阶段后会自然放缓”。脚本/配置/加速逻辑不变。

> **v0.8.4 新增本机兼容性检测**：加载 `chgctl.ko` 前核对 vermagic 是否等于本机内核（`uname -r`）；缺失、vermagic 不匹配或加载失败（内核/CRC 不一致）时不再反复尝试 `insmod`，自动回退为**仅用户态加速**（MCA 投票 + sysfs 节点，buck / CP / 恒压与温控解除照常生效，仅无 CP 启动加速与全程 hook）。`status` / `boost status` 显示“CP 内核检测”，`web-status` 输出 `cpboost_compat` / `cpboost_compat_reason`，WebUI 摘要给出回退原因；更换匹配本机内核的 `chgctl.ko` 或 OTA 换内核后自动重新检测。

## 安装
KernelSU 管理器 → 模块 → 从本地安装 → 选择 `charge-booster-ksu-v0.9.5.zip` → 重启。

## 可视化控制台（WebUI）
模块自带 `webroot/index.html`，安装后 **KernelSU 管理器 → 模块 → 澎湃充电加速助手卡片 →「打开」**（WebUI 按钮）即可直接在手机上看到控制界面，不需要电脑 / ADB。v0.9.5 起为**翻页式界面**：顶栏提示“加速效果在电量低于 70% 最明显”，底部导航栏切换三页：

- **首页**：实时指标（充电功率、电流、电压、温度、电量，每 2 秒刷新）、实时曲线（温度 + 充电功率 + 温度上限虚线）、监控守护（启动/停止守护进程、模块启用开关、采样间隔）、设备与适配诊断（机型、系统、快充协商、限流节点、诚实结论）
- **模式**：充电加速（四挡预设 · 仅原装快充头）与自定义参数、运行日志、导出报告到 `/sdcard/Download/`
- **关于**：开发者信息（酷安 `@酷安lll000`）、GitHub 开源地址 `https://github.com/yl175139-beep/-v0.9.3-KernelSU-`、反馈群链接 `https://qm.qq.com/q/DHkTtQY8h2`（点击链接加入群聊【澎湃充电加速反馈】）

- 充电加速（四挡预设 · 仅原装快充头）：显示适配器判定（real_type / quick_charge_type / power_max），启用开关与 **原厂 / 均衡 / 狂暴 / 自定义** 四个挡位按钮（当前挡位高亮并显示说明）；自定义挡位可编辑 buck / CP / 恒压 / CP 启动倍率 / 过温退出 / 恢复温度 / 温控解除 / 全程快充，输入框带上下限；并显示 debugfs 节点、effective 值、chgctl.ko 参数与运行计数（cp_active / cp_peak / taper_nulled / fcc_forced / tune_boosted / ov_rewrites / thermal_ignored）
- 满电保护：真实电量 100% 自动还原全部加速节点

> 需要 KernelSU 管理器版本支持 Module WebUI（`webroot` 目录）；页面通过管理器注入的 `ksu.exec` 以 root 执行本模块脚本。普通浏览器打开页面不会执行任何命令。

## 充电加速（MCA 投票，仅原装快充头生效）
参考 [Cyzah/chgctl-17Pro](https://github.com/Cyzah/chgctl-17Pro) 在 SM8850 + 小米 MCA 充电栈上的加速机制，改用**无需内核模块、可逆的用户态接口**（`/proc/mounts` 动态查找 debugfs 挂载点）：

| 接口 | 作用 | 还原 |
|---|---|---|
| `charger_thermal/wired_thermal_remove=1` | 让厂商撤销 `mca_thermal` 在 `buck_5v_ich / buck_9v_ich / div*` 等 votable 上的限流投票（解除有线温控限流） | 写回 `0` |
| `debugfs/business-votable/buck_charge_curr/force_{val,active}` | 强制普通/并联 buck 充电电流目标（`BOOST_BUCK_MA`，mA） | `force_active=0` |
| `debugfs/business-votable/curr_max/force_{val,active}` | 强制电荷泵快充总电流目标（`BOOST_CP_MA`，mA） | `force_active=0` |
| `debugfs/business-votable/term_volt/force_{val,active}` | 强制恒压/过压线（`BOOST_TERM_VOLT_MV`，mV，原厂约 4450~4530） | `force_active=0` |

- **仅原装/快充头加速**：只有接入有线原装/快充适配器时才启用加速与 CP 启动加速。判定读取 `qcom-battery/{real_type,quick_charge_type,power_max}` 与 `xm_power/charger/charger_common/*`：要求 `usb/online=1`、`real_type` 不是 `SDP/CDP/UNKNOWN/VOID`，且满足快充条件之一（`quick_charge_type != 0`、`power_max >= 15000mW`、`usb/voltage_now >= 6V`、`/proc/chgctl` 显示 `cp: active=1`）。**电脑 USB（SDP/CDP）、普通 5V 口、无线充电一律不加速**，并自动还原已写入的加速节点；`status` / WebUI 会显示当前适配器判定结果。sysfs 无法校验品牌真伪，因此按“是否协商到有线快充”作为原装快充头判据。
- **生效条件**：`ENABLED=1`、`BOOST_ENABLE=1`、**原装/快充头**、充电中、真实电量 < 100%、真实温度 < `TARGET_TEMP_C` 且守护进程运行。
- **自动还原**：拔电、非原装/退出快充、满电保护触发、过温、关闭加速（`set BOOST_ENABLE 0` / `boost off`）、停止守护、卸载模块都会回退本模块改过的节点；`boost.state` 只记录本模块做过的改动，不会误清其它工具（如 chgctl）的设置。
- **幂等补写**：守护进程每轮只补写缺失或被厂商 HAL 改回的节点，正常状态不重复写入、不刷日志。
- **全程保持快充 + CP 启动加速**（`CP_FULL_BOOST=1` / `CP_BOOST_FACTOR=1~8`）：随模块分发 `bin/chgctl.ko`（来自 [Cyzah/chgctl-17Pro](https://github.com/Cyzah/chgctl-17Pro)，GPL-2.0，许可证见 `LICENSE-chgctl`）。`BOOST_ENABLE=1` 且（`CP_FULL_BOOST=1` 或 `CP_BOOST_FACTOR≥2`）且**原装快充头**充电中、未满电、未过温时由守护进程按需 `insmod`，按 `BOOST_*` 配置写入以下参数（不启用内核级温度/循环伪装）；关闭充电加速后守护进程立即还原并卸载，不再重新加载：

  | chgctl 参数 | 写入值 | 作用 |
  |---|---|---|
  | `pdm_taper_off` | `1` | 关闭 CP quickchg taper，把 CP `curr_max` 保持在此前峰值（`taper_nulled` 计数） |
  | `pdm_fcc_force` | `BOOST_CP_MA` | 强制 buck & CP 的 `curr_max` 电流（`fcc_forced` 计数） |
  | `flatten_step` + `force_fcc` | `1` + `BOOST_BUCK_MA` | 把 `buck_charge_curr` 投票固定为 `force_fcc`，压平阶梯充电 |
  | `pdm_swcv_guard` + `pdm_swcv_max` | `1` + `BOOST_TERM_VOLT_MV` | 固定 `term_volt` 投票，阻止软件 CV guard 降低恒压线 |
  | `ov_guard` + `ov_w0` | `1` + `BOOST_TERM_VOLT_MV` | 把恒压 FV override 提到 `BOOST_TERM_VOLT_MV`（上限 4600mV，`ov_rewrites` 计数） |
  | `thermal_ignore` | `1` | 忽略 userspace 温控投票（`wired_thermal_remove` + `mca_thermal` gate，`thermal_ignored` 计数） |
  | `pdm_fcc_target` | `0` | 关闭自适应降温降流环 |
  | `pdm_tune_boost` | `CP_BOOST_FACTOR` | CP 启动加速倍率（kretprobe `platform_class_cp_get_fsw_step`，`tune_boosted` 计数） |

  参数仅在实际变化时写入（幂等，不刷日志）；拔电 / 非原装 / 满电 / 过温 / 关闭 / 停止守护 / 卸载时全部还原默认并 `rmmod chgctl`（只卸载由本模块加载的实例）。`/proc/chgctl` 的 `cp: active / curr_max_eff / cp_peak / taper_nulled / fcc_forced / tune_boosted / ov_rewrites / thermal_ignored` 会在 `status` / WebUI 中展示，便于确认 hook 是否真正生效。
- **本机兼容性检测与用户态回退**：加载前从 `chgctl.ko` 的 `.modinfo` 提取 vermagic 与本机 `uname -r` 比对；只要出现以下任一情况就**不加载内核模块**，自动只用用户态加速（MCA 投票 + sysfs 节点）：缺少 `bin/chgctl.ko`、vermagic 与本机内核不一致、`insmod` 失败（内核/CRC 不匹配，失败记录写入 `cpboost.incompat`，不会每轮重试）。回退后仅失去 CP 启动加速与全程 hook（taper / FCC / 阶梯 / 恒压线 / 温控投票 hook），buck / CP / 恒压强制与温控解除仍生效。检测按“内核版本 + ko 文件大小”做指纹：OTA 换内核或更换 `chgctl.ko` 后自动重新检测；检测结论在 `status`、`boost status` 的“CP 内核检测”与 WebUI 摘要中显示。
- 本机（Xiaomi 17 Max / byron，内核 `6.12.69-android16-6-g43b5ab7e247d-abogki561813157-4k`）适配核对：401 个 vendor 模块提取的 4552 个符号 CRC 与 `chgctl.ko` 的 30 个导入符号完全一致；vermagic 与运行内核一致；`CONFIG_MODULE_SIG=y` 但 `MODULE_SIG_FORCE` 未开启（`sig_enforce=N`），未签名模块可加载；真机 `insmod`/`rmmod` 与 `/proc/chgctl` 挂接状态已验证。本机 vendor CRC 证据保存在源码包 `tools/chgctl-17max/vendor-crcs.json`，OTA 升级内核后需重新导出 kheaders 与 CRC 并重编（见 `tools/chgctl-17max/README.md`）。
- 与 chgctl 的差异：本模块不启用 chgctl 的内核级温度/循环伪装（`temp_mode` / `temp_fixed` / `fake_cycle`），也不使用 `pdm_fcc_target` 自适应降温降流环；其余全程 hook 均按上表由 `BOOST_*` 参数联动。节点不存在或写入被驱动忽略时会在日志 / WebUI 提示，不会假装成功。

### 多机型兼容通道（v0.9.2，按机型家族判定，仅小米 13 及以后）

模块先按机型家族（`device_family`）决定快充方案，再确认节点是否存在（`boost_profile`）：

| 机型家族 | 判定依据（市场名/型号） | 快充方案 | 写入节点 |
|---|---|---|---|
| `xiaomi17` | `Xiaomi 17` / `17 Max` / `17 Pro` / `17 Ultra` | `mca`（只走 MCA，找不到 `business-votable` 时返回 `none`，不降级 legacy） | `wired_thermal_remove` + `buck_charge_curr` / `curr_max` / `term_volt`，内核匹配时加载 `chgctl.ko` |
| `xiaomi13_15` | `Xiaomi 13` / `14` / `15` | `legacy` | `battery/constant_charge_current_max`（或 `constant_charge_current`）、`usb/input_current_limit`（或 `battery/input_current_limit`、`usb/current_max`、`usb/input_current_max`、`battery/input_current_max`）；上限 buck 12000mA、input 6000mA；多候选依次探测，驱动夹断按实际值生效 |
| `redmi_k` | `Redmi K60` / `K70` / `K80` / `K90` | `legacy` | 同上 |
| `redmi_note` | `Redmi Note 13` / `14` / `15` | `legacy` | 同上 |
| `redmi_turbo` | `Redmi Turbo` | `legacy` | 同上 |
| `poco` | `POCO F5` / `F6` / `F7` | `legacy` | 同上 |
| `xiaomi_other` | 市场名未细分，但 `ro.product.first_api_level ≥ 33` 且为小米/红米/POCO | `legacy`（节点存在时） | 同上 |
| `other` | 早于小米 13 或非小米/红米 | `none` | 不写任何节点 |

- 通用 sysfs 通道的电流按当前值自动识别 mA / µA，写入后回读校验，驱动夹断按实际值生效、完全忽略只告警不刷屏（原因写入 `legacy.fail`，`status` / `diag` 可见）；不再写 `charge_control_limit`（限流挡位不是加速接口）；不改恒压、不加载 `chgctl.ko`。
- 未挂载 debugfs 的机型会自动尝试临时挂载 debugfs 探测 `business-votable`（按内核版本只试一次；找到则保留并优先走 MCA，找不到立即卸载；卸载模块时清理挂载点）。
- 适配器判定同样有回退：缺少 `qcom-battery` / `xm_power` 字段时读取 `usb/real_type` / `usb/type`（自动去掉 `USB_` 前缀，使 `USB_SDP` 等也能被正确排除）、`usb/voltage_now`、`usb/power_max`、`usb/quick_charge_type`、`battery/real_type` 等；仍需已协商快充证据（`quick_charge_type ≠ 0`、`power_max ≥ 15W` 或 USB 电压 ≥ 6V），SDP / CDP / 普通 5V 口仍不加速。
- 写入前把原始值记录在 `boost.state`（`legacy_buck` / `legacy_input` 以及实际写入的 `*_path`），关闭加速、拔电、满电、过温、停止守护时恢复原值；驱动忽略写入（回读未变化）时不会标记生效，也不会每轮刷日志。
- 兼容通道只作用于用户态 sysfs，`chgctl.ko` 在非本机内核上仍会被兼容性检测拦下并回退，不会尝试加载。

### 关于 chgctl.ko 适配（为什么不在手机上自动编译/改写）

`chgctl.ko` 与本机内核强绑定：除了 `vermagic` 必须等于 `uname -r`，还需要 `__versions` 中每个导入符号的 CRC 与内核导出一致；它的 kprobe hook 目标（`strategy_buckchg_charge_limit`、`mca_vote` 等）只存在于小米 17 系列这代 MCA 充电栈内核中，小米 13~15、Redmi K/Note 等旧架构内核里根本没有这些函数。因此：

- **不能在手机上自动编译**：手机没有内核头文件、交叉编译工具链和 `chgctl` 源码，只有二进制 `.ko`。
- **不建议自动改写 vermagic / CRC**：即使强行改掉字符串或 CRC，结构体布局、符号签名、hook 目标缺失也会导致加载失败甚至内核崩溃；在非 MCA 内核上即使加载成功也无 hook 可挂，没有意义。
- **可行做法**：为对应机型/内核单独编译 `chgctl.ko`（源码与流程见 `tools/chgctl-17max/README.md`，需要该机 kheaders 与 vendor CRC），然后放进模块 `bin/` 目录，命名为 `chgctl-<内核版本>.ko`（或直接替换 `bin/chgctl.ko`）；守护进程会按 `vermagic` 自动选中匹配的那个加载。没有匹配文件时自动回退用户态加速，不会反复尝试。

### 四挡预设（v0.8.2，默认狂暴=最快速）
| 挡位 | `BOOST_MODE` | 改动内容 | 过温阈值 |
|---|---|---|---|
| **原厂** | `stock` | 不改动任何充电节点：不写 `wired_thermal_remove` / debugfs 投票、不加载 `chgctl.ko`，选择后立即还原已写入节点，仅保留温度监控 | 38 / 35°C |
| **均衡** | `balanced` | v0.7.0 方案：`wired_thermal_remove=1` + debugfs 强制 `buck 12000mA / CP 22000mA / 恒压 4560mV` + CP 启动 x8（`pdm_tune_boost=8`），**不启用** chgctl 全程 hook（旧值 `aggressive` 兼容映射到此挡） | 38 / 35°C |
| **狂暴**（默认） | `berserk` | 均衡的全部 + 参数提到 `buck 14000mA / CP 26000mA / 恒压 4600mV` + chgctl 全程 hook 全开（`pdm_taper_off=1`、`pdm_fcc_force=26000`、`flatten_step=1 + force_fcc=14000`、`pdm_swcv_guard=1 + pdm_swcv_max=4600`、`ov_guard=1 + ov_w0=4600`、`thermal_ignore=1`、`pdm_fcc_target=0`） | 45 / 42°C |
| **自定义** | `custom` | 使用配置里的自定义参数，仅该挡位下 `set` 可单独修改；超出上下限会被拒绝，手改配置越界会自动夹到边界 | 自定义 35~50 / 30~49°C |

#### 自定义挡位参数上下限
| 参数 | 键 | 范围 |
|---|---|---|
| buck 电流 | `BOOST_BUCK_MA` | 4000~16000 mA |
| CP 电流 | `BOOST_CP_MA` | 8000~30000 mA |
| 恒压线 | `BOOST_TERM_VOLT_MV` | 4300~4600 mV（受 chgctl `ov_w0` 上限 4600 限制） |
| CP 启动倍率 | `CP_BOOST_FACTOR` | 1~8（1=关闭 CP 启动加速） |
| 解除温控限流 | `BOOST_THERMAL_REMOVE` | 0 / 1 |
| 全程保持快充 | `CP_FULL_BOOST` | 0 / 1 |
| 过温退出温度 | `TARGET_TEMP_C` | 35~50 °C |
| 降温恢复温度 | `RESUME_TEMP_C` | 30~49 °C，且必须小于 `TARGET_TEMP_C` |

> 参考建议范围（手动研究用）：buck 4000~12000mA；CP 8000~18000mA；恒压 4450~4560mV；CP 启动 2~4 倍起步。狂暴挡默认值已超出常规建议区间，属激进设置，风险自负。预设挡位下参数只读（`set` 会提示先切到 `custom`）；切换挡位不会覆盖已保存的自定义参数。

## 满电保护
- 始终开启：真实电量达到 **100%** 时自动退出充电加速并还原全部加速节点（含 `chgctl.ko`），在日志 / WebUI 中提示。
- 电量回落到 99% 以下且仍满足加速条件（原装快充头、充电中、非过温）时，守护进程自动恢复加速。
- 判定读取的是真实电量（sysfs `capacity`，读不到时以 `status=Full` 兜底），不受任何上报值影响。
- 满电保护依赖**守护进程运行**：若守护进程未运行，满电时不会自动还原；WebUI 在“加速生效但守护进程未运行”时会给出警告。

## 配置
`/data/adb/charge-booster/config.conf`（首次安装写入默认值；WebUI 或 `set` 命令可直接修改，守护进程每轮自动重读）：

| 键 | 默认 | 说明 |
|---|---|---|
| `ENABLED` | `1` | 1=启用，0=禁用（禁用时不加速、不监控，守护进程退出并还原） |
| `MONITOR_INTERVAL` | `5` | 采样间隔（秒） |
| `LOG_MAX_LINES` | `3000` | 日志行数上限（超出截半） |
| `BOOST_MODE` | `berserk` | 四挡预设：`stock` 原厂 / `balanced` 均衡 / `berserk` 狂暴（最快速）/ `custom` 自定义；脚本以此为准 |
| `BOOST_ENABLE` | `1` | 充电加速总开关（原厂模式下固定为 0） |
| `TARGET_TEMP_C` / `RESUME_TEMP_C` / `BOOST_THERMAL_REMOVE` / `BOOST_BUCK_MA` / `BOOST_CP_MA` / `BOOST_TERM_VOLT_MV` / `CP_BOOST_FACTOR` / `CP_FULL_BOOST` | 随挡位 / 自定义 | 预设挡位下由脚本按挡位生效；`custom` 挡位下使用并保存这里的值（修改前请切到 `custom`） |

## 控制脚本
```sh
sh /data/adb/modules/charge-booster/bin/charge-booster.sh status
sh .../charge-booster.sh web-status               # key=value 状态（WebUI 用）
sh .../charge-booster.sh start | stop | reload
sh .../charge-booster.sh set BOOST_MODE berserk   # 切挡位：stock 原厂 / balanced 均衡 / berserk 狂暴 / custom 自定义
sh .../charge-booster.sh boost mode stock         # 同上，等价快捷方式：boost mode stock|balanced|berserk|custom
sh .../charge-booster.sh set BOOST_MODE custom    # 切到自定义挡位后单独调参（带上下限）
sh .../charge-booster.sh set BOOST_BUCK_MA 13000
sh .../charge-booster.sh set BOOST_CP_MA 24000
sh .../charge-booster.sh set BOOST_TERM_VOLT_MV 4500
sh .../charge-booster.sh set CP_BOOST_FACTOR 6
sh .../charge-booster.sh set CP_FULL_BOOST 0
sh .../charge-booster.sh set BOOST_THERMAL_REMOVE 1
sh .../charge-booster.sh set TARGET_TEMP_C 40
sh .../charge-booster.sh set RESUME_TEMP_C 36
sh .../charge-booster.sh boost status             # 查看当前挡位、参数、适配器判定、debugfs 节点与 effective 值
sh .../charge-booster.sh boost on | off           # 立即启用/关闭充电加速并还原节点（原厂模式不允许 on）
sh .../charge-booster.sh log 100
sh .../charge-booster.sh diag                   # 节点诊断（值/权限/候选/失败原因）
sh .../charge-booster.sh export                 # 导出到 /sdcard/Download/（含节点诊断）
```
白名单：`ENABLED` / `MONITOR_INTERVAL` / `BOOST_ENABLE` / `BOOST_MODE`，以及仅 `custom` 挡位可改的 `BOOST_THERMAL_REMOVE` / `BOOST_BUCK_MA` / `BOOST_CP_MA` / `BOOST_TERM_VOLT_MV` / `CP_BOOST_FACTOR` / `CP_FULL_BOOST` / `TARGET_TEMP_C` / `RESUME_TEMP_C`。KernelSU 管理器的「执行」按钮（action.sh）会显示状态。

## 安全说明
- 充电加速通过解除温控投票 / 强制 MCA 投票 / chgctl 内核 hook 实现，属于**绕过原厂部分充电保护**的操作：强制电流、调高恒压、关闭 taper/阶梯/温控可能明显增加发热、电池损耗甚至安全风险。v0.8.2 默认取**狂暴挡**（buck 14000mA / CP 26000mA / 恒压 4600mV / CP 启动 x8 / 全程快充 / 过温 45°C），且**仅原装快充头生效**；如担心风险可切到**均衡**（v0.7.0 方案，无全程 hook）、**原厂**（不改动任何节点）或**自定义**（在上下限内自行调低）。温度 ≥ `TARGET_TEMP_C` 时守护进程仍会自动还原全部加速节点。
- 自定义挡位虽有上下限，但上限仍高于常规建议值（buck 16000mA / CP 30000mA / 恒压 4600mV / CP 启动 x8），上限附近同样属于高风险设置，风险自负。
- 旧版 `charge_control_limit` 提到节点上限的逻辑已收拢进通用 sysfs 兼容通道（仅小米 13 及以后非 MCA 机型，守护进程每轮幂等补写，并在关闭 / 拔电 / 满电 / 过温时还原原值）；启动时不再单独写入。
- 通用 sysfs 兼容通道（`legacy`，仅小米 13 及以后）属**实验性**：未在这些机型逐一实测，不同机型节点可写性与单位可能不同，模块会回读校验，写入被忽略时不生效；上限 buck 12000mA / input 6000mA 仍可能高于部分机型原厂设计，风险自负。
- 均衡 / 狂暴 / 自定义（`CP_BOOST_FACTOR≥2` 或 `CP_FULL_BOOST=1`）会加载随模块分发的内核模块 `chgctl.ko`（均衡只写 `pdm_tune_boost`；狂暴与自定义开启全程快充时额外写入全程快充参数），属于内核态操作：虽然已按本机内核与 vendor CRC 核对并实测加载/卸载成功，仍存在内核模块固有风险（OTA 后不匹配会在加载前检测到并自动回退为仅用户态加速，不影响用户态功能）。
- 过温保护读的是 sysfs 真实温度；`stop`、`ENABLED=0` 或卸载会还原加速节点（含卸载本模块加载的 `chgctl.ko`）。
- 满电保护在真实电量 100% 时自动还原全部加速节点，无需配置。
- 守护进程未运行时，满电/拔电/过温不会自动还原加速（WebUI 会给出警告）；请保持守护进程运行，或手动执行 `boost off`。
- 升级自 v0.6.x 及更早版本：安装时与首次启动会自动执行 `dumpsys battery reset`、卸载旧版深度层挂载点并清理 `deep.status` / `deep/` 目录，设备端与电脑端配置里的伪装相关键会被忽略或删除。
- 日志：`/data/adb/charge-booster/charge-booster.log`，开机日志：`boot.log`。
