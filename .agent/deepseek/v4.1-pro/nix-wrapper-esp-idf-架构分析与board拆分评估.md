# nix-wrapper-esp-idf 组件架构分析 与 board 拆分评估

> 分析对象：`components/nix-wrapper-esp-idf`（独立 git 子模块，origin `https://github.com/Nixy4/nix-wrapper-esp-idf`，branch `main`）
> 版本：`0.1.1`，targets：`esp32s3` / `esp32p4`，依赖 IDF `>=5.5.4`
> 分析日期：2026-11-26

---

## 1. 总体定位

`nix-wrapper-esp-idf` 是作者自用的 **C++ 风格 ESP-IDF 封装层**，目标是把 IDF 繁琐的
`xxx_config_t` 结构体初始化、多步初始化流程封装成构造器 + 方法调用的面向对象风格，
供上层 app 与板级代码复用。

从 README 的自我定位看，它划分为三大块：

| 块 | 说明 |
| ---- | ------ |
| **wrapper**（=`local`） | ESP-IDF 本体组件封装、芯片本身功能、中间件接口、纯软件组件 |
| **device** | 建立在 wrapper 之上，对各中外设进行封装 |
| **board** | 集合核心总线与 IO 初始化、外设初始化的板级代码 |

实际源码里又额外分化出 `registry`（在线注册组件封装）与 `misc`（杂项）两个目录。

---

## 2. 分层结构（5 层）

```
src/
├── local/      (39 文件)  ESP-IDF 本体/总线/纯软件封装
├── registry/   ( 8 文件)  ESP Component Registry 组件封装（中间件）
├── device/     (34 文件)  设备驱动（芯片级 + 模块级，均独立可复用）
├── board/      (12 文件)  板级 BSP / 编排器（m5stack / lilygo / seeed-studio）
└── misc/       ( 4 文件)  console 命令 + u8g2-hal（已禁用编译）
```

### 2.1 `local/` —— IDF 本体封装（最底层）

对 ESP-IDF 原生能力与总线的薄封装，**与板卡无关、纯可复用**：

- 总线：`i2c` / `spi` / `i2s` / `uart` / `ledc`
- 外设抽象：`display`（LCD panel 抽象）、`display-dsi`（P4 专用）、`encoder`、`ldo`、`soc`
- 存储：`fatfs` / `spiffs` / `sd_mmc` / `sd_spi` / `partition`
- 系统/纯软：`logger`、`freertos`、`console`、`ota`

特点：用 `struct XxxConfig : public xxx_config_t` 的方式，在构造函数里一次性填完
IDF 结构体，把「结构体嵌套填参」收敛到构造参数表，消除默认未初始化成员风险。
所有总线类持有一个 `Logger& logger_` 引用做统一日志。

### 2.2 `registry/` —— 注册组件封装（中间件层）

封装 ESP Component Registry 上的第三方组件，**同样板卡无关**：

- `audio`（`esp_codec_dev`）→ `Speaker` / `Microphone` / `AudioCodec`
- `lvgl`（`esp_lvgl_port`）→ `LvglPort` / 各种 `Lvgl*Config`
- `touch`（`esp_lcd_touch_*`）
- `elf_loader`（`espressif/elf_loader`）→ 加载/运行 ELF 应用

### 2.3 `device/` —— 设备驱动层（芯片级 + 模块级，均独立可复用）

**关键澄清**：`device/` 层**不引用 `board/`**（grep 验证为空），所有设备通过构造器
或 `Init()` 注入总线/底层芯片，因此可以**脱离 board 单例单独使用**。命名带厂商/板卡
名，是因为这些模块由对应厂商定义（M5Stack ComX LTE 模组、LilyGo 键盘矩阵等），
**并非「板级代码」**。

按抽象粒度分两类：

**A. 芯片级驱动**（寄存器级裸驱动，可被任意板卡/模块复用）：
`xl9555`、`bq25896`、`st7796`、`tca8418`、`axp2101`、`aw9523`、`gt911`、`ili9341`、
`ili9881c`、`ssd1306`、`ip5306`、`pi4ioe5v6408`。

