# Video publisher for YouTube and TikTok

**Own project, November 2026.** Python, SQLite, YouTube Data API, TikTok Content Posting API. The code is private.

## Problem

I publish short videos on several platforms. If an upload times out, the platform may or may not have received it. Retrying without checking can publish the same video twice.

## Decisions

| Decision | Reason |
|---|---|
| Separate temporary, permanent and **ambiguous** errors | Only errors where nothing was sent are safe to retry |
| Ambiguous uploads wait for reconciliation | The tool checks with the platform before doing anything else |
| Approval stores a hash of the video, text, account and schedule | Changing any of them after approval cancels it |
| One job per video, account and destination | Running the same command twice creates nothing new |
| A lease on each upload | If the process dies, the job is marked for review and not resent |

## Results

- 38 jobs for 20 videos: 19 on YouTube and 19 on TikTok.
- 91 automated tests.
- An Instagram adapter is written and tested, but hasn't published any videos yet.

I used the same idea in [creator-outreach-api](https://github.com/fjpa654/creator-outreach-api), where the code is public.
