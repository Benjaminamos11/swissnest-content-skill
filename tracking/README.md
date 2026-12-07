# Tracking: from post to the next idea

## 1. Every link gets a UTM

```
<guide URL>?utm_source=<channel>&utm_medium=social&utm_campaign=guide-<slug>
```

- `channel`: linkedin, instagram, facebook, whatsapp
- `slug`: a short name of the guide, e.g. `self-employed`, `dog`, `without-b-permit`

Then visits from each post show up in your website analytics under that campaign.

## 2. One line per post in `log.csv`

Add the line when you publish. Fill the numbers after 24 hours and after 7 days.

| Column | What |
|---|---|
| date | publish date, YYYY-MM-DD |
| guide | guide slug |
| channel | linkedin / instagram / … |
| format | post / video / post+video |
| utm_campaign | guide-<slug> |
| impressions_7d | from the platform |
| clicks_7d | link clicks from the platform |
| video_views_7d | for videos (3-second views) |
| avg_watch_s | average watch time, videos only |
| guide_visits_7d | analytics sessions with that utm_campaign |
| calls_booked_7d | free calls booked by people who came through that link (ask «how did you find us?» if unsure) |
| comments_questions | questions people asked in comments or DMs |
| next_idea | the guide or post this suggests next |

## 3. Close the loop

Once a month, sort the log by calls booked, then by guide visits. The winning topics and the questions people asked go into `ideas.md` as the next guides. Questions from your own calls and WhatsApp count as much as the numbers.
