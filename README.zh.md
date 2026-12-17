# Academic Humanizer MCP 服务器

[English](README.md) | 中文

用学习过 63,000 多篇已发表论文的学术 AI，以及只用你自己的论文训练的文风模型，改写你的论文。Academic Humanizer 是远程 MCP 服务器，无需安装，用自己的账号登录即可。

- **属于你自己的文风模型。** 在网站上传 1–10 篇你写的论文，只需一次。Style Training 会据此训练你的个人模型，之后在任何会话中说“用我的文风”即可，无需再粘贴范文。你的论文只用于训练你的模型。
- **核对引用与数字。** 由独立程序将每个改写后的句子与原句比对。只要引用、数字或你指定的术语有变化，该句就恢复为你的原文。
- **直接在文件中改写。** Word（.docx）或 Hangul（.hwpx）文件的正文段落原位改写，标题、表格、公式和格式保持不变。
- **逐句重写。** 指出想修改的句子，即可结合全文语境重新改写。

改写支持：英语、韩语、日语、中文、德语、法语、西班牙语、葡萄牙语、意大利语。Style Training 可学习英语、韩语、日语、西班牙语、法语或俄语论文。

## 连接

服务器地址：`https://academichumanizer.ai/mcp`（Streamable HTTP，OAuth 2.1，支持动态客户端注册）

```json
{
  "mcpServers": {
    "academic-humanizer": {
      "type": "streamable_http",
      "url": "https://academichumanizer.ai/mcp"
    }
  }
}
```

应用会打开浏览器窗口，登录（或注册）并同意连接即可，无需填写 API Key。所用应用需支持远程 MCP 服务器的 OAuth 登录。

改写使用你 Academic Humanizer 账号中的点数：每 3,000 个字符 1 点，注册即送 10 点。如需断开，请在 Academic Humanizer 的 Settings → Connected AI apps 中点击 Disconnect。

## 试一试

```text
用我的文风改写这段草稿，并保留“双重差分”不变：……
给我一个上传链接，用我的文风改写论文章节（Word 文件）。
把刚才结果的前两句再改写一次。
我的 Academic Humanizer 文风模型训练好了吗？
```

## 链接

- 使用指南：https://academichumanizer.ai/connect
- 隐私政策：https://academichumanizer.ai/privacy-policy
- 使用条款：https://academichumanizer.ai/terms-of-use

由 tlooto 开发。
