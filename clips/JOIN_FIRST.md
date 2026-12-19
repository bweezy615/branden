# Join first: GTA 6 launch campaigns (Nov 19, 2026)

GTA 6 launched today, and streamer marathons are live right now. Pool campaigns split a fixed pot by each clipper's share of approved views **when the pool ends**, so posting early, while few clippers have joined, wins the biggest share. Also on the supervisor's per-view list (`clips/campaigns.md`): Clix x JBL (needs a JBL logo overlay; files unlock after joining) and Bobby Van Riper. All campaigns below pay on Instagram and use Twitch streams, which our pipeline handles.

| Join order | Campaign | Pay | Competition (Dec 19, 07:45 UTC) | Twitch | Rules that matter |
|---|---|---|---|---|---|
| 1 | [Nogla $5,000](https://contentrewards.com/c/campaigns/ae573d30-b451-4d3b-ac9b-2cd3f72edd11) (Reach) | **$2.00 per 1K views**, up to $500/clip | 13 clippers, **$1,470 left** | nogla (+ emerome) | Only clips from the Nov 14 / Nov 18 streams (`"clips_between"`). [Rules](https://reachclipping.com/Nogla). |
| 2 | [Lanah Cherry $2,500](https://contentrewards.com/c/campaigns/d0441daa-c362-4da3-9fa1-81c9bf8873f6) (Reach) | $1.00 per 1K views, up to $150/clip | **34 clippers, $573 left** (nearly spent) | lanahcherry (clips up to 1.3K views this week) | Any of her stream content. Reach rules. |
| 3 | [Emiru $7,500](https://contentrewards.com/c/campaigns/71fd4b6c-f7d6-457f-a18d-843e3f8cc620) (Reach) | **$2.00 per 1K views** | 66 clippers, **$1,204 left** (nearly spent; no spend in 24 h) | emiru, extraemily | Only clips from Emiru's or ExtraEmily's **Nov 29** streams (`"clips_between"`). [Rules](https://reachclipping.com/Emiru). Reach rules. |
| 4 | [CORE Gaming: Adapt + Silky + Jason](https://contentrewards.com/c/campaigns/b0614c84-a926-4237-bf28-6ba7f768d436) (Reach) | $1.00 per 1K views, up to $500/clip | 255 clippers, $5.4K left | adapt, silky, jasontheween | Only their **Dec 6 Fortnite Chapter 8** streams (`"clips_between"` + `"game": "Fortnite"`). [Rules](https://reachclipping.com/COREGAMING). Reach rules. |
| 5 | [Yugi $3,000 Pool](https://contentrewards.com/c/campaigns/ed654eb8-7204-4e57-9a9d-e3c9f1f8a67d) (Reach) | $3K pool; ends Jan 4 | 176 clippers | yugi2x | His livestreams or YouTube footage (we use Twitch). [Rules](https://reachclipping.com/Yugi). Reach rules. |
| 6 | [Arky $3,000 Pool](https://contentrewards.com/c/campaigns/772d9a4f-b60a-4bcb-b9b3-25d7b2edbf25) (Reach) | $3K pool; ends Dec 19 | 139 clippers; **ends today (Dec 19)** | arky | Reach rules. |
| 7 | [Jason $9,000 Pool](https://contentrewards.com/c/campaigns/2cf93185-6bb3-4507-ae54-40c46aac0a33) (Reach) | $9K pool, split by views | 914 clippers | jasontheween | Any of his content. Reach rules. |

**Also open:** [Girlies Cup $10K](https://contentrewards.com/c/campaigns/c738ec68-3846-448c-8042-de5cae33cc4a) (Reach, $1/1K up to $300/clip, 7 clippers, $7.8K left): only footage from its approved streamers or the official Fortnite broadcast; the streamer list unlocks after joining ([rules](https://reachclipping.com/GirliesCup)), so no config entry yet. **Crowded:** YourRAGE pool (729), Lacy 30-day pool (3,584), Silky pool (694), Silky, CORE, Clix, KreekCraft, Kai Cenat. **Skipped:** TJR $100K (Kick/YouTube, finance, $0.65/1K).

Full scan with every pool and per-view campaign: `clips/campaigns.md`. Crowded pools we skip for now: Clix GTA VI marathon pool (149 clippers), CORE (739), Lacy 30-day (5,980).

**Skipped:**
- Absorber Fortnite $8.5K (new Dec 13): YouTube livestreams only.
- Jynxzi $15K: closed Dec 15, 3 days after launch.
- SypherPK: closed Dec 16. Astrid Wett: paused Dec 17.
- CORE $30K pool (923 clippers by Dec 19): its sources are CORE's YouTube, TikTok, Instagram and X posts, not Twitch, and we can't download from those.
- Clixmas x Buffalo Wild Wings ($1/1K, Dec 9 restaurant stream): needs the BWW logo on screen for the whole video and a 10K-view minimum; our renderer has no logo overlay yet.
- OhnePixel x Caedrel: budget spent ($10K), paused Dec 10.
- Lauren Hamden GTA 6: wants an account dedicated to her.
- TOMO GTA VI: streams on YouTube, which we can't download from.
- "Tokyo Girl" GTA 6: a music-promotion campaign, not a streamer.
- Gambling/crypto campaigns.

## Reach's rules, which apply to Emiru, Jason, Nogla, Yugi, Lanah Cherry, CORE Gaming, YourRAGE, Arky, Lacy and Silky
From [reachclipping.com/LACYGTA](https://reachclipping.com/LACYGTA):
- **"Logos of any kind are not allowed."** Our on-screen @clipamole tag could count, so these entries use `"brand_tag": false`. The twitch.tv credit and #ad stay.
- **"AI-generated content removes you from every Reach campaign permanently."** Our clips are the streamer's real footage, with captions transcribed from the real audio. That isn't AI-generated content, but **the hook text must be written by a human or the supervisor**, never invented quotes, and never fake or AI voice or video.
- The video must actually feature the streamer, not just an intro, and must not portray them negatively or "hate farm".
- No botting, reposts or collab posts. The account's niche must match: a gaming/streamer clip page is fine.
- Pool share needs a minimum total of approved views.

## GTA 6 story spoilers
Rockstar issues takedowns over story and ending content. The supervisor drops any clip whose transcript or check frame shows a cutscene or story reveal, and keeps free-roam chaos and reactions.

## `clips/config.json` entries
Add an entry **only after the owners confirm they joined** that campaign. Re-read each brief after joining, because rules unlock then.

```json
{"twitch": "adapt", "name": "Adapt", "campaign": "https://contentrewards.com/c/campaigns/b0614c84-a926-4237-bf28-6ba7f768d436", "facecam": "auto", "clips_between": ["2026-12-06", "2026-12-08"], "game": "Fortnite", "tags": ["#adapt", "#fortnite"], "brand_tag": false},
{"twitch": "silky", "name": "Silky", "campaign": "https://contentrewards.com/c/campaigns/b0614c84-a926-4237-bf28-6ba7f768d436", "facecam": "auto", "clips_between": ["2026-12-06", "2026-12-08"], "game": "Fortnite", "tags": ["#silky", "#fortnite"], "brand_tag": false},
{"twitch": "jasontheween", "name": "Jason", "campaign": "https://contentrewards.com/c/campaigns/b0614c84-a926-4237-bf28-6ba7f768d436", "facecam": "auto", "clips_between": ["2026-12-06", "2026-12-08"], "game": "Fortnite", "tags": ["#jasontheween", "#fortnite"], "brand_tag": false},
{"twitch": "silky", "name": "Silky", "campaign": "https://contentrewards.com/c/campaigns/37f68297-664c-4820-a020-9bbb4a703bf9", "facecam": "auto", "tags": ["#silky"], "brand_tag": false},
{"twitch": "emiru", "name": "Emiru", "campaign": "https://contentrewards.com/c/campaigns/71fd4b6c-f7d6-457f-a18d-843e3f8cc620", "facecam": "auto", "clips_between": ["2026-11-29", "2026-12-01"], "tags": ["#emiru"], "brand_tag": false},
{"twitch": "extraemily", "name": "ExtraEmily", "campaign": "https://contentrewards.com/c/campaigns/71fd4b6c-f7d6-457f-a18d-843e3f8cc620", "facecam": "auto", "clips_between": ["2026-11-29", "2026-12-01"], "tags": ["#emiru"], "brand_tag": false},
{"twitch": "jasontheween", "name": "Jason", "campaign": "https://contentrewards.com/c/campaigns/2cf93185-6bb3-4507-ae54-40c46aac0a33", "facecam": "auto", "tags": ["#jasontheween"], "brand_tag": false},
{"twitch": "nogla", "name": "Nogla", "campaign": "https://contentrewards.com/c/campaigns/ae573d30-b451-4d3b-ac9b-2cd3f72edd11", "facecam": "auto", "clips_between": ["2026-11-14", "2026-11-16"], "tags": ["#nogla"], "brand_tag": false},
{"twitch": "emerome", "name": "Emerome", "campaign": "https://contentrewards.com/c/campaigns/ae573d30-b451-4d3b-ac9b-2cd3f72edd11", "facecam": "auto", "clips_between": ["2026-11-18", "2026-11-20"], "tags": ["#nogla"], "brand_tag": false},
{"twitch": "yourragegaming", "name": "YourRAGE", "campaign": "https://contentrewards.com/c/campaigns/2064cdb1-4357-4380-b99c-119c5b320d31", "facecam": "auto", "tags": ["#yourrage"], "brand_tag": false},
{"twitch": "lacy", "name": "Lacy", "campaign": "https://contentrewards.com/c/campaigns/dc7183a8-7779-4b54-99a8-b7ac8c8452ec", "facecam": "auto", "tags": ["#Lacy"], "caption_note": "Lacy", "brand_tag": false},
{"twitch": "kreekcraft", "name": "KreekCraft", "campaign": "https://contentrewards.com/c/campaigns/2eaa14fb-6927-4136-897e-b096e0d907d6", "facecam": null, "game": "Grand Theft Auto VI", "tags": ["#kreekcraft", "#gta6"], "caption_note": "Watch live: twitch.tv/kreekcraft"},
{"twitch": "lanahcherry", "name": "Lanah Cherry", "campaign": "https://contentrewards.com/c/campaigns/d0441daa-c362-4da3-9fa1-81c9bf8873f6", "facecam": "auto", "tags": ["#lanahcherry"], "brand_tag": false},
{"twitch": "yugi2x", "name": "Yugi", "campaign": "https://contentrewards.com/c/campaigns/ed654eb8-7204-4e57-9a9d-e3c9f1f8a67d", "facecam": "auto", "tags": ["#yugi"], "brand_tag": false},
{"twitch": "arky", "name": "Arky", "campaign": "https://contentrewards.com/c/campaigns/772d9a4f-b60a-4bcb-b9b3-25d7b2edbf25", "facecam": "auto", "tags": ["#arky"], "brand_tag": false},
{"twitch": "kaicenat", "name": "Kai Cenat", "campaign": "https://contentrewards.com/c/campaigns/1d2bcb00-c904-415f-aa82-f95b96baad86", "facecam": "auto", "game": "Grand Theft Auto VI", "tags": ["#kaicenat", "#gta6"]}
```

A streamer can be in two campaigns (Lacy, Jason): each plan item carries its campaign, and a clip goes to the first config entry that picks it, never to two. List the narrower CORE entries above the open-ended ones. The `"game"` value must match Twitch's exact category name. The supervisor checks it with `Twitch.game_id` on the first run.
