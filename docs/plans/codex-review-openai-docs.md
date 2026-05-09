# OpenAI 官方文档审查：电商 AI 生图方案

审查日期：2026-05-08  
被审文档：
- `docs/plans/2026-05-08-ecommerce-ai-image-guide-plan.md`
- `STRATEGY.md`

审查范围：只按 OpenAI 官方资料核对，包括 OpenAI Blog、OpenAI Help、OpenAI API Docs、OpenAI Codex Docs、OpenAI Codex Rate Card。

---

## 1. ChatGPT Images 2.0 / GPT Image 2

### 1.1 官方名称

【声明内容】  
“ChatGPT Images 2.0”是官方名称。

【官方依据（含URL）】  
- OpenAI Blog 使用标题 “Introducing ChatGPT Images 2.0”：https://openai.com/index/introducing-chatgpt-images-2-0/
- OpenAI Help 发布说明使用 “ChatGPT Images 2.0”：https://help.openai.com/en/articles/6825453-chatgpt-release-notes

【结论：准确】  
可继续使用“ChatGPT Images 2.0”。如果写 API 模型名，应写“GPT Image 2 / `gpt-image-2`”，不要把产品名和 API 编号混在一起。

---

### 1.2 模型编号 `gpt-image-2`

【声明内容】  
ChatGPT Images 2.0 对应 API 模型编号 `gpt-image-2`。

【官方依据（含URL）】  
- OpenAI API 图像生成指南写明最新 GPT Image 模型包括 `gpt-image-2`：https://developers.openai.com/api/docs/guides/image-generation
- OpenAI 模型页列出 GPT Image 2，别名为 `gpt-image-2`：https://developers.openai.com/api/docs/models/gpt-image-2

【结论：准确】  
面向开发者/API 的写法应使用 `gpt-image-2`。

---

### 1.3 一次最多生成 8 张

【声明内容】  
ChatGPT Images 2.0 一次最多生成 8 张图。

【官方依据（含URL）】  
- OpenAI API 图像生成指南只说可以用 `n` 参数一次生成多张，没有写“最多 8 张”：https://developers.openai.com/api/docs/guides/image-generation
- OpenAI API 图像生成接口文档中，`n` 参数的范围是 1 到 10，不是 1 到 8：https://developers.openai.com/api/reference/resources/images/methods/generate
- OpenAI Help 的 ChatGPT Images FAQ 没有给出“8 张”上限：https://help.openai.com/en/articles/11084440-chatgpt-images-faq

【结论：不准确】  
不能把“最多 8 张”写成 OpenAI 官方能力。建议改成：“API 可一次请求多张；ChatGPT 网页端实际可选数量以界面为准。”

---

### 1.4 宽高比范围 3:1 到 1:3

【声明内容】  
Images 2.0 / `gpt-image-2` 支持的宽高比范围是 3:1 到 1:3。

【官方依据（含URL）】  
- OpenAI API 图像生成指南写明 `gpt-image-2` 的长边与短边比例不得超过 3:1：https://developers.openai.com/api/docs/guides/image-generation
- OpenAI API 图像生成接口文档写明 `gpt-image-2` 的尺寸约束为长宽比在 1:3 到 3:1 之间：https://developers.openai.com/api/reference/resources/images/methods/generate

【结论：准确】  
可以写“宽高比支持从 3:1 横图到 1:3 竖图”。

---

### 1.5 推理模式 / Thinking Mode

【声明内容】  
ChatGPT Images 2.0 有推理模式，可以在生成前先规划和细化画面。

【官方依据（含URL）】  
- OpenAI Help 发布说明写明 “Images with thinking” 由 ChatGPT Images 2.0 提供，可先规划和细化请求再生成图片：https://help.openai.com/en/articles/6825453-chatgpt-release-notes

【结论：准确】  
能力描述准确。但官方更常用的说法是 “Images with thinking” 或 “ChatGPT Images 2.0 with Thinking”，教程里写“思考模式”可以，最好注明这是界面里的 Thinking 能力。

---

### 1.6 文字渲染改善程度

【声明内容】  
Images 2.0 的文字渲染比上一代大幅改善，英文短文本基本准确，中文短标题成功率高，长中文仍可能出错。

