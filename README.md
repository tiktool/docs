# TikTok LIVE API documentation

Is there a TikTok LIVE API or WebSocket for reading chat and gifts in real time? TikTok's own [developer product list](https://developers.tiktok.com/products/) names no API for LIVE chat, gifts or viewers (checked 2026-12-25). [TikTool](https://tik.tools/tiktok-live-api) is an independent one: open a WebSocket to `wss://api.tik.tools` with a creator's username and an API key, and every chat message, gift, like, follow, battle and viewer count from that public LIVE arrives as JSON.

You do not need the creator's password or a TikTok login. This repository holds the documentation, readable at [tiktools.mintlify.app](https://tiktools.mintlify.app).

## Quick start

Node.js 22 or later, nothing to install:

```javascript
const ws = new WebSocket('wss://api.tik.tools?uniqueId=CREATOR_USERNAME&apiKey=YOUR_KEY');

ws.onmessage = ({ data: raw }) => {
  const { event, data } = JSON.parse(raw);
  if (event === 'chat') console.log(`${data.user.uniqueId}: ${data.comment}`);
  if (event === 'gift') console.log(`${data.user.uniqueId} sent ${data.giftName} (${data.diamondCount} diamonds)`);
  if (event === 'roomUserSeq') console.log(`${data.viewerCount} viewers`);
};
ws.onclose = ({ code, reason }) => console.log('closed', code, reason);
```

Python, after `pip install websockets`:

```python
import asyncio, json, websockets

async def listen():
    async with websockets.connect("wss://api.tik.tools?uniqueId=CREATOR_USERNAME&apiKey=YOUR_KEY") as ws:
        async for message in ws:
            msg = json.loads(message)
            if msg["event"] == "chat":
                print(f"{msg['data']['user']['uniqueId']}: {msg['data']['comment']}")

asyncio.run(listen())
```

The creator has to be live. If they are not, the connection closes with code 4404. Get a key from the [dashboard](https://tik.tools/dashboard): Sandbox is a free 7-day evaluation with no credit card, and paid plans are on the [pricing page](https://tik.tools/pricing).

## What you can read from a TikTok LIVE

| You want | Event | What it carries |
|----------|-------|-----------------|
| Chat messages | `chat` | Sender and comment text |
| Gifts | `gift` | Sender, gift name, count and diamond value |
| Likes, follows, shares | `like`, `social` | Who did it, and like totals |
| Viewers joining | `member` | The viewer who joined |
| Viewer count and top viewers | `roomUserSeq` | Current viewers, plus the top viewers with rank and score |
| Battles | `battle`, `battleArmies` | Battle state, scores and contributors |

There are 90+ event types. The most used ones are in the [WebSocket events reference](websocket/events.mdx).

## Common questions

**Can I use it from any language?** Yes. Any language with a WebSocket client works. There are SDKs for [Node.js](https://www.npmjs.com/package/@tiktool/live) and [Python](https://pypi.org/project/tiktok-live-api/), both MIT licensed, and the docs include Java, Go, C# and cURL examples.

**Can I use it in a browser?** Yes, but never ship your API key. Create a short-lived token on your server and connect with that. See [authentication](authentication.mdx).

**Can I check if someone is live without a WebSocket?** Yes, with the [REST API](rest-api/overview.mdx). It also covers room details and the gift catalog.

**Can I get a call when a creator goes live?** Yes, with signed [webhooks](webhooks.mdx) on every paid plan.

**Can I use it in Unreal Engine?** Yes, there is an [Unreal Engine 5 plugin](integrations/unreal-engine.mdx) for games that viewers control.

## Documentation

- [Quick start](quickstart.mdx)
- [Authentication](authentication.mdx)
- [WebSocket connection](websocket/connection.mdx), [events](websocket/events.mdx) and [close codes](websocket/close-codes.mdx)
- [REST API](rest-api/overview.mdx)
- [Webhooks](webhooks.mdx)
- [Rate limits](reference/rate-limits.mdx) and [error codes](reference/error-codes.mdx)
- Service health: [tik.tools/status](https://tik.tools/status)

TikTool is not affiliated with or endorsed by TikTok.

## Preview the docs locally

```bash
npm i -g mint
mint dev
```
