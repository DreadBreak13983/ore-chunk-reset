# Ore Chunk Reset

独立的 **Minecraft 26.3 / Fabric** 模组：用世界种子重置指定区块、指定高度和指定矿石的矿脉分布，或把矿石转换回指定的载体方块。支持图形界面、最多 64 个区块、一次撤销和红色警告提示。

## 依赖与安装

- Minecraft **26.3**
- Fabric Loader **0.20.1**（要求 `>=0.15.3`）
- Fabric API **0.166.2+26.3**
- Java 25

专用服务器装在服务端 `mods/`，想使用图形界面的客户端也需要安装同一个 jar；单人游戏或局域网主机直接装进客户端 `mods/`。命令和图形界面操作都需要 `COMMANDS_GAMEMASTER` 权限（OP/管理员）。未安装该模组的客户端仍然可以使用服务端命令。

## 图形界面（GUI）

在游戏内直接输入（不需要任何参数）：

```text
/orechunkreset
```

聊天栏不会打开界面时，请确认客户端和服务端都装有本模组，并且你已经连接进世界。界面标题为“矿石区块重置”。

![Ore Chunk Reset GUI](screenshots/gui.png)

![当前维度不可用的红色标签](screenshots/gui-unavailable.png)

### 界面字段

| 字段 | 默认值 | 说明 |
|---|---|---|
| 矿石列表 | 空 | 要处理的矿石方块 ID，逗号分隔，例如 `minecraft:diamond_ore,minecraft:deepslate_diamond_ore`；支持 `#标签` 和 `all` |
| 载体列表 | `minecraft:stone,minecraft:deepslate` | 石头、深板岩等载体，逗号分隔；支持 `#标签` |
| 最低 Y | `-64` | 包含边界 |
| 最高 Y | `-1` | 包含边界 |
| 区块数 | `1` | 1–64，以你当前所在位置为中心选择最近的 N 个区块 |

界面会自动去掉列表中的空格，所以 `minecraft:stone, minecraft:deepslate` 也可以直接填写。输入框的矿石列表和载体列表不能为空。

### 材质图标按钮

矿石和载体输入框下方各有一排带方块材质的图标按钮：

- 点击图标会把它对应的方块 ID 添加或移除到所在列表；已包含的 ID 会以绿色边框和绿色背景高亮。
- 鼠标悬停会显示方块的本地化名称和完整 ID。
- 矿石或载体较多时，使用两端的 `<`、`>` 按钮翻页，字段标题旁会显示当前页码。
- 不属于当前维度的矿石图标底部带有红色“不可用”小标签；点击它不会写入列表，底部会用红字提示该矿石不能在此维度重置或转载体。
- 除常见载体外，载体图标还会自动加入当前维度可用矿石的 `RuleTest` 匹配到的所有已注册载体。例如火星维度会显示火星石，月球维度会显示月岩、月球玄武岩等星球载体；其他维度的专属载体不会显示，例如水星深色风化层不会出现在主世界。
- 图标按钮只对应输入框中显式写出的 ID。使用 `#标签` 或 `all` 时，请继续在输入框中编辑。

![火星维度自动出现的火星石载体按钮](screenshots/gui-mars-carrier.png)

主世界只会出现主世界矿脉可用的载体，不会混入水星专属载体：

![主世界载体按钮](screenshots/gui-overworld-carrier.png)

### 按钮

- **重置矿石**：提交参数，按世界种子重新生成矿脉；不会立刻修改世界。
- **矿石转载体**：提交参数，只把选中矿石转换回所选载体，不重新生成矿石；等同于 `strip` / `clear`。
- **确认执行**：执行刚才提交的请求；请求 30 秒内有效。
- **撤销上一次**：撤销该玩家最近一次执行的重置或转换。
- **取消**：取消尚未确认的请求。
- **关闭**：关闭界面，保留当前填写的参数供下次打开使用。

“撤销上一次”的悬停提示固定分为“撤销最近一次重置或矿石转载体”“只能撤销 1 次”“重启服务器后记录失效”三行，不会再出现“1”和“次”被换行拆开的情况。

