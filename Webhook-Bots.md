We have two Discord webhooks set up that each are connected to an activepieces workflow. Here are how those workflows are configured:

## YouTube Bot

Webhook that posts to #yt-and-twitch that notifies about new videos on the SGOCE channel.

![image](https://github.com/chimps121/SGOCE-Wiki/assets/15304925/a704efb3-5e33-4d93-beea-89fec48c11bd)

Web request action config:

* URL: URL of the webhook bot (`https://discordapp.com/api/webhooks/...`)
* Message: New SGOCE video: (attach New Video In Channel link﻿)

## Twitch Bot

Webhook that posts to #yt-and-twitch but it notifies about livestreams rather than vod uploads.

<img src="https://user-images.githubusercontent.com/15304925/233824402-657f830b-bfe4-4e60-99e1-b42de54c09b0.png" width=500>

Web request action config:

* URL: URL of the webhook bot (`https://discordapp.com/api/webhooks/...`)
* Method: POST
* Content-Type: application/json
* Body:
```
{ "content": "The SGOCE Twitch stream is now live!", "embeds": [{ "title": "{{ChannelUrl}}", "url": "{{ChannelUrl}}", "color": 6570404, "footer": { "text": "{{CreatedAt}}" }, "image": { "url": "{{StreamPreview}}" }, "author": { "name": "{{ChannelName}} is now streaming" }, "fields": [ { "name": "Playing", "value": "{{Game}}", "inline": true }, { "name": "Started at (streamer timezone)", "value": "{{CreatedAt}}", "inline": true } ] }] }
```

## Twitter Tech Bot (deprecated)

Webhook that used to post to #twitter-tech that notifies about people posting using the Skullgirls tech hashtags on Twitter. **Unfortunately we can't use this one any more because of Twitter API changes.**

<img src="https://user-images.githubusercontent.com/15304925/233824526-935ffefd-4f4a-4f81-9f29-21327379168e.png" width=500>

Web request action config:

* URL: URL of the webhook bot (`https://discordapp.com/api/webhooks/...`)
* Method: POST
* Content-Type: application/json
* Body: `{ "content":"{{LinkToTweet}}" }`

