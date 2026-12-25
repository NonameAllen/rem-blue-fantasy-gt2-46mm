# 雷姆·蓝梦（Rem Blue Fantasy）— 华为 Watch GT2 46mm 表盘

版本 1.0.0 ｜ 适用设备：华为 Watch GT2 46mm（HWHD02，454×454 圆形屏） ｜ 表盘固件版本：2.5.1

本目录是「Rem Crystal Reverie - Huawei Watch GT2 46mm watch face」的本地发布包。表盘主文件为 `Rem_Blue_Fantasy_GT2_46mm.hwt`，面向华为 Watch GT2 46mm（HWHD02，454×454）制作；**尚未在本项目经过 GT2 46mm 真机验证**，安装前请阅读下文限制与校验说明。预览图仅用于展示效果。

## 重要：不要解压或改名

- **不要解压**：`.hwt` 本身就是 ZIP 容器，解压后的文件夹无法作为表盘安装。
- **不要改名**：请保持文件名 `Rem_Blue_Fantasy_GT2_46mm.hwt` 原样。改名会改变文件标识，也与下面的 SHA256 校验值不符。
- 只安装 `.hwt` 文件本身；`preview*.png`、`README.md`、`manifest.json`、`SHA256SUMS.txt` 仅供查看与校验，不需要放进手表。

## 文件清单

### 安装文件与预览图

| 文件 | 大小（字节） | SHA256（大写） | 说明 |
| --- | ---: | --- | --- |
| `Rem_Blue_Fantasy_GT2_46mm.hwt` | 519825 | `687E8B8E08DCBED509ADF0F45CB448CF916223D6CFCA22D2409B21239E469D75` | 表盘安装包，唯一需要安装到手机/手表的文件 |
| `preview.png` | 946654 | `8B64A8F2F90BA0BB80C6E580559E4608E63D765301CFC6D56AF96FAC9474BE95` | 960×960 预览图（数字为示意值） |
| `preview_454.png` | 248525 | `F9DBF3F7EF65F62705E697CE1D52839B3A2737A08EE0DB6E1FC7D458A3B6B0DC` | 454×454 实际尺寸预览图（数字为示意值） |

### 发布辅助文件

| 文件 | 说明 |
| --- | --- |
| `README.md` | 本说明文档 |
| `manifest.json` | 发布元数据（设备、文件大小、SHA256、校验结论、上传状态等） |
| `SHA256SUMS.txt` | 标准 `HASH  filename` 校验和清单，覆盖上述 HWT、两张预览图、README.md 与 manifest.json |

`README.md`、`manifest.json` 自身的 SHA256 记录在 `SHA256SUMS.txt` 中。

## 适用设备与禁止事项

- **仅适用于华为 Watch GT2 46mm**：屏码 `HWHD02`，分辨率 454×454，圆形屏。
- **严禁用于华为 Watch GT2 42mm**：屏码 `HWHD01`，分辨率 390×390，与本表盘不兼容。
- **严禁用于其他分辨率或屏码的手表**（包括但不限于其他 GT 系列型号）。GT2e / GT2 Pro 即使屏码相近也未经本项目验证，请勿直接使用。
- 刷入不匹配的表盘可能导致无法显示、被系统拒绝或需要恢复出厂设置，风险自负。

## Android 安装方法

### 方式一（优先）：Gadgetbridge → File Installer / 安装器

1. 在 Android 手机上安装并打开 **Gadgetbridge**，完成与手表的配对与连接。
2. 在 Gadgetbridge 中找到 **File Installer（文件安装器 / 安装器）** 入口（不同版本菜单名称和位置可能略有差异）。
3. 选择本目录中未经解压、未经改名的 `Rem_Blue_Fantasy_GT2_46mm.hwt` 进行安装。
4. 安装完成后，在手表表盘列表中查找并选择 **Rem Blue Fantasy / 雷姆·蓝梦**。

> Gadgetbridge 对华为 GT2 系列的表盘安装能力取决于 Gadgetbridge 版本、手表固件与手机系统，并非所有组合都可用。若找不到 File Installer 入口、安装失败或安装后手表不显示该表盘，请改用方式二或更新 Gadgetbridge 后再试。

### 方式二（备选）：Huawei Health 本地主题路径

> 以下做法**来自参考项目**，并非本项目在真机上的实测步骤。不同 **Huawei Health（华为运动健康）版本、手机系统与地区** 的可用性不一：入口可能不存在、菜单路径可能不同，或系统拒绝加载本地表盘文件。

1. 将 `Rem_Blue_Fantasy_GT2_46mm.hwt` 原样复制到手机本地存储（例如 `Download` 目录），不要解压或改名。
2. 打开 Huawei Health（华为运动健康）→ 设备 → 表盘 → 查找「本地表盘 / 自定义 / 从文件安装」一类入口（具体名称与位置随版本、地区变化）。
3. 在文件选择器中选中 `Rem_Blue_Fantasy_GT2_46mm.hwt` 并安装；完成后在手表表盘列表中切换。
4. 如果当前版本没有对应入口，请不要通过解压、改名或修改文件的方式绕过——这不会让表盘变得可用，只会让文件失去校验依据。

## SHA256 校验

安装前建议核对文件完整性。校验值与 `SHA256SUMS.txt` 一致，均使用大写十六进制：

```text
687E8B8E08DCBED509ADF0F45CB448CF916223D6CFCA22D2409B21239E469D75  Rem_Blue_Fantasy_GT2_46mm.hwt
8B64A8F2F90BA0BB80C6E580559E4608E63D765301CFC6D56AF96FAC9474BE95  preview.png
F9DBF3F7EF65F62705E697CE1D52839B3A2737A08EE0DB6E1FC7D458A3B6B0DC  preview_454.png
```

