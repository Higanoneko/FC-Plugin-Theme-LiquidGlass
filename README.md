# Apple Liquid Glass

[furrycons-theme-liquidglass-v1.4.0.zip](https://github.com/Higanoneko/FEC-Plugin-Theme-LiquidGlass/releases/download/v1.4.0/furrycons-theme-liquidglass-v1.4.0.zip) · [主题商店](https://github.com/Higanoneko/FEC-Plugin-Theme) · [插件主页](https://github.com/Higanoneko/astrbot_plugin_furrycons)

半透明玻璃卡片让海报颜色透进内容区。展会编号和状态放在独立胶囊中，缩写紧挨标题。海报保持原比例，按卡片高度贴右排列。

| 展会列表 | 单场详情 |
| --- | --- |
| [![列表预览](docs/dark-list.png)](docs/dark-list.png) | [![详情预览](docs/dark-detail.png)](docs/dark-detail.png) |

[浅色列表](docs/light-list.png) · [浅色详情](docs/light-detail.png) · [深色列表](docs/dark-list.png) · [深色详情](docs/dark-detail.png)

预览均由插件渲染器离线生成，使用示意封面和虚构活动。

## 在机器人上使用

FurryCons 插件已内置这款主题。管理员可以在「主题外观」里直接选择它。如需独立跟随此仓库更新，打开「主题仓库」，载入[主题索引](https://github.com/Higanoneko/FEC-Plugin-Theme/blob/main/themes.yaml)，试览并安装「Apple Liquid Glass」。也可以下载上方的主题 ZIP 手动导入。

安装后在管理页选择本地版本，设置全局或当前会话的默认主题。内置副本仍可使用。插件 v0.6.0 起，标题包含主办方，列表将徽标放在标题旁。旧版插件保留单独的主办方行。

- 主题标识 `liquidglass`，版本 `1.4.0`，格式 1，模板数据 2。
- 兼容插件 `>=0.4.0,<1.0.0`。仓库安装需要 v0.5.0 或更高版本。
- 紧凑、海报、网格三种列表布局，均支持明暗模式。
- 玻璃底色、强调色和明暗模式由管理页配置。海报边缘分段延展，缺图时使用内置占位。

## 修改与验证

独立源码位于 [theme/](theme)。从[开发包](https://github.com/Higanoneko/FEC-Plugin-Theme/releases)解压 `furrycons-theme-kit`，将开发包目录与本仓库目录并排放置。进入开发包目录，使用 Python 3.12 及以上和 uv 执行以下命令。

```sh
uv sync --locked --no-dev
uv run --no-dev python -m playwright install chromium
uv run --no-dev python scripts/theme_dev.py check ../FEC-Plugin-Theme-LiquidGlass/theme
uv run --no-dev python scripts/theme_dev.py preview ../FEC-Plugin-Theme-LiquidGlass/theme previews --mode dark --sample-cover "#5693d8"
uv run --no-dev python scripts/theme_dev.py pack ../FEC-Plugin-Theme-LiquidGlass/theme dist/furrycons-theme-liquidglass-v1.4.0.zip
uv run --no-dev python scripts/theme_dev.py check dist/furrycons-theme-liquidglass-v1.4.0.zip
```

| 修改内容 | 文件 |
| --- | --- |
| 名称、版本、配色与布局 | [theme.json](theme/theme.json) |
| 列表卡片与详情层级 | [list.html](theme/list.html)、[detail.html](theme/detail.html) |
| 海报构图 | [_poster.html](theme/_poster.html)、[layout.css](theme/layout.css) |
| 玻璃效果与标签 | [glass.css](theme/glass.css)、[capsules.css](theme/capsules.css) |

改编为自己的主题时，请使用独立的标识、名称和作者。发布更新前提高版本号，确认 ZIP 根目录能直接看到 `theme.json`。详见[主题提交指南](https://github.com/Higanoneko/FEC-Plugin-Theme/blob/main/CONTRIBUTING.md)。
