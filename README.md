# Academic Humanizer MCP server

English | [中文](README.zh.md)

Rewrite your paper with an academic AI trained on more than 63,000 published papers, and a style model trained only on
yours. Academic Humanizer is a remote MCP server: nothing to install, and you sign in with your own account.

- **A style model of your own.** Upload 1–10 papers you wrote, once, on the website. Style Training trains a personal
  model on them, and "my style" then works in every session with nothing to paste. Your papers train only your model.
- **Citations and numbers checked.** A separate program compares every rewritten sentence with the original. If a
  citation, a number or a term you listed changed, that sentence is put back as you wrote it.
- **Works inside your file.** Body paragraphs of a Word (.docx) or Hangul (.hwpx) file are rewritten in place. Headings,
  tables, equations and formatting stay as they are.
- **Rework any sentence.** Name the sentences you want changed and they are rewritten in the context of the whole text.

Languages: English, Korean, Japanese, Chinese, German, French, Spanish, Portuguese and Italian. Style Training learns
from papers in English, Korean, Japanese, Spanish, French or Russian.

## Connect

Server address: `https://academichumanizer.ai/mcp` (Streamable HTTP, OAuth 2.1 with dynamic client registration)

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

Your app opens a browser window for sign-in (or sign-up) and approval. The app must support OAuth for remote MCP servers;
there is no API key to paste. Some apps write the type as `http` or `streamable-http`.

| App | How |
| --- | --- |
| Claude | Find Academic Humanizer in the connectors directory |
| Claude Code | `claude mcp add --transport http academic-humanizer https://academichumanizer.ai/mcp` |
| Gemini CLI, Antigravity | [academic-humanizer-gemini](https://github.com/CODECRAIN-LLC/academic-humanizer-gemini) |
| DeepSeek Harness | [dsh-academic-humanizer](https://github.com/CODECRAIN-LLC/dsh-academic-humanizer) |

Runs use the credits of your Academic Humanizer account: 1 credit per 3,000 characters, and 10 credits when you sign up.
To end access, open Academic Humanizer → Settings → Connected AI apps → Disconnect.

## Try it

```text
Rewrite this paragraph of my draft in my style, and keep "difference-in-differences" unchanged: ...
Give me an upload link to rewrite my thesis chapter (Word file) in my style.
In that result, rework the first two sentences again.
Is my Academic Humanizer writing style ready?
```

## Links

- Guide: https://academichumanizer.ai/connect
- Style Training: https://academichumanizer.ai/style-training
- Privacy policy: https://academichumanizer.ai/privacy-policy
- Terms of use: https://academichumanizer.ai/terms-of-use

Made by tlooto.
