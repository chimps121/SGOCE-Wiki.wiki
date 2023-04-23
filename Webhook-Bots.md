We have three Discord webhooks set up that each are connected to an IFTTT workflow. Here are how those workflows are configured:

## YouTube Bot

Webhook that posts to #yt-and-twitch that notifies about new videos on the SGOCE channel.

<img src="https://user-images.githubusercontent.com/15304925/233824468-0caf93ce-0db5-478a-b59d-ae5cfbd3e76a.png" width=500>

Web request action config:

* URL: URL of the webhook bot (`https://discordapp.com/api/webhooks/...`)
* Method: POST
* Content-Type: application/json
* Body:
```
{ "content":"New SGOCE video: {{Url}}" }
```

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

## Twitter Tech Bot

Webhook that posts to #twitter-tech that notifies about people posting using the Skullgirls tech hashtags on Twitter.

<img src="https://user-images.githubusercontent.com/15304925/233824526-935ffefd-4f4a-4f81-9f29-21327379168e.png" width=500>

Web request action config:

* URL: URL of the webhook bot (`https://discordapp.com/api/webhooks/...`)
* Method: POST
* Content-Type: application/json
* Body:
```
{ "content":"{{LinkToTweet}}" }
```

