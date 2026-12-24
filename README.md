# Which Leap example should I use?

Start with one of the [six current templates](https://github.com/leap-ai#start-with-a-working-app). Each demo runs locally without a key. For live requests, keep your key on a server.

## Rebuilt projects

The original repository URLs and Git history remain available. The new apps use Node.js and JavaScript. Earlier versions use different interfaces.

| Project | What changed |
| --- | --- |
| [Leap AI Avatars](https://github.com/leap-ai/leap-ai-avatars) | Supply one reference photo for an avatar or headshot. The app no longer trains a custom model. |
| [Leap AI Cover Images](https://github.com/leap-ai/leap-ai-cover-images) | Choose a platform and preview the crop. One preset makes the cover. |
| [Draw It](https://github.com/leap-ai/draw-it) | Draw on a canvas. The server uploads a PNG and passes its file ID to the sketch model. |

## Retired examples

Start new projects with the links in the second column. Treat the old setup guides as historical. Never put a current key in an old demo.

| Older repository | Current path |
| --- | --- |
| remix-my-face | [Avatars](https://github.com/leap-ai/leap-ai-avatars) shows how to use a reference photo. |
| ambience, wallpapers-ai, wallpapers.py | Use [Image Studio](https://github.com/leap-ai/flux-image-studio) for images with a seed and aspect ratio. |
| leap-generate-mario, cog-realistic-vision-v4 | [Image Studio](https://github.com/leap-ai/flux-image-studio) runs a hosted image model. For available models, see the [catalog](https://www.tryleap.ai/models). |
| leap-sdk-demo | Follow the [API quickstart](https://www.tryleap.ai/docs/quickstart) or try [a JavaScript client](https://github.com/leap-ai/flux-image-studio). |
| toonify-ios, toonify-backend | See [photo uploads](https://www.tryleap.ai/docs/files) and the [photo-to-cartoon schema](https://api.tryleap.ai/v1/public/models/leap/photo-to-cartoon@2). Keep the key out of mobile apps. |

## Previous SDKs and documentation

Existing integrations can depend on earlier releases. Check the input and response formats before you migrate. Current REST calls use the [generation endpoint](https://www.tryleap.ai/docs/generations).

| Older repository | Current path |
| --- | --- |
| leap-sdk-deprecated, leap-sdks | [API quickstart](https://www.tryleap.ai/docs/quickstart) and [authentication](https://www.tryleap.ai/docs/authentication) |
| workflows-sdks, leap-workflows-swift-sdk | [Track a video job](https://github.com/leap-ai/veo-image-to-video) or read about [generations](https://www.tryleap.ai/docs/generations). The old workflow IDs do not apply. |
| api-schemas, docs-v2 | [OpenAPI document](https://www.tryleap.ai/docs/openapi.json) and [API reference](https://www.tryleap.ai/docs/api-reference/introduction) |

For AI assistants, [connect Leap Media MCP](https://www.tryleap.ai/docs/mcp/connect) or [build a read-only MCP client](https://github.com/leap-ai/leap-mcp-quote-lab).

For help with a run, contact [Leap support](https://www.tryleap.ai/docs/support). Keep private data out of public issues.