**B. 模块级驱动**（封装完整功能的独立模块，同样可单独使用）：

- `lilygo_t_lora_pager_keyboard`：封装 `Tca8418` 的 4×10 键盘矩阵 → 注入 `Logger&` + `Tca8418&`
- `m5stack_cardputer_keyboard`：Cardputer 键盘模块 → 依赖 `local/i2c.hpp`
- `m5stack_tab5_keyboard`：Tab5 键盘模块（多模式：Normal/Hid/String/Ble）→ 依赖 `local/i2c.hpp`
- `m5stack_comx_lte`：LTE AT 命令模块 → 继承 `AtDevice`（`local/uart.hpp`）
- `m5stack_unit_extio2`：IO 扩展模块 → 继承 `I2cDevice`（`local/i2c.hpp`）

**设计意图**：这些模块与板卡是「解耦」的——用户可以在对应开发板上**只使用其中某个
设备**（例如只用键盘、只用 LTE 模组），无需通过 `board` 单例。是否启用某设备、如何
组合设备，是 `board` 层的编排职责，而非设备驱动自身的事。

### 2.4 `board/` —— 板级 BSP / 编排层（最高层）

`board/` 的职责是**编排（orchestrate）**，而不是「拥有」设备：它负责按某块开发板的
引脚分配与上电顺序，实例化总线 → 实例化并 `Init()` 底层设备/模块 → 决定启用哪些设备
并组合成开箱即用的板级支持，最后把获取器暴露给 app。设备本身（`device/`）保持独立。

每个板卡一个单例类。目前：

- `m5stack/core-s3`（433 行 cpp）
- `m5stack/cardputer`（178 行）
- `m5stack/tab5`（490 行，P4 + DSI）
- `m5stack/powerhub`（605 行，**被 CMake 无条件编译**）
- `lilygo/t-lora-pager`（685 行，本项目在用）
- `seeed-studio/xiao-sense`（空占位）

### 2.5 `misc/` —— 杂项

- `console/keyboard.cpp`：console 键盘监控命令
- `u8g2-hal-esp-idf`：u8g2 HAL 源码，**已在 CMake 中 `list(FILTER ... EXCLUDE)` 排除编译**（避免强制依赖 u8g2）

---

## 3. 依赖关系

依赖方向严格单向，**不存在反向依赖**（`local`/`registry`/`device` 均不引用 `board`）：

```mermaid
graph TD
    APP[app / main] --> B[board 板级 BSP / 编排器]
    APP -.设备级使用.-> D
    B --> L[local IDF封装]
    B --> R[registry 中间件]
    B --> D[device 设备零件: 芯片级 + 模块级]
    D --> L
    D --> R
    R --> L
    M[misc console] --> L

    style B fill:#ffe0b2,stroke:#e65100
    style D fill:#fff9c4,stroke:#f9a825
```

实测 `src/board/**` 的 include 统计（出现次数）：

| 依赖 | 次数 | 依赖 | 次数 |
| ------ | ----- | ------ | ----- |
| `local/i2c` | 7 | `local/logger` | 6 |
| `registry/audio` | 6 | `registry/lvgl` | 5 |
| `local/spi` | 5 | `local/i2s` | 5 |
| `local/display` | 5 | `registry/touch` | 3 |
| `local/ledc` | 3 | `device/*`（多种） | 各 1–2 |

board 层同时依赖 `local` + `registry` + `device` 三层，是典型的「上层消费底层」结构。

---

## 4. 关键设计模式

1. **单例 + 不可拷贝**：所有 board 类均为 `GetInstance()` 静态局部单例，删除拷贝/移动构造。
2. **Config 继承封装**：`struct XxxConfig : public xxx_config_t` 构造器填参，屏蔽 IDF 结构体细节。
3. **Logger 引用注入**：`Logger& logger_` 贯穿所有类，统一标签化日志。
4. **CMake 变量化 + glob**：`INCLUDE_DIRS`/`REQUIRES_*`/`SOURCES` 用变量声明后统一 `idf_component_register`。
5. **Kconfig 板卡选择**：`WRAPPER_ESP32_BOARD` 选项 + `IDF_TARGET` 条件编译，决定编译哪个 board cpp。