![撤销按钮悬停提示](screenshots/gui-undo-tooltip.png)

### 操作流程

1. 站在要处理的区域，输入 `/orechunkreset` 打开界面。
2. 点击材质图标或手动填写矿石、载体、高度和区块数，点击“重置矿石”或“矿石转载体”。
3. 界面底部的状态行会显示服务端返回的确认提示；界面顶部始终以红字显示 4 条警告。
4. 点击“确认执行”立即执行，或点击“取消”放弃。结果会以绿色（成功）或红色（失败）显示在底部状态行。
5. 需要回退时点击“撤销上一次”。再次点击会提示唯一一次撤销机会已经用完。

界面每次操作都会在服务端重新校验权限、ID、高度和区块数；客户端输入校验只是为了尽早提示错误。

### 维度限制

矿石只能在其实际能够生成的维度处理，例如：

- 下界石英、远古残骸只能在下界处理。
- Galacticraft 的月球、火星、金星等星球矿石只能在对应星球维度处理。
- 主世界矿石只能在主世界处理，末地矿石只能在末地处理。

在错误维度显式输入这些矿石 ID，例如在主世界输入 `minecraft:nether_quartz_ore` 或 `galacticraft:mars_iron_ore`，请求会被拒绝并显示类似提示：

```text
矿石 minecraft:nether_quartz_ore 不属于当前维度 minecraft:overworld，
不能在这里重置或转载体。下界石英只能在下界处理，其他星球矿石只能在对应星球处理。
```

图形界面中，矿石图标会保留显示，但用红色“不可用”小标签标出当前维度不能处理的矿石；命令的 Tab 补全、`all` 和 `#标签` 也只包含当前维度有效的矿石。

载体规则同样按当前维度过滤：如果一个矿石方块在多个维度共用，但各维度矿脉使用的载体规则不同，本模组只采用当前维度实际存在的矿脉特征对应的规则。因此主世界不会发现只属于水星、火星等维度的专属载体，手动填写这些载体也不能通过校验。

## 命令

不带参数打开图形界面（需要装有本模组的客户端）：

```text
/orechunkreset
```

命令方式（仍然完整支持，适用于未安装客户端模组的玩家或服务器控制台）：

```text
/orechunkreset <reset|strip|clear> <矿石列表> <载体列表> <最低Y> <最高Y> [区块数]
/orechunkreset confirm
/orechunkreset cancel
/orechunkreset undo
```

### reset：按世界种子重新生成矿脉

```text
/orechunkreset reset <矿石列表> <载体列表> <最低Y> <最高Y> [区块数]
```

- 先列出本次要重置的区块、矿石种类、载体种类和高度，再输入 `/orechunkreset confirm` 执行；30 秒内有效。
- 在原区块的私有副本上：先把选中的矿石替换成所选载体，再按世界种子重放包含所选矿石的生成阶段，最后只把允许的“载体 ↔ 矿石”变化写回。原版主世界矿脉位于 `UNDERGROUND_ORES`，下界石英、远古残骸等位于 `UNDERGROUND_DECORATION`，两种都会按正确阶段重放。
- 会重放目标区块外一圈相邻区块的矿脉，用于还原跨区块边界的矿脉贡献。
- 只作用于 `[最低Y, 最高Y]` 和目标区块内；不会修改范围外或未选中的方块。

### strip / clear：只把矿石恢复为载体

```text
/orechunkreset strip <矿石列表> <载体列表> <最低Y> <最高Y> [区块数]
```

`clear` 与 `strip` 等价。它只把选中的矿石方块按所选载体还原，**不会重新生成矿石**，适合清除某类矿石或把矿石位置还原为石头/深板岩。同样需要 `/orechunkreset confirm`，同样会生成一次撤销记录。

### undo：撤销最近一次重置或 strip

```text
/orechunkreset undo
```

