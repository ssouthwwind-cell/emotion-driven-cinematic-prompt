# Emotion-Driven Cinematic Prompt

一个用于 Gemini / ChatGPT 的电影感提示词 Skill。它把用户的情绪意图、叙事关系和画面问题，转译成具体的镜头、构图、光影、色彩、材质和细节密度控制，适合辅助编写文生图、图生图、动漫电影感、真人电影感、机甲科幻和复杂场景提示词。该技能可以有效避免GPT生图带来的大量噪点、暗部死黑、过度锐化问题，本skill支持多图编辑模式，把图片和skill一起使用即可

## 能做什么

- 根据一句简单想法生成结构化电影感提示词
- 把普通提示词改写成更稳定、更有镜头逻辑的版本
- 根据“脏、灰、过锐、暗部堵死、细节太乱”等问题修复提示词
- 针对动漫、真人电影、机甲、科幻、动作场景分别控制画面质感
- 输出中文或英文提示词，默认跟随用户输入语言

## 安装

把整个 `emotion-driven-cinematic-prompt` 文件夹放到 Codex skills 目录中, 或者解压文件使用MD文件直接在聊天框使用：

```text
~/.codex/skills/emotion-driven-cinematic-prompt
```

Windows 常见位置：

```text
C:/Users/<你的用户名>/.codex/skills/emotion-driven-cinematic-prompt
```

目录结构应类似：

```text
emotion-driven-cinematic-prompt/
  SKILL.md
  agents/
    openai.yaml
  examples/
    01-space-mecha.png
    ...
```

重启 Gemini / ChatGPT 后即可使用。

## 使用方式

你可以直接提出需求，例如：

```text
帮我写一个电影感文生图提示词：月球基地上，一台重型机甲抵挡来自宇宙的能量冲击。
```

也可以要求修复画面问题：

```text
这张图太脏、暗部太黑、细节太碎，帮我重写提示词，让画面更干净但仍然有电影感。
```

或者要求指定风格：

```text
把这个提示词改成真人电影质感，低机位、压迫感、暗部干净，不要数码锐化。
```

该套技能适用于本身就具有电影感的画面，建议脑海中先有画面再进行简单描述

## 输出特点

默认完整提示词会按固定字段输出：

```text
【镜头角度】
【镜头尺寸】
【景别】
【景深】
【电影机/胶片质感】

【主体】
【核心身份/物种】
【体型/外貌特征】
【材质/纹理】
【动作/姿态】

【核心机位位置】
【天气与氛围】
【前景】
【中景】
【远景】
【背景】
【主光源/方向】
【光线软硬质感】
【辅光源/互动光】
【特效光/气氛光】
【整体色温/基调】
【色彩饱和体系】
【高光与阴影倾向】
【对比度与饱和度】
```

这种格式的目的不是堆砌电影术语，而是让每个视觉选择都服务于情绪、叙事和画面稳定性。

## 案例展示

以下图片为案例图，用于展示该 Skill 适合生成或优化的电影感提示词方向。

| Space Mecha | Boxing Close-up | Snow Overhead |
|---|---|---|
| ![Space Mecha](examples/01-space-mecha.png) | ![Boxing Close-up](examples/02-boxing-closeup.png) | ![Snow Overhead](examples/03-snow-overhead.png) |

| Monumental Scale | Fantasy Battle | Hospital Drama |
|---|---|---|
| ![Monumental Scale](examples/04-sandworm-scale.png) | ![Fantasy Battle](examples/05-fantasy-battle.png) | ![Hospital Drama](examples/06-hospital-drama.png) |

| Car Chase | Pirate Adventure | Mecha Red |
|---|---|---|
| ![Car Chase](examples/07-car-chase.png) | ![Pirate Adventure](examples/08-pirate-adventure.png) | ![Mecha Red](examples/09-mecha-red.png) |

## 适合场景

- AI 绘画提示词工程
- 真人电影感画面提示词
- 动漫电影感画面提示词
- 机甲、科幻、幻想史诗场景
- 动作、追逐、战争、灾难、冒险镜头
- 修复画面“脏、灰、糊、碎、过锐、暗部堵死”等问题

## 注意事项

- 这个 Skill 只负责写作和优化提示词，不会自动生成图片。
- 如果需要生成图片，请把输出提示词复制到你使用的图像模型或工作流中。
- 不同图像模型对提示词字段的理解不同，建议根据模型习惯适当删减或调整。
- 案例图仅作效果展示，不代表任何模型、平台或第三方服务的官方输出承诺。

## 声明

开源声明、案例图使用说明和责任边界见 [DECLARATION.md](DECLARATION.md)。