---

## 5. 已发现的架构问题

### 5.1 `device/` 与 `board/` 分层正确（无问题）

澄清：`device/` 下的「厂商/板卡命名」设备是**独立模块驱动**，通过注入总线/底层芯片
实现解耦，可脱离 board 单独使用。这是合理的模块化设计，**不构成职责泄漏**，
拆分 board 时**无需**迁移这些文件。真正的边界是：`device/` = 可复用设备零件，
`board/` = 按板卡编排这些零件的组装逻辑。

### 5.2 死依赖 `esp32-camera`

`idf_component.yml` 声明了 `esp32-camera: ^2.0.11 (public)`，但 `src/` 全量 grep
**无任何引用**。属于历史遗留，应删除。

### 5.3 板级依赖挂在 wrapper 上

`idf_component.yml` 中的 `m5stack_core_s3`、`m5stack_tab5`、`esp_lcd_ili9881c`、
`esp_lcd_touch_gt911`、`esp_io_expander_pi4ioe5v6408` 均为**板级专属依赖**，却由通用
wrapper 组件声明（且 `public: true`），会把板卡负担传染给所有消费者。

> 注意：`m5stack_*_keyboard` / `comx_lte` / `unit_extio2` 等模块级设备虽然名带板卡，
> 但它们只依赖 IDF 本体 + `local`，**不引入额外 registry 依赖**，因此它们属于
> wrapper 是合理的；真正应随 board 下放的只有上述「板级专属」依赖。

### 5.4 缺少板级抽象接口

app 直接 `#include "board/lilygo/t-lora-pager.hpp"` 并调用 `LilyGoLoraPager::GetInstance()`，
无 `BoardBase` 之类的统一接口。好处是零抽象开销，代价是换板卡需改 app 代码。

### 5.5 `PowerHub` 无条件编译

`src/board/m5stack/powerhub.cpp` 被 `list(APPEND SOURCES ...)` 无条件加入，未受
`CONFIG_WRAPPER_ESP32_BOARD_*` 门控，任何 target 都会编译这个 M5 专属文件。

---

## 6. board 拆分评估：是否应独立为 `nix-board-esp-idf`

### 6.1 结论

**建议拆分。** 且由于 `device/` 的模块级设备本就与板卡解耦（可留在 wrapper），
拆分的边界变得**更清晰**：只需要把「板级编排逻辑 + 板级专属依赖」分离出去，
`device/` 层整体留在 wrapper，无需迁移。

`board/` 本质是 **BSP（Board Support Package）+ 设备编排器**，与 `local/registry/device`
的「可复用 HAL/中间件/设备零件」性质不同。从分层、依赖方向、变更频率、目标耦合四个
维度看，独立为 `nix-board-esp-idf` 是更合理的工程决策。

### 6.2 支持拆分的核心理由

1. **依赖方向天然支持**：board 单向依赖 wrapper，无反向依赖。拆出后形成
   `nix-board-esp-idf → REQUIRES nix-wrapper-esp-idf` 的干净自顶向下依赖，
   wrapper 不再需要感知任何具体板卡。

2. **变更频率不同**：近期提交几乎都围绕 board（`392a7e3 修正 T-Lora Pager XL9555 引脚映射`、
   `cc90884 改善 t-lora-pager display power`、`a7eafc6 键盘支持`）。板级引脚/初始化是
   最易变、最「脏」的代码，隔离后板级迭代不再触碰通用 wrapper 的版本。

3. **目标/依赖耦合**：board 与 `IDF_TARGET`（S3 vs P4）强绑定，并拉入一堆重依赖
   （m5stack BSP、DSI LCD、GT911、Pi4IOE、ES8311 等）。通用 wrapper 不应背负这些。

4. **可扩展性**：seeed-studio 已留空占位，后续板卡会持续增加；若不拆，wrapper 会
   越来越臃肿，且每个新增板卡都会污染通用组件。