- 只保留“最近一次”执行的重置或 strip 的改动前快照。
- **只能撤销 1 次！** 撤销后立即消耗掉本次机会；再输入 `undo` 会提示没有可撤销记录。
- 重新执行一次 reset/strip 会替换旧的撤销记录，不会同时保留多次历史。
- 撤销时只有当前方块仍然等于重置后的状态才会恢复；如果该位置之后又被玩家或其他操作改动，会跳过并统计跳过数量。
- 撤销记录只保存在**当前服务器运行内存**中，重启服务器后丢失；发起重置的玩家/控制台各自只有自己最近一次操作的撤销记录。

### 参数格式

- **矿石列表**：逗号分隔的方块 ID，或 `#` 开头的方块标签，例如：
  ```text
  galacticraft:deepslate_aluminum_ore,minecraft:deepslate_diamond_ore
  #c:ores/aluminum
  ```
  `ores` 可以写 `all`，表示当前维度实际可生成的、受支持的矿脉输出方块。
- **载体列表**：逗号分隔的方块 ID 或 `#标签`，例如：
  ```text
  minecraft:stone,minecraft:deepslate
  #minecraft:stone_ore_replaceables,#minecraft:deepslate_ore_replaceables
  ```
  当一个矿石可以匹配多个所选载体时，按载体列表的先后顺序优先。
- 界面按钮和命令补全会自动列出常见载体，以及当前维度可用矿石的替换规则匹配到的所有已注册载体（包括模组的星球石材、月岩、玄武岩、岩石小行星等）；其他载体仍可手动输入 ID 或 `#标签`。
- **最低Y / 最高Y**：包含边界；超出当前维度高度的部分会被夹到维度范围内，如果范围完全不重叠会报错。
- **区块数**：可选，默认 **1**，最大 **64**。以命令执行位置（图形界面中为玩家所在位置）的区块为圆心，按区块中心到圆心的距离平方从小到大选取前 N 个区块。距离相同时，先取 X 更小（更靠西）的区块；若 X 相同，再取 Z 更小（更靠北）的区块，因此同距离时偏向西北：正西先于正北，正北先于正南，正南先于正东；同距离对角线的顺序是西北、西南、东北、东南。N 不是边长，N 较小或不是平方数时，最外圈可能只取到部分区块。
- 矿石和载体都可用 Tab 补全方块 ID；矿石只列出当前维度有效的矿石，载体除常见载体外还会自动补全当前维度矿石规则匹配到的模组载体。

### 示例：把主世界深层铝/锡/硅矿重置

先确认：

```text
/orechunkreset reset galacticraft:aluminum_ore,galacticraft:deepslate_aluminum_ore,galacticraft:tin_ore,galacticraft:deepslate_tin_ore,galacticraft:silicon_ore,galacticraft:deepslate_silicon_ore minecraft:stone,minecraft:deepslate -64 -1 25
```

再执行：

```text
/orechunkreset confirm
```

撤销：

```text
/orechunkreset undo
```

## 红色警告提示

图形界面顶部固定显示以下 4 条红色警告；通过命令发起 reset/strip 时，这 4 条警告会以红字发送到聊天栏：

- **警告：重置范围过大会导致严重卡顿、卡死，甚至游戏崩溃！**
- **警告：重置可能会破坏原有结构、洞穴、装饰方块或其他建筑！**
- **注意：本次重置只能撤销 1 次！撤销记录保存在服务器运行内存中，重启服务器后会丢失。**
- **警告：重置前请先备份存档！**

命令方式下，撤销成功后会用红字再次提醒撤销机会已用完；再次尝试撤销时会收到红字错误提示。图形界面中红色“只能撤销 1 次”的警告始终可见，撤销结果显示在底部状态行。

## 实现与限制

