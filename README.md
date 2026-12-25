# Which Leap example should I use?

Start with one of the [eight current templates](https://github.com/leap-ai#start-with-a-working-app). The six browser demos show saved results. You can also [open a sample mesh in Blender](https://github.com/leap-ai/text-to-3d) or [estimate the cost of a voice-over](https://github.com/leap-ai/leap-voice-over) with public prices. None of these steps requires a key.

To make new media, [connect a workspace key](https://www.tryleap.ai/docs/examples/github#connect-to-leap) on the server. Check the price for free. A successful generation uses paid credit.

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
| remix-my-face (archived) | [Avatars](https://github.com/leap-ai/leap-ai-avatars) shows how to use a reference photo. |
| ambience, wallpapers-ai, wallpapers.py | Use [Image Studio](https://github.com/leap-ai/flux-image-studio) for images with a seed and aspect ratio. |
| leap-generate-mario, cog-realistic-vision-v4 | [Image Studio](https://github.com/leap-ai/flux-image-studio) runs a hosted image model. For available models, see the [catalog](https://www.tryleap.ai/models?utm_source=github&utm_medium=referral&utm_campaign=leap_examples&utm_content=migration_docs). |
| leap-sdk-demo | Follow the [API quickstart](https://www.tryleap.ai/docs/quickstart?utm_source=github&utm_medium=referral&utm_campaign=leap_examples&utm_content=migration_docs) or try [a JavaScript client](https://github.com/leap-ai/flux-image-studio). |
| toonify-ios, toonify-backend | See [photo uploads](https://www.tryleap.ai/docs/files?utm_source=github&utm_medium=referral&utm_campaign=leap_examples&utm_content=migration_docs) and the [photo-to-cartoon schema](https://api.tryleap.ai/v1/public/models/leap/photo-to-cartoon@2). Keep the key out of mobile apps. |

## Previous SDKs and documentation

Existing integrations can depend on earlier releases. Check the input and response formats before you migrate. Current REST calls use the [generation endpoint](https://www.tryleap.ai/docs/generations?utm_source=github&utm_medium=referral&utm_campaign=leap_examples&utm_content=migration_docs).

| Older repository | Current path |
| --- | --- |
| [leap-sdk-deprecated (archived)](https://github.com/leap-ai/leap-sdk-deprecated), leap-sdks | [API quickstart](https://www.tryleap.ai/docs/quickstart?utm_source=github&utm_medium=referral&utm_campaign=leap_examples&utm_content=migration_docs) and [authentication](https://www.tryleap.ai/docs/authentication?utm_source=github&utm_medium=referral&utm_campaign=leap_examples&utm_content=migration_docs) |
| workflows-sdks, leap-workflows-swift-sdk | [Track a video job](https://github.com/leap-ai/veo-image-to-video) or read about [generations](https://www.tryleap.ai/docs/generations?utm_source=github&utm_medium=referral&utm_campaign=leap_examples&utm_content=migration_docs). The old workflow IDs do not apply. |
| api-schemas, docs-v2 | [OpenAPI document](https://www.tryleap.ai/docs/openapi.json?utm_source=github&utm_medium=referral&utm_campaign=leap_examples&utm_content=migration_docs) and [API reference](https://www.tryleap.ai/docs/api-reference/introduction?utm_source=github&utm_medium=referral&utm_campaign=leap_examples&utm_content=migration_docs) |

For Swift clients that receive HTTP 413, check the [file upload limits](https://www.tryleap.ai/docs/files). Send supported images up to 4 MB as bytes. Use direct uploads for video and sound. Pass the returned file ID into your generation request.

For AI assistants, [connect Leap Media MCP](https://www.tryleap.ai/docs/mcp/connect?utm_source=github&utm_medium=referral&utm_campaign=leap_examples&utm_content=migration_docs) or [build a read-only MCP client](https://github.com/leap-ai/leap-mcp-quote-lab).

For help with a run, contact [Leap support](https://www.tryleap.ai/docs/support?utm_source=github&utm_medium=referral&utm_campaign=leap_examples&utm_content=migration_docs). Keep private data out of public issues.
