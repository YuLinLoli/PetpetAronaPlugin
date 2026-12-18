# petpet · Arona 插件

把 [Dituon/petpet](https://github.com/Dituon/petpet) 的模板渲染能力移植进 Arona-rs 框架的
**功能插件**：识别触发词后，按模板把头像与文字合成成表情图片（PNG / GIF 动图）回复出去。

## 发布信息

```text
petpet 0.1.10
适用于 Arona-rs 1.7.0（符号布局 11）
Windows：rustc 1.98.0，x86_64-pc-windows-msvc，--release，crt-static
Linux：  rustc 1.98.0，x86_64-unknown-linux-gnu，--release，cargo-zigbuild 按 glibc 2.17 基线链接
下载后放进 <框架运行目录>/plugins/petpet/，重启框架
```

产物名 Windows 是 `petpet_plugin.dll`、Linux 是 `libpetpet_plugin.so`，**两者不能互换**：
插件是被 `dlopen` 进宿主进程的，装载前框架要逐项比对工具链指纹，目标三元组就是其中一项。
Linux 那份按 glibc 2.17 链接，所以框架的标准包与 compat 包宿主装的是同一个 `.so`，不必二选一；
这个后缀只影响链接阶段，指纹里的 `target` 仍是 `x86_64-unknown-linux-gnu`，与普通 gnu 构建一致。

插件 id 为 `petpet`，决定 `config/petpet/arona.yml`、`data/petpet/` 这两个目录。工具链必须与
宿主完全一致，对不上会被装载器直接拒载（框架 `PLUGIN_DEVELOPMENT.md` §22）。
框架 1.2.1 起只比布局号 + 工具链指纹，crate 版本不再参与；但 1.2.0 及更早编的插件在 1.2.1
宿主上会被拒载——指纹串去掉了 `arona/<版本>` 前缀，而比对是全等，按同一份源码重编即可。

## 安装

1. 用同一套工具链编译出动态库（见「从源码构建」）：Windows 是 `petpet_plugin.dll`，
   Linux 是 `libpetpet_plugin.so`。
2. 放进 `<运行目录>/plugins/petpet/`：Windows 用 `petpet_plugin.dll`，Linux 用 `libpetpet_plugin.so`。
3. 重启框架，在管理面板里启用「Petpet 表情包」功能。
4. 首次启动会创建 `data/petpet/templates/` 并写入一份说明文件。
5. 把模板（每个模板一个子目录）放进 `data/petpet/templates/<模板名>/`：
   - 官方素材：<https://github.com/Dituon/petpet-templates>
   - 一个字目录里要有 `template.json`（新版）或 `data.json`（旧版），以及它引用的图片。
     旧版模板的背景就是该目录里的 `0.png`、`1.png`…… 帧序列。
6. 新增/修改模板后，在管理面板重载插件，或改动一次 `config/petpet/arona.yml` 触发热重载。

## 用法

默认触发指令是 `pet`：

| 消息 | 行为 |
| --- | --- |
| `pet` | 回复所有可用模板的索引（该条不受冷却限制） |
| `pet <模板>` | 用指定模板，头像取发送者 + At/图片 |
| `pet <模板> @某人 文本` | 头像按 At 顺序填入，`文本` 作为 `${0}` 等文本参数 |
| `pet @某人` | At 了人但没写模板 → 随机模板（`random_on_at`） |
| `kiss @某人` | `command_head` 为空时，首词命中模板 id / 别名即触发 |
| At 或直接发送图片 | 图片会替换图像参数 |

- **头像映射**：`to` 取最后一个头像（通常是 At 的人），`from` 取倒数第二个，`group` 是群头像，
  `bot` 是机器人头像；没有 At/图片时自动补成 `[bot, 发送者]`。
- **文本映射**：`to` / `from` / `group` / `bot` 是名字，`raw` / `text` 是整段附加文本，
  `0`、`1`…… 取第 n 个空格分隔的文本参数。
- **触发文本只取文字段**（与原版 petpet 的 `MessageChain.contentText` 一致）：图片、@、引用、表情
  都不参与匹配，所以 `@某人 亲亲`、`[图片]pet`、`亲亲[图片]`、`pet @某人` 都能触发，谁先谁后都行。
- **戳一戳**：群内收到戳一戳（Poke / Nudge）时，若全局 `nudge_enabled` 与本群的
  `petpet.nudge` 开关都开启，有 `nudge_probability` 概率用随机模板生成一张图，并单独计时冷却。
- **回复会引用触发消息**：群内生成的表情图带 `reply` 段引用触发它的那条消息（与原版 petpet 的群回复一致）；私聊不引用。
- **模板索引走合并转发**：群里直接发 `pet` 会用合并转发（节点昵称 `Petpet!`）发出模板列表；私聊或实现端不支持时自动降级成文本 / 平铺消息。
- **GIF 无限循环**：动图模板导出的 GIF 写入 `NETSCAPE2.0` 循环块，和原版一样一直循环播放。
- 冷却：`cooldown_time`（群）、`user_cooldown_time`（用户）与 `global_cooldown_time`
  （全局，所有群 / 用户共用，普通触发与戳一戳都生效）；命中冷却时按 `in_cooldown_message`
  回复，填 `[nudge]` 表示改戳一戳，留空则不回复。

### 管理指令

命令名会按框架设置自动补上前缀 `/`，也就是 `/pet`（别名 `/petpet`），需要群管理员
（或框架管理员）身份：

| 指令 | 说明 |
| --- | --- |
| `/pet on` / `/pet off` | 开启 / 关闭本群的 Petpet（等价 `/pet feature on\|off`） |
| `/pet enable` / `/pet disable` | 全局启用 / 停用 Petpet 插件 |
| `/pet plugin on` / `/pet plugin off` | 在本群整体启用 / 停用 Petpet 插件 |
| `/pet nudge on` / `/pet nudge off` | 单独开关本群的戳一戳响应（与渲染开关互不影响） |
| `/pet ban @某人` / `/pet unban @某人` | 加入 / 移出本群黑名单（也可回复某人的消息，或直接写 QQ 号） |
| `/pet banlist` | 查看本群黑名单 |
| `/pet status` | 查看当前开关状态 |

不带斜杠的 `pet on` 之类同样会被识别并执行，鉴权走同一套群管理员判断。

### 群开关与黑名单（与 GUI 互通）

- 插件向框架登记了三个可分群开关的功能：`petpet`（渲染）、`petpet.nudge`（戳一戳）与
  `petpet.admin`（管理指令），在管理面板「功能开关」页会各自出现一个勾选框，按插件折叠后
  还能整组开关。戳一戳的勾选框与 `/pet nudge on\|off` 是同一份数据。
- 群内黑名单直接写进框架的 `group_settings.<群号>.blacklist`，与管理面板「群成员」页的
  开关是**同一份数据**：面板里勾选/取消与 `/pet ban`、`/pet unban` 双向同步。
- 消息事件的黑名单过滤由框架统一完成；戳一戳（notice）事件不走消息链路，插件内单独挡了一道。

## 配置

配置文件由框架生成并热重载：`config/petpet/arona.yml`（区名 `petpet`）。

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `command` | `pet` | 触发指令；单独出现时回复模板索引 |
| `command_head` | 空 | 关键词前缀；设为 `#` 则需 `#kiss @某人` |
| `cooldown_time` | `0` | 群聊冷却（毫秒），0 不冷却 |
| `user_cooldown_time` | `1000` | 同一用户在群内的冷却（毫秒） |
| `in_cooldown_message` | `技能冷却中...` | 冷却提示；`[nudge]` 表示改戳一戳，留空不回复 |
| `nudge_enabled` | `true` | 戳一戳总开关（全局）；与按群的 `/pet nudge` 开关取 AND |
| `nudge_probability` | `0.3` | 戳一戳触发随机模板的概率（0-1） |
| `global_cooldown_time` | `0` | 全局冷却（毫秒），所有群 / 用户共用，0 不冷却 |
| `default_template` | 空 | 默认模板 id，留空自动选权重最高者 |
| `disabled_templates` | `[]` | 禁用的模板 id |
| `avatar_size` | `640` | 头像请求尺寸，会吸附到 40/100/140/640 |
| `templates_dir` | 空 | 模板目录，留空用 `data/petpet/templates` |
| `font_path` | 空 | 字体文件；留空自动在系统字体里找中文字体 |
| `random_on_at` | `true` | At 机器人但没写模板时是否用随机模板 |
| `max_frames` | `120` | 单条消息的动画帧数上限 |
| `max_side` | `1200` | 合成结果最大边长，超出等比缩小 |
| `cache_entries` | `512` | 资源缓存条数上限 |
| `cache_bytes` | `268435456` | 资源缓存字节上限（默认 256 MB） |

## 性能与内存

- **输入 / 输出图都不落盘**：输入图的字节会内联成 `data:` URI，解码后随本次请求一起释放；
  输出图直接交给框架内嵌发送（同机部署可在框架侧开 `send_image_as_file` 改走直传）。
  `data/petpet/image/` 不再写文件，旧版本遗留的会在启动时清理。
- **逐帧流式渲染**：合成时按帧渲染 → 缩放 → 编码后立即释放，不再一次性把整段动画的所有帧
  留在内存里；`max_frames`、`max_side` 同时压制峰值占用。
- **字面那一层不在本插件里**，用框架的 `arona::runtime::text`（2026-10-17 先换惰性后端、同日三份重复
  实现并成这一份）。它装的是"字体文件的原始字节 + 按 (字符, 字号) 计的有界字形缓存 + `PxScale` 换算 +
  Weak 缓存"，画到哪个字才解析哪个字。换掉的 fontdue 那条路会把字体文件里**每个码位**的轮廓全量
  预解析后常驻，实测 126~170 MB（simhei 126、msyh 160.6、simsun 156、Noto 170——只跟字形个数与
  轮廓复杂度走，跟文件多大无关，换小文件省不下来）。惰性这一档常驻就是文件字节那一档、装载 0.01 s。
  换后端**不改观感**：两档的几何逐字比过（TrueType 与 CFF 两类轮廓都验），包围盒与 advance
  最大偏差 0 格、0.0 px。
  两个口径由框架保证与 fontdue 一致，图上的字才不会跳：`PxScale` 的基准是
  `height_unscaled() = ascent - descent` 而不是 `unitsPerEm`（雅黑 1320 vs 1000），不换算整张图的文字
  会整体小 24%；`line_metrics` 是 hhea 三数乘 `px / units_per_em`、`new_line_size = ascent - descent + line_gap`，
  取不到仍落回 0.8/-0.2/1.2 那一档兜底。
- **粗体用随包那份真 Bold**（`SourceHanSerifCN-Bold.otf`），不是把常规描粗：四亚像素偏移叠画那种假粗
  在衬线体上会把笔画糊掉。字面里没配到粗体那一档时（比如用户只放一个单文件进 `fonts/`）才退回叠画，
  `has_bold()` 就是那道口。量宽与折行也跟着换面——拿常规去量、用粗体去画会溢出模板里那个框。
  判据 `the_bold_style_draws_heavier_than_regular`（粗体那一张的墨必须比常规多，两条路都成立）。
- **字面出图一结束就还**：插件里**不再有字面槽，也没有宽限期**（2026-10-17 按用户意见收掉）。缓存与
  生命周期都在框架那一级——只存 `Weak`，谁渲染谁拿强引用，最后一次渲染放手就整个还给分配器。
  原来那十分钟宽限期为的是躲开 fontdue 的 0.33 s 重解析；惰性后端下装载是 0.01 s，那一档代价小到
  不值得为它多维护一份状态。`PetpetAssetSweep` 那个 tick 现在只管素材缓存。
  启动与热重载仍探测一次并把用的字体名记进日志（配置写错当场说），那份探测结果只用于打日志。
- **资源缓存双上限 + 闲置回收**：模板图片 / 解析后的帧数据按「条数 `cache_entries` + 字节
  `cache_bytes`」双重上限做 LRU 淘汰，超出即从头淘汰最久未用的条目；LRU 只在新素材挤进来时才动，
  所以另有一条每 5 分钟跑一次的 `PetpetAssetSweep`，把 10 分钟内没被任何一次渲染碰过的条目丢掉
  （热的留下）。代价是那批素材下次用到要重读重解：本地文件几毫秒，远端 URL 多一次下载。
- **渲染并发限流**：同时进行的合成任务被限制在固定并发（默认 2），避免多群同时放大图打满内存。
- **冷却表清理**：群 / 用户 / 全局冷却表条目超过阈值时顺手清一次过期项，长跑不涨。
- **内存读数怎么量**：`src/memprobe.rs` 是只在 `cfg(test)` 编译的计数分配器（生产 dll 不含），
  存活字节、高水位、drop 之后回不回得来各自是数，另从 `K32GetProcessMemoryInfo` 取工作集与私有字节
  （任务管理器「内存」那一列就是工作集）。跑法：
  `cargo test --release --lib -- --ignored --test-threads=1 --nocapture the_font_goes_back`。
  本机实测（收进框架那一份实现之后）：取字面 **34.9 MB**（雅黑常规 + 粗体两份，本插件用得到粗体）、
  装载 0.02 s，出图期间再取多占 0.0 MB / 耗时 0.161 ms（查表 + Arc 计数，不再读盘），
  两次渲染都放手之后存活 **0.0 MB**、工作集 6.8 → 6.9 MB、私有 1.2 → 1.2 MB、
  进程峰值工作集 41.8 MB，之后再取能重新长回来（0.02 s）。这四条都钉成了断言。
  换之前同一枚探针：160.6 MB / 0.33 s，回收后再取要 0.39 s。

## 模板支持

- **新版 `template.json`**：`type`（`image`/`gif`）、`metadata`（`alias`/`description`/
  `in_random_list`/`default_template_weight`/`hidden`/`preview`）、`canvas`、`delay`/`fps`、
  `elements`（`image` / `avatar` / `text` / `background`）。
- **旧版 `data.json`**：`type`（`IMG`/`GIF`）、`avatar`（`pos` 支持逐帧数组、`fit`、`round`、
  `avatarOnTop`、`crop`、`angle`、`opacity`、`style`/`filter`）、`text`（含 `$txt1[默认]` 旧语法）、
  `background`（画布尺寸/颜色）、`alias`、`delay`、`reverse`、`hidden`。
  `background.size` 支持 `avatar0Width` / `avatar0Height` 这类元素尺寸变量（对称系模板靠它反推画布）。
- **长度表达式**：`px` / `vw` / `vh` / `cw` / `ch` / `%`、四则运算、变量（如 `to_width`），
  以及 `min(a, b)` / `max(a, b)`。
- **图像元素**：
  - `coords` 支持 XYWH 与 **P4A 四点透视**（`[[x,y]×4, [anchorX,anchorY]]`，含 `null` 空帧）；
  - `crop` 支持矩形 `[x1,y1,x2,y2]`（或 `[w,h]`）与多边形；
  - `fit`（`fill`/`cover`/`contain`/`none`）、`position`、圆角、`origin`、`angle`、
    `rotate` 逐帧旋转、`opacity`、`start`/`end` 帧区间、`reverse`。
- **滤镜全集**：`gray`、`binarize`、`mirror`、`flip`、`blur`、`contrast`、`hsb`、`noise`、
  `swirl`、`bulge`、`swim`、`halftone`、`dot_screen`、`denoise`、`oil`、`swing_twist`、
  `mirage`（会按需再取一张「内层图」参与亮度融合）。
- **文本元素**：变量替换 `${name}`、`${name:默认值}`（`:-` / `:=` / `:+` 同样接受）、
  `$name` 短格式、`\` 转义与默认值嵌套；排版支持换行（`break`）、按宽度缩放（`zoom`）、
  对齐（`left`/`center`/`right`）、基线（`top`/`alphabetic`/`middle`/`bottom`）与描边，
  以及 `style`（`BOLD` / `ITALIC` / `BOLD_ITALIC`，由渲染层合成）。

## 已知限制

- 不支持模板里的 `main.js` 动态脚本（petpet 的 script 模块）；只有 `main.js` 的模板会被跳过。
- 模板引用的素材缺失时，该元素会被跳过并在日志里给出提示，而不是整张图渲染失败。
- 文字排版用 ab_glyph 逐字惰性栅格化，与 Java AWT 的字形度量可能有 1~2px 差异；
  复杂的艺术字效果（阴影、渐变）未移植。

## 从源码构建

```powershell
cd <本仓库>
cargo build --release           # 产物 target/release/petpet_plugin.dll
cargo test                      # 单元测试 + 端到端渲染测试
```

需要与宿主一致的 rustc 1.98.0 与静态 CRT（仓库里的 `rust-toolchain.toml`、
`.cargo/config.toml` 已经钉好）。默认依赖同级的本地框架仓库 `../Arona-rs`——两个仓一起挪盘
不用改任何东西，只有框架挪到别处时才需要动 `Cargo.toml` 里的 `arona` 路径。

用真实模板素材跑一次渲染冒烟（可选）：

```powershell
$env:PETPET_TEMPLATES_DIR = "G:\jvmprojects\petpet-templates\templates\kiss"
$env:PETPET_SAMPLE_IMAGE  = "G:\jvmprojects\petpet\core\src\test\resources\test-images\input.png"
cargo test renders_real_template_dir_smoke -- --ignored --nocapture

# 遍历整个模板目录逐个渲染（需要目录本身）：
$env:PETPET_TEMPLATES_DIR = "G:\jvmprojects\petpet-templates\templates"
cargo test renders_every_template_in_dir -- --ignored --nocapture
```

## 致谢与许可

- 渲染语义、模板格式与头像接口移植自 [Dituon/petpet](https://github.com/Dituon/petpet)（AGPL-3.0）。
- 本插件以 AGPL-3.0-or-later 发布。
