<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/leap-ai/.github/main/profile/build/mobile-dark.webp">
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/leap-ai/.github/main/profile/build/mobile.webp">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/leap-ai/.github/main/profile/build/desktop-dark.webp">
  <img src="https://raw.githubusercontent.com/leap-ai/.github/main/profile/build/desktop.webp" width="100%" alt="What will you build? A travel poster, a film frame, a record and a mint green radio from Leap.">
</picture>

# Leap Agent Skills, SDKs, API and MCP examples

Install [Leap Agent Skills](https://github.com/leap-ai/skills) in one command for **Claude Code**, **Codex**, or **Cursor** to make images, product photos, video ads, voice-overs, music, and 3D models from one Leap balance.

```sh
# Cross-agent skills (Claude Code, Codex, Cursor)
npx --yes skills add leap-ai/skills -y --agent claude-code

# Claude Code plugin (skills + MCP server)
claude plugin marketplace add leap-ai/skills && claude plugin install leap@leap

# Leap CLI via Homebrew (quote-first with --max-usd spend limits)
brew install leap-ai/tap/leap
```

Or build with the OpenAPI-generated TypeScript and JavaScript SDK ([`leap-ai/leap-js`](https://github.com/leap-ai/leap-js), `@leap-ai/sdk`):

```ts
import { Leap } from "@leap-ai/sdk";

const leap = new Leap({ apiKey: null });
const model = await leap.publicModels.retrieve("google/nano-banana-3");
console.log(model.pricing, model.input_schema);
```

**[tryleap.ai](https://www.tryleap.ai?utm_source=github&utm_medium=referral&utm_campaign=leap_examples&utm_content=profile_home)** · **[Install Agent Skills](https://github.com/leap-ai/skills)** · **[TypeScript SDK](https://github.com/leap-ai/leap-js)** · **[Python SDK](https://github.com/leap-ai/leap-python)** · **[Leap CLI](https://github.com/leap-ai/cli)** · **[Homebrew Tap](https://github.com/leap-ai/homebrew-tap)** · **[Next.js Starter](https://github.com/leap-ai/app-templates)** · **[Wallpapers AI](https://github.com/leap-ai/wallpapers-ai)** · **[Ambience (Chrome MV3)](https://github.com/leap-ai/ambience)** · **[Get an API key](https://app.tryleap.ai/go/api?utm_source=github&utm_medium=referral&utm_campaign=leap_examples&utm_content=profile)** · [SDK docs](https://www.tryleap.ai/docs/sdks?utm_source=github&utm_medium=referral&utm_campaign=leap_examples&utm_content=profile_docs) · [CLI docs](https://www.tryleap.ai/docs/cli?utm_source=github&utm_medium=referral&utm_campaign=leap_examples&utm_content=profile_docs) · [Connect an MCP client](https://www.tryleap.ai/docs/mcp/connect?utm_source=github&utm_medium=referral&utm_campaign=leap_examples&utm_content=profile_docs) · [OpenAPI](https://www.tryleap.ai/docs/openapi.json)

[Setup guides for all eight templates](https://www.tryleap.ai/docs/examples/github) · [Make and edit media in Leap chat](https://www.tryleap.ai/chat)

## Start with a working app

<p><a href="https://github.com/leap-ai/flux-image-studio"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/leap-ai/.github/main/profile/build/flux-dark.webp"><img src="https://raw.githubusercontent.com/leap-ai/.github/main/profile/build/flux.webp" width="49%" alt="Text to image with FLUX.2 Pro"></picture></a> <a href="https://github.com/leap-ai/veo-image-to-video"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/leap-ai/.github/main/profile/build/veo-dark.webp"><img src="https://raw.githubusercontent.com/leap-ai/.github/main/profile/build/veo.webp" width="49%" alt="Image to video with Veo 3.1 Lite"></picture></a></p>
<p><a href="https://github.com/leap-ai/leap-voice-over"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/leap-ai/.github/main/profile/build/voice-dark.webp"><img src="https://raw.githubusercontent.com/leap-ai/.github/main/profile/build/voice.webp" width="49%" alt="Text to speech with Python"></picture></a> <a href="https://github.com/leap-ai/leap-mcp-quote-lab"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/leap-ai/.github/main/profile/build/mcp-dark.webp"><img src="https://raw.githubusercontent.com/leap-ai/.github/main/profile/build/mcp.webp" width="49%" alt="Compare FLUX prices with MCP"></picture></a></p>
<p><a href="https://github.com/leap-ai/leap-ai-avatars"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/leap-ai/.github/main/profile/build/avatars-dark.webp"><img src="https://raw.githubusercontent.com/leap-ai/.github/main/profile/build/avatars.webp" width="49%" alt="Avatars and headshots from one photo"></picture></a> <a href="https://github.com/leap-ai/leap-ai-cover-images"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/leap-ai/.github/main/profile/build/banners-dark.webp"><img src="https://raw.githubusercontent.com/leap-ai/.github/main/profile/build/banners.webp" width="49%" alt="Profile banners for five platforms"></picture></a></p>
<p><a href="https://github.com/leap-ai/draw-it"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/leap-ai/.github/main/profile/build/sketch-dark.webp"><img src="https://raw.githubusercontent.com/leap-ai/.github/main/profile/build/sketch.webp" width="49%" alt="Sketch to image with a canvas"></picture></a> <a href="https://github.com/leap-ai/text-to-3d"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/leap-ai/.github/main/profile/build/text-to-3d-dark.webp"><img src="https://raw.githubusercontent.com/leap-ai/.github/main/profile/build/text-to-3d.webp" width="49%" alt="Text to 3D with Meshy 6"></picture></a></p>

## Choose your example

- **[Next.js starter for the Leap API](https://github.com/leap-ai/app-templates)** — A one-page demo of `@leap-ai/sdk` on Next.js 15, with four shadcn blocks (`npx shadcn@latest list leap-ai/app-templates`). It runs Nano Banana 3, FLUX 3.1 Image, Kling 4.0, Veo 3.1 Fast and Eleven v4 with Upstash Redis spend caps. Deploy it to Vercel with one click.
- **[Python SDK (`leap-ai`)](https://github.com/leap-ai/leap-python)** — Official sync (`Leap`) and async (`AsyncLeap`) Python SDK on `httpx` covering all 35 OpenAPI endpoints with automated drift checks.
- **[Leap CLI](https://github.com/leap-ai/cli)** — Official terminal CLI (`@leap-ai/cli`, `brew install leap-ai/tap/leap`) with upfront quotes, interactive approval, and `--max-usd` caps for scripts.
- **[Wallpapers AI](https://github.com/leap-ai/wallpapers-ai)** — Next.js 15 + `@leap-ai/sdk` wallpaper studio with Nano Banana 3 and FLUX 3.1 Image, server-side key, spend caps, and one-click Vercel deploy.
- **[Ambience](https://github.com/leap-ai/ambience)** — Zero-build Manifest V3 Chrome new-tab extension with offline Leap wallpapers, quotes, and optional BYOK generation.
- **[Text to image](https://github.com/leap-ai/flux-image-studio)** — Control a seed and aspect ratio with FLUX.
- **[Image to video](https://github.com/leap-ai/veo-image-to-video)** — Give Veo a first frame and resume a job after a reload.
- **[Text to speech](https://github.com/leap-ai/leap-voice-over)** — Price a script with Python or TypeScript. Record a voice-over with Python.
- **[Text to 3D](https://github.com/leap-ai/text-to-3d)** — Try a local crystal in Blender. Save a 3D GLB with TypeScript.
- **[MCP client](https://github.com/leap-ai/leap-mcp-quote-lab)** — Compare quotes in Node.js and inspect both MCP tool calls.
- **[Avatars and headshots](https://github.com/leap-ai/leap-ai-avatars)** — Get permission and upload one reference photo.
- **[Profile banners](https://github.com/leap-ai/leap-ai-cover-images)** — Preview a crop for LinkedIn, YouTube, Facebook, X or Twitch.
- **[Sketch to image](https://github.com/leap-ai/draw-it)** — Draw on a canvas. Try a watercolor, photo, illustration or 3D render.

The gallery and browser demos use saved Leap results so you can explore without a key. Keep API keys on the server. Quotes are free and [successful runs use credit](https://www.tryleap.ai/docs/pricing?utm_source=github&utm_medium=referral&utm_campaign=leap_examples&utm_content=profile_docs).

## Check a flagship model without a key

Use curl and jq to list the clip lengths Kling 4.0 accepts.

```sh
curl -fsS https://api.tryleap.ai/v1/public/models/kling/kling-4.0 \
  | jq '.input_schema.properties.duration.enum'
```

For earlier SDKs, training jobs and Workflows projects, see the [migration guide](https://github.com/leap-ai/.github). [Developer guide](https://www.tryleap.ai/developers?utm_source=github&utm_medium=referral&utm_campaign=leap_examples&utm_content=profile_developers) · [Support](https://www.tryleap.ai/docs/support?utm_source=github&utm_medium=referral&utm_campaign=leap_examples&utm_content=profile_docs)
