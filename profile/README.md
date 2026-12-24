<a href="https://www.tryleap.ai/developers?utm_source=github&utm_medium=referral&utm_campaign=leap_examples&utm_content=profile_logo"><img src="https://raw.githubusercontent.com/leap-ai/.github/main/profile/leap.png" width="56" alt="Leap"></a>

# Leap API and MCP examples

Build an image generator, animate a photo or compare prices before you spend credit. The Leap API also supports audio and 3D models. Connect an AI assistant to [Leap Media MCP](https://www.tryleap.ai/docs/mcp/overview?utm_source=github&utm_medium=referral&utm_campaign=leap_examples&utm_content=profile_docs) to use the same models.

[Get an API key](https://app.tryleap.ai/go/api?utm_source=github&utm_medium=referral&utm_campaign=leap_examples&utm_content=profile) · [API quickstart](https://www.tryleap.ai/docs/quickstart?utm_source=github&utm_medium=referral&utm_campaign=leap_examples&utm_content=profile_docs) · [Model catalog](https://www.tryleap.ai/models?utm_source=github&utm_medium=referral&utm_campaign=leap_examples&utm_content=profile_docs) · [Connect an MCP client](https://www.tryleap.ai/docs/mcp/connect?utm_source=github&utm_medium=referral&utm_campaign=leap_examples&utm_content=profile_docs)

## Start with a working app

With Node.js 22.13 or newer, run these commands in a terminal. Open [127.0.0.1:4311](http://127.0.0.1:4311), choose **Check price**, then **Run demo**.

```sh
git clone https://github.com/leap-ai/flux-image-studio.git
cd flux-image-studio
npm start
```

All six demos run locally without an API key. Open a repository and select **Use this template** to make your own copy.

| [Text to image](https://github.com/leap-ai/flux-image-studio) | [Image to video](https://github.com/leap-ai/veo-image-to-video) | [MCP price comparison](https://github.com/leap-ai/leap-mcp-quote-lab) |
| --- | --- | --- |
| [![A red cable car in the Alps](https://raw.githubusercontent.com/leap-ai/.github/main/profile/flux-image-studio.png)](https://github.com/leap-ai/flux-image-studio) | [![A sailboat at sunset](https://raw.githubusercontent.com/leap-ai/.github/main/profile/veo-image-to-video.png)](https://github.com/leap-ai/veo-image-to-video) | [![Sample prices for two images on Pro and Max](https://raw.githubusercontent.com/leap-ai/.github/main/profile/leap-mcp-quote-lab.png)](https://github.com/leap-ai/leap-mcp-quote-lab) |
| Set a seed and aspect ratio. Check the price before you run FLUX.2 Pro. | Send a first frame to Veo 3.1 Lite. Resume a video job after a reload. | Compare two FLUX quotes with a read-only Node.js client. Inspect both tool calls. |

| [AI avatars and headshots](https://github.com/leap-ai/leap-ai-avatars) | [Profile banners](https://github.com/leap-ai/leap-ai-cover-images) | [Sketch to image](https://github.com/leap-ai/draw-it) |
| --- | --- | --- |
| [![Illustrated portrait with round glasses](https://raw.githubusercontent.com/leap-ai/.github/main/profile/leap-ai-avatars.png)](https://github.com/leap-ai/leap-ai-avatars) | [![A coastal villa above a bay](https://raw.githubusercontent.com/leap-ai/.github/main/profile/leap-ai-cover-images.png)](https://github.com/leap-ai/leap-ai-cover-images) | [![Lighthouse at dusk](https://raw.githubusercontent.com/leap-ai/.github/main/profile/draw-it.png)](https://github.com/leap-ai/draw-it) |
| Use one selfie for an avatar or headshot. Ask for consent before upload. | Preview your text and crop for LinkedIn, YouTube, Facebook, X or Twitch. | Sketch on a canvas. Turn the lines into a photo, illustration, watercolor or 3D render. |

The previews show local samples. Live image and video runs use [paid credit](https://www.tryleap.ai/docs/pricing?utm_source=github&utm_medium=referral&utm_campaign=leap_examples&utm_content=profile_docs). Quotes are free. Keep your API key on the server.

## Check a model from Python

This public lookup lists the video lengths Veo accepts. It uses Python 3 and needs no key.

```python
import json
from urllib.request import urlopen

url = "https://api.tryleap.ai/v1/public/models/google/veo-3.1-lite"
with urlopen(url, timeout=15) as response:
    model = json.load(response)
print(model["input_schema"]["properties"]["duration"]["enum"])
```

## Moving from an older Leap project?

Avatars, Cover Images and Draw It now use the current API. The old SDKs and Workflows examples use earlier interfaces. Start new code with [the current REST API](https://www.tryleap.ai/docs/api-reference/introduction?utm_source=github&utm_medium=referral&utm_campaign=leap_examples&utm_content=profile_docs) or [MCP tools](https://www.tryleap.ai/docs/mcp/tools?utm_source=github&utm_medium=referral&utm_campaign=leap_examples&utm_content=profile_docs). See [which example to use](https://github.com/leap-ai/.github/blob/main/README.md).

[Developer guide](https://www.tryleap.ai/developers?utm_source=github&utm_medium=referral&utm_campaign=leap_examples&utm_content=profile_docs) · [Support](https://www.tryleap.ai/docs/support?utm_source=github&utm_medium=referral&utm_campaign=leap_examples&utm_content=profile_docs)