【官方依据（含URL）】  
- OpenAI API 图像生成指南写明 GPT Image 的文字渲染已经显著改善，但在精确位置和清晰度上仍可能失败：https://developers.openai.com/api/docs/guides/image-generation
- OpenAI Help 的 ChatGPT Images FAQ 说明可用 ChatGPT Images 添加文字，但没有给出英文/中文短文本成功率：https://help.openai.com/en/articles/11084440-chatgpt-images-faq

【结论：无法验证】  
“文字渲染显著改善”有官方依据；“英文短文本基本准确、中文短标题成功率高”没有官方成功率依据。建议改成：“短文字效果明显变好，但价格、日期、中文和长段文字仍必须人工核对。”

---

## 2. Codex 图片生成

### 2.1 Codex 自动调用 `gpt-image-1.5`

【声明内容】  
Codex 批量生图会自动调用 `gpt-image-1.5`，不是最新 Images 2.0，质量略差一档。

【官方依据（含URL）】  
- OpenAI Codex Rate Card 列出的图片模型计费项是 GPT-Image-2.0，不是 `gpt-image-1.5`：https://help.openai.com/en/articles/20001106-codex-rate-card
- OpenAI API 模型页显示当前 GPT Image 2 的模型别名是 `gpt-image-2`：https://developers.openai.com/api/docs/models/gpt-image-2
- OpenAI API 图像生成指南列出 `gpt-image-2` 和 `gpt-image-1.5` 都存在，但没有说 Codex 默认使用 `gpt-image-1.5`：https://developers.openai.com/api/docs/guides/image-generation

【结论：不准确】  
不能写“Codex 会自动调用 `gpt-image-1.5`”。更稳妥写法：“Codex 的内置生图能力由当前可用的 OpenAI 图像模型提供；当前官方 Codex 计费页出现的是 GPT-Image-2.0。不要承诺固定模型编号，除非用 API/CLI 显式指定。”

---

### 2.2 `$imagegen` 触发方式

【声明内容】  
在 Codex 里可以用 `$imagegen` 或直接描述生图需求来触发图片生成。

【官方依据（含URL）】  
- OpenAI Codex Skills 文档说明，技能可以通过 `$` 显式提及，也可以由 Codex 根据描述自动匹配：https://developers.openai.com/codex/skills

【结论：准确】  
作为“Codex 技能触发方式”是准确的。但 `$imagegen` 是本机技能名，不是 OpenAI API 的通用命令；面向客户教程要避免写成所有 Codex 环境都必然有这个命令。

---

### 2.3 图片生成配额消耗是普通任务 3-5 倍

【声明内容】  
Codex 图片生成任务消耗配额速度是普通文本任务的 3-5 倍。

【官方依据（含URL）】  
- OpenAI Codex Rate Card 以 credits / million tokens 列出不同模型和输入/输出类型的计费，并未给出“图片任务等于普通任务 3-5 倍”的固定倍率：https://help.openai.com/en/articles/20001106-codex-rate-card

【结论：无法验证】  
没有官方固定倍率依据。实际消耗取决于模型、输入图片数量、输出图片大小、文字 token 和任务时长。建议改成：“图片生成通常比纯文字任务更耗额度，具体以 Codex 当时的额度提示和官方 Rate Card 为准。”

---

## 3. DALL·E 3 退役日期

### 3.1 2026 年 5 月 12 日退役

【声明内容】  
DALL·E 3 退役日期是 2026 年 5 月 12 日。

【官方依据（含URL）】  
- OpenAI API Deprecations 页面列出 DALL·E model snapshots，替代模型为 GPT Image 2，关闭日期为 2026-05-12：https://developers.openai.com/api/docs/deprecations

【结论：准确】  
准确，但应写清楚这是 API 模型快照退役，不等于 ChatGPT 里所有历史 DALL·E 入口同日消失。

---

## 建议直接修正文案

1. 把“Codex 会自动调用 gpt-image-1.5 模型”改为：“Codex 可调用 OpenAI 图像生成能力；当前官方 Codex 计费页出现的是 GPT-Image-2.0，实际模型以当前 Codex 环境为准。”
2. 把“一次最多生成 8 张”改为：“API 支持一次请求多张；网页端可生成数量以界面为准。”
3. 把“消耗配额速度是普通文本任务的 3-5 倍”改为：“图片生成通常比纯文字任务更耗额度，具体以官方 Rate Card 和界面提示为准。”
4. 把“英文短文本基本准确、中文短标题成功率高”改为：“短文字效果明显变好，但所有文字、价格、日期都必须人工核对。”
