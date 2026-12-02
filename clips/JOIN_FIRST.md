# Join first: GTA 6 launch campaigns (Nov 19, 2026)

GTA 6 launched today, and streamer marathons are live right now. Pool campaigns split a fixed pot by each clipper's share of approved views **when the pool ends**, so posting early, while few clippers have joined, wins the biggest share. Also on the supervisor's per-view list (`clips/campaigns.md`): Clix x JBL (needs a JBL logo overlay; files unlock after joining) and Bobby Van Riper. All campaigns below pay on Instagram and use Twitch streams, which our pipeline handles.

| Join order | Campaign | Pay | Competition (Dec 2, 07:45 UTC) | Twitch | Rules that matter |
|---|---|---|---|---|---|
| 1 | [Emiru $7,500](https://contentrewards.com/c/campaigns/71fd4b6c-f7d6-457f-a18d-843e3f8cc620) (Reach) | **$2.00 per 1K views** | **0 clippers, new Dec 2** | emiru, extraemily (30 clips in 7 days) | Only clips from Emiru's or ExtraEmily's **Nov 29** streams (`"clips_between"`). [Rules](https://reachclipping.com/Emiru). Reach rules. |
| 2 | [Jason $9,000 Pool](https://contentrewards.com/c/campaigns/2cf93185-6bb3-4507-ae54-40c46aac0a33) (Reach) | $9K pool, split by views | **0 clippers, new** (a fresh cycle; the last Jason pool ended with ~3,000 clippers) | jasontheween (30 clips in 7 days) | Any of his content. Reach rules. Will fill fast. |
| 3 | [Nogla $5,000](https://contentrewards.com/c/campaigns/ae573d30-b451-4d3b-ac9b-2cd3f72edd11) (Reach) | **$2.00 per 1K views**, up to $500/clip | 0 clippers (6 days; may not be shown in the campaign browser) | nogla (+ emerome) | Only clips from the Nov 14 / Nov 18 streams (`"clips_between"`). [Rules](https://reachclipping.com/Nogla). |
| 4 | [Arky $3,000 Pool](https://contentrewards.com/c/campaigns/772d9a4f-b60a-4bcb-b9b3-25d7b2edbf25) (Reach) | $3K pool; ends Dec 19 | 90 clippers (35 yesterday; ~$33 per clipper) | arky | Reach rules. |

**Nearly spent:** SypherPK ($1,638 left of $7,500, 43 clippers). **Crowded:** YourRAGE pool (427), Lacy 30-day pool (1,477), Silky, CORE, Clix, KreekCraft, Kai Cenat. **Skipped:** TJR $100K (Kick/YouTube, finance, $0.65/1K).

Full scan with every pool and per-view campaign: `clips/campaigns.md`. Crowded pools we skip for now: Clix GTA VI marathon pool (149 clippers), CORE (739), Lacy 30-day (5,980).

**Skipped:**
- Lauren Hamden GTA 6: wants an account dedicated to her.
- TOMO GTA VI: streams on YouTube, which we can't download from.
- "Tokyo Girl" GTA 6: a music-promotion campaign, not a streamer.
- Gambling/crypto campaigns.

## Reach's rules, which apply to Emiru, Jason, Nogla, SypherPK, YourRAGE, Arky, Lacy and Silky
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
{"twitch": "silky", "name": "Silky", "campaign": "https://contentrewards.com/c/campaigns/37f68297-664c-4820-a020-9bbb4a703bf9", "facecam": "auto", "tags": ["#silky"], "brand_tag": false},
{"twitch": "emiru", "name": "Emiru", "campaign": "https://contentrewards.com/c/campaigns/71fd4b6c-f7d6-457f-a18d-843e3f8cc620", "facecam": "auto", "clips_between": ["2026-11-29", "2026-12-01"], "tags": ["#emiru"], "brand_tag": false},
{"twitch": "extraemily", "name": "ExtraEmily", "campaign": "https://contentrewards.com/c/campaigns/71fd4b6c-f7d6-457f-a18d-843e3f8cc620", "facecam": "auto", "clips_between": ["2026-11-29", "2026-12-01"], "tags": ["#emiru"], "brand_tag": false},
{"twitch": "jasontheween", "name": "Jason", "campaign": "https://contentrewards.com/c/campaigns/2cf93185-6bb3-4507-ae54-40c46aac0a33", "facecam": "auto", "tags": ["#jasontheween"], "brand_tag": false},
{"twitch": "nogla", "name": "Nogla", "campaign": "https://contentrewards.com/c/campaigns/ae573d30-b451-4d3b-ac9b-2cd3f72edd11", "facecam": "auto", "clips_between": ["2026-11-14", "2026-11-16"], "tags": ["#nogla"], "brand_tag": false},
{"twitch": "emerome", "name": "Emerome", "campaign": "https://contentrewards.com/c/campaigns/ae573d30-b451-4d3b-ac9b-2cd3f72edd11", "facecam": "auto", "clips_between": ["2026-11-18", "2026-11-20"], "tags": ["#nogla"], "brand_tag": false},
{"twitch": "sypherpk", "name": "SypherPK", "campaign": "https://contentrewards.com/c/campaigns/f2c529a0-6777-4e8a-b50b-4c8bd4e4d90f", "facecam": "auto", "clips_between": ["2026-11-15", "2026-11-17"], "tags": ["#sypherpk"], "brand_tag": false},
{"twitch": "yourragegaming", "name": "YourRAGE", "campaign": "https://contentrewards.com/c/campaigns/2064cdb1-4357-4380-b99c-119c5b320d31", "facecam": "auto", "tags": ["#yourrage"], "brand_tag": false},
{"twitch": "lacy", "name": "Lacy", "campaign": "https://contentrewards.com/c/campaigns/dc7183a8-7779-4b54-99a8-b7ac8c8452ec", "facecam": "auto", "tags": ["#Lacy"], "caption_note": "Lacy", "brand_tag": false},
{"twitch": "kreekcraft", "name": "KreekCraft", "campaign": "https://contentrewards.com/c/campaigns/2eaa14fb-6927-4136-897e-b096e0d907d6", "facecam": null, "game": "Grand Theft Auto VI", "tags": ["#kreekcraft", "#gta6"], "caption_note": "Watch live: twitch.tv/kreekcraft"},
{"twitch": "arky", "name": "Arky", "campaign": "https://contentrewards.com/c/campaigns/772d9a4f-b60a-4bcb-b9b3-25d7b2edbf25", "facecam": "auto", "tags": ["#arky"], "brand_tag": false},
{"twitch": "kaicenat", "name": "Kai Cenat", "campaign": "https://contentrewards.com/c/campaigns/1d2bcb00-c904-415f-aa82-f95b96baad86", "facecam": "auto", "game": "Grand Theft Auto VI", "tags": ["#kaicenat", "#gta6"]},
{"twitch": "darealboeshi", "name": "Boeshi", "campaign": "https://contentrewards.com/c/campaigns/5c01ecdb-a148-4489-ba26-5aadbbb5bf69", "facecam": "auto", "tags": ["#boeshi"]}
```

The `"game"` value must match Twitch's exact category name. The supervisor checks it with `Twitch.game_id` on the first run.
