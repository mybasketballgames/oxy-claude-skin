# oxy-claude-skin

OxygenCode 换肤插件 —— 按 **Claude(Anthropic)官方配色与移动端 UI 风格** 定制。

## 效果

| 扩展点 | 值 | 说明 |
|---|---|---|
| `brandColor` | `#CC785C` | 品牌色从默认 DeepSeek 蓝 `#4D6BFE` 换成 Claude 官方陶土橙(warm clay terracotta) |
| `greeting` | `有什么我可以帮你完成的?` | 首页问候语改为 Claude 式温和口吻 |
| `promptAdditions` | 见清单 | 系统提示词追加「Claude 风格约定」段:温和克制、先结论后依据、最小改动、不粉饰风险 |

## 设计依据

Claude 客户端的视觉语言(公开可见的设计系统特征):

- **画布**:暖米白(cream / warm off-white),而非纯白或冷灰
- **品牌色**:陶土橙 / 暖 clay(`#CC785C` 一带),用于主按钮、链接、选中态
- **文本**:深炭近黑(`#1F1E1D` 一带),次级文本为暖灰
- **整体氛围**:低饱和、暖色温、克制留白,无高饱和撞色

本插件通过 OxygenCode 插件系统的 `brandColor` / `greeting` / `promptAdditions` 三个扩展点生效,无需改宿主代码。

## 安装

1. 打开 OxygenCode → 设置 → 插件
2. 搜索 `oxy-claude-skin`(或 `oxy-claude`)
3. 点击安装,重启应用生效

卸载后自动回滚全部覆盖(品牌色、问候语、提示词段)。

## 目录结构

```
oxy-claude-skin/
├── oxygen-plugin.json   # 插件清单(扩展点声明)
├── README.md
└── prompts/
    └── oxy-claude-skin-style.md   # Claude 风格提示词(按需注入)
```

## 许可

MIT
