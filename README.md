<div align="center">

<img src="assets/banner.png" alt="克隆音色配音 Skill — voice_cloning_dubbing by oaze-aigc 小羊" width="100%" />

# 🎙️ 克隆音色配音 Skill

**用经同意的声音克隆配音：先试听确认，再批量生成。**

![触发词](https://img.shields.io/badge/触发词-用克隆音色配音-1f6feb?style=for-the-badge)
![Muse](https://img.shields.io/badge/Muse-Skill-8957e5?style=for-the-badge)
![License](https://img.shields.io/github/license/oaze-aigc/voice-cloning-dubbing-skill?style=for-the-badge&color=07c160)
![Stars](https://img.shields.io/github/stars/oaze-aigc/voice-cloning-dubbing-skill?style=for-the-badge&color=f0b429)

</div>

---

## 这是什么

- 同意与样本硬门槛：10–20 秒干净录音 + 准确逐字稿
- 双路线：本地 CosyVoice 开源 / Fish Audio 在线试克隆
- 一句试听先行，一次只改一个变量
- 长稿拆句生成、ffmpeg 拼接、响度统一

完整流程、边界与验收清单见 [`SKILL.md`](SKILL.md)，模板见 [`examples/sample-and-trial-checklist.md`](examples/sample-and-trial-checklist.md)。

## 安装

把仓库链接发给你的 Muse，说一句：

> 学这个 skill：https://github.com/oaze-aigc/voice-cloning-dubbing-skill

或手动安装：

```bash
git clone https://github.com/oaze-aigc/voice-cloning-dubbing-skill.git
cp -r voice-cloning-dubbing-skill ~/workspace/custom-skills/voice_cloning_dubbing
```

## 使用

装好后直接说触发词：

> **用克隆音色配音**

## 边界（实话版）

- 无同意不克隆，不克隆未成年人声音，不冒充他人
- 克隆音色不能变成 Muse 语音聊天音色
- 免费层多为个人用途，商用先核授权

## 作者

小羊（[@oaze-aigc](https://github.com/oaze-aigc)）· 武汉 AIGC 创作者 · 慢慢做，认真做 🐑

MIT License，欢迎 Star / Fork / 提 Issue。
