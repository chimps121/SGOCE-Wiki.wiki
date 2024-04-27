## YouTube Bot

Automation that posts to #yt-and-twitch that notifies about new videos on the SGOCE channel. This currently uses an [Activepieces](https://cloud.activepieces.com) workflow that posts to a webhook. (We are logged into activepieces via the SGOCE google account)

![image](https://github.com/chimps121/SGOCE-Wiki/assets/15304925/a704efb3-5e33-4d93-beea-89fec48c11bd)

* URL: URL of the webhook bot (`https://discordapp.com/api/webhooks/...`)
* Message: New SGOCE video: (attach New Video In Channel link﻿)

## Twitch Bot

Automation that posts to #yt-and-twitch but it notifies about livestreams rather than vod uploads. It uses an [Integrately](https://integrately.com/) integration. (We are logged into Integrately via the SGOCE google account)

![image](https://github.com/chimps121/SGOCE-Wiki/assets/15304925/f70a6fe8-e9f2-4aa4-819d-1d2e9f55a718)

## Twitter Tech Bot (deprecated)

Webhook that used to post to #twitter-tech that notifies about people posting using the Skullgirls tech hashtags on Twitter. **Unfortunately we can't use this one any more because of Twitter API changes.**

<img src="https://user-images.githubusercontent.com/15304925/233824526-935ffefd-4f4a-4f81-9f29-21327379168e.png" width=500>

Web request action config:

* URL: URL of the webhook bot (`https://discordapp.com/api/webhooks/...`)
* Method: POST
* Content-Type: application/json
* Body: `{ "content":"{{LinkToTweet}}" }`

