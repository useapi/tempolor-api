# TemPolor API examples: v4.9 songs, i4 instrumentals, MIDI and stems (useapi.net)

Examples for the [TemPolor API](https://useapi.net/docs/api-tempolor-v1?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api) by [useapi.net](https://useapi.net/?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api): make royalty-free songs with vocals in TemPolor v4.9 and instrumentals with TemPolor i4, from a prompt, your lyrics or a MIDI file. It runs on your own [TemPolor subscription](https://www.tempolor.com/pricing): Lite $9.79, Pro $13.99 or Ultra $29.99 a month (as of December 2026), with no TemPolor developer key and no prepaid credits. useapi.net is a third-party service, not affiliated with TemPolor.

[![Video of five AI music APIs on the same prompt: TemPolor, Mureka, MiniMax, Google Lyria and ACE Music in a list, with the sound bars of the song that plays](https://i.ytimg.com/vi/MSUGckk4JqU/maxresdefault.jpg)](https://www.youtube.com/watch?v=MSUGckk4JqU)

*Hear TemPolor next to four other music APIs on the same prompts. The video was made with v4.8, the model before v4.9. [Every song and prompt](https://useapi.net/docs/articles/ai-music-flagships-compared?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api).*

## New in December 2026

- **December 23:** [your accounts](https://useapi.net/docs/api-tempolor-v1/get-tempolor-accounts?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api) show their TemPolor plan in `plan`, `plan_name` and `plan_original`.
- **December 17:** [TemPolor v4.9](https://useapi.net/docs/api-tempolor-v1/post-tempolor-music-song?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api), the newest song model, is the default. It took the place of v4.8.
- **December 17:** the [mp3 download](https://useapi.net/docs/api-tempolor-v1/get-tempolor-music-download-job_id?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api) is there as soon as a track is `COMPLETED`.

## Models and features

| Model or feature | What it does | Docs |
|---|---|---|
| **TemPolor v4.9** | Songs with vocals, up to 5 minutes long, in more than 30 languages, from a prompt or your own lyrics | [POST /music/song](https://useapi.net/docs/api-tempolor-v1/post-tempolor-music-song?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api) |
| **TemPolor i4** | Instrumentals up to 3 minutes long, in the key, the chords and the tempo (50 to 190 BPM) you set | [POST /music/instrumental](https://useapi.net/docs/api-tempolor-v1/post-tempolor-music-instrumental?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api) |
| **Artist voices** | One of TemPolor's ready-made voices sings your song | [GET /music/artist-voices](https://useapi.net/docs/api-tempolor-v1/get-tempolor-music-artist-voices?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api) |
| **MIDI to song** | A song built on your own MIDI file | [POST /music/midi](https://useapi.net/docs/api-tempolor-v1/post-tempolor-music-midi?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api) |
| **Stem splitter** | Splits your own audio, such as an MP3, WAV or FLAC, into stems, with no charge per split on Pro and Ultra | [POST /music/stems-splitter](https://useapi.net/docs/api-tempolor-v1/post-tempolor-music-stems-splitter?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api) |
| **Downloads** | Every track as mp3, wav or a ZIP of its stems | [GET /music/download](https://useapi.net/docs/api-tempolor-v1/get-tempolor-music-download-job_id?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api) |
| **Webhooks** | `replyUrl` sends you the progress and the result of a job. Save the address once in your useapi.net account, and every job uses it | [POST /music/song](https://useapi.net/docs/api-tempolor-v1/post-tempolor-music-song?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api) |

TemPolor has switched voice cloning off, so new voice clones fail. To make songs in your own voice, use the [Mureka API](https://useapi.net/docs/api-mureka-v1?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api) with the [`own-voice`](https://github.com/useapi/mureka-api/tree/main/own-voice) example.

## Examples

| Example | What it does | Docs |
|---|---|---|
| [`instrumental/`](./instrumental) | Make an i4 instrumental from a prompt, with an optional key, tempo and chords, poll until it is final and download every track as mp3 | [POST music/instrumental](https://useapi.net/docs/api-tempolor-v1/post-tempolor-music-instrumental?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api) |

## Quick start

You need a useapi.net [API token](https://useapi.net/docs/start-here/setup-useapi?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api) and a TemPolor account with an active subscription, connected with [Setup TemPolor](https://useapi.net/docs/start-here/setup-tempolor?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api) (one [$15/month subscription](https://useapi.net/docs/subscription?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api) covers every useapi.net API). The setup page has a one-click connect page that links your TemPolor account right in your own browser, a quick copy-and-paste with no software to install.

Start an instrumental with [POST music/instrumental](https://useapi.net/docs/api-tempolor-v1/post-tempolor-music-instrumental?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api):

```bash
export USEAPI_TOKEN=user:12345-...      # your useapi.net API token

curl -s -X POST https://api.useapi.net/v1/tempolor/music/instrumental \
     -H "Authorization: Bearer $USEAPI_TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"prompt": "A relaxing lo-fi beat with piano and soft drums", "tonality": "C:major", "bpm": 80, "chords": "C F G Am"}'
```

The answer lists the new jobs in `jobs`, and on Lite and Pro also the tracks your plan has left this month (`remainNum` of `totalNum`):

```json
{
  "result": true,
  "jobs": [
    "user:12345-tempolor:user_id-job:abcdef123456789",
    "user:12345-tempolor:user_id-job:fedcba987654321"
  ],
  "unlimited": false,
  "remainNum": 1534,
  "totalNum": 3000
}
```

Poll each job with [GET music/`job_id`](https://useapi.net/docs/api-tempolor-v1/get-tempolor-music-job_id?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api) until `status_final` is `true`: `status_name` is then `COMPLETED` or `FAILED`, and a finished track carries its title, cover, style, key, BPM and length. In our tests a track took 51 to 103 seconds.

```bash
curl -s -H "Authorization: Bearer $USEAPI_TOKEN" \
     https://api.useapi.net/v1/tempolor/music/user:12345-tempolor:user_id-job:abcdef123456789
```

Then get a temporary download link with [GET music/download/`job_id`](https://useapi.net/docs/api-tempolor-v1/get-tempolor-music-download-job_id?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api), with `file_format` `mp3` (default), `wav` or `stems`:

```bash
curl -s -H "Authorization: Bearer $USEAPI_TOKEN" \
     "https://api.useapi.net/v1/tempolor/music/download/user:12345-tempolor:user_id-job:abcdef123456789?file_format=mp3"
```

It answers with `url` and `remainSeconds`, how long the link stays valid. A song with vocals works the same way with [POST music/song](https://useapi.net/docs/api-tempolor-v1/post-tempolor-music-song?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api): `prompt` (up to 2,000 characters), optional `lyrics` (up to 3,000, TemPolor writes them when you leave them out), and either `artistVoiceItemId` or `midiItemId`. When every connected account is busy the API answers `429`: wait 30 seconds and send it again. Each job can also post its progress and result to your webhook with `replyUrl`.

The same three steps as a script, with [Node.js](https://nodejs.org) v21 or newer and no dependencies to install:

```bash
git clone https://github.com/useapi/tempolor-api.git
cd tempolor-api/instrumental
node ./instrumental.mjs "Lo-fi hip hop with dusty piano and soft drums" A:minor 90 "Am F C G"
```

## MCP server

[![TemPolor MCP connector](https://glama.ai/mcp/connectors/net.useapi/tempolor/badges/score.svg)](https://glama.ai/mcp/connectors/net.useapi/tempolor)

useapi.net also runs a hosted [Model Context Protocol](https://modelcontextprotocol.io) server for TemPolor, so an AI assistant such as the Claude app, ChatGPT, Claude Code, Cursor or VS Code Copilot can make music on your TemPolor accounts. It has 20 tools: write songs with vocals in TemPolor v4.9, from your lyrics or lyrics TemPolor writes, sung by an artist voice, or built on your MIDI file; make instrumentals with i4 in the key, tempo and chords you set; download every track as mp3, wav or stems; split your own audio into stems; and manage your tracks, voices and MIDI files. Nothing to install or run locally.

- Endpoint: `https://api.useapi.net/v1/tempolor/mcp`
- Transport: Streamable HTTP
- Authorization: your useapi.net API token in the `Authorization: Bearer …` header, and an account connected with [Setup TemPolor](https://useapi.net/docs/start-here/setup-tempolor?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api). The Claude app and ChatGPT sign in with OAuth instead.

Claude Code:

```bash
claude mcp add --transport http useapi-tempolor https://api.useapi.net/v1/tempolor/mcp --header "Authorization: Bearer YOUR_API_TOKEN"
```

Cursor, VS Code, Windsurf, the Claude app, ChatGPT and the full tool list: [TemPolor MCP server docs](https://useapi.net/docs/api-tempolor-v1/mcp?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api). useapi.net is a third-party API, not affiliated with TemPolor.

## Use with Claude Code

This repo is also a Claude Code plugin marketplace. The plugin adds the hosted TemPolor MCP server, and reads your token from the `USEAPI_TOKEN` environment variable, so set it before you start Claude Code:

```bash
export USEAPI_TOKEN=user:12345-...      # your useapi.net API token
```

Then, inside Claude Code:

```
/plugin marketplace add useapi/tempolor-api
/plugin install tempolor@useapi-tempolor
```

On Claude Code 2.1.275 or later, `/plugin install tempolor --marketplace useapi/tempolor-api` does both in one step. Run `/mcp` to check that `useapi-tempolor` is connected.

## Use with Gemini CLI

This repo is also a Gemini CLI extension with the same MCP server:

```bash
gemini extensions install https://github.com/useapi/tempolor-api
```

The install asks for your useapi.net API token and keeps it in the system keychain. Change it later with `gemini extensions config useapi-tempolor`, and check the connection with `gemini mcp list`.

## Common questions

<!-- Facts from useapi.net/docs/api-tempolor-v1, its MCP page and the comparison there, read 2026-12-23: Lite $9.79, Pro $13.99, Ultra $29.99 a month; a song about $0.005 on Pro; developer API $0.04 a song or an instrumental, $0.01 more when it writes the lyrics, $0.05 a split (https://platform.tempolor.com/docs/6665893m0), no input for a singer's voice, a MIDI file or chords (https://platform.tempolor.com/docs/296524438e0); Ultra can stop an account after about 300 songs in a day until midnight UTC; voice cloning is switched off at TemPolor. -->

### Is there a TemPolor API?

Yes, through useapi.net, on the TemPolor subscription you already have. You get songs sung by an [artist voice](https://useapi.net/docs/api-tempolor-v1/get-tempolor-music-artist-voices?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api), songs built on your [MIDI file](https://useapi.net/docs/api-tempolor-v1/post-tempolor-music-midi?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api), and instrumentals in the key, tempo and chords you set. TemPolor's own [developer API](https://platform.tempolor.com/docs/296524438e0) has no input for a singer's voice, a MIDI file or chords (as of December 2026).

### How much does the TemPolor API cost?

Through useapi.net, a song works out to about $0.005 on TemPolor Pro ($13.99 a month), and on Ultra ($29.99 a month) you pay only for the plan. TemPolor's own [developer API](https://platform.tempolor.com/docs/6665893m0) charges $0.04 for a song (as of December 2026). TemPolor sells Ultra with unlimited tracks, but it can stop an account after about 300 songs in a day, until midnight UTC. New songs then go to your other accounts. See the [Prices](https://useapi.net/prices?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api#services=tempolor) page. The [price calculator](https://useapi.net/prices?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api#calculator) works out the cost of your own request.

### Is there a TemPolor API key?

Through useapi.net, you call TemPolor with our [API token](https://useapi.net/docs/start-here/setup-useapi?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api) and connect your TemPolor website account once with [Setup TemPolor](https://useapi.net/docs/start-here/setup-tempolor?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api). You need no TemPolor developer key and no prepaid credits.

### Is there a TemPolor stem separation API?

Yes, through useapi.net, with no charge per split on TemPolor Pro or Ultra. Every song and instrumental [downloads](https://useapi.net/docs/api-tempolor-v1/get-tempolor-music-download-job_id?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api) as a ZIP of its stems, and [POST /music/stems-splitter](https://useapi.net/docs/api-tempolor-v1/post-tempolor-music-stems-splitter?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api) splits your own audio file. TemPolor's own [developer API](https://platform.tempolor.com/docs/6665893m0) charges $0.05 for each split (as of December 2026).

### Is there a TemPolor MCP server?

Yes, through useapi.net: a hosted [TemPolor MCP server](https://useapi.net/docs/api-tempolor-v1/mcp?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api) with 20 tools for songs, instrumentals, MIDI files and stems, on your TemPolor subscription, with nothing to install. The Claude app and ChatGPT sign in with OAuth. It is the TemPolor server in the official MCP Registry, as `net.useapi/tempolor`.

### How many TemPolor accounts can I connect?

Through useapi.net, one [$15 a month subscription](https://useapi.net/docs/subscription?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api) covers every API and 3 TemPolor accounts, and each extra $10 a month adds 3 more. One account runs up to 10 jobs at the same time, and a new job goes to an account with a free place.

More answers: [TemPolor API questions](https://useapi.net/docs/api-tempolor-v1?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api#questions).

## Tutorials and videos

- [Suno API Alternative: ACE Music, Mureka, Lyria 3.5, TemPolor and MiniMax](https://useapi.net/docs/articles/suno-api-alternative?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api). Also in [中文](https://useapi.net/docs/articles/suno-api-alternative-zh?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api) · [日本語](https://useapi.net/docs/articles/suno-api-alternative-ja?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api) · [Español](https://useapi.net/docs/articles/suno-api-alternative-es?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api) · [Português](https://useapi.net/docs/articles/suno-api-alternative-pt?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api) · [Tiếng Việt](https://useapi.net/docs/articles/suno-api-alternative-vi?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api) · [Bahasa Indonesia](https://useapi.net/docs/articles/suno-api-alternative-id?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api) · [ไทย](https://useapi.net/docs/articles/suno-api-alternative-th?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api)
- [Five AI Music APIs on the Same Six Briefs: ACE Music v1, TemPolor v4.8, MiniMax Music-3.0, Lyria 3.5 and Mureka V9.5](https://useapi.net/docs/articles/ai-music-flagships-compared?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api), with the [Node.js scripts](https://github.com/useapi/ai-music-comparison/tree/main/same-brief-four-flagships) and the [video](https://www.youtube.com/watch?v=MSUGckk4JqU). Also in [中文](https://useapi.net/docs/articles/ai-music-flagships-compared-zh?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api) · [日本語](https://useapi.net/docs/articles/ai-music-flagships-compared-ja?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api) · [Español](https://useapi.net/docs/articles/ai-music-flagships-compared-es?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api) · [Português](https://useapi.net/docs/articles/ai-music-flagships-compared-pt?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api) · [Tiếng Việt](https://useapi.net/docs/articles/ai-music-flagships-compared-vi?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api) · [Bahasa Indonesia](https://useapi.net/docs/articles/ai-music-flagships-compared-id?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api) · [ไทย](https://useapi.net/docs/articles/ai-music-flagships-compared-th?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api)
- Songs to hear: [TemPolor in several languages](https://useapi.net/blog/260321?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api), made with v4.5

More music APIs with examples: [mureka-api](https://github.com/useapi/mureka-api), [flowmusic-api](https://github.com/useapi/flowmusic-api) (Google's Lyria 4) and [acemusic-api](https://github.com/useapi/acemusic-api).

## About useapi.net

[useapi.net](https://useapi.net/?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api) is a third-party REST API for AI services, not affiliated with TemPolor. The TemPolor API runs on your [TemPolor subscription](https://www.tempolor.com/pricing), so your songs and instrumentals count against your plan's monthly tracks (Ultra has no track limit, though after heavy use TemPolor can limit an account to about 300 songs a day) instead of metered developer-API pricing. See the models and pricing on the [TemPolor API overview](https://useapi.net/docs/api-tempolor-v1?utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api).

Is TemPolor working right now? See the [status page](https://useapi.net/status?api=tempolor&utm_source=github.com&utm_medium=referral&utm_campaign=tempolor-api).

Visit our [Discord Server](https://discord.gg/w28uK3cnmF) or [Telegram Channel](https://t.me/use_api) for any support questions and concerns.

We regularly post guides and tutorials on the [YouTube Channel](https://www.youtube.com/@useapi-net).

## License

The example code in this repository is released under the [MIT License](./LICENSE). It covers the example scripts only, not the useapi.net service or API.
