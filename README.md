# j-ai-assets

AI 角色多媒体与提示词资产库（成图与独立提示词目录分离管理；每张定稿图对应一份合并收口后的单一完整可抵达提示词）。

## 目录结构

```text
j-ai-assets/
├─ AGENTS.md                         # 角色半写实基准资产制作与归档规范
└─ 角色/
   ├─ gemini/
   │  ├─ 二次元/                     # 原始二次元立绘与四张完整设定图
   │  └─ 日韩半写实_唯美半写实/       # 半身像 + 三视图 + 服装细节 + 道具细节（原生图 + 4K 超分）
   │     ├─ prompts/                # _spec.txt + 单图单一可抵达提示词 (<图名>-v1.txt)
   │     └─ ref/                    # 去文字去边框参考图与纯 3D 局部参考图
   ├─ grok/
   │  ├─ 二次元/                     # 原始二次元四张完整设定图
   │  └─ 日韩半写实_唯美半写实/       # 半身像 + 三视图 + 服装细节 + 道具细节（原生图 + 4K 超分）
   │     ├─ prompts/                # _spec.txt + 单图单一可抵达提示词 (<图名>-v1.txt)
   │     └─ ref/                    # 去文字去边框参考图与纯 3D 局部参考图
   └─ muse/                         # Muse 原图 + 独立半身像（原生图 + 4K 超分）+ 舞蹈视频（无二次元原设层）
      └─ prompts/                   # _spec.txt + 单图单一可抵达提示词 (<图名>-v1.txt)
```

## 角色资产一览

| 角色 / 风格目录 | 核心定稿资产 | 提示词索引 |
|---|---|---|
| `角色/gemini/日韩半写实_唯美半写实/` | `01-人物半身像-v1.png` / `-4k.png`、`02-全身三视图-v1.png` / `-4k.png`、`03-服装细节-v1.png` / `-4k.png`、`04-道具细节-v1.png` / `-4k.png` | [prompts/README.md](角色/gemini/日韩半写实_唯美半写实/prompts/README.md) |
| `角色/grok/日韩半写实_唯美半写实/` | `01-人物半身像-v1.png` / `-4k.png`、`02-全身三视图-v1.png` / `-4k.png`、`03-服装细节-v1.png` / `-4k.png`、`04-道具细节-v1.png` / `-4k.png` | [prompts/README.md](角色/grok/日韩半写实_唯美半写实/prompts/README.md) |
| `角色/muse/` | `muse.png` / `muse-4k.png`、`01-人物半身像-v1.png` / `-4k.png`、`muse跳舞.mp4` | [prompts/README.md](角色/muse/prompts/README.md) |
