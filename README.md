# 🧠 Hermes Agent Custom Skills

自定义 Skills 集合，适用于 [Hermes Agent](https://hermes-agent.nousresearch.com) by Nous Research。

## 📦 Skills 列表

| Skill | 分类 | 描述 |
|-------|------|------|
| [dream-interpretation](./dream-interpretation/) | lifestyle | 🌙 解梦：分析梦境象征意义，结合心理学（弗洛伊德/荣格）和传统文化（周公解梦）解读梦境 |
| [zhouyi-divination](./zhouyi-divination/) | lifestyle | 🔮 周易占卜：六爻起卦、卦象解读、易经智慧。支持报数起卦、时间起卦、铜钱法 |
| [ni-haixia-tcm](./ni-haixia-tcm/) | lifestyle | 🏥 倪海厦中医体系：经方辨证、六经传变、常用经方、针灸要穴、养生要诀 |
| [x-obsidian](./x-obsidian/) | productivity | 🔖 X书签同步至Obsidian：把 X（Twitter）书签归档为 Obsidian 笔记，并做增量去重与索引维护 |

## 🚀 安装方法

### 方法一：手动安装
将 Skill 文件夹复制到 Hermes Agent 的 skills 目录：
```
Windows: %LOCALAPPDATA%\hermes\skills\<category>\<skill-name>\
macOS:   ~/Library/Application Support/hermes/skills/<category>/<skill-name>/
Linux:   ~/.local/share/hermes/skills/<category>/<skill-name>/
```

### 方法二：通过 Hermes Agent 命令
在与 Hermes Agent 对话时说：
```
安装解梦Skill
安装周易占卜Skill
安装倪海厦Skill
```

## 📋 Skill 详细说明

### 🌙 dream-interpretation（解梦）
- **心理学解读**：弗洛伊德（潜意识欲望）、荣格（原型意象）、认知心理学
- **传统文化解读**：周公解梦参考
- **常见梦境速查**：坠落、飞翔、蛇、水、牙齿脱落等12种常见梦境
- **使用方式**：描述你的梦境，获得多维度解读

### 🔮 zhouyi-divination（周易占卜）
- **起卦方式**：报数起卦 / 时间起卦 / 铜钱法
- **卦象体系**：八卦 + 六十四卦完整速查
- **解卦框架**：本卦、变卦、动爻、五行生克
- **综合建议**：事业/感情/财运/健康多维分析
- **使用方式**：说「帮我起卦」，报两个三位数即可

### 🏥 ni-haixia-tcm（倪海厦中医）
- **六经辨证**：太阳/阳明/少阳/太阴/少阴/厥阴完整体系
- **十大经方**：桂枝汤、小柴胡汤、四逆汤等常用方剂
- **针灸要穴**：四总穴歌 + 10个常用穴位
- **诊断体系**：望诊、十问、脉诊
- **健康六标准**：倪海厦养生要诀
- **使用方式**：描述症状，获得经方辨证分析

## ⚠️ 免责声明

- 所有 Skill 内容仅供学习参考
- 中医方剂不可自行用药，需在专业医师指导下使用
- 占卜解梦仅供参考，不可替代理性判断
- 如有健康问题请及时就医

## 📄 License

MIT License

---

> 💡 这些 Skills 是为 Hermes Agent 用户提供的传统文化和生活类工具，传承中华智慧。