### 在 Android 上用 Termux 校验

```bash
# 如提示找不到 sha256sum，可先执行：pkg install coreutils
termux-setup-storage
# 进入存放本发布包的目录（按实际下载位置调整）
cd ~/storage/downloads/rem-blue-fantasy-release
sha256sum Rem_Blue_Fantasy_GT2_46mm.hwt
# 或一次性校验本目录全部文件（需与本说明、manifest.json 位于同一目录）
sha256sum -c SHA256SUMS.txt
```

`Rem_Blue_Fantasy_GT2_46mm.hwt` 的 SHA256 应为：`687E8B8E08DCBED509ADF0F45CB448CF916223D6CFCA22D2409B21239E469D75`。

### 用手机校验工具校验

也可使用文件管理器自带的校验功能或任意哈希校验 App（选择 SHA-256），计算 `.hwt` 文件的摘要并与上面的值逐字符比对（忽略大小写差异也可以，但本项目统一输出大写）。

### 在电脑上校验（可选）

```powershell
Get-FileHash .\Rem_Blue_Fantasy_GT2_46mm.hwt -Algorithm SHA256
```

```bash
sha256sum Rem_Blue_Fantasy_GT2_46mm.hwt
```

## 功能与已知限制

- **仅 GT2 46mm**：`HWHD02`，454×454 圆形屏；禁止用于 GT2 42mm（`HWHD01`，390×390）或其他分辨率，详见上文「适用设备与禁止事项」。
- **最终布局（2026-12-24 晚间版 + 修复）**：顶部为动态温度（值码 4，左）+ 居中动态电量（值码 9）+ 动态天气图标（值码 53，右）；中部为人物与左右步数/心率圆环（下方中文 `步数` / `心率`）；底部为时间与日期/星期；全部无方框。
- **动态温度/天气**：已移除烘焙在背景中的 `18°C` / `多云` 静态文字。温度使用值码 4（2 位数字 + 负号图片 + 静态 `℃`），天气使用值码 53（11 张天气图标，容器 data_type 21）。天气数值依赖手机/华为运动健康把天气数据同步到手表；没有天气文字值码，因此只显示天气图标。月份使用 13 张图（索引 1–12），星期使用 8 张图（索引 1–7 = 周一至周日）；步数/心率圆弧的 center_point 为图片内坐标。
- **无 AOD**：未包含息屏常亮（Always-On Display）模式。
- **尚未经过 GT2 46mm 真机验证**：当前仅在构建环境中完成了格式级检查（ZIP/CRC、华为二进制容器、图片编码、布局与值码、预览图等），未在 Android 手机与实体 GT2 46mm 上实际安装、显示或验证实时数据刷新。
- **格式校验结果**：40 项通过（PASS）、2 项显式警告（WARN）、0 项失败（FAIL），结论为 `PASS_WITH_WARNINGS_FORMAT_ONLY`。两项警告分别是「未进行真机验证」与「天气数据依赖手机同步且未真机验证」。完整报告见 `docs/COMPATIBILITY_REPORT.md`（仓库内）与 `docs/verification.json`。
- **预览数字为示意**：预览图中的时间、日期、步数、心率、电量、温度与天气图标均为渲染用示例值（例如 时间 03:51、日期 12/22、8264 步、心率 72 次/分、电量 78%），仅用于展示版式，不代表实际佩戴时的实时数据；实际显示由手表实时数据驱动（时间、日期、星期、步数、心率、电量、温度、天气图标及步数/心率进度弧均为动态值码）。
- 表盘支持点击步数、心率、电量小组件跳转到手表对应应用（点击目标 `tapApp` 为 10 / 11 / 17，不是数据值码），实际跳转行为取决于手表固件且未真机验证。

## 发布状态

- **已上传到 GitHub 仓库**，Android 手机浏览器下载页面（稳定 HTTPS）：
  https://nonameallen.github.io/rem-blue-fantasy-gt2-46mm/download.html?v=687E8B8E
- 说明：HWT 在仓库中拆分为 8 个 64KB 片段（`release/parts/`），下载页面会在手机浏览器中自动拼接并用 SHA-256 校验后保存为 `Rem_Blue_Fantasy_GT2_46mm.hwt`，无需手动拼接。
- GitHub 仓库：https://github.com/NonameAllen/rem-blue-fantasy-gt2-46mm
- 发布页面：https://github.com/NonameAllen/rem-blue-fantasy-gt2-46mm/releases/tag/v1.0.0
- 发布元数据：https://raw.githubusercontent.com/NonameAllen/rem-blue-fantasy-gt2-46mm/main/release/manifest.json ；校验清单：https://raw.githubusercontent.com/NonameAllen/rem-blue-fantasy-gt2-46mm/main/release/SHA256SUMS.txt
- 更新日期：2026-12-25T09:58:28.225Z

## 构建与校验信息

- 项目：Rem Crystal Reverie - Huawei Watch GT2 46mm watch face
- 表盘标题：Rem Blue Fantasy（雷姆·蓝梦）
- 发布版本：1.0.0
- 构建时间（UTC）：2026-12-25T09:54:24.787Z
- 表盘文件：`Rem_Blue_Fantasy_GT2_46mm.hwt`，519825 字节，SHA256 `687E8B8E08DCBED509ADF0F45CB448CF916223D6CFCA22D2409B21239E469D75`
- 校验结论：`PASS_WITH_WARNINGS_FORMAT_ONLY`（40 PASS / 2 WARN / 0 FAIL）
- 硬件验证：未进行；天气支持：是（值码 4/53，依赖手机同步）；AOD：无

生成时间以 `manifest.json` 中的 `built_at`（来自 `docs/build-metadata.json`）为准；本发布包内容由 `scripts/make-release.js` 确定性生成。
