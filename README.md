# aiboom MCP Recipes (`https://aiboom.ai/mcp`)

[![aiboom MCP connector](https://glama.ai/mcp/connectors/ai.aiboom/aiboom/badges/score.svg)](https://glama.ai/mcp/connectors/ai.aiboom/aiboom)

Connect **Claude Desktop**, **Claude Code**, **Cursor**, **ChatGPT**, or **Codex** to [aiboom.ai](https://aiboom.ai) over the Model Context Protocol (MCP) and generate videos, images, and music directly from your agent workflow.

- **Glama MCP Listing:** [glama.ai/mcp/connectors/ai.aiboom/aiboom](https://glama.ai/mcp/connectors/ai.aiboom/aiboom) — browse tools, inspect endpoint status, or test online in [MCP Inspector](https://glama.ai/mcp/inspector).
- **Open-Source Local Studio (MIT):** [tenlyra-ai/aiboom-studio](https://github.com/tenlyra-ai/aiboom-studio) — run `npx aiboom-studio` for a zero-dependency local web studio (`127.0.0.1:4310`) covering all 56+ media models over `aiboom.ai/mcp` plus open BYOK support.

- **Studio catalog:** 67 models total — **56 media models** (28 video: Vivix W1.2, MAGI-2, Kling 4.0, Seedance 2.5, HappyWan, Veo 3.1 Lite, Wan 3.0; 27 image: Nano Banana 3, Nano Banana Pro, Seedream 5.5, FLUX 3.1, GPT Image 1.5; 1 music: Suno V6) + **11 Agent chat models** (plus Seed Audio 1.5 re-dubbing, ElevenLabs v3 voice-over, and 4K image upscale).
- **Balance protection:** every paid generation requires calling `quote` first to obtain a signed 10-minute `quoteToken`. Always show the credit quote to the human and get explicit confirmation before calling `start`.
- **Automatic refunds:** failed generations refund credits automatically.
- **Pricing & machine-readable docs:** [aiboom.ai/pricing.md](https://aiboom.ai/pricing.md) · [aiboom.ai/llms.txt](https://aiboom.ai/llms.txt)

## MCP Tools (4)

| Tool | Purpose |
|---|---|
| `catalog` | Lists live media models (`video`, `image`, `music`) and `tools` (`image_upscale`) with credit prices, durations, aspect ratios, and availability. |
| `quote` | Calculates the exact server-side credit cost and returns a single-use 10-minute `quoteToken`. |
| `start` | Launches a generation job using a confirmed `quoteToken`, `prompt`, and optional `https://` `imageUrls` / `audioUrls`. |
| `status` | Polls a `jobId` until done and returns a temporary signed download URL (`MP4` / `PNG` / `MP3`). |

## Connect in 1 Minute

### 1. Claude Desktop / ChatGPT (OAuth 2.1 PKCE)
Add remote MCP server URL:
```text
https://aiboom.ai/mcp
```
Sign in with your `aiboom.ai` account and approve the OAuth prompt. You can revoke access at any time from your MCP settings on `aiboom.ai`.

### 2. Claude Code (Bearer Token)
Create a permanent token in the **MCP** tab of `aiboom.ai`, then run:
```bash
claude mcp add --transport http aiboom https://aiboom.ai/mcp \
  --header "Authorization: Bearer YOUR_AIBOOM_MCP_TOKEN"
```

### 3. Cursor (`mcp.json`)
```json
{
  "mcpServers": {
    "aiboom": {
      "url": "https://aiboom.ai/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_AIBOOM_MCP_TOKEN"
      }
    }
  }
}
```

### 4. OpenAI Codex CLI
```bash
codex mcp add aiboom --url https://aiboom.ai/mcp \
  --bearer-token-env-var AIBOOM_MCP_TOKEN
```

---

## Recipe 1 · Batch Product Videos from a CSV With a Hard Credit Cap

Turn a list of product photos (`https://` URLs) into 9:16 vertical ad videos without overspending.

**Prompt to paste into Claude Code / Cursor / Codex:**
```text
Read products.csv (columns: sku, title, image_url).
1. Call aiboom `catalog` to verify `vivix_w12` is available at 720p, 5 seconds.
2. For each row (up to 20 rows), call `quote` for modelId="vivix_w12", seconds=5, resolution="720p", aspect="9:16".
3. Print a table with SKU, model, credits per item, and total credits.
4. STOP and ask me for explicit approval before calling `start`. Never spend more than 600 credits total.
5. After I approve, call `start` once per row (do not auto-retry `start` if a jobId was already returned), poll `status` until finished, and save the mapping `sku -> video_url` to output_videos.csv.
```

## Recipe 2 · 3D Blockout in Blender → AI Commercial Clip

Pair a local Blender MCP server with `https://aiboom.ai/mcp`.

**Prompt:**
```text
1. Render the current camera view in Blender and upload or expose it as an https:// image URL.
2. Call aiboom `quote` for modelId="kling4" (or "magi2"), seconds=5, aspect="16:9", resolution="720p".
3. Show me the exact credit price and wait for my confirmation.
4. After I confirm, call `start` with that quoteToken, imageUrls=[frame_url], and a clean lighting/camera prompt, then poll `status` and return the final MP4 link.
```

## Recipe 3 · Product Key Visual + 5s Video + Suno V6 Track in One Run

**Prompt:**
```text
Using aiboom MCP:
1. Call `quote` for:
   - `nano_banana_3` (aspect="9:16") for a studio key visual of our product,
   - `vivix_w12` (seconds=5, resolution="720p", aspect="9:16") to animate the key visual,
   - `suno-v6` for an upbeat instrumental background track.
2. Show the itemized credit total and ask for my "yes" before starting.
3. Once approved, run `start` → `status` for the image first, pass the returned image URL into the video `start`, generate the Suno track in parallel, and return all three asset URLs.
```

## Pricing & Support
- New accounts get **45 trial credits** after sign-in (enough for 1 `Vivix W1.2` 720p 5 s video + 1 `Nano Banana 3` image, or up to 22 s of `Seed Audio 1.5` re-dubbing on the web).
- Paid plans start at **Starter $19/mo (9,990 KZT) for 1,200 credits**.
- Support: `support@aiboom.ai` · Telegram `@aiboom_ai_bot`
