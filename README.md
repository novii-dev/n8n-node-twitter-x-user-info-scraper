# n8n node: Twitter (X.com) User Info Scraper

Scrape X (Twitter) user profiles by username, user ID or URL, plus their followers and following. Get follower counts, bio, location, website, emails from bios and verified status. No login.

This community node runs the [Twitter (X.com) User Info Scraper](https://apify.com/xtdata/twitter-x-user-info-scraper?fpr=7hce1m) Actor on [Apify](https://apify.com?fpr=7hce1m) and
returns its results to your workflow, one n8n item per result. It also works as a tool for the n8n
AI Agent.

## Installation

1. In n8n, go to **Settings > Community Nodes**.
2. Select **Install**, enter `n8n-nodes-twitter-x-user-info-scraper` and confirm.

For self-hosted n8n you can also run `npm install n8n-nodes-twitter-x-user-info-scraper` in your n8n custom nodes folder.
See the [n8n community nodes docs](https://docs.n8n.io/integrations/community-nodes/installation/).

## Credentials

You need an [Apify account](https://console.apify.com/sign-up?fpr=7hce1m). In the node, pick one of:

- **API Key**: paste your token from [Apify Console > Settings > API & Integrations](https://console.apify.com/settings/integrations).
- **OAuth2**: sign in with Apify (n8n cloud).

The Actor is billed to your Apify account. See the pricing on the [Actor page](https://apify.com/xtdata/twitter-x-user-info-scraper?fpr=7hce1m).

## Parameters

Only the fields you fill in are sent to the Actor; empty fields use the Actor's own defaults.

| Parameter | Type | Default | Description |
|---|---|---|---|
| **Start URLs**<br>`startUrls` | List |  | Profile URLs, for example https://x.com/apify. |
| **Usernames**<br>`usernames` | List |  | Twitter/X usernames (with or without @) to look up. You can provide usernames, user IDs, or both. |
| **User IDs**<br>`userIds` | List |  | Twitter/X numeric user IDs to look up. You can provide usernames, user IDs, or both. |
| **Scrape User Info**<br>`shouldScrapeUserInfo` | Boolean | `true` | Scrape the profile of each user. Applies to usernames, user IDs and profile URLs. If no other option is selected for them, the profile is scraped anyway. |
| **Scrape Followers**<br>`shouldScrapeFollowers` | Boolean | `false` | Also scrape the followers of each user. |
| **Scrape Followings**<br>`shouldScrapeFollowings` | Boolean | `false` | Also scrape the accounts each user follows. |
| **Max users per list**<br>`maxItems` | Number | `20` | Maximum number of followers or following to deliver per user. Not used for user info. |
| **Minimum followers**<br>`minFollowers` | Number | `0` | Only deliver users with at least this many followers. |
| **Maximum followers**<br>`maxFollowers` | Number | `0` | Only deliver users with at most this many followers. |
| **Only verified**<br>`onlyVerified` | Boolean | `false` | Only deliver verified users (legacy verified or blue verified). |
| **Only with email in bio**<br>`onlyWithEmail` | Boolean | `false` | Only deliver users who have an email address in their bio. |
| **Only with website**<br>`onlyWithWebsite` | Boolean | `false` | Only deliver users who have a website in their profile. |
| **Max profiles checked per target**<br>`maxScanned` | Number | `0` | When filters are on, the Actor stops after checking this many profiles of one user, even if fewer than Max users matched. Default: Max users per list x 5. |
| **Custom map function**<br>`customMapFunction` | Text |  | Function that takes each result object as argument and returns the object to save. It runs in an isolated process with plain JavaScript only (no modules, timers, Buffer or import). See the README for the available globals. It is not intended for filtering: if it returns nothing or fails, the origina |

## Output example

Each dataset item becomes one n8n item. A shortened example (the real items have more fields):

```json
{
  "type": "userInfo",
  "id": "1068479892537384960",
  "name": "n8n.io",
  "username": "n8n_io",
  "description": "Build AI agents and workflows you can understand and control",
  "followersCount": 86778,
  "followingCount": 1,
  "tweetCount": 3033,
  "likeCount": 3182,
  "listedCount": 0,
  "mediaCount": 1286,
  "createdAt": "Fri Nov 30 12:20:32 +0000 2018",
  "location": "Berlin, Germany",
  "verified": false,
  "isBlueVerified": true,
  "profileImageUrl": "https://pbs.twimg.com/profile_images/2112499582831652864/ecZ7Ro2O_normal.jpg",
  "profileBannerUrl": "https://pbs.twimg.com/profile_banners/1068479892537384960/1792494125",
  "profileUrl": "https://x.com/n8n_io",
  "protected": false,
  "pinned_tweet_ids_str": [
    "2120431328458076315"
  ],
  "website": "https://n8n.io",
  "emails": [],
  "sourceUser": "n8n_io"
}
```

## How it works

The node starts a run of the Actor with your parameters, waits for it to finish, and returns the
items of the run's dataset. If the run fails without producing any items, the node throws an error
with the run's status message (enable **Continue On Fail** to keep the workflow going).

## Changelog

- **0.1.1** (2026-12-31): fix the credential test, which called a non-existent Apify endpoint.
- **0.1.0** (2026-12-02): first release.

## Links

- [Actor on Apify Store](https://apify.com/xtdata/twitter-x-user-info-scraper?fpr=7hce1m)
- [Apify integration with n8n](https://docs.apify.com/platform/integrations/n8n)
- [Report an issue](https://apify.com/xtdata/twitter-x-user-info-scraper/issues)

## License

[MIT](LICENSE.md)
