---
name: fetch-x-twitter-post
description: Fetch and read X (Twitter) posts, quoted posts, and attached media. Use whenever the user shares or asks about an x.com or twitter.com post URL, including status links, before attempting to open the post in a browser or web tool.
---

# Fetch an X or Twitter post

Extract the numeric status ID from the URL. Fetch the post first using FxTwitter, without first opening X in a browser or web tool:

```bash
curl -fsSL --max-time 15 "https://api.fxtwitter.com/status/POST_ID"
```

Replace `POST_ID` with the numeric ID. Verify that the response indicates success and that `tweet.id` matches the requested ID. Read `tweet.text` and any quoted post in `tweet.quote`.

Inspect attached images when relevant to understanding the post, including images in a quoted post. Photo URLs are in `tweet.media.photos` and `tweet.quote.media.photos`; open them using an available image-capable tool. Check for videos and other media and inspect them when necessary and possible. A media URL or thumbnail alone does not establish the contents of an image or video.

If FxTwitter fails, try `https://api.vxtwitter.com/Twitter/status/POST_ID` and verify its `tweetID`. Cite the original X or Twitter URL. If relevant text or media cannot be accessed, say so rather than guessing.
