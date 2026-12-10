# 生日拼贴卡 · birthday-collage-card

一个豆包 / Doubao Agent 技能（Skill）：上传一张**人像或宠物照片**，自动生成拼贴手账风生日祝福海报——写实照片白边贴纸抠图 + Q 版卡通化身 + 手绘蛋糕 / 星星 / 信封等贴纸元素 + 手写标题，生日主题默认采用「Happy（主体头像）Birthday」标题嵌头像版式。

![生日拼贴卡效果示例](assets/style-reference.png)

## 效果特征

- 上下两段式分色纹理背景（默认浅蓝波点布 + 粉色卡纸，可换配色）
- 主体白边贴纸抠图 + 同款 Q 版手绘卡通化身，人宠合影严格保持物种边界
- 手绘贴纸元素：闪粉星星、草莓蛋糕、信封火漆印、对话气泡、曲线箭头等
- 手写体主标题 / 祝福 / 气泡短词，默认禁止多余文字与水印
- 默认 3:4 竖版，支持 9:16、1:1、4:3

## 安装

将整个 `birthday-collage-card` 文件夹放入豆包 Agent 工作区的用户技能目录：

```text
<workspace>/workspace/.user_skills/birthday-collage-card/
├── SKILL.md
├── references/
│   └── style-dna.md
└── assets/
    └── style-reference.png
```

重启 / 新开对话后自动加载。

## 使用

上传人物、宠物或人宠合影照片，然后说：

- “用生日拼贴卡做成这种拼贴手账风生日海报”
- “把这张照片做成生日拼贴卡 / 剪贴簿风贺卡”

可在生成后继续调整：名字 / 年龄 / 祝福语、配色、装饰元素、画幅、是否保留标题嵌头像。

## 目录说明

| 路径 | 作用 |
|---|---|
| `SKILL.md` | 技能入口：触发描述与六步工作流 |
| `references/style-dna.md` | 风格 DNA、提示词模板、画幅参数与质检清单 |
| `assets/style-reference.png` | 风格锚点参考图 / 效果示例（image_edit 多图参考用） |

## 自定义

- 调整提示词结构、元素库、文案模板：编辑 `references/style-dna.md`。
- 替换风格基准：用同风格参考图覆盖 `assets/style-reference.png`（文件名保持不变）。
- 修改触发词与流程：编辑 `SKILL.md` 顶部 `description` 与正文。

## 效果示例与隐私说明

`assets/style-reference.png` 既是 image_edit 多图参考的风格锚点，也是本技能生成的效果示例（生日主题、标题嵌头像版式）。图中人物为示例形象，由用户上传照片经本技能生成，仅用于风格参考与展示；如需完全无真人的公开示意，可替换为纯卡通 / 虚构角色示意图（文件名保持不变）。
