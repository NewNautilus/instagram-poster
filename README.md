[Instagram Poster](https://apify.com/alizarin_refrigerator-owner/instagram-poster?fpr=data)

Instagram Automation Tool - Post images to Instagram with captions and hashtags. No API required - uses secure browser automation. Perfect for social media marketing, content scheduling, and brand management. Supports feed posts with optimal image handling.

**BYOK (Bring Your Own Key)** -- you provide your own API credentials.

---

## Before You Start

This actor requires your own API credentials to fetch real data.

**Where to get your key:** Instagram password (not needed if using cookies)

You can test with **Demo Mode** first (free, no key needed) to see the output format before committing.

---

## Quick Start

### Test with Demo Mode (free, no API key needed)

```
{
  "demoMode": true,
  "imageUrl": "https://example.com"
}
```

### Run with real data

```
{
  "demoMode": false,
  "password": "YOUR_API_KEY_HERE",
  "cookieKvStoreName": "cookie-sessions",
  "imageUrl": "https://example.com",
  "timeout": 120
}
```

---

## Input Parameters

| Parameter | Type | Default | Required | Description |
| --- | --- | --- | --- | --- |
| `username` | string | - | No | Instagram username (not needed if using cookies) |
| `password` | string | - | Yes* | Instagram password (not needed if using cookies) |
| `cookies` | string | - | No | JSON array of cookies from logged-in browser session. Recommended for 2FA accounts. Not needed if using Cookie Manager. |
| `cookieStorageKey` | string | - | No | Key to load cookies from the Cookie Manager KV store (e.g. 'instagram-myaccount'). Use this instead of pasting cookies manually. Requires a prior run of the Cookie Manager actor to capture and store your session. |
| `cookieKvStoreName` | string | `"cookie-sessions"` | No | Name of the Key-Value store where Cookie Manager saved the session. Defaults to 'cookie-sessions'. |
| `imageUrl` | string | - | No | URL of the image to post (required - Instagram requires an image) |
| `caption` | string | - | No | Post caption text |
| `hashtags` | array | - | No | Hashtags to add (with or without # prefix) |
| `timeout` | integer | `120` | No | Maximum time to wait for operations |
| `demoMode` | boolean | `true` | No | Run in demo mode without real credentials. Returns mock success response for testing. |
| `webhookUrl` | string | - | No | URL to receive a POST request when the actor run finishes. Useful for integrations with Zapier, Make, n8n, or custom automation workflows. |
| `indexNowKey` | string | - | No | Optional IndexNow API key for instant search engine indexing of posted content. Get your key at [https://www.bing.com/indexnow](https://www.bing.com/indexnow) |

*Required when Demo Mode is off.

---

## Pricing

This actor uses **pay-per-event** billing:

| Event | Description | Price |
| --- | --- | --- |
| Post Created | Each Instagram post created | $0.05 |

**Demo mode is free** -- no charges for sample data.

---

## Troubleshooting

### "API key is required"

You have Demo Mode turned **off** but didn't provide an API key. Either:

- Turn Demo Mode **on** to test with sample data
- Add your API key in the input

### "API error 403" or "Unauthorized"

Your API key is invalid, expired, or doesn't have access to this specific API endpoint. Double-check your key and account permissions.

### "API error 429" or "Rate limit"

Too many requests. Wait a minute and try again, or reduce the number of items per run.

### No results or empty dataset

Check the run log for error messages. Common causes:

- Invalid input format (check the examples above)
- API key without proper permissions
- The target data doesn't exist or is too small to track

### How do I test without an API key?

Enable **Demo Mode** in the input. This returns realistic sample data so you can verify the output format works for your workflow.

---

**Built by John Rippy | [Actor Arsenal](https://actorarsenal.com)**