- 支持所有继承原版 `AbstractOreFeature` 的矿脉方块——包括原版矿石和 Galacticraft 的矿石；矿石 ID 通过实际加载的 `PlacedFeature` 自动发现。
- 维度可用性由当前维度实际生物群系中、各生成阶段的矿脉特征计算；主世界和下界的矿脉若位于不同生成阶段，会各自在正确阶段重放。`all` 和 `#标签` 也会按当前维度过滤。
- 载体由当前维度实际矿脉特征的 `RuleTest` 自动发现，可覆盖模组星球石材、月岩、玄武岩、小行星岩石等；同一矿石方块跨维度共用时不会混用其他维度的载体规则。常见载体仍保留在按钮列表和补全中，未自动发现的载体也可以手动输入。
- 只修改选中的矿石方块和选中的载体方块；石头/深板岩之外的方块不会被当作普通载体替换。
- 不会把已经挖成空气的洞穴或隧道填回石头/深板岩；只处理当前仍是载体或选中矿石的方块。
- 按世界种子和当前地形重放矿脉，包含边界相邻区块的贡献；由于原版跨区块重叠矿脉会受最初区块生成顺序影响，极少数区块边界位置可能与世界首次生成时略有差异。需要完全恢复某次具体操作前的状态，请使用 `undo`。
- **区块数越大，撤销快照占用的内存和命令执行时间越多**；超过 64 个区块不会接受。执行前务必备份存档。
- 图形界面是模组自带的客户端屏幕；专用服务器和客户端都需要安装本模组。没有安装客户端模组时仍可使用命令。
- 图形界面的操作以玩家当前位置为中心选取区块；控制台发起的操作以 `positioned` 指定的位置为中心。

## 构建（Gradle 9.9.2）

```text
JAVA_HOME=<JDK 25> gradle build
```

输出：`build/libs/orechunkreset-1.0.0.jar`。

## English quick reference

Standalone Fabric 26.3 utility mod. Requires Fabric API. Type `/orechunkreset` with no arguments in game to open the graphical editor (both server and client need the mod); the same operations remain available as commands (gamemaster permission):

```text
/orechunkreset reset <ores> <carriers> <minY> <maxY> [chunks]
/orechunkreset strip <ores> <carriers> <minY> <maxY> [chunks]
/orechunkreset clear ...          # alias of strip
/orechunkreset confirm
/orechunkreset cancel
/orechunkreset undo
```

`reset` replays seeded ore features on private chunk copies and copies back only selected carrier↔ore changes. `strip`/`clear` only converts selected ores back to selected carriers. Lists are comma-separated block IDs or `#tags`; chunks default to 1 and are capped at 64. Every reset/strip requires confirmation. Warnings are shown in red. Only the single most recent reset/strip per player/console can be undone, once, and the undo snapshot is held in server memory only (lost on restart). Air/other blocks are never restored, and a block changed again after the reset is skipped by undo.

Ores are dimension-restricted: each ore can only be processed in a dimension whose biomes actually contain its ore feature. For example, nether quartz and ancient debris belong to the Nether, and planet ores belong to their own planet dimensions. A wrong-dimension request is rejected with a dedicated message. The GUI shows every ore-like material icon, marks ores unavailable in the current dimension with a small red badge, and displays the same dimension message if one of those icons is clicked. Generated ore steps are replayed where they actually belong (nether quartz/ancient debris use `UNDERGROUND_DECORATION`, overworld ores use `UNDERGROUND_ORES`); `all` and `#tags` are limited to ores valid in the current dimension.

Carrier buttons and command completion are also automatic: in addition to the common vanilla carriers, every registered block that matches the `RuleTest` of a current-dimension ore is offered. This includes modded planet stone, moon rock, lunar basalt, Venus rock and asteroid rock. Carrier rules are dimension-scoped: if an ore block is shared by several dimensions with different carrier rules, only the rules from the current dimension's ore features are used, so a Mercury carrier will not appear in the Overworld. Other carriers can still be entered manually as IDs or `#tags`.

The GUI has fields for ores, carriers, min Y, max Y and chunks, material icon buttons under both the ore and carrier fields (click to toggle an ID; use `<`/`>` to page), plus buttons to request a reset, request a strip, confirm, cancel, undo the most recent operation, or close. It always shows the four warnings in red at the top and displays the server's result in green/red at the bottom. The requested reset/strip is centered on the player's chunk. Chunks are ordered nearest first; equal-distance ties prefer smaller X (west), then smaller Z (north).
