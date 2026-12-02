# j-ai-assets

AI 角色多媒体与提示词资产库（成图与独立提示词目录分离管理，支持多轮复现与图生视频参考）。

## 目录结构

```text
j-ai-assets/
└─ 角色/
   ├─ grok/
   │  ├─ 二次元/                     # 原始二次元四张完整设定图
   │  └─ 日韩半写实_唯美半写实/       # 半身像 + 全身三视图（原生图 + 4K 超分）
   │     ├─ prompts/                # 独立提示词资产（_spec.txt + 按图名分目录）
   │     └─ ref/                    # 去文字去边框单格参考图
   └─ muse/                         # Muse 原图 + 独立半身像（原生图 + 4K 超分）+ 舞蹈视频
      └─ prompts/                   # 独立提示词资产（_spec.txt + 按图名分目录）
```

## 角色资产一览

| 角色 / 风格目录 | 核心定稿资产 | 提示词说明 |
|---|---|---|
| `角色/grok/日韩半写实_唯美半写实/` | `01-人物半身像-v1.png` / `-4k.png`、`02-全身三视图-v1.png` / `-4k.png`、`03-服装细节-v1.png` / `-4k.png`、`04-道具细节-v1.png` / `-4k.png` | [prompts/README.md](角色/grok/日韩半写实_唯美半写实/prompts/README.md) |
| `角色/muse/` | `muse.png` / `muse-4k.png`、`01-人物半身像-v1.png` / `-4k.png`、`muse跳舞.mp4` | [prompts/README.md](角色/muse/prompts/README.md) |