5. **「设备级使用」与「板级使用」的清晰分离**：`device/` 的模块级设备已支持脱离 board
   单独使用（直接实例化并注入总线/底层芯片）。拆分 board 后，这一解耦更彻底——
   用户想只用某个设备时，只依赖轻量的 wrapper；想开箱即用整块板时，才依赖
   `nix-board-esp-idf`。两个使用层级对应两个组件，语义清晰。

6. **生态一致性**：作者已有 `nix-launcher-esp-idf` / `nix-wrapper-esp-idf` 两个独立
   仓库，再拆 `nix-board-esp-idf` 形成「launcher / wrapper(HAL) / board(BSP)」三层，
   职责清晰。

### 6.3 拆分前提（必须先做的清理）

1. **PowerHub 门控**：`powerhub.cpp` 应纳入 `CONFIG_WRAPPER_ESP32_BOARD_*` 条件编译，
   而不是无条件 `APPEND`。（或随 board 一起下放，见 6.4）

2. **剥离板级专属依赖**：把 `m5stack_core_s3`、`m5stack_tab5`、`esp_lcd_ili9881c`、
   `esp_lcd_touch_gt911`、`esp_io_expander_pi4ioe5v6408` 从 wrapper 的 `idf_component.yml`
   移入 `nix-board-esp-idf`；并删除死依赖 `esp32-camera`。
   —— `device/` 下的模块级设备**保留在 wrapper**，它们只依赖 IDF 本体，无需迁移。

3. **迁移 Kconfig + CMake 板卡选择**：`WRAPPER_ESP32_BOARD` 菜单与「按板卡选择源文件」
   逻辑从 wrapper 移入 `nix-board-esp-idf` 的 `Kconfig.projbuild` + `CMakeLists.txt`。

### 6.4 拆分后目标结构

```
nix-wrapper-esp-idf (通用 HAL/中间件/设备零件, 板卡无关)
└── src/
    ├── local/      IDF 本体封装
    ├── registry/   注册组件封装
    ├── device/     芯片级驱动 (xl9555/bq25896/st7796/axp2101/...)
    │               + 模块级设备 (lilygo_t_lora_pager_keyboard / m5stack_comx_lte /
    │                 m5stack_unit_extio2 / *_keyboard 等，保留)
    └── misc/       console / u8g2-hal

nix-board-esp-idf (BSP / 设备编排器, REQUIRES nix-wrapper-esp-idf)
└── src/board/
    ├── lilygo/t-lora-pager/
    ├── m5stack/core-s3/ cardputer/ tab5/ powerhub/
    └── seeed-studio/xiao-sense/
    + Kconfig.projbuild (板卡选择菜单)
    + idf_component.yml (板级专属依赖)
```

### 6.5 可选增强（非必须）

- 在 wrapper 定义 `BoardBase` 抽象接口，board 提供具体实现，app 只依赖接口 + 工厂/Kconfig，
  彻底解耦「app ↔ 具体板卡」。当前 app 直接写死具体 board 单例，短期够用，
  若后续要「同一套 app 跑多块板」再引入即可。

- 若要进一步强化「设备级使用」体验，可在 wrapper 侧提供一个「设备组合器」（非板卡绑定），
  让用户按需实例化若干 `device/` 模块而不经过 board。这属于可选演进，当前直接实例化
  设备类已可满足需求。

### 6.6 风险与注意

- 拆分涉及子模块仓库切割，需新建 `nix-board-esp-idf` 仓库 + `.gitmodules` 增加条目，
  并更新根仓库子模块指针（参照 `git.md` 中 launcher/wrapper 子模块操作惯例）。
- `device/` 模块级设备保留在 wrapper，拆分时**不应**迁移它们，避免破坏「设备可独立
  使用」的解耦设计。
- 拆分初期建议「先清理、后拆分」两步走，避免一次提交混入太多语义变更。

---

## 7. 一句话总结

`nix-wrapper-esp-idf` 是「`local`(IDF封装) → `registry`(中间件) → `device`(设备零件：
芯片级 + 模块级) → `board`(BSP/编排器)」的四层单向架构。`device/` 与 `board/` 的边界
是「可复用设备零件」vs「按板卡编排设备」，二者解耦（device 不依赖 board，可单独使用），
设计合理。当前仅剩的问题是：wrapper 背负板级专属依赖与死依赖 `esp32-camera`、以及
`powerhub.cpp` 未门控。**把 board 独立为 `nix-board-esp-idf` 是合理且推荐的，
且拆分更干净——`device/` 整体留在 wrapper，只需下放板级编排逻辑与专属依赖。**

