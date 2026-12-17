<div align="center">
  <a href="https://www.detail-x.ai/">
    <img src="./detailx-banner.svg" alt="DetailX — Every frame matters. AI Video Super-Resolution up to 4K–12K and 60 FPS Frame Interpolation." width="100%" />
  </a>

  <h1>DetailX</h1>
  <p><strong>AI Video Super-Resolution (4K–12K) · Motion-Compensated 60 FPS Frame Interpolation · Direct REST API &amp; Official OAuth 2.1 MCP</strong></p>

  <p>
    <a href="https://www.detail-x.ai/">Website</a> ·
    <a href="https://www.detail-x.ai/video-upscaler/">4K Video Upscaler</a> ·
    <a href="https://www.detail-x.ai/compare/ai-video-upscalers/">5-Dim Benchmark (17/19 #1)</a> ·
    <a href="https://www.detail-x.ai/api-mcp/">API &amp; Official MCP</a> ·
    <a href="https://www.detail-x.ai/pricing/">Pricing</a> ·
    <a href="https://www.detail-x.ai/download">Desktop App (Win/Mac)</a> ·
    <a href="https://www.detail-x.ai/help/website">Docs</a> ·
    <a href="https://www.detail-x.ai/llms.txt">llms.txt</a> ·
    <a href="https://www.detail-x.ai/zdr/">Enterprise ZDR</a> ·
    <a href="https://www.detail-x.cn/">中国大陆站</a>
  </p>
</div>

---

## About DetailX

**DetailX** ([detail-x.ai](https://www.detail-x.ai/)) is a cloud AI video super-resolution and 60 FPS frame interpolation platform for real-world camera footage, archival clips, and AI-generated videos (Seedance, Kling, MiniMax H3, Wan). Built for creators, studios, developers, and AI agents across **Web Studio**, native **Windows &amp; macOS Desktop Apps**, **Direct REST API**, and our **Official Streamable HTTP OAuth 2.1 MCP Server** (22 tools).

### Three Engine Modes (Zero Extra Fee on Controls)

| Mode | Best For | Resolutions &amp; Controls |
| --- | --- | --- |
| **DetailX Professional** (`professional`, default) | Flagship skin, hair, fabric &amp; foliage texture restoration with optical bokeh preservation | `720p`–`4K` · `detail_enhance`, `light_correct`, `flow_smooth`, `trajectory_smooth` |
| **DetailX Plus** (`plus`) | High-speed batch processing at **0.5× credit cost** | `720p`–`4K` · `light_correct`, `flow_smooth`, `trajectory_smooth` |
| **DetailX Cinema** (`cinema`) | Commercial post-production &amp; **4K–12K** cinema upscaling (`≥ 1K` input) | `4K`–`12K` · 5-level `cinema_sharpness` (`0`–`1.0`) + `trajectory_smooth` |

- **Transparent Pay-As-You-Go**: Free sign-in trial (no card required), `$1 = 25 credits` on `detail-x.ai` (`¥1 = 80 credits` via Alipay/WeChat on `detail-x.cn`), settled on actual output duration with **100% automatic refund on failed or timed-out jobs**.

---

## Quantified 5-Dimension Benchmark (32 Clips · 17/19 Leading)

| Dimension | Clips | Leading | Detailed Report |
| --- | :---: | :---: | --- |
| **Skin &amp; Hair Naturalness** | 19 | **4 / 4** | [Skin &amp; Hair Texture Report](https://www.detail-x.ai/compare/skin-hair-texture/) |
| **Optical Depth of Field &amp; Bokeh** | 19 | **4 / 4** | [Depth of Field &amp; Bokeh Report](https://www.detail-x.ai/compare/depth-of-field-bokeh/) |
| **60fps Motion &amp; Temporal Consistency** | 9 | **4 / 5** | [60fps Motion Consistency Report](https://www.detail-x.ai/compare/motion-60fps-consistency/) |
| **Material Micro-Texture** | 23 | **3 / 4** | [Material Texture Report](https://www.detail-x.ai/compare/material-texture-detail/) |
| **Video Denoising &amp; Detail Retention** | 32 | **2 / 2** | [Video Denoising Report](https://www.detail-x.ai/compare/video-denoising/) |

---

## Quick Connect: Official MCP &amp; Direct REST API

**Official Streamable HTTP OAuth 2.1 MCP (`https://www.detail-x.ai/api/v1/mcp/`):**

```sh
# Claude Code
claude mcp add --transport http --scope local detailx "https://www.detail-x.ai/api/v1/mcp/"

# Codex
codex mcp add detailx --url "https://www.detail-x.ai/api/v1/mcp/"
codex mcp login detailx
```

**Direct REST API (`POST https://www.detail-x.ai/api/v1/developer/generations`):**

```sh
curl -X POST "https://www.detail-x.ai/api/v1/developer/generations" \
  -H "Authorization: Bearer $DETAILX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"input_video_url":"https://example.com/clip.mp4","mode":"professional","resolution":"4K","fps":60,"trajectory_smooth":true}'
```

---

## Official Ecosystem &amp; Verified Listings

- **Primary MCP Showcase &amp; Integration Docs Repo**: [DetailX-Video-Upscale/detailx-video-upscaler](https://github.com/DetailX-Video-Upscale/detailx-video-upscaler) *(canonical repository for Official MCP Registry &amp; Glama)*
- **Official MCP Registry (`v1.1.0`)**: [`io.github.DetailX-Video-Upscale/detailx-video-upscaler`](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.DetailX-Video-Upscale%2Fdetailx-video-upscaler/versions/latest)
- **Glama MCP Directory (Grade A · Healthy 100%)**: [DetailX Video Upscaler on Glama](https://glama.ai/mcp/connectors/io.github.DetailX-Video-Upscale/detailx-video-upscaler)
- **Postman Public API Network (29 Public Endpoints)**: [DetailX Public API Workspace](https://www.postman.com/detailx-video-upscale-1309706/detailx-public-api/overview)
- **Replicate Adapter**: [detailx-video-upscale/detailx-video-upscaler](https://replicate.com/detailx-video-upscale/detailx-video-upscaler)
- **M8ven Trust Index (Verified Publisher)**: [DetailX on M8ven](https://m8ven.ai/mcp/detailx-video-upscale/detailx-video-upscaler)
- **Hugging Face Space**: [detail-x/Video-Enhancement](https://huggingface.co/spaces/detail-x/Video-Enhancement)

<p align="center">
  <a href="https://www.detail-x.ai/terms/">Terms of Use</a> ·
  <a href="https://www.detail-x.ai/privacy/">Privacy Policy</a> ·
  <a href="https://www.detail-x.ai/zdr/">Enterprise ZDR</a> ·
  <a href="https://www.detail-x.ai/support/">Support Center</a><br />
  Support: <a href="mailto:support@detail-x.ai">support@detail-x.ai</a> ·
  Business: <a href="mailto:business@detail-x.ai">business@detail-x.ai</a>
</p>
