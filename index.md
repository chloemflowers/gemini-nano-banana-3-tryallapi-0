---
layout: default
title: "gemini-nano-banana-3 上架 TryAllAPI：原生透明背景、图层分解，最低 $0.0293/次"
description: "Google 的新一代图像模型 gemini-nano-banana-3（Nano Banana 3） 现已上架 TryAllAPI。它主打原生 alpha 透明度、图层分解、对象分割和基于搜索的生成，分辨率最高支持 8K，按次计费，最低 $0.0293/次。"
---

# gemini-nano-banana-3 上架 TryAllAPI：原生透明背景、图层分解，最低 $0.0293/次

Google 的新一代图像模型 **gemini-nano-banana-3（Nano Banana 3）** 现已上架 TryAllAPI。它主打原生 alpha 透明度、图层分解、对象分割和基于搜索的生成，分辨率最高支持 8K，按次计费，最低 $0.0293/次。

> 模型上架：gemini-nano-banana-3

![TryAllAPI 模型广场搜索 banana，列出 gemini-nano-banana-2.1 和 gemini-nano-banana-3](https://upload.maynor1024.live/file/1796869747944_01-tryallapi-nb3-plaza-search.png)

*模型广场搜索 banana：同时列出 gemini-nano-banana-2.1（$0.0209 起）和 gemini-nano-banana-3（$0.0293 起），两者都是 Google 的图像模型，按次计费。*

## 一、gemini-nano-banana-3 是什么

模型广场对 gemini-nano-banana-3 的描述是：

> 一个图像生成和对话编辑模型，具有原生 alpha 透明度、图层分解、对象分割、基于搜索的生成，以及在 1K、2K、4K 和 8K 分辨率下可配置的思维。标准 批处理

- 供应商：Google
- 模型类型：图像
- 标签：绘画
- 计费方式：按次计费

## 二、Nano Banana 3 擅长什么

- **透明背景 PNG**：原生支持 alpha 透明度，可以直接生成透明背景的图片，适合做贴纸、图标、素材和抠图类需求，不用再单独去背景。
- **图层分解**：可以把一张图拆分成多个图层，方便后续做动画、换元素或二次排版。
- **对象分割**：能识别并分割画面中的对象，便于单独处理某个元素。
- **基于搜索的生成**：生成时可以结合搜索获取信息。
- **1K 到 8K 多档分辨率**：支持 1K、2K、4K、8K 四档分辨率，并支持可配置的思维。
- **对话编辑**：支持通过对话的方式编辑图片。

## 三、接口与分组价格

### 支持的 API 端点

| 格式 | 方法 | 路径 |
| --- | --- | --- |
| gemini | POST | `/v1beta/models/gemini-nano-banana-3:generateContent` |
| openai | POST | `/v1/chat/completions` |

### 分组价格

auto 分组调用链路：→ Aistudio-Gemini-3

| 分组 | 计费类型 | 1K | 2K | 4K | 8K |
| --- | --- | --- | --- | --- | --- |
| Discounted-Banana-2 | 按次计费 | $0.0293 | $0.0440 | $0.0989 | $0.1483 |
| Aistudio-Gemini-3 | 按次计费 | $0.1254 | $0.1881 | $0.4232 | $0.6348 |
| Vertex-Gemini-3 | 按次计费 | $0.2559 | $0.3839 | $0.8637 | $1.295 |
| Aistudio-Gemini-4 | 按次计费 | $0.2718 | $0.4077 | $0.9173 | $1.376 |

![gemini-nano-banana-3 模型详情：基本信息、API 端点和分组价格](https://upload.maynor1024.live/file/1796869752032_02-tryallapi-nb3-detail.png)

*gemini-nano-banana-3 详情页：右侧是 API 端点（gemini 和 openai 两种格式），下方「分组价格」按价格从低到高排列，auto 分组调用链路指向 Aistudio-Gemini-3。*

![gemini-nano-banana-3 四个分组在 1K、2K、4K、8K 下的按次价格](https://upload.maynor1024.live/file/1796869753877_03-tryallapi-nb3-group-pricing.png)

*向下滚动后可以看到全部 4 个分组：Discounted-Banana-2、Aistudio-Gemini-3、Vertex-Gemini-3、Aistudio-Gemini-4。*

![用户提供的 TryAllAPI gemini-nano-banana-3 模型详情截图](https://upload.maynor1024.live/file/1796869754869_04-tryallapi-nb3-model-detail-screenshot.png)

*TryAllAPI 模型详情截图：左侧模型广场搜索 banana，右侧是 gemini-nano-banana-3 的基本信息、API 端点和分组价格。*

Discounted-Banana-2 分组价格最低，1K 只要 $0.0293/次，8K 也只要 $0.1483/次。auto 分组默认走 Aistudio-Gemini-3。各分组实际价格请以模型广场显示为准。

## 四、API 调用示例

使用 Gemini 原生格式调用（把 `YOUR_API_KEY` 换成控制台生成的 API Key）：

```bash
curl -X POST "https://tryallapi.com/v1beta/models/gemini-nano-banana-3:generateContent" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -d '{
    "contents": [
      {
        "role": "user",
        "parts": [
          { "text": "生成一个透明背景的卡通香蕉贴纸，PNG 格式" }
        ]
      }
    ]
  }'
```

也可以使用 OpenAI 兼容格式 `POST /v1/chat/completions`，模型名填 `gemini-nano-banana-3`。

## 五、如何开始使用

1. [注册 TryAllAPI 账号](https://tryallapi.com/register?aff=5A6A)

   ![TryAllAPI 用户注册页](https://upload.maynor1024.live/file/1796869755956_05-tryallapi-register.jpg)

   *第 1 步：打开注册链接，填写用户名、密码和邮箱，获取验证码后点击「注册」。*
2. 登录后充值额度
3. 在控制台生成 API Key，按需要选择分组（价格最低的是 Discounted-Banana-2，auto 默认走 Aistudio-Gemini-3）
4. 调用 `gemini-nano-banana-3` 开始生成和编辑图片

👉 立即注册体验：[https://tryallapi.com/register?aff=5A6A](https://tryallapi.com/register?aff=5A6A)