---

## 8. 拆分前清理：执行记录（2026-11-26）

### 8.1 已完成

| # | 清理项 | 改动文件 | 说明 |
| --- | -------- | ---------- | ------ |
| 1 | PowerHub 门控 | `Kconfig.projbuild`、`CMakeLists.txt` | 新增 `CONFIG_WRAPPER_ESP32_POWERHUB`（默认 `n`），`powerhub.cpp` 仅在启用时编译 |
| 2 | 删除死依赖 `esp32-camera` | `idf_component.yml` | `src/` 零引用；它同时是 `m5stack_core_s3` 的传递依赖 |
| 3 | 删除未使用 BSP 依赖 `m5stack_core_s3` / `m5stack_tab5` | `idf_component.yml` | 源码未使用这两个 BSP 组件（board/m5stack/*.cpp 直接用 esp_lcd_* / device/* 驱动） |
| 4 | 锁定 lvgl 版本（编译验证附带修复） | `main/idf_component.yml` | 移除上述依赖触发依赖锁重解析，`lvgl` 被从 9.5.0 升到 9.6.0~1，其中 `LV_MEM_SIZE_KILOBYTES` / `LV_ASSERT_HANDLER_INCLUDE` 弃用告警在 `-Werror=cpp` 下编译失败；锁定 `lvgl/lvgl: 9.5.0` 恢复 |

### 8.2 验证结果

- `idf.py build` **通过**（esp32s3，app 分区剩余 67%）。
- `# CONFIG_WRAPPER_ESP32_POWERHUB is not set`；`build/build.ninja` 中 `powerhub` 出现 0 次（确认未编译）。
- `dependencies.lock` 中 `esp32-camera` / `esp_jpeg` / `m5stack_core_s3` / `m5stack_tab5` 已消失；
  `managed_components/` 中对应目录已被组件管理器自动清除。
- `lvgl` 版本回到 `9.5.0`。

### 8.3 暂未执行（留待拆分阶段）

- **板级专属依赖下放**（`esp_lcd_ili9341`/`esp_lcd_st7789`/`esp_lcd_touch_ft5x06`/
  `esp_io_expander_pi4ioe5v6408`/`esp_lcd_ili9881c`/`esp_lcd_touch_gt911`）：
  需要目标仓库 `nix-board-esp-idf` 存在后才能迁移，且这些组件当前被 `board/`、`device/`
  源码实际引用，现阶段不能从 wrapper 移除。
- **`WRAPPER_ESP32_BOARD` 菜单与「按板卡选源文件」逻辑迁移**：属于拆分本体动作。

> 注：`device/` 下的模块级设备（`*_keyboard`、`comx_lte`、`unit_extio2`）**未被改动**，
> 保留在 wrapper，符合「设备可独立使用」的解耦设计。

---

## 9. 板级依赖下放的风险评估 与 wrapper 条件编译可行性（2026-11-26）

### 9.1 依赖现状与真实耦合

wrapper 中依赖 registry 组件的位置（`src/` 实测）：

| wrapper 位置 | 依赖组件 | 代码引用方式 |
| --- | --- | --- |
| `device/ili9341.hpp` | `espressif/esp_lcd_ili9341` | **硬 include**，无守卫 |
| `device/ili9881c.hpp` | `espressif/esp_lcd_ili9881c` | **硬 include**，无守卫 |
| `device/gt911.hpp` `.cpp` | `espressif/esp_lcd_touch_gt911` | `#if __has_include(...)` 守卫 |
| `device/pi4ioe5v6408.hpp` | `espressif/esp_io_expander_pi4ioe5v6408` | `#if __has_include("esp_io_expander.h")` |
| `registry/touch.hpp` | `espressif/esp_lcd_touch` | 硬 include，**且未在 manifest 显式声明**（靠 ft5x06 / gt911 传递获得） |

这 4 个 device 驱动的**实际使用者只有 board 代码**：

- `ili9341` → `board/m5stack/core-s3.cpp`
- `ili9881c` / `gt911` / `pi4ioe5v6408` → `board/m5stack/tab5.{hpp,cpp}`

其余 device（xl9555 / bq25896 / tca8418 / axp2101 / aw9523 / ssd1306 / ip5306 / st7796）
只依赖 IDF 本体，`st7796` 更是本地移植（源 LilyGoLib），没有 registry 依赖。

### 9.2 直接把依赖下放到 board、代码不动的后果（4 类）

1. **编译期直接失败**：`ili9341.hpp`、`ili9881c.hpp` 无条件 include 组件头。
   wrapper 的 TU 中找不到该头 → `fatal error: esp_lcd_ili9341.h: No such file`。
   （IDF 的 include 目录只经 REQUIRES 逐级**向下**传播，board 的 REQUIRES 不会回流到 wrapper）

2. **静默功能丢失（最隐蔽）**：`gt911` / `pi4ioe5v6408` 用 `__has_include` 守卫。
   依赖下放后 wrapper 的 TU 中 `__has_include` 为 false → 头文件整体被跳过、`.cpp` 编译成空。
   **编译不报错**，直到 board 调用这些类时在**链接期**报 `undefined reference`。

3. **ODR 违例风险**：`__has_include` 是**逐 TU（translation unit）求值**的。
   board 的 TU 能看到组件头（board 有 REQUIRES）→ 类定义存在；wrapper 的 TU 看不到 → 类定义不存在。
   同一头文件在不同 TU 展开结果不同，属于未定义行为。

4. **隐式传递依赖断裂**：`registry/touch.hpp` 硬 include `esp_lcd_touch.h`，
   但 `idf_component.yml` 里**从未直接声明** `espressif/esp_lcd_touch`，只靠
   `esp_lcd_touch_ft5x06` / `esp_lcd_touch_gt911` 传递。这两个一旦下放到 board，
   `esp_lcd_touch` 就会从 wrapper 的 REQUIRES 闭包里消失 → `registry/touch` 编译失败。
   **这是当前已存在的隐藏耦合**，无论是否拆分都应先补上显式声明。

### 9.3 wrapper 能否「自动检测环境是否提供某组件并自动启用编译」—— 可以，但必须在 CMake 层做

#### 实测（在 wrapper/CMakeLists.txt 中打印检测结果，`idf.py reconfigure`）

由于 IDF 会把每个组件的 CMakeLists 执行**两遍**（第一遍：`__component_get_requirements`
早期的脚本模式实例，用于展开 REQUIRES；第二遍：正式处理并建库），检测表达式必须两遍结果一致：

| 检测表达式 | 第一遍 | 第二遍 | 可用 |
| --- | --- | --- | --- |
| `TARGET idf::espressif__esp_lcd_ili9341` | NO | YES | ❌ 不一致 |
| `idf_build_get_property(bc BUILD_COMPONENTS)` 查列表 | 空（0 项） | 148 项 | ❌ 不一致 |
| `"___idf_espressif__esp_lcd_ili9341" IN_LIST BUILD_COMPONENT_TARGETS` | YES | YES | ✅ |
| 以上对未安装组件（s3 下的 gt911） | NO | NO | ✅ 一致 |

结论：

- **managed component 的组件名带命名空间前缀**，形如 `espressif__esp_lcd_ili9341`
  （不是 `esp_lcd_ili9341`）。
- `idf::<name>` 别名在 REQUIRES 展开阶段还不存在，**不能**用于条件 REQUIRES。
- `BUILD_COMPONENTS` 在该阶段为空，**不能**用。
- 可用的稳定信号是 `BUILD_COMPONENT_TARGETS` 里的占位 target `___idf_<ns>__<name>`
  （占位 target 在 `__component_add` 阶段创建，早于任何组件 CMakeLists）。
- 组件因 `rules`（如 `target == esp32p4`）未安装时，检测结果为「不存在」，行为正确。

> 注意：`___idf_` 是 IDF 内部命名约定，跨 IDF 大版本可能变化；升级 IDF时需回归验证。

#### 可用的实现骨架（方案 B）

```cmake
# 1) 能力探测（两遍一致）
idf_build_get_property(__build_component_targets BUILD_COMPONENT_TARGETS)
function(wrapper_component_available out name)
  if("___idf_${name}" IN_LIST __build_component_targets)
    set(${out} TRUE PARENT_SCOPE)
  else()
    set(${out} FALSE PARENT_SCOPE)
  endif()
endfunction()

# 2) 条件加入源文件 + REQUIRES + 能力宏
wrapper_component_available(HAS_ILI9341 espressif__esp_lcd_ili9341)
if(HAS_ILI9341)
  list(APPEND SOURCES src/device/ili9341.cpp)
  list(APPEND REQUIRES espressif__esp_lcd_ili9341)
endif()

idf_component_register(SRCS ${SOURCES} INCLUDE_DIRS ${INCLUDE_DIRS} REQUIRES ${REQUIRES})

# 3) 能力宏用 PUBLIC 传播给依赖方（board），保证所有 TU 看到一致定义 → 规避 ODR
idf_component_get_property(__lib ${COMPONENT_NAME} COMPONENT_LIB)
if(HAS_ILI9341)
  target_compile_definitions(${__lib} PUBLIC WRAPPER_HAS_ILI9341=1)
endif()
```

头文件侧：

```cpp
#pragma once
#if defined(WRAPPER_HAS_ILI9341)   // 不要用 __has_include（per-TU 求值会 ODR 分裂）
#include "esp_lcd_ili9341.h"
class Ili9341 { ... };
#endif
```

#### 方案 B 的固有局限

- 组件是否被**下载**取决于 `idf_component.yml`：能力检测只能决定「环境中已存在时是否启用」。
  若 wrapper 单用（无 board），组件不会被下载 → 该能力自动关闭，符合预期；
  但反过来「环境里恰好装了但没人用」也会被自动启用，属可接受但需知晓的行为。
- 条件 REQUIRES 仍要求 wrapper 自己编得通，即**代码与依赖必须同时条件化**，只条件化依赖没有意义。
- 拆分后若 board 需要这些类，board 必须自己 REQUIRES 对应组件（能力宏经 PUBLIC 传播，能保证声明一致）。

### 9.4 结论与建议

| 方案 | 做法 | 评价 |
| --- | --- | --- |
| **A（推荐）** | 把 `device/ili9341`、`device/ili9881c`、`device/gt911`、`device/pi4ioe5v6408` **连同依赖一起**移到 `nix-board-esp-idf` | 这 4 个驱动只被 board 使用，本质是板级显示/IO 封装；移动后 wrapper/device 零 registry 依赖，不需要条件编译复杂度，也无 ODR/链接隐患 |
| B（可选） | 依赖下放 board，wrapper 内用 CMake 能力检测 + 条件编译 | 技术上可行（已实测），但需维护 `___idf_` 内部命名依赖、能力宏传播、两遍一致性；复杂度换来的收益仅是「wrapper 单用时也能按需启用」 |
| 混合 | 依赖留在 wrapper（带 `rules: target == ...`），仅做能力检测编译 | 拆分意义被削弱，仅隔离了编排逻辑 |

**推荐 A**，并附两项必须的前置修复：

1. `registry/touch.hpp` 显式声明 `espressif/esp_lcd_touch`（补当前隐藏的传递依赖）。
2. 若保留 `gt911` / `pi4ioe5v6408` 在 wrapper（不推荐），必须把 `__has_include` 改为
   CMake 注入的能力宏，避免 ODR 与静默链接失败。

---

## 10. 最终决策（方案 C）：wrapper 全量依赖，board 只依赖 wrapper

### 10.1 决策

综合「device 层全部保留在 wrapper（未来可能有其它板卡复用这些设备）」的定位，
**不采用**第 9 节的方案 A（依赖下放）与方案 B（条件编译），改为：

> **wrapper 的 `idf_component.yml` 保留所有依赖组件配置，默认启用全部功能与依赖；
> 拆出的 `nix-board-esp-idf` 只通过 `REQUIRES nix-wrapper-esp-idf` 获得底层能力，
> 不自行声明这些组件依赖。**

- device 层的设备封装及其所需 registry 组件（`esp_lcd_ili9341` / `esp_lcd_ili9881c` /
  `esp_lcd_touch_gt911` / `esp_io_expander_pi4ioe5v6408` / `esp_lcd_st7789` /
  `esp_lcd_touch_ft5x06` / `esp_codec_dev` / `esp_lvgl_port` / `elf_loader` / `esp_lcd_touch`）
  全部留在 wrapper 并声明为 `public`。
- board 项目（`nix-board-esp-idf`）依赖 wrapper 后，这些 public 依赖经 REQUIRES 闭包
  自动传递，board 源码可直接使用对应头文件，无需重复声明。
- 「按开发板裁剪无用组件」作为后续优化项，不在本次实现（届时再评估方案 B 的能力检测
  或组件瘦身策略）。

### 10.2 本决策下的关键点

1. **不用再纠结依赖下放的 4 类风险**（编译硬失败 / 静默链接失败 / ODR / 传递依赖断裂）：
   依赖不下放，风险自然消失。
2. **`__has_include` 守卫保留**：`gt911` / `pi4ioe5v6408` 目前用 `__has_include`。
   在「wrapper 全量依赖」前提下，wrapper 自身的 TU 一定能看到对应组件头（因 public
   依赖在 wrapper 内可用），`__has_include` 恒为 true，不会产生 ODR 分裂。
   —— 前提是这些组件在 wrapper 的 `idf_component.yml` 中确实已声明（已满足）。
3. **`registry/touch.hpp` 的隐藏耦合必须显式化**（已修复）：`esp_lcd_touch.h` 此前靠
   `esp_lcd_touch_ft5x06` 传递提供。若 board 项目只依赖 wrapper 而不直接依赖 ft5x06，
   只要 wrapper 显式 `public` 声明了 `espressif/esp_lcd_touch`，board 侧仍能正确展开。

### 10.3 本次改动（已执行并验证）

- `idf_component.yml`：新增 `espressif/esp_lcd_touch`（`public: true`, `version: ^1.2.0`），
  显式化 `registry/touch.hpp` 依赖。
- 验证：`idf.py reconfigure` + `idf.py build` 通过；`dependencies.lock` 中
  `espressif/esp_lcd_touch` 进入 `direct_dependencies`；`lvgl/lvgl` 保持 `9.5.0` 未升级。

### 10.4 最终决定（已确认）

- **死依赖不恢复**：`esp32-camera`（纯死依赖）、`m5stack_core_s3` / `m5stack_tab5`
  （官方 BSP，手写 board 代码未引用）保持删除状态，不再加入 `idf_component.yml`。
- **PowerHub 相关错误配置项已删除**：
  - 澄清：M5Stack PowerHub 是**独立模块/开发板**，属板级代码，不属于 wrapper 通用能力。
    之前在「拆分前清理」中为其新增的 `CONFIG_WRAPPER_ESP32_POWERHUB` Kconfig 项及
    「与开发板解耦、可按需启用」的描述是**错误的**。
  - 处理：删除 `Kconfig.projbuild` 中的 `CONFIG_WRAPPER_ESP32_POWERHUB` 配置项，
    删除 `CMakeLists.txt` 中的 `if(CONFIG_WRAPPER_ESP32_POWERHUB)` 门控（改为注释），
    并从 `sdkconfig` 移除残留的 `# CONFIG_WRAPPER_ESP32_POWERHUB is not set`。
  - `powerhub.cpp` 不再参与 wrapper 编译（`build/build.ninja` 中出现 0 次）。
  - `powerhub.cpp` / `powerhub.hpp` 源码**保留**，待后续建立新工作区独立 board 时
    一并迁移。注：其实现本就不完善（`powerhub.hpp` 的空 `PowerHub` 单例与
    `powerhub.cpp` 的 `PowerHubI2c` 实现脱节），迁移时需一并修正。
- **后续计划**：另建新工作区继续，独立 board 部分为 `nix-board-esp-idf`。